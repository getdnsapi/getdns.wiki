While the implementation attempts to adhere to the [getdns API specification](http://vpnc.org/getdns-api/) as close as possible, there are a few implementation details that must be called out.  This page compliments the Unimplemented Features page.

Synchronous API and timeouts
----------------------------

At the moment, request timeouts are not honored when doing synchronous calls.  See issue #10 

Context Finalization
--------------------

Prior to issuing a DNS query with a context, all supported setters work properly and configure the context appropriately.  Upon issuing a query, the context is considered "finalized" and calling the following setters on the context will result in a `GETDNS_RETURN_CONTEXT_UPDATE_FAIL`

 - `getdns_context_set_resolution_type`
 - `getdns_context_set_namespaces`
 - `getdns_context_set_follow_redirects`
 - `getdns_context_set_dns_root_servers`
 - `getdns_context_set_suffix`
 - `getdns_context_set_upstream_recursive_servers`

OPT Record Format
-----------------

When OPT records are returned, `class` and `ttl` are not returned.  The following fields are in the dictionary instead:
 - `udp_payload_size`
 - `extended_rcode`
 - `version`
 - `do`
 - `z`

EDNS do bit is always on
------------------------

Calling `getdns_context_set_edns_do_bit` with a value that is not 1 results in `GETDNS_RETURN_CONTEXT_UPDATE_FAIL`

DNS Root Servers
----------------

The implementation delegates to unbound for the DNS root servers used.

