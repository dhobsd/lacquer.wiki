# Lacquer Wiki

Lacquer is a project to implement a highly scalable, open-source network server framework in C. Our [goals document](https://github.com/dhobsd/lacquer/wiki/Goals) describes our tenets for design and implementation of the framework, as well as some of the rationale. The project is currently in a planning phase; we are identifying what components we need to implement and drafting design documents for those components prior to implementation. Although Lacquer's goal is primarily to be a server framework, we also intend to implement various internet protocols and services on top of the libraries, once they're completed.

The core of Lacquer will include a set of libraries upon which network services can be built. A current list of features we intend to implement includes:

 * Event / thread hybrid scheduling of lightweight tasks
 * Per-CPU memory management
 * Network wrappers
 * Asynchronous I/O
 * Caching and storage of whole and partial objects
 * Configuration
 * Process isolation / sandboxing
 * Dynamic extension language
 * Clustered communication
 * Watchdog / process management
 * Module and hook system
 * Logging
 * Tools for auto-configuration of concurrency levels based on system resources (e.g. disk throughput/latency, CPU affinity, NUMA-awareness, etc.)

When designs for the above points are complete, they will be linked in the list. As this project is in the planning phase, this list may change over time.

In some cases, we intend to use existing libraries upon which to build these features and achieve our goals. Some of these libraries and tools include:

 * [Concurrency Kit](http://concurrencykit.org/) for lock-free / wait-free data structures, spinlocks, and safe memory reclamation.
 * [libfsm](https://github.com/katef/libfsm) for lexer generators, regular expressions, and more.
 * [theft](https://github.com/silentbicycle/theft) for property based testing.
