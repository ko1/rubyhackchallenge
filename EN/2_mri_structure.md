# (2) MRI source code structure

## About this document

This document introduces the structure of the MRI source code.
It also introduces the minimum required knowledge for hacking on MRI.

There are the following topics:

* Exercise: Clone the MRI source code.
* Exercise: Build MRI and install built binaries.
* Use LLMs and coding agents as much as you like.
* Exercise: Execute Ruby programs with the Ruby you built.
* MRI source code structures.
* Ruby's build process.
* Exercise: the 1st hack. Change the version description.

## Assumptions

The following commands assume an Unix-like environment, such as Linux, macOS, etc. If you're using a Windows environment, you will need to refer to other resources.

NOTE: Example Dockerfiles with the packages needed for building MRI are available in [`docker/`](../docker/) of this repository (`docker build -f docker/Dockerfile.noble .`). Use them if you don't want to install the dependencies on your machine.

We assume the use of the following directory structure:

* `workdir/`
  * `ruby/` <- git cloned directory
  * `build/` <- build directory (`*.o` files and other compilation artifacts are stored here)
  * `install/` <- install directory (`workdir/install/bin/ruby` is the installed binary)

The commands `git`, `ruby`, `autoconf`, `gcc` (or `clang`, etc), and `make` are required.
Standard Ruby extensions (such as zlib, openssl, etc.) will be built if the libraries they depend on are available.

A `ruby` command is required because some of the tools that generate source code during the build are written in Ruby (it is called `BASERUBY`). It needs to be reasonably new (3.1 or later at the time of writing), so if the `ruby` shipped with your OS is old, use one installed with rbenv or similar.

If you use `apt-get` (or `apt`) for package management in your environment, then you can get all dependencies with the following command:

```
$ sudo apt-get install git ruby autoconf gcc make zlib1g-dev libffi-dev libreadline-dev libgdbm-dev libssl-dev libyaml-dev
```

If you would like to install other than `apt-get`, see for example [Home · rbenv/ruby\-build Wiki](https://github.com/rbenv/ruby-build/wiki)

NOTE: Ruby has two JIT compilers, YJIT and ZJIT, and both are written in Rust. If `rustc` is available, they are built together with Ruby (YJIT needs rustc 1.58 or later, ZJIT needs 1.85 or later). Without `rustc` the build still succeeds and you get a Ruby without JIT. Pass `--disable-yjit --disable-zjit` to `configure` if you want to leave them out explicitly.

NOTE: The up-to-date list of dependencies is in the source tree: [`doc/contributing/building_ruby.md`](https://github.com/ruby/ruby/blob/master/doc/contributing/building_ruby.md).

## Exercise: Clone the MRI source code

Use the following commands:

1. `$ mkdir workdir`
2. `$ cd workdir`
3. `$ git clone https://github.com/ruby/ruby.git` # The cloned source code will be available in `workdir/ruby`

Due to limited network bandwidth at the venue, please clone the source code at home.

## Exercise: Build MRI and install built binaries

1. Check the required commands described above.
2. `$ cd workdir/` # Move to `workdir`
3. `$ cd ruby` # Move to `workdir/ruby`
4. `$ ./autogen.sh`
5. `$ cd ..`
6. `$ mkdir build` # Create `workdir/build`
7. `$ cd build`
8. `$ ../ruby/configure --prefix=$PWD/../install --enable-shared`
  * the `prefix` option specifies an install directory. You can specify the directory of your choice by supplying the full absolute path (in this case, `workdir/install` is specified).
  * users of `Homebrew` will need to add the following options `--with-openssl-dir="$(brew --prefix openssl)" --with-readline-dir="$(brew --prefix readline)" --disable-libedit`
  * `-C` (or `--config-cache`) makes the next `configure` runs faster.
  * If you are going to hack and debug MRI, a build without optimization and with the debugging code enabled is convenient: `cppflags="-DRUBY_DEBUG=1" --enable-debug-env optflags="-O0 -fno-omit-frame-pointer"` (with `RUBY_DEBUG=1`, assertions are enabled and you notice your bugs earlier).
9. `$ make -j` # Run build. `-j` specifies *parallel build*.
  * Now you should have the `ruby` and `miniruby` commands in `workdir/build`.
  * The extension libraries are stored in `.ext/`.
10. `$ make install`
  * Now everything is installed into `../install`, that is, `workdir/install`. Take a look at what is actually installed there.
  * Tip: for a faster install, instead run `make install-nodoc` to install ruby without rdoc/ri documentation.
11. `$ ../install/bin/ruby -v` will show the version description of your installed ruby command, so you can confirm that Ruby is installed (`ruby -v` prints the version and exits).

NOTE: Running `make` with the `V=1` option (i.e. `make V=1 -j`, etc.) will output the full commands that are executed during the build. By default, `V=0` is specified and detailed output is suppressed.

NOTE: With `make -j`, compilation and other processes run in parallel, which can make the build finish faster. You can limit the number of parallel processes with a number, such as `make -j4`.

The above steps mainly do the following:

* Generate the `configure` script with `autoreconf` (run by `autogen.sh`)
* Generate `Makefile` with `configure`
* Generate `./ruby` with `make` (running `make` alone means `make all`). This consists of several steps:
  * Generate `./miniruby` with `make miniruby`
  * Generate the encoding-related extension libraries with `make encs`
  * Generate the extension libraries with `make exts`
  * Generate `./ruby` with `make ruby`
* Populate the install directory with `make install` (rdoc/ri documentation is also generated here)

You can do the two `make` invocations in one with `make all install`.

### If a build you haven't run for a while fails

If you have built Ruby in the above way before, the `make` command may fail.
In that case, run

```
make clean
```

to remove old files and directories, and then run `make` again.

If it still fails,

```
make distclean
```

and starting over from `configure` may work.

## Use LLMs and coding agents as much as you like

Hacking MRI used to have three walls in front of the first step: the C language, a huge source tree, and a set of conventions you just had to know. With LLMs (and coding agents), **those walls are a lot lower now. Please use them.**

This document was not written to make you suffer through builds. "Clone the Ruby source code and build it" is often something you can just ask an agent to do. If that gets you moving, that is the best outcome.

They are especially good at:

* **Getting the build to pass.** Most build errors are environment-specific: a missing library, a version that is too old, Homebrew putting things somewhere else. Paste the command you ran and the error message, with your OS and versions, and you usually get a good guess right away.
* **Navigating the source.** "What does `rb_ary_entry()` do?" "Who calls this function?" "What is this field of `rb_control_frame_t`?" You don't need to understand the whole tree to find where to look.
* **Learning MRI's conventions.** The meaning of the last argument of `rb_define_method()`, converting between `VALUE` and C values (`INT2NUM` / `NUM2INT` and friends), the format string of `rb_scan_args()`, how to raise an exception. This is the kind of knowledge that takes a second if you know it and half an hour if you don't.
* **Using the debugger.** gdb / lldb commands, how to read a backtrace, where to set a breakpoint. Pasting a whole `[BUG]` log and asking "how do I read this?" works well too (see [(4) Fixing bugs](4_bug.md)).
* **Writing tests.** Which file to put a test in, and in which style (`bootstraptest/`, `test/`, `spec/`).
* **A first draft of a patch.** Ask for "`Array#second` written in C", then **read it yourself and fix it**. It is faster than starting from nothing, and it gives you something concrete to think about.
* **English.** Ticket descriptions, commit messages, pull request text. If English is what stops you from reporting something, write it with help, check it yourself, and send it.

### But checking is your job

An LLM can confidently invent a `configure` option or a C API that doesn't exist. MRI's internal APIs change often, so it can also answer with information that was true a few versions ago. So don't take an answer at face value — check it on your machine. The good news is that this document introduces all the tools you need for that.

* Whether a function or API really exists is a `grep` away (`$ grep -rn "rb_ary_entry" *.c *.h`).
* Whether it really behaves that way is answered by a `printf` and `make run`, or by stopping in gdb.
* Whether it is really fixed is answered by the tests (`make test-all` and friends).

The fun part of hacking MRI is that you can see what is going on inside with your own eyes, instead of guessing. An LLM is a very good tool for getting there faster. Use both.

> Note: when you send the resulting patch to Redmine or as a pull request, make sure you understand it and that the tests pass. There is nothing wrong with having written it with AI; asking someone to review code that you haven't read yourself is just not a good use of their time.

## Exercise: Execute Ruby programs with the Ruby you built

There are several ways to run Ruby scripts on the Ruby you built.

The simplest way is to launch the installed Ruby directly, i.e. invoke `workdir/install/bin/ruby`. This is the same as invoking a pre-built Ruby binary. However, this means you will need to run `make install` every time you make a change to the Ruby source code, which can be rather time-consuming (`make install` takes tens of seconds, depending on your machine).

Here we introduce a few convenient ways to launch our version of Ruby without installing.

### Use miniruby

After building Ruby, the `miniruby` command is available in `workdir/build`. `miniruby` is a limited version of Ruby for building Ruby itself. The limitations of `miniruby`, however, are minimal: it is unable to load extension libraries and limited encodings are available. You can try most of Ruby's syntax using `miniruby`.

`miniruby` is built during the first phase of the Ruby build process. Thus, `miniruby` is useful for a early verification of modifications made to MRI.

The following development loop is very efficient:

1. Modify MRI
2. Run `make miniruby` to build `miniruby` (this is faster than `make` or `make all`)
3. Run a Ruby script related to your modifications, such as `workdir/build/script.rb`, with `./miniruby script.rb` to test the correctness of your modifications.

To support this development loop, we provide a `make run` rule in the Makefile. This rule does the following:

1. Build `miniruby`
2. Run `workdir/ruby/test.rb` (`test.rb` in source directory) with the built miniruby.

Using `make run`, you can test your modifications with the following steps.

1. Write a test for your modifications in `ruby/test.rb`. Note that you can't require gems or extension libraries in `test.rb`.
2. Modify MRI.
3. Invoke `$ make run` in the build directory (`workdir/build`).

It builds `./miniruby` with `make miniruby`, and then runs `./miniruby ../ruby/test.rb` for you.
You don't have to type `./miniruby ...` every time.
It also doesn't build the extension libraries and so on, which makes it faster.
In other words, it makes the "modify a little, then try" cycle quick and easy.

If your modification is broken and, for example, a compile error occurs, the process stops there (that's what `make` does).

When you work on a new modification, you need to rewrite `test.rb`. Instead of deleting everything, writing `__END__` before the existing script is convenient: you can add a new script and keep the old one.

```
# new test script

__END__

# previous script
```

ko1's `test.rb` was 4,000 lines long (he deletes it from time to time, so it is not that big).

### Use fully-featured Ruby (not miniruby)

If you want to run the "normal" Ruby, which can load extension libraries, you can use `make runruby`. This allows you to run Ruby without the `make install` step, which should save you some time.

1. Write in `ruby/test.rb` what you want to check. Note that gems installed on your system are not available.
2. Modify MRI.
3. Invoke `$ make runruby` in the build directory.

### Debug with gdb

NOTE: Running `gdb` on macOS can be quite difficult. The following commands assume a Linux environment.

When modifying the MRI source code, you can easily introduce critical problems that result in a SEGV. To debug such problems, we provide Makefile rules to support debugging with gdb. Of course, you can also debug with break points.

1. Write in `ruby/test.rb` what you want to check. Note that you can't use gems or extension libraries in `test.rb`.
2. Invoke `$ make gdb` in the build directory to run miniruby with gdb. If there are no problems, gdb finishes silently.

`make gdb` uses `./miniruby`. If you want to debug with `./ruby`, use `make gdb-ruby` instead.

If you want to use break points, modify the `run.gdb` file generated by the `make gdb` command.
For example, the `b func_name` gdb command inserts a break point at the beginning of the `func_name` function.

There is a similar rule for [lldb](https://lldb.llvm.org/), `$ make lldb`, for using lldb instead of gdb (but Koichi doesn't know the details because he doesn't use lldb). It may be useful if you use macOS.

### Run Ruby tests

1. `$ make btest` # run bootstrap tests in `ruby/bootstraptest/`
2. `$ make test-all` # run test-unit tests in `ruby/test/`
3. `$ make test-spec` # run tests provided in `ruby/spec`

These three tests have different purposes and characteristics.

* `ruby/bootstraptest/`: minimal tests, such as whether a method call works. Each test runs in a separate process. They are written in their own format: `assert_equal 'expected result', 'Ruby code'`.
* `ruby/test/`: tests for (the goal is) all of Ruby's features. They are written in test-unit notation (classes inheriting `Test::Unit::TestCase`; the test framework is MRI's own one in `ruby/tool/lib/test/`).
* `ruby/spec/`: tests from the ruby/spec project (formerly rubyspec), which aims to describe the specification of Ruby. They are written in an RSpec-like notation (mspec).

`make check` runs all of these tests at once.

## MRI source code structures

### Interpreter

At a glance, the following directory structure you can observe:

* `ruby/*.c` MRI core files
    * VM cores
        * VM
            * `vm*.[ch]`: VM implementation
            * `vm_core.h`: definitions of VM data structure
            * `insns.def`: definitions of VM instructions
        * `compile.c, iseq.[ch]`: instruction sequence (bytecode)
        * `gc.c`, `gc/`: GC and memory management (`gc/` contains pluggable GC implementations: `gc/default/` is the standard one, `gc/mmtk/` is an experimental MMTk-based one)
        * `shape.[ch]`: layout of instance variables (object shapes)
        * `thread*.[ch]`: thread management (including the M:N thread scheduler)
        * `ractor.[ch]`, `ractor.rb`, `ractor_sync.c`, `ractor_core.h`: Ractor (see [(7) Let's try Ractor](7_ractor.md))
        * `variable.c`: variable management
        * `dln*.c`: dll management for extension libraries
        * `main.c`, `ruby.c`: the entry point of MRI
        * `st.c`: Hash algorithm implementation (see https://blog.heroku.com/ruby-2-4-features-hashes-integers-rounding)
    * Embedded classes
        * `string.c`: String class
        * `array.c`: Array class
        * ... (file names show class names, such as time.c for Time class)
* `ruby/*.h`: internal definitions. C-extension libraries can't use them.
* `ruby/internal/`: internal definitions, too.
* `ruby/include/ruby/*`: external definitions. C-extension libraries can use them.
* `ruby/prism/`: Prism, the default parser (copied from the `ruby/prism` repository).
* `ruby/yjit/`, `ruby/zjit/`, `ruby/jit/`: the JIT compilers (written in Rust).
* `ruby/enc/`: encoding information.
* `ruby/coroutine/`: context switching for Fibers (per CPU/ABI).
* `ruby/defs/`: various definitions.
* `ruby/tool/`: tools to build MRI.
* `ruby/missing/`: implementations for features that are missing in some OSes
* `ruby/cygwin/`, `ruby/win32/`, `ruby/wasm/`, ...: OS/system dependent code.

### Libraries

There are two kinds of libraries.

* `ruby/lib/`: Standard libraries written in Ruby.
* `ruby/ext/`: Bundled extension libraries written in C.

### Tests

* `ruby/basictest/`: place of old test
* `ruby/bootstraptest/`: bootstrap test
* `ruby/test/`: tests written in test-unit notation
* `ruby/spec/`: tests written in RSpec notation

### misc

* `ruby/doc/`, `ruby/man/`: documentation
    * `ruby/doc/contributing/` describes how to build, test and contribute ([building_ruby.md](https://github.com/ruby/ruby/blob/master/doc/contributing/building_ruby.md), [testing_ruby.md](https://github.com/ruby/ruby/blob/master/doc/contributing/testing_ruby.md) and so on)
* `ruby/benchmark/`: benchmarks (`make benchmark` runs them)
* `ruby/misc/`: configurations for editors and debuggers

## Ruby's build process

the Ruby build process is composed of several phases involving source code generation and so on. Several tools are written in Ruby, so the Ruby build process requires the Ruby interpreter. Release tarballs contain generated source code so that installing Ruby with a release tarball does not require the Ruby interpreter (and other development tools such as autoconf).

If you want to build MRI with source code fetched from the Git repository, you need a Ruby interpreter.

The following steps describe the build and install process (steps 1-4 are what `make all` does, and steps 5-6 are what `make install` does):

1. Build miniruby
    1. parse.y -> parse.c: Compile syntax rules into C code with the lrama parser generator
    2. insns.def -> vm.inc: Compile VM instructions into C code with ruby (`BASERUBY`)
    3. `*.c` -> `*.o` (`*.obj` on Windows): Compile C code into object files.
    4. link object files into miniruby
2. Build encodings
    1. translate enc/... to appropriate C code with `miniruby`
    2. compile C code
3. Build C-extension libraries
    1. Generate `Makefile` from `extconf.rb` with `mkmf.rb` and `miniruby`
    2. Run `make` using generated `Makefile`.
4. Build `ruby` command
5. Generate documentation (`rdoc`, `ri`)
6. Install MRI (to the install directory specified by the `configure --prefix` option)

There are actually many more steps in the process. It is difficult, however, to comprehensively list all the steps (even I don't know all of them!), so the above is an abbreviated sequence of steps. If you are curious, you can see all the rules in `common.mk` and related files.

NOTE: Since Ruby 3.4, the default parser is not `parse.y` but [Prism](https://github.com/ruby/prism) (found in `prism/`). If `ruby -v` shows `+PRISM`, Prism is in use. The `parse.y` parser is still there and you can switch to it with `ruby --parser=parse.y`.

## Exercise: the 1st hack. Change the version description

Let's start modifying MRI. We assume that all source code is placed at `workdir/ruby/`.

For your first exercise, let's modify the version description which is displayed with `ruby -v` (or  `./miniruby -v`) to display it as your own Ruby (for example, show a version description with your name included).

1. Open `version.c` in your editor.
2. Briefly skim over the entirety of `version.c`.
3. The function `ruby_show_version()` seems like what we're looking for
4. `fflush()` is a C function that flushes the output buffer, so we can guess that adding some printing code just before `fflush()` call could work.
5. Add the line `printf("...\n");` (Replace  `...` with a string of your choice)
6. `$ make miniruby` and build (don't forget to move to the build directory)
7. run `$ ./miniruby -v` and check the result.
8. `$ make install` and install build ruby.
9. run `$ ../install/bin/ruby -v` and check the result with the installed ruby.

Finally, instead of just inserting a `printf(...)` statement, try replacing the entire `ruby ...` description with something else (such as `perl ...` and so on) would be interesting ;p

