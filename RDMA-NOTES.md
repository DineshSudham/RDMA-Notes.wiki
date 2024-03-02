## Essence of Verbs API
Verbs API support the major RDMA protocols, through unified interface, similar RDMA application can run in different platforms regardless of underlying hardware and link differences.The biggest advantage of RDMA technology is that user mode can bypass the kernel and directly control the HW to send and receive data, reducing number of system calls and memory copies.Therefore most of the RDMA apps are user mode applications.

## libibverbs providers:
The NIC vendors have to support the libibverbs API by providing a user space driver and the kernel driver that actually do the work.The vendor specific libraries are called providers.providers directly interact with kernel driver for control and RNIC for the Data path.When the RDMA application calls the control path functions, providers has contains the hook functions registered by each manufacturer driver in the logic of various APIs.

## RDMA Operations:

## Performance Guidelines:
Reduce CPU to NIC messages(MMIOs)
Reduce NIC to CPU messages(DMAs)


## ib_uverbs kernel module:
Provide the kernel mode verbs API to applications that use kernel mode verbs, it implements character device special devices that are used for control path operations, such as allocation user space contexts and pinning user space memory as well as creating IB resources such as queue pair and completion queue.

Why 

## Data Transfer Modes:

Reliable Connection(RC)
Unreliable Connection(UC)
Reliable Datagram(RD)
Unreliable Datagram(UD)

The distinction between Reliable and Unreliable is that - "In a reliable connection mode data is transferred in order and guaranteed to arrive"In an Unreliable connection neither of those guaranteed is made".

