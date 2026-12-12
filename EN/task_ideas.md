# Task ideas

Here are some ideas for the Ruby Hack Challenge.
Feel free to choose any of them, or find a topic of your own — that is very welcome too.

## Check unresolved issues

We file all issues on Redmine <https://bugs.ruby-lang.org/projects/ruby-master/issues> and there are many unresolved tickets. A ticket you are interested in, or one that affects you, is a good place to start.

### Bug tickets

We need to fix many bugs, but we don't have enough hands. Please help us.

* **Check if the bug still reproduces**: some tickets are actually resolved but not closed, for many reasons (someone forgot to close it, another fix resolved it by accident, and so on). Check whether the bug reproduces on a new version and report it on the ticket. That is very important information.
* **Make a small reproduction**: a report with a long reproduction procedure (install xxx and yyy, run it with zzz and wait for several minutes...) is very hard to debug. Try to find a way to reproduce it with a small example. Reproduction code that runs with `make run` is excellent. Once you can reproduce a bug, more than half of the work is done.
* **Try to fix it**: of course, a patch is very welcome.

If you find a new bug yourself, file a ticket and do the same.

### Feature tickets

* **Consider a feature request**: think about a proposed feature and write what you think. Concrete use cases from your own experience help us. Conversely, an opinion based only on how you feel is usually not enough. Facts are preferable (for example, consistency with other features, how other languages do it, and so on).
* **Try a patch**: some tickets come with a patch. Try it and report how you like it.
* **Implement it**: some tickets have no patch. Please implement them.

Open feature tickets are listed at <https://bugs.ruby-lang.org/projects/ruby-master/issues?set_filter=1&tracker_id=2>. Some of them are small enough to be a good first hack; an implementation often moves a stalled discussion forward.

## Dig through unresolved tickets with an agent

Redmine has many bug tickets that stalled because nobody could reproduce them (see [(1)](1_culture.md)).
Handing a ticket to a coding agent — write a reproduction script from the description, run it on the Ruby you built, run `git bisect` once you have a lead — takes a lot of the mechanical work off you.

Then **check for yourself that it really reproduces, and that the cause is really the cause**, and comment on the ticket.
Pinning down a reproduction is more than half of solving the bug.

## Add a feature

Take this chance to add a feature you think Ruby is missing. Adding your favorite syntax can be fun, too.

To propose it, file a ticket and do the same as in "Feature tickets" above.
For example, there are many methods in ActiveSupport that are not in Ruby's builtin or standard library.
Porting them is one topic (but you need to persuade Matz to introduce it).

## Libraries

`ruby/lib/` contains libraries written in Ruby.
You can modify them without any C knowledge.
Find an issue that bothers you and try to fix it.

## Documentation

Ruby's documentation is written in RDoc, inside the `.rb` and `.c` source files.
If there is something you want to know and can't find documentation for (for example, the C API for extension libraries), read the source code and add the documentation. Adding examples is welcome, too.

The Japanese reference manual (rurema) <https://github.com/rurema/doctree> also welcomes help.

## Tests and test environments

### Run tests on your environment

Ruby has test suites (explained in the lecture materials).
We run them on some environments (GitHub Actions for every pull request, and <https://rubyci.org> and <https://ci.rvm.jp> periodically), but not on all environments.

Run the test suite on your environment, and if you have any trouble, report it. Even better, fix it.

### Add tests

Measure C-level and Ruby-level coverage (see chapter (6), available in Japanese only), and add tests where coverage is missing.

### Remove warnings under -w

Running `ruby -w` shows warnings that you don't usually see. For example,

```
def foo
  end
```

warns because the indentation doesn't match. Something undesirable is probably going on there.

So run `make test-all` with `-w` and see whether it warns. If it does, improve the tests so that the warnings go away.

### Add a new warning

A continuation of the previous one. Think of a case where you would like Ruby to warn you (for example, warn when Refinements are used, because they should be avoided), and modify Ruby to emit the warning.

Very strict warnings may be the job of tools such as RuboCop.

### Test gems on the Ruby you built

`make test-bundled-gems` fetches the sources of the bundled gems (the gems shipped with Ruby) and runs their tests on the Ruby you built. To try only some of them, list them separated by commas, like `BUNDLED_GEMS=rake,minitest`.
Run it on your environment, and report any failure. Even better, fix it.

It is also worth running the tests of other gems you use often on the Ruby you built. That finds changes that break them before the new Ruby is released.

### Improve the CI machines

Look into the current state of the test environments at <https://rubyci.org> and <https://ci.rvm.jp>, and think about what is missing. If you can, help us improve them.

## Play with Ractor

See [(7) Let's try Ractor](7_ractor.md). Write a parallel program with Ractors, find something that doesn't work well (an error message that doesn't tell you enough, a library that can't be used from a Ractor, a case that doesn't scale), and report it. Reports from actual use are exactly what Ractor needs right now.

## Visualization

Now you can modify MRI by yourself! Think about ways to see what is going on inside from the outside.

You can insert any `printf` into MRI's C source code to see the behavior.
This is the simplest *visualization*.
Going further: the Ruby VM is a stack machine, so you could draw its stack as a picture, or play a sound at a certain moment. Make your own visualization on the terminal, a GUI, sound or something cool.

## Performance

### Measure performance

Use the tools introduced (or not introduced) in (5) to measure the performance of a Ruby application you use often.
If you can, implement a way to improve it.

### Evaluate GC parameters

[Feature #13388](https://bugs.ruby-lang.org/issues/13388), a proposal of methods to change GC parameters at runtime, was rejected in 2024 with "Try with `GC.config`".
`GC.config` reads and writes the GC configuration while the program runs (with the default GC, `rgengc_allow_full_mark` stops major GCs).

First look at what GC parameters Ruby has (environment variables such as `RUBY_GC_HEAP_GROWTH_FACTOR`, and `GC.config`), then find out whether tuning them helps in an application you have, and report what you found.

### Add benchmarks

Following chapter (5), add benchmarks.
Then look for a method that is slow compared to others, and write code to improve it.

### Add your debug counter

`ruby/debug_counter.[ch]` provides debug counters, which count how many times something is executed (a poor man's DTrace).
The counters are compiled in, not added at runtime, and they are off by default.

Build with `USE_DEBUG_COUNTER` set to 1 (for example, pass `cppflags=-DUSE_DEBUG_COUNTER=1` to configure) and run your script; the counter values are shown at exit.
Read the implementation, then add your own counters to check the *true* behaviour of MRI.
