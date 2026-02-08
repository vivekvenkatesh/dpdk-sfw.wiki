# Multiple lcores used

* Lcore for virtual TAP port (worker lcore), for processing pkts from the interface inside the DPDK VM to the external bridge network
* Lcore for the NIC port (main lcore), for processing pkts into the VM from the external bridge network

# Connection Tracking Table

rte_hash implementation is used for the connection tracking table.

## rte_mempool used for hash table entries

rte_mempool implementation is used for objects in this hash table, instead of heap. Some advantages of using rte_mempool over heap are:

* Fixed‑size, cache‑friendly objects: A mempool manages same‑size objects and can align/pad them to cache lines and memory channels, which improves cache locality and reduces false sharing compared to arbitrary heap allocations.

* Very fast alloc/free: It uses a ring plus per‑core caches; most rte_mempool_get/put calls are just cache operations with no locks or complex metadata walking, so they’re much cheaper than general‑purpose heap allocators.

* Low fragmentation and predictable footprint: Memory is reserved up front as a contiguous pool of objects, so there is no long‑term fragmentation and you know exactly how many objects you can have at once.