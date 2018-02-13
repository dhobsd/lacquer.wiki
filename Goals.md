# Lacquer Project Goals

The project aims to create a modern caching reverse proxy that checks a bunch of boxes. The high level goals of the project are:

 * Scalability
 * Security
 * Extensibility
 * Visibility

The impetus for this project is a recognition that the state-of-the-art in network server software doesn't seem reflected in the design of many or most open-source network servers. Although multicore and manycore systems are nearly ubiquitous, most servers still use threading models and synchronization strategies that inherently limit throughput and induce worst-case latency under high load. Multitenancy, when supported by software, comes at the cost of security: cross-user data is often only logically separated. Finally, these systems are often difficult to extend or adapt to new use-cases, often due to rigid architectures.

## Scalability

Scalability, not performance, is the primary goal of Lacquer. The system should scale predictably to increasing load. We contend that a system designed to be scalable will also necessarily perform well in the average case.

Performance is often confused for scalability. The goal of a scalable system is to be predictable. Predictability is of paramount importance in modern systems software. When our systems are predictable, we have the ability to confidently model the impact of various changes in the system given various workloads.

Premature optimization is not a goal. The design criteria listed below come from experience with and documentation of existing systems. While rigid, these design principles result in predictability and scalability, not necessarily in higher performance. When making performance-related changes, profiling data are required.

### Avoid Shared Mutable State

Whenever possible, avoid sharing memory. Shared-nothing systems are friendlier for modern architectures; atomic operations place a relatively high burden on CPUs and memory busses. A shared-nothing approach allows processors to make better use of caches and requires no heavyweight synchronization. Be careful here: because extensibility is a goal of the system, it's possible that users will devise creative ways to mutate data assumed to be read-only. Similarly, tasks running on the system should have relatively strict processor affinity. In the path of a request, we should avoid ping-ponging around different processors (and for sure different sockets).

### Avoid Lock-Based Synchronization

Mutual exclusion locking strategies lead to queueing behaviors that necessarily increase latency (thereby reducing throughput) under high contention. Highly contended resources (counters, objects, connections, log production, etc.) should be managed using non-blocking synchronization (using e.g. lock-free queues). When mutable state must be shared, prefer mutating that state from a single concurrent actor. Multiple-producer systems are notoriously difficult to manage.

### Data Locality and Layout

Modern architectures incur heavy penalties when they need to access data in remote memory. When mutating data, attempt to make sure that mutation occurs on a CPU or socket local to those data. Avoid indirection between data structures that are often accessed frequently.

Similarly, the layout of data in memory can have an impact on performance and scalability. Keep related data close in compound data structures. In doing so, also avoid false sharing.

### Asynchronous I/O

When I/O operations would block, it makes sense to deschedule the blocking task such that another can make progress. We should not rely on OS preemptive scheduling to do this; context switches are unpredictable both in terms of when they occur, but in some cases how long they take.

### Real-time Guarantees

When executing logic on behalf of a tenant of the system, we must place upper bounds on the amount of time that code can execute to maintain predictability. We leave it up to the administrator(s) of the system to determine what an acceptable upper bound may be. 

## Security

Multitenant software systems often go no further than a logical separation of data between tenants of the system. One of the more unfortunate consequences of this property is that bugs and exploits often yield access to potentially sensitive data belonging to another tenant of the system. Ideally, our design will also provide some security between outstanding requests in the system. While it may not be possible to protect against all data-sharing bugs (for example, leaking data between disparate requests to a single tenant as a result of a bug), a security- and privacy-first approach to systems design will go a long way towards mitigating these risks.

### Network Security

All network connections should use TLS by default.

### Data Security

Logical separation of data (provided by e.g. a large cryptographic hash space) is not enough to protect data between requests and between tenants of the system. Each tenant of the system should be confident that their data are protected by avoiding sharing of address space whenever possible.

## Extensibility

### Configuration
### Modular Design
### Tenant-Specified Logic

## Visibility

### Debugging
### Metrics
### Logs
