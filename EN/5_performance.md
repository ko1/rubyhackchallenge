
# (5) Performance improvements

## About this article

This document will present several ideas and tips for performance improvements that can be used in MRI.

## What are performance improvements

When hearing "performance improvement" we most of the time think of increasing the speed of a program, which means usually shorting the execution time, don't you think?
Of course, speed is one of the most important performance factors, but there are other indicators to improve, and which of them matters depends on the application and how it is used.

There are many performance indicators, I'm writing down those that currently come to mind, but there are probably more.

* time related indicators
  * execution time (throughput)
  * real-time properties (latency)
  * start-up time

* resource related indicators
  * memory consumption
    * count of live objects
    * real memory usage, size of the virtual memory space (e.g. TLB misses)
    * copy on write affinity of process forking
  * CPU usage (for the same execution time, less usage is better)
  * CPU utilisation probability (does performance improve when adding more CPU power/cores)
  * file descriptors needed for I/O 
  * disc space usage（binary size etc.）

Some of these indicators depend on each other, in correlation or in inverse correlation.

Examples of correlations:

* by dropping memory consumption, cache misses also drop, which improves throughput.
* by reducing the amount of created objects, throughput increases

Examples of inverse correlations:

* to improve the real-time rate, a real-time GC is needed → throughput declines
* having special code paths for often occurring values might increase memory or disc usage

It's important to be aware which of these indicators need to improve, what influence that will have on the other indicators and if those changes are still in acceptable limits.
Furthermore, as computers are constantly evolving, it might be important to reevaluate one's choices that were appropriate in the past.

For instance, a long time ago, memory was the main restriction, but the amount of memory we can use has constantly grown over time. But this time we might want to use cloud computing, where memory usage equals money, so memory consumption might be relevant yet again.

It's important to decide what needs improvement right now.

## Performance improvement mindset

### Measuring first

I know this is always said, but it is absolutely important to properly measure the current performance before trying to implement any improvements. 

In case of throughput improvement, it is vital to find the correct places inside the program that are slow.
To find out which parts of MRI need improvement, you can use stackprof and the like for ruby-level analysis and Linux' perf command to analyze the details.

(By the way, these tools don't always tell the truth. In the end, tools produced by humans can't be trusted 100% (especially because it's a difficult and hard to debug field). Sometimes when you have strange outputs you should doubt the tools. To clear your doubts, it's important to understand how these tools work and produce their results.)

### Algorithms and data structures

It's probably common sense that for performance optimization, exchanging the underlying algorithms can have the biggest impact.

For example, let's consider the problem of optimizing the computation of the n-th Fibonacci number. When sticking close to the mathematical definition, we write some code like this:

```
def fib(n)
  if n < 2
    1
  else
    fib(n-2) + fib(n-1)
  end
end

n = Integer(ARGV.shift || 35)
puts "fib(#{n}) = #{fib(n)}"
```
To speed it up in general, we could develop a JIT compiler (Just-in-Time compiler, compiling at run time), or make recursion cheaper by turning the recursive method calls into simple jumps (in fact, since this document was written, MRI got the JIT compilers YJIT and ZJIT; try `ruby --yjit`). But we would get a performance improvement of several times to hundreds of times at best (well, you could argue that that much of an improvement would be fine on its own).

Of course, there's a faster algorithm to compute the Fibonacci numbers.

```
def fib n
  a, b = 1, 1
  n.times{
    a, b = b, a+b
  }
  a
end

n = Integer(ARGV.shift || 35)
puts "fib(#{n}) = #{fib(n)}"
```
For algorithm classification, we replaced an O(k^n) algorithm with an O(n) one. Depending on n, this algorithm can be much faster than only hundred times compared to the original algorithm.
(By the way, there is an algorithm that computes Fibonacci numbers with O(log n).)

In that sense, it is very important to evaluate whether it is possible to replace the given algorithm.

That is pretty base-level performance improvement knowledge, let me just mention a little bit more.

For instance if we have an algorithm to improve, but we know that the given n is small enough, there might be another algorithm that is more effective in this case (like linear search vs binary search).
Also it can be better to use a simpler and slower algorithm instead of a complex and fast one, because we get it to work earlier and with less bugs. It might not be so fast, but who would want to use an algorithm with (potentially more) bugs inside.
Also, consider we could write a program that runs for 3 seconds and needs 5 minutes development time, or we could write an improved version that runs in only 0.3 seconds, but which would need an hour development time, and let's say we need to run it only once. I guess you'd agree we'd choose the former.

Depending on the problem at hand, we have to be flexible with our methods.

## Adjusting MRI

These are places of MRI that can be improved

* Built-in class methods
  * See if we can improve their algorithms (not only for class methods though). Sometimes we are using ineffective algorithms out of convenience (which are simpler and have less bugs though).
  * Consider specializations for common values. We should optimize for the most used cases. For example, in `Array#[]` we have usually function arguments with small integers (index).
* Standard library (`lib/`)
  * As it is written in Ruby, reducing the allocation of unneeded objects can be effective. <https://github.com/ko1/allocation_tracer> should be useful for this.
* Object management, garbage collector
  * Evaluating the GC algorithm. But is there anything left to do?
  * Inspecting the object memory layout.
* VM
  * Review the instruction set.
  * JIT compilation. MRI now has two JIT compilers written in Rust: YJIT (since Ruby 3.1) and ZJIT (since Ruby 4.0), in `yjit/` and `zjit/`.
  * Consider optimizations of the compiler such as instruction replacement, inlining, etc.

And I think there are yet many other places.

## Let's measure: execution time

Now let's actually measure something.

First, let's check how long it takes to run a program.

The sample outputs below were taken with ruby 4.1.0dev (December 2026). The numbers vary with the machine and the Ruby version.

### Using Time

To measure the execution time of a program, take the time before (t1) and after (t2) running it; the difference (t2-t1) is the execution time. Like this:

```ruby
t1 = Time.now
sleep 0.5      # some workload
t2 = Time.now
p t2 - t1
```

Easy, isn't it?

### Using benchmark

Writing `Time.now` every time is tedious, so let's use the benchmark library, which does the same thing for us.

```ruby
require 'benchmark'

Benchmark.bm{|x|
  x.report{
    sleep 0.5
  }
}

#=> output:
#       user     system      total        real
#   0.000085   0.000017   0.000102 (  0.500574)
```

It is longer than writing `Time.now`, but it nicely shows the user time, system time, total time and the real (wall clock) time. You can also measure several benchmarks with several `x.report`.

If you don't want it to print anything, `Benchmark.measure` returns only the result.

```ruby
require 'benchmark'

p Benchmark.measure{
  sleep 0.5
}

#=> output:
# #<Benchmark::Tms:0x00007f6074dd77b0 @utime=9.10000000000008e-05, @stime=1.8000000000000654e-05, @cutime=0.0, @cstime=0.0, @real=0.5004756130219903, @label="", @total=0.00010900000000000146>
```

The result is a `Benchmark::Tms` object. See its documentation for details.

### Measuring programs that run for a short time: part 1

From here on it gets harder. How can we get an accurate execution time of a program that runs for a very short time?

For example, say we have two strings `s1 = "str1"; s2 = "str2"`, and we want to know which is faster for concatenating them: `s1 + s2` or `"#{s1}#{s2}"`.

A straightforward way to write it would be:

```ruby
require 'benchmark'

s1 = "str1"
s2 = "str2"

Benchmark.bm{|x|
  x.report{
    _a = s1 + s2
  }
  x.report{
    _b = "#{s1}#{s2}"
  }
}
```

On my machine the output was:

```
       user     system      total        real
   0.000007   0.000001   0.000008 (  0.000007)
   0.000006   0.000002   0.000008 (  0.000007)
```

From this, the real time seems to be the same.

However, it is known that measuring the execution time of a short program accurately is hard, for many reasons. So it seems we should run the same program N times in a loop and divide the time by N afterwards.

But now we have to decide the number of iterations N. If it is too small, we again can't measure; if it is too large, we waste time measuring.

That is why the `benchmark/ips` library is often used.

`benchmark/ips` first finds, during a warm-up (2 seconds by default), the number of iterations N that takes about 100ms. Then, during the measurement (5 seconds by default), it runs N iterations again and again, measures their time, and computes the ips (iterations per second, that is, how many iterations it could run in one second) and its spread.

Let's try it.

```ruby
require 'benchmark/ips'

s1 = "str1"
s2 = "str2"

Benchmark.ips do |x|
  x.report { _a = s1 + s2 }
  x.report { _b = "#{s1}#{s2}" }
end
```

The output looked like this:

```
ruby 4.1.0dev (2026-12-11T19:08:46Z HEAD dcc7d9aaea) +PRISM [x86_64-linux]
Warming up --------------------------------------
                         1.226M i/100ms
                       970.158k i/100ms
Calculating -------------------------------------
                         12.061M (± 1.8%) i/s   (82.91 ns/i) -     61.302M in   5.082818s
                          9.573M (± 1.1%) i/s  (104.46 ns/i) -     48.508M in   5.067097s
```

In this result we got 12.1M ips and 9.6M ips, so `_a = s1 + s2` is about 1.26 times faster. Handy, isn't it?

### Measuring programs that run for a short time: part 2

We saw that `benchmark/ips` measures the execution time nicely. However, in `benchmark/ips` each iteration includes a block call, which is a relatively expensive overhead, so the result may not be accurate.

`benchmark-driver` solves this by automatically generating a program that repeats with a `while` loop, the lightest way to repeat. This library is designed to remove various kinds of noise from the benchmark. Instead of a block, you pass the program to measure as a string, and it generates and measures the target program from it.

Concretely, a benchmark is written like this:

```ruby
require 'benchmark_driver'

Benchmark.driver do |x|
  x.prelude <<~RUBY
    s1 = "str1"
    s2 = "str2"
  RUBY

  x.report %q{ _a = s1 + s2 }
  x.report %q{ _b = "#{s1}#{s2}" }
end
```

It looks fairly similar to `benchmark/ips`, but the code snippets are passed as strings instead of blocks.

The result was:

```
Warming up --------------------------------------
       _a = s1 + s2     17.746M i/s -     17.751M times in 1.000277s (56.35ns/i, 62clocks/i)
  _b = "#{s1}#{s2}"     13.393M i/s -     13.529M times in 1.010153s (74.67ns/i, 256clocks/i)
Calculating -------------------------------------
       _a = s1 + s2     22.363M i/s -     53.238M times in 2.380585s (44.72ns/i, 49clocks/i)
  _b = "#{s1}#{s2}"     15.403M i/s -     40.179M times in 2.608543s (64.92ns/i, 220clocks/i)

Comparison:
       _a = s1 + s2 :  22363328.5 i/s
  _b = "#{s1}#{s2}" :  15402926.9 i/s - 1.45x  slower
```

According to this, the former is 1.45 times faster than the latter. The numbers are quite different from the previous two methods. You can see that the accuracy is getting better step by step.

> Note: Why is string interpolation slower? You can investigate further, in more detail (at the C level), with tools such as Linux's `perf` command.

> Note: `44.72ns/i` in the result means that one iteration took 44.72ns (nanoseconds): the total execution time (2.380585s, about 2.4 seconds) divided by the number of iterations (53.238M, about 53 million). Quite a small value.

`benchmark-driver` also accepts a benchmark file in YAML, so it may be a good idea to write your benchmarks in YAML.

```yaml
prelude: |
  s1 = "str1"
  s2 = "str2"
benchmark:
  - _a = s1 + s2
  - _b = "#{s1}#{s2}"
```

Running this with the `benchmark-driver` command gives the following result:

```
Warming up --------------------------------------
        _a = s1 + s2    18.351M i/s -     18.798M times in 1.024392s (54.49ns/i, 189clocks/i)
   _b = "#{s1}#{s2}"    13.247M i/s -     13.779M times in 1.040184s (75.49ns/i, 83clocks/i)
Calculating -------------------------------------
        _a = s1 + s2    21.554M i/s -     55.052M times in 2.554180s (46.40ns/i, 158clocks/i)
   _b = "#{s1}#{s2}"    15.165M i/s -     39.740M times in 2.620471s (65.94ns/i, 72clocks/i)

Comparison:
        _a = s1 + s2:  21553552.8 i/s
   _b = "#{s1}#{s2}":  15165169.3 i/s - 1.42x  slower
```

Almost the same.

> Note: For example, `s1` and `s2` were 4-character strings. How would the result change if they were 100-character strings?

A set of such benchmarks for Ruby's methods is
<https://github.com/benchmark-driver/ruby-method-benchmarks>
(it has not been updated since 2021; it used to be measured regularly at <https://benchmark-driver.github.io/>, but that site moved to <https://rubybench.github.io/>, which now measures other benchmarks).
The `benchmark/` directory of the Ruby source also has many YAML benchmarks in the same format, which you can run with `make benchmark ITEM=<name>`.

(For details of the YAML format, see the samples in the repository above.)

There is a lot of tricky theory around this as well, but let's put the details aside and just explore.

If you try several methods while changing `self` and the arguments, you may find things like "only this one method is slow compared to the others" or "it is somehow slow when given this data". If you find one and improve it, that is a performance improvement of Ruby.

@watson1978 wrote up how he made such improvements in ["How to optimize Ruby internal."](https://rubykaigi.org/2017/presentations/watson1978.html); have a look at it.

----

(to be continued, maybe)
