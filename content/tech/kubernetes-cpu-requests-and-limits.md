---
title: Kubernetes CPU requests and limits
date: 2026-12-26T09:35:16.145Z
author: Sitesh Pattanaik
---
Most of you SDEs would be aware of:

* `limits.cpu`
* `requests.cpu`

while building and configuring Kubernetes applications. So, what exactly do they mean underneath? Let's understand that in very simple language.

#### requests.cpu

* This is an interesting part of a Pod spec which tells the scheduler that the pod should be placed on a node with at least this much unallocated CPU capacity.
* But, in no sense, is this a guarantee that the kernel or any other component will reserve those \`X\` physical CPUs for this pod.
* Underneath, Kubernetes translates this request into CPU shares/weight for the container's cgroup. This determines its relative CPU entitlement in case of CPU contention.
* Think of it as a placement decision and a fairness mechanism during CPU contention.
* The actual CPU usage, including bursty traffic, is somewhat independent of this. If the node has spare CPU capacity, a pod can use more CPU than it has requested, provided it doesn't have a CPU limit.

#### limits.cpu

* This is generally not recommended for many Kubernetes applications, particularly latency-sensitive ones, because it puts an upper ceiling on the amount of CPU time the container can consume.
* Underneath, Kubernetes configures a CPU quota through cgroups. Once the container exhausts its allocated CPU quota for a scheduling period, the Linux kernel throttles it until the next period.
* This is called CFS (Completely Fair Scheduler) bandwidth throttling.
* Think of this as a hard ceiling that applies even when the node has plenty of idle CPU capacity. The kernel doesn't care whether other CPUs are sitting idle; your container has exhausted its quota.

If you're running a Go-based application within Kubernetes pods, the following parts would make you more interested.

#### GOMAXPROCS and Go 1.25+

The maximum number of CPUs that can execute Go code simultaneously is usually controlled by `GOMAXPROCS`.

> **A small clarification: `GOMAXPROCS` controls the maximum number of threads that can execute Go code simultaneously. It doesn't mean Go will always create or utilize that many threads. The actual parallelism depends on how much concurrent work the application has.**

Before Go 1.25, the default `GOMAXPROCS` was based on the number of logical CPUs available to the process.

With Go 1.25+, there is a little bit of a catch in how things work.

Go introduced container-aware `GOMAXPROCS` configuration. If a container has a CPU limit, Go considers that limit when deciding the default `GOMAXPROCS` value.

However, it does not consider `requests.cpu`.

So, what happens when developers don't set CPU limits, following the Kubernetes recommendation?

Go falls back to the number of logical CPUs available to the process (subject to CPU affinity and other runtime constraints).

So, if the pod is placed on a bigger node with 96 vCPUs, Go could set `GOMAXPROCS` to 96. And if it's placed on a smaller node with 8 vCPUs, it could be set to 8.

That itself is not necessarily a problem. It's definitely a problem when the application's parallelism depends on the size of the node it gets placed on and keeps varying with a bit of unpredictability.

Imagine an application that requests 2 CPUs but ends up on a 96-vCPU node. Its runtime might now allow 96 goroutines to execute Go code simultaneously, even though the workload only has a 2-CPU request.

When the node is under CPU contention, this can result in excessive runnable work competing for relatively limited CPU time. It can introduce additional scheduling overhead, context switching and increased contention between application work and runtime activities such as garbage collection.

**More parallelism doesn't automatically mean more useful work!**

So, make sure you understand this distinction and consider passing `requests.cpu` to `GOMAXPROCS` using the Kubernetes Downward API, so that the application's runtime parallelism remains predictable across different node sizes.

The idea is simple: let Kubernetes and the kernel manage CPU scheduling and resource contention, while letting the application runtime configure its parallelism based on the CPU resources declared by the workload.
