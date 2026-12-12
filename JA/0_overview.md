# (0) Ruby 処理系の概念マップ

`ruby foo.rb` と打ったとき、Ruby 処理系（MRI）は何をしているのでしょうか。この章では、MRI の部品を一つずつ取り上げて、それぞれが何をしているのか、ソースコードのどこを読めばいいのかを書きます。言語処理系について知らなくても読めるように書いたつもりです。

全部わかる必要はありません。気になった部品のファイルを開いてみるきっかけになれば十分です。

* ファイル名は、`ruby/` ディレクトリ（[(2)](2_mri_structure.md) で clone したもの）からの相対パスです。
* コマンドの出力は、2026 年 12 月の master（ruby 4.1.0dev）で取ったものです。ビルドした ruby で試してみてください。
* 関数名は、ソースの中を `grep -n '^関数名' *.c` のように探すと、定義が見つかります。

## 全体図

```mermaid
flowchart LR
  src["foo.rb<br>(ソースコード)"] --> parse["① 構文解析<br>prism/"]
  parse --> ast["構文木<br>(AST)"]
  ast --> comp["② コンパイル<br>prism_compile.c"]
  comp --> iseq["命令列<br>(ISeq)"]
  iseq --> vm["③ VM で実行<br>vm*.c"]
  iseq -. よく動く所だけ .-> jit["④ JIT<br>yjit/ zjit/"]
  jit --> native["機械語"]
  vm <--> obj["⑤ オブジェクト"]
  vm <--> meth["⑥ クラスとメソッド"]
  obj <--> gc["⑦ GC"]
  vm <--> conc["⑧ Thread / Ractor"]
```

上の段（①〜④）は、プログラムを読んで動かすまでの流れです。下の段（⑤〜⑧）は、動かしている間に使う仕組みです。

## そもそも言語処理系とは

CPU が直接実行できるのは、**機械語**と呼ばれる、数値の並びで書かれた単純な命令だけです。「メモリのこの番地の値を読む」「2 つの値を足す」「条件が成り立てばあの番地へ飛ぶ」といった命令です。`[1, 2, 3].map { |x| x * 2 }` のような Ruby のプログラムを、CPU はそのままでは実行できません。

人間が書いたプログラムを受け取って、実行できるようにするプログラムを**言語処理系**と呼びます。`ruby` コマンドは Ruby の言語処理系です。

処理系の作り方には、大きく分けて 2 通りあります。

* **コンパイラ**: プログラムを前もって機械語に変換しておく（C 言語の `gcc` など）。実行は速いのですが、変換に時間がかかります。
* **インタプリタ**: プログラムを読みながら、その場で実行する。手軽ですが、遅くなりがちです。

MRI はその中間で、次のように動きます。

1. Ruby のプログラムを、まず VM（仮想マシン）用の命令列に変換する（コンパイル）
2. その命令列を、C で書かれた VM が 1 命令ずつ実行する（インタプリタ）
3. 何度も実行される部分は、実行中に機械語へ変換する（JIT コンパイラ）

Java や Python なども、似た作りをしています。

## ① 構文解析: 文字の並びを構文木にする

ソースコードは、ただの文字の並びです。これを、プログラムの構造として読み取るのが構文解析です。

### 中で起きていること

細かく見ると、2 つの段階があります。

1. **字句解析**: 文字の並びを、**トークン**（単語のようなもの）に区切る。`x = 1 + 2` は `x`、`=`、`1`、`+`、`2` の 5 つになります。
2. **構文の組み立て**: トークンの並びを、文法に従って組み立てる。「`x` に代入する。値は `1` の `+` メソッドを `2` を引数にして呼んだ結果」という構造になります。

できあがった構造は木の形をしていて、**構文木**（AST: Abstract Syntax Tree）と呼ばれます。文法の誤り（`SyntaxError`）は、この段階で見つかります。

MRI の既定のパーサは Prism（`prism/`）です。Ruby 3.4 から既定になりました。Prism は C で手書きされたパーサで、トークンを 1 つ切り出しては組み立てる、を交互に進めます。従来のパーサ `parse.y` も残っていて、`ruby --parser=parse.y` で使えます。`parse.y` は文法の定義ファイルで、ビルドのときにパーサジェネレータ lrama がこれを C のコードに変換します。

### 読むならここ

* `ruby.c` の `process_options()`: コマンドラインのオプションを解釈して、スクリプトを読み込むところ。`ruby` コマンドの入口です。そこから `prism_script()` でパースします。
* `prism/prism.c` の `pm_parse()`: パースの入口。字句解析は `parser_lex()` です。
* `prism/config.yml`: 構文木のノードの種類（`CallNode`、`IntegerNode` など）の一覧です。

### 見てみよう

```
$ cat a.rb
x = 1 + 2
p x
$ ./ruby --dump=parsetree a.rb
@ ProgramNode (location: (1,0)-(2,3))
+-- locals: [:x]
+-- statements:
    @ StatementsNode (location: (1,0)-(2,3))
    +-- body: (length: 2)
        +-- @ LocalVariableWriteNode (location: (1,0)-(1,9))
        |   +-- name: :x
        |   +-- value:
        |   |   @ CallNode (location: (1,4)-(1,9))
        |   |   +-- receiver:
        |   |   |   @ IntegerNode (location: (1,4)-(1,5))
        |   |   |   +-- value: 1
        |   |   +-- name: :+
        |   |   +-- arguments:
        |   |   |   ... (2 が入っている)
（長いので一部省略）
```

`1 + 2` は、`1` をレシーバとして `+` メソッドを呼ぶ `CallNode` として読まれています。Ruby では、足し算もメソッド呼び出しです。

## ② コンパイル: 構文木を命令列にする

構文木をそのままたどって実行することもできますが、遅いので、MRI は構文木を VM 用の命令列に変換してから実行します。この変換がコンパイルで、できた命令列を MRI では **ISeq**（Instruction Sequence）と呼びます。

### 中で起きていること

コンパイラは構文木を根から順にたどり、ノードの種類ごとに決まった命令を出していきます。例えば `CallNode`（メソッド呼び出し）なら、「レシーバを計算する命令」「引数を計算する命令」「メソッドを呼ぶ命令」をこの順に出します。レシーバや引数もまたノードなので、同じ処理を再帰的に呼びます。

命令を出し終わったら、次の後処理をします。

* **最適化**: 無駄な命令を消したり、よく使う命令の組み合わせを、専用の速い命令に置き換えたりします（のぞき穴最適化、peephole optimization）。
* **番地の確定**: `if` やループの飛び先を、命令列の中の番地に置き換えます。

ISeq は、プログラム全体に 1 つではなく、メソッドやブロックごとに 1 つ作られます。

### 読むならここ

* `prism_compile.c` の `pm_compile_node()`: ノードの種類ごとの巨大な `switch` 文です。`case PM_CALL_NODE:` のように、気になるノードを探して読んでみてください。
* `compile.c` の `iseq_peephole_optimize()`: のぞき穴最適化。`iseq_set_sequence()` が番地を確定して、最終的な命令列を作ります。
* `insns.def`: VM の命令の定義です。命令ごとに、名前、オペランド（命令に付く値）、スタックから取る値と積む値、処理の中身が書かれています。ここに命令を足すと、VM に新しい命令が増えます。
* `vm_core.h` の `struct rb_iseq_constant_body`: ISeq の中身を表す構造体です。

### 見てみよう

```
$ ./ruby --dump=insns a.rb
== disasm: #<ISeq:<main>@a.rb:1 (1,0)-(2,3)>
local table (size: 1, argc: 0 [opts: 0, rest: -1, post: 0, block: -1, kw: -1@-1, kwrest: -1])
[ 1] x@0
0000 putobject_INT2FIX_1_                                             (   1)[Li]
0001 putobject                              2
0003 opt_plus                               <calldata!mid:+, argc:1, ARGS_SIMPLE>[CcCr]
0005 setlocal_WC_0                          x@0
0007 putself                                                          (   2)[Li]
0008 getlocal_WC_0                          x@0
0010 opt_send_without_block                 <calldata!mid:p, argc:1, FCALL|ARGS_SIMPLE>
0012 leave
```

「1 を積む」「2 を積む」「足す（`opt_plus`）」「`x` に入れる」「`self` を積む」「`x` を積む」「`p` を呼ぶ」「終わる」と読めます。Ruby の 2 行が、8 つの命令になりました。

`putobject_INT2FIX_1_` は「1 を積む」専用の命令で、`putobject 1` を最適化で置き換えたものです。`opt_plus` も、`+` の呼び出しを専用の命令にしたものです（③で中身を読みます）。

Ruby の中からも、`RubyVM::InstructionSequence.compile("1 + 2").disasm` で同じものが見られます。

## ③ VM: 命令列を実行する

VM（Virtual Machine、仮想マシン）は、②の命令列を先頭から 1 つずつ読んで実行するプログラムです。CPU を C でまねしたもの、と考えるとわかりやすいかもしれません。

### 中で起きていること

MRI の VM は**スタックマシン**です。値を一時的に置いておく場所として、**スタック**（積み上げた皿の山のようなもの）を使います。スタックには、上に積む（push）ことと、上から取る（pop）ことしかできません。②の例は、次の順に実行されます。

1. `putobject_INT2FIX_1_`: 1 を積む → `[1]`
2. `putobject 2`: 2 を積む → `[1, 2]`
3. `opt_plus`: 上の 2 つを取って足し、結果を積む → `[3]`
4. `setlocal_WC_0 x`: 上から取って、ローカル変数 `x` に入れる → `[]`

VM の本体は、「次の命令を読む → その命令の処理をする」を繰り返す大きなループです。

メソッドを呼ぶときは、そのメソッド用の作業場所（**フレーム**）を新しく積みます。フレームには、次に実行する命令の位置、`self`、ローカル変数の場所などが入っています。メソッドから戻るとフレームを片付けて、呼び出し元の続きから実行します。例外のバックトレースの 1 行 1 行は、このフレームに対応しています。

呼ばれたメソッドが Ruby で書かれていれば、その ISeq の先頭から実行します。C で書かれていれば、その C 関数を呼びます。

### `opt_plus` の中身

`insns.def` で `opt_plus` を探すと、こう書いてあります。

```c
DEFINE_INSN
opt_plus
(CALL_DATA cd)
(VALUE recv, VALUE obj)
(VALUE val)
{
    val = vm_opt_plus(recv, obj);

    if (UNDEF_P(val)) {
        CALL_SIMPLE_METHOD();
    }
}
```

`vm_insnhelper.c` の `vm_opt_plus()` は、両方が整数（Fixnum）ならその場で足します。Float 同士、String 同士、Array 同士も、ここで直接処理します。ただし、どれもその `+` が再定義されていないときだけです。それ以外は `Qundef`（「ここでは処理しなかった」という印）を返し、普通のメソッド呼び出し（`CALL_SIMPLE_METHOD()`）に回ります。`1 + 2` のようなよくある計算で、メソッド探索を省くためです。

再定義のチェックがあるので、`Integer#+` を書き換えると、ちゃんとそれが呼ばれます。

```
$ ./ruby -e 'p 1 + 2
class Integer; def +(o) = 42; end
p 1 + 2'
3
42
```

### 読むならここ

* `insns.def` の `opt_plus` と、`vm_insnhelper.c` の `vm_opt_plus()`: 上で見たところ。
* `vm_exec.c` の `vm_exec_core()`: VM のループ本体です。各命令の処理は、ビルドのときに `insns.def` から生成される `vm.inc`（ビルドディレクトリにあります）に並んでいます。
* `vm_insnhelper.c` の `vm_sendish()`: メソッド呼び出し命令の処理。メソッドを探して、Ruby のメソッドなら `vm_push_frame()` でフレームを積み、C のメソッドなら `vm_call_cfunc()` で C 関数を呼びます。
* `vm_core.h` の `rb_control_frame_t`: フレームの中身です。`pc`（次の命令の位置）、`sp`（スタックの一番上）、`self`、`iseq` などがあります。

## ④ JIT: よく動く部分を機械語にする

VM は、命令を 1 つ実行するたびに「次の命令を読んで、どの命令か調べる」手間がかかります。そこで、何度も実行される部分を実行中に機械語に変換して、次からはそれを直接 CPU で実行します。これが **JIT**（Just-In-Time）コンパイラです。一度しか動かない部分まで変換すると、変換の時間がむだになるので、よく動く部分だけを変換します。

MRI には JIT が 2 つあり、どちらも Rust で書かれています。

* **YJIT**（`yjit/`）: Ruby 3.1 から入っていて、実際のアプリケーションで広く使われています。
* **ZJIT**（`zjit/`）: Ruby 4.0 で入った新しい JIT です（experimental）。

`./ruby --yjit foo.rb`、`./ruby --zjit foo.rb` で有効になります。ビルドには Rust のコンパイラが必要です。

### 中で起きていること

YJIT は、メソッドが一定の回数（既定で 30 回、ISeq が多いプログラムでは 120 回）呼ばれると、そのメソッドの ISeq を機械語に変換します。変換するときに、実際に動いている値を見て、「ここは整数が来る」という前提で専用の機械語を作ります。`opt_plus` なら、整数の足し算をする数個の CPU 命令になります。前提が外れた（整数でない値が来た）ときは、別の機械語を作るか、VM に処理を戻します。

ZJIT は、命令列をいったん独自の中間表現（HIR）に変換して最適化してから、機械語を作ります。

### 読むならここ

* `vm.c` の `jit_exec()`: VM から JIT で作った機械語に入るところ。
* `yjit/src/codegen.rs` の `gen_opt_plus()`: `opt_plus` 命令から機械語を作るところ。③の `vm_opt_plus()` と見比べてみてください。
* `zjit/src/hir.rs`: ZJIT の中間表現。

## ⑤ オブジェクト: 値はメモリの中でどう表されているか

Ruby では、数値も文字列も `nil` も、すべてオブジェクトです。C で書かれた MRI の中では、どのオブジェクトも `VALUE` という 1 つの型で扱います。`VALUE` の中身は、ポインタと同じ大きさの整数です。

### 中で起きていること

`VALUE` には 2 種類あります。

* **即値**: 小さな整数（Fixnum）、`nil`、`true`、`false`、シンボル、一部の浮動小数点数（Flonum）は、`VALUE` の数値そのものに値を埋め込んでいます。メモリを確保しないので速いです。下位のビットを見れば、どの種類かがわかります。例えば Fixnum は一番下のビットが 1 で、整数 `n` は `2n+1` という数値で表されます。`nil` は 4 です。
* **ポインタ**: それ以外（文字列、配列、自分で作ったクラスのインスタンスなど）は、ヒープ（メモリ上のオブジェクト置き場）の番地です。指す先の先頭には、どのオブジェクトにも共通の `struct RBasic` があり、`flags`（オブジェクトの種類や、freeze されているかなど）と `klass`（クラス）が入っています。その後ろに、種類ごとの中身が続きます。文字列なら、文字の並びとその長さです。

`Object.new` は、`rb_obj_alloc()` から GC（⑦）にメモリを 1 つもらって、`RBasic` を埋めます。

インスタンス変数を入れると（`rb_ivar_set()`）、オブジェクトの **shape**（形）が変わります。shape は「どの順にどのインスタンス変数を持っているか」を表していて、同じ順にインスタンス変数を作ったオブジェクトは同じ shape になります。shape が同じなら `@x` が何番目にあるかも同じなので、インスタンス変数の読み書きでキャッシュが効きます。

### 読むならここ

* `include/ruby/internal/special_consts.h`: `Qnil` などの即値の定義。ビットの割り当てがコメントに書いてあります。
* `include/ruby/internal/core/rbasic.h` の `struct RBasic`、`include/ruby/internal/core/rstring.h` の `struct RString`: オブジェクトのメモリ上の形。
* `object.c` の `rb_obj_alloc()`: オブジェクトを作るところ。
* `variable.c` の `rb_ivar_set()` と、`shape.h` の `struct rb_shape`: インスタンス変数と shape。

### 見てみよう

```ruby
p 1.object_id, 2.object_id  #=> 3, 5   (2n+1)
p nil.object_id             #=> 4

require 'objspace'
puts ObjectSpace.dump("hello")
#=> {"address":"0x7cfbc0e02cc8", "type":"STRING", ..., "slot_size":40, ..., "value":"hello", "encoding":"UTF-8", ...}
```

`"hello"` は、ヒープ上の 40 バイトのスロットに置かれた `STRING` です。

```ruby
require 'objspace'
class Point;  def initialize(x, y) = (@x = x; @y = y); end
class Point2; def initialize(x, y) = (@y = y; @x = x); end
[Point.new(1, 2), Point.new(3, 4), Point2.new(5, 6)].each do |o|
  puts ObjectSpace.dump(o)[/"shape_id":\d+/]
end
#=> "shape_id":117
#   "shape_id":117
#   "shape_id":119
```

`@x`、`@y` の順に作った 2 つは同じ shape で、逆の順に作った `Point2` は別の shape になっています（番号は環境によって変わります）。

## ⑥ クラスとメソッド: `obj.foo` で何が呼ばれるか

### 中で起きていること

クラスはそれぞれ**メソッドテーブル**（メソッド名から、メソッドの中身への対応表）を持っています。`obj.foo` を実行すると、VM はまず `obj` のクラスのテーブルで `foo` を探し、なければ親クラスのテーブルを探し、と継承をさかのぼって探します。これを**メソッド探索**と呼びます。`include` したモジュールは、この継承の並びの中に差し込まれます。

```ruby
p Integer.ancestors
#=> [Integer, Numeric, Comparable, Object, Kernel, BasicObject]
```

毎回さかのぼって探すと遅いので、メソッドを呼ぶ場所ごとに、前回見つけたメソッドを覚えておきます（**インラインキャッシュ**）。次に同じクラスのオブジェクトが来たら、探さずにそれを使います。どこかでメソッドが定義されたり再定義されたりすると、関係するキャッシュは捨てられます。`--dump=insns` の出力に出てくる `<calldata!mid:+, ...>` は、呼び出しの情報（メソッド名や引数の数）とこのキャッシュを組にしたもの（call data）です。

メソッドには、中身の種類がいくつかあります。

* **C で書かれたメソッド**: 組み込みクラスのメソッドの多くがこれです。C の関数を `rb_define_method()` でメソッドテーブルに登録しています。[(3)](3_practice.md) で `Array#second` を足すのが、これです。
* **Ruby で書かれた組み込みメソッド**: `array.rb`、`kernel.rb` などにあり、ビルドのときに処理系に組み込まれます。
* **ユーザが Ruby で書いたメソッド**: ②で ISeq になって、③の VM で実行されます。

```ruby
p [].method(:first).source_location  #=> ["<internal:array>", 129]   array.rb に Ruby で書かれている
p [].method(:each).source_location   #=> nil                          C で書かれている
```

### 読むならここ

* `method.h` の `rb_method_entry_t`: メソッドテーブルに入っているもの。
* `vm_method.c` の `search_method()`: 継承をさかのぼって探すところ。`rb_add_method_cfunc()` は、`rb_define_method()` が C の関数をテーブルに登録するところです。
* `vm_insnhelper.c` の `vm_search_method()` と、`vm_callinfo.h` の `struct rb_callcache`: インラインキャッシュ。
* `class.c` の `rb_include_module()`: モジュールを継承の並びに差し込むところ。

## ⑦ GC: いらなくなったオブジェクトを片付ける

プログラムはオブジェクトを次々に作ります。使い終わったものを片付けないと、そのうちメモリが足りなくなります。C 言語ではプログラマが自分で `free()` しますが、Ruby では、もうどこからも使われていないオブジェクトを処理系が見つけて、自動で片付けます。これが **GC**（Garbage Collection、ゴミ集め）です。

### 中で起きていること

オブジェクトは、ヒープの中の決まった大きさの区画（**スロット**、40 バイトなど）に 1 つずつ置かれます。空いているスロットがなくなると、GC が動きます。

MRI の GC は、基本的に **mark & sweep** です。

1. **mark**: 確実に使われているもの（ルート）から始めて、参照をたどり、届いたオブジェクトに印を付けていきます。ルートは、VM のスタックやローカル変数、グローバル変数、定数などです。配列ならその要素、オブジェクトならインスタンス変数、というように、種類ごとに「何を指しているか」をたどります。
2. **sweep**: ヒープ全体を見て、印が付いていないオブジェクトのスロットを空きに戻します。

毎回すべてのオブジェクトをたどると時間がかかるので、**世代別 GC** にしています。「作ってすぐ捨てられるオブジェクトが多い」という経験則があるので、何度かの GC を生き延びたオブジェクトは old（古い）として、ふだんの GC（minor GC）では調べません。全部を調べる GC（major GC）は、たまにだけ行います。

ただし、old なオブジェクトが新しいオブジェクトを指すようになると、minor GC ではその新しいオブジェクトに印が付かず、まだ使っているのに片付けられてしまいます。そこで、オブジェクトの中に参照を書き込むときには **write barrier** という処理を通して、「old から新しいものへの参照ができた」ことを GC に知らせます。C でオブジェクトの中身を直接書き換えるコードがこれを忘れると、GC がらみの、再現しにくいバグになります（[(4)](4_bug.md) の GC のバグの話につながります）。

GC の実装は差し替えられるようになっていて、`gc.c` が共通部分、`gc/default/default.c` が標準の GC です。`gc/mmtk/` は別の GC の実装です。

### 読むならここ

* `gc/default/default.c` の `rb_gc_impl_new_obj()`: 空きスロットを 1 つ渡すところ。空きがなければここから GC が始まります。
* `gc/default/default.c` の `gc_start()`、`gc_marks()`、`gc_sweep()`: GC の流れ。
* `gc.c` の `rb_gc_mark_roots()`: ルートの一覧。`rb_gc_mark_children()` は、オブジェクトの種類ごとに「何を指しているか」をたどるところです。
* `gc.c` の `rb_gc_writebarrier()`: write barrier。

### 見てみよう

```ruby
p GC.count       # これまでに GC が動いた回数
GC.start
p GC.count       # 1 増える
p GC.stat(:minor_gc_count), GC.stat(:major_gc_count)
```

## ⑧ Thread と Ractor: 同時に動かす

### 中で起きていること

**Thread** は、OS のスレッドの上で動きます。ただし、Ruby のコードを実行できるのは、**GVL**（Global VM Lock）というロックを持っている 1 つのスレッドだけです。ほかのスレッドは GVL が空くのを待ちます。

GVL は、次のようなときに手放されます。

* ファイルやネットワークの読み書き、`sleep` などで待つとき。待っている間に、ほかのスレッドが Ruby のコードを実行できます。
* 同じスレッドが一定時間実行し続けたとき。ほかのスレッドに順番を回します。

このため、待ち時間の多い処理は Thread で速くなりますが、計算ばかりの処理は、CPU のコアがいくつあっても同時には進みません。GVL があるおかげで、VM の中身やオブジェクトを複数のスレッドが同時に書き換えて壊す心配がない、という面もあります。

**Ractor** は、Ruby のコードを本当に同時に（並列に）実行するための仕組みです。GVL は Ractor ごとに 1 つあるので、別々の Ractor は別々の CPU コアで同時に動けます。そのかわり、Ractor の間では、書き換えられるオブジェクトを共有できません。共有できるのは、整数や、freeze されていて中身も全部 freeze されているオブジェクトなど（**shareable なオブジェクト**）だけです。それ以外のオブジェクトを別の Ractor に送ると、コピーが渡ります（`move: true` を付けると、コピーせずに渡して、送った側からは使えなくなります）。どのオブジェクトも、書き換えられるのは 1 つの Ractor からだけ、というわけです。

**Fiber** は、1 つのスレッドの中で、処理を途中で止めたり、再開したりする仕組みです。

### 読むならここ

* `thread.c` の `thread_create_core()`: `Thread.new` がスレッドを作るところ。
* `thread_sched.c` の `thread_sched_to_running()`、`thread_sched_to_waiting()`: GVL を受け取る・手放すところ。
* `thread.c` の `rb_thread_call_without_gvl()`: GVL を手放して C の関数を呼ぶ関数。IO の処理などで使われています。
* `ractor.c` の `ractor_create()`、`rb_ractor_make_shareable()`、`ractor_sync.c` の `ractor_send()`、`ractor_receive()`: Ractor の作成、shareable にする処理、メッセージのやりとり。
* `cont.c`: Fiber。

Thread と Ractor の違いは、[(7) Ractor を触ってみよう](7_ractor.md) で実際に試します。

## ⑨ ライブラリと `require`

`ruby` コマンドに最初から入っている機能にも、いくつかの種類があります。

| 種類 | 例 | 場所 |
|---|---|---|
| 組み込みクラス | `String`、`Array`、`Hash`、`Integer`、`Set` | `string.c`、`array.c` などと `*.rb` |
| 拡張ライブラリ（C で書かれた標準添付ライブラリ） | `json`、`openssl` | `ext/` |
| 標準ライブラリ（Ruby で書かれたもの） | `fileutils`、`optparse` | `lib/` |
| bundled gems（gem として同梱） | `minitest`、`rake` | ビルドのときに取ってくる |

### 中で起きていること

`require 'json'` を実行すると、次のことが起きます。

1. `$LOAD_PATH` に並んだディレクトリを順に見て、`json.rb` や `json.so` を探す
2. 見つかったファイルがすでに読み込み済みでないか、`$LOADED_FEATURES` で確かめる
3. Ruby のファイルなら、①〜③の流れでパースして実行する。`.so`（C の拡張ライブラリ）なら、OS の機能で読み込んで、`Init_json` のような名前の初期化関数を呼ぶ（[(3)](3_practice.md) の拡張ライブラリの演習で書く `Init_array_second` が、これです）

実は、`require` は RubyGems によって上書きされていて、まず gem を探す処理が走ります。

### 読むならここ

* `load.c` の `require_internal()`: `require` の本体。読み込み済みかどうかは `rb_feature_p()` で確かめます。
* `dln.c` の `dln_load()`: `.so` を読み込んで、`Init_` で始まる関数を呼ぶところ。
* `lib/rubygems/core_ext/kernel_require.rb`: RubyGems が上書きした `require`。

### 見てみよう

```ruby
require 'json'
p $LOADED_FEATURES.grep(/json/).first(3)
#=> [".../json/version.rb", ".../json/common.rb", ".../x86_64-linux/json/ext/parser.so"]
p method(:require).source_location
#=> ["<internal:.../rubygems/core_ext/kernel_require.rb>", 36]
```

`require 'json'` の 1 行で、Ruby のファイルと `.so` の両方が読み込まれています。

[(8) Ruby::Box](8_box.md) は、この読み込み先や読み込み済みの一覧を、箱ごとに分ける仕組みです。

文字列がどの文字コード（UTF-8 など）で書かれているかは**エンコーディング**として扱われ、`encoding.c` と `enc/` にあります。

## ⑩ 処理系を開発するための道具

MRI 自体を開発するための仕組みです。ほかの章で詳しく扱います。

* **ビルド**: MRI のビルドには Ruby が必要です（`parse.y` や `insns.def` から C のコードを生成するのに Ruby を使うため）。まず最小限の `miniruby` を作り、それを使って残りを作ります。→ [(2)](2_mri_structure.md)
* **テスト**: `bootstraptest/`、`test/`、`spec/` の 3 種類があります。→ [(1)](1_culture.md)、[(2)](2_mri_structure.md)
* **デバッグ**: `make gdb`、gdb の `rp` コマンド、C のコードに埋め込む `bp()`。→ [(3)](3_practice.md)、[(4)](4_bug.md)
* **性能の計測**: → [(5)](5_performance.md)

## 部品と章の対応

| 部品 | まず読むところ | 関係する章 |
|---|---|---|
| ① 構文解析 | `prism/prism.c` の `pm_parse()` | [(2)](2_mri_structure.md) |
| ② コンパイル | `prism_compile.c` の `pm_compile_node()`、`insns.def` | [(3)](3_practice.md) の発展演習 |
| ③ VM | `vm_insnhelper.c` の `vm_opt_plus()`、`vm_sendish()` | [(4)](4_bug.md)、[(5)](5_performance.md) |
| ④ JIT | `yjit/src/codegen.rs` の `gen_opt_plus()` | [(5)](5_performance.md) |
| ⑤ オブジェクト | `struct RBasic`、`rb_ivar_set()` | [(3)](3_practice.md)、[(4)](4_bug.md) |
| ⑥ クラスとメソッド | `vm_method.c` の `search_method()` | [(3)](3_practice.md) |
| ⑦ GC | `gc/default/default.c` の `gc_marks()`、`gc_sweep()` | [(4)](4_bug.md)、[発展課題](tasks.md) |
| ⑧ Thread・Ractor | `thread_sched.c`、`ractor.c` | [(7)](7_ractor.md) |
| ⑨ ライブラリ | `load.c` の `require_internal()` | [(3)](3_practice.md)、[(8)](8_box.md) |

読んでいてわからないところは、コーディングエージェントに「`vm_insnhelper.c` の `vm_sendish()` は何をしている？」のように聞くと、たいてい答えてくれます。答えが本当かどうかは、`bp()` を入れて止めてみたり、`printf` を足してみたりして、自分で確かめてみてください。
