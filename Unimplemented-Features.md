While the implementation attempts to adhere to the [getdns API specification](http://vpnc.org/getdns-api/) as close as possible, there are a few features that are not available in the current implementation.

EDNS related features
---------------------

The following EDNS related functions/options have no effect or are unsupported:
 - `getdns_context_set_edns_version`
 - `getdns_context_set_edns_extended_rcode`
 - The `add_opt_parameters` extension

Context Resolution Features
---------------------------

The following functions have no effect when called on a context:
- `getdns_context_set_append_name`
- `getdns_context_set_suffix`
- `getdns_context_set_dnssec_trust_anchors`
- `getdns_context_set_dns_root_servers`
- `getdns_context_set_dns_transport` with `GETDNS_CONTEXT_TCP_ONLY_KEEP_CONNECTIONS_OPEN`

Context Namespaces
------------------

Only the `DNS` and `LOCALFILES` namespaces are supported.  `MDNS` and `NetBIOS` are ignored.

In addition, detecting changes in OS files such as resolv.conf and /etc/hosts is also not implemented.

Memory Allocators
-----------------

The spec defines the following functions:

- `getdns_context_set_memory_allocator`
- `getdns_context_set_memory_deallocator`
- `getdns_context_set_memory_reallocator`

This implementation has removed these functions and replaced the API.  Please see [Custom Memory Allocators](Additional Functions#wiki-custom-memory-allocators) for more information.
