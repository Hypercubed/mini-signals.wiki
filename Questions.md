# Why?

There are several advantages to signals over event emitters (see [Comparison between different Observer Pattern implementations](https://github.com/millermedeiros/js-signals/wiki/Comparison-between-different-Observer-Pattern-implementations)).  Theoretically signals should be faster than standard API event emitters.  However, the current implementation of [js-signals](https://github.com/millermedeiros/js-signals) is (arguably) slow compared to [EventEmitter3](https://github.com/primus/eventemitter3).  I thought I could do better.

# How?

Linked lists and v8 optimizations.  One issue impacting other event micro-frameworks is v8 engine [Optimization-killers](https://github.com/petkaantonov/bluebird/wiki/Optimization-killers) particularly unsafe use of the `arguments`.  `mini-signals` calls listeners functions in a [optimization safe way](https://github.com/petkaantonov/bluebird/wiki/Optimization-killers#what-is-safe-arguments-usage).

# Proof?

[EventsSpeedTests](https://github.com/Hypercubed/EventsSpeedTests)

# Is it really faster in the real world?

This is the real world... but yeah, benchmarks can be misleading.  See [Performance and benchmarking](https://www.youtube.com/watch?v=65-RbBwZQdU).

# Can I help?

Yes, please try it out, give feedback.  I'd like to make solid decisions in the core API before 1.0.0.