In addition to the functions related to [Asynchronous Support](Asynchronous Support) provided by this implementation, a number of additional convenience functions are supplied.  All functions documented are declared in `getdns_extra.h` unless stated otherwise.

Enabling DNSSEC Status on every request
---------------------------------------

The API specification allows the user to enable DNSSEC status on a *per request* basis via the `dnssec_return_status` extension.  As a convenience, this implementation provides a means to enable this extension on every request for a given context.

```
/* Enable the return_dnssec_status extension on every request.
   value is either GETDNS_EXTENSION_TRUE or GETDNS_EXTENSION_FALSE
   returns GETDNS_RETURN_GOOD on success or GETDNS_RETURN_INVALID_PARAMETER if context or value is invalid */
getdns_return_t getdns_context_set_return_dnssec_status(getdns_context* context, int enabled);
```

Dictionary Utilities
--------------------

As a convenience, the implementation provides some utilities for getting and setting strings from a `getdns_dict`.  Under the covers the strings are stored as bindata structures.

```
/* dict util */
/* set a string as bindata */
getdns_return_t getdns_dict_util_set_string(struct getdns_dict * dict, char *name,
    const char *value);

/* get a string from a dict.  the result must be freed if valid */
getdns_return_t getdns_dict_util_get_string(struct getdns_dict * dict, char *name,
    char **result);
```
