While the implementation attempts to adhere to the [getdns API specification](http://vpnc.org/getdns-api/) as close as possible, there are a few features that are not available in the current implementation.

Context Resolution Features
---------------------------

The following functions have no effect when called on a context:
- `getdns_context_set_follow_redirects`

Context Namespaces
------------------

Only the `DNS` and `LOCALFILES` namespaces are supported.  `MDNS`, `NIS` and `NetBIOS` are ignored.

In addition, detecting changes in OS files such as resolv.conf and /etc/hosts is also not implemented.
