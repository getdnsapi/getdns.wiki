The [getdns specification](http://vpnc.org/getdns-api/) emphasizes the asynchronous nature of the API and allows implementations to define their own approach.  This page documents this implementation's decisions and facilities provided to the developer.

This implementation provides asynchronous support via the following mechanisms:
 - [Event Loop Integrations](#wiki-included-event-loop-integrations):
   - [libevent](#wiki-libevent1-and-libevent2)
   - [libuv](#wiki-libuv)
   - [libev](#wiki-libev)
 - [Build-in Event Loop](#wiki-build-in-event-loop)
 - [Custom Event Loop Integrations](#wiki-custom-event-loop-integrations)

All functions and types discussed in this page are declared in `getdns_extra.h`


Included Event Loop Integrations
--------------------------------

A number of applications achieve asynchronous behavior by leveraging event loop abstraction libraries.  If the build system discovers a supported event loop, the event loop extension is built in addition to the getdns library.  Extensions are built as an additional shared library.  The following event loop libraries are supported:

### libevent1 and libevent2

The libevent extension allows a context to attach to a `event_base`.  The event loop is then run like any other application using libevent via `event_base_dispatch` or `event_base_loop` and expect getdns callbacks to fire.

Note that if both libevent1 and libevent2 reside on system, the extension uses libevent2.

 - Extension library: `libgetdns_ext_event.[shared_lib_ext]`
 - Extension header: `getdns/getdns_ext_libevent.h`

### libuv

The libuv extension allows a context to attach to a `uv_loop_s`.  The event loop can then be run like any other application using libuv via `uv_run` and expect getdns callbacks to fire.

 - Extension library: `libgetdns_ext_uv.[shared_lib_ext]`
 - Extension header: `getdns_ext_libuv.h`

### libev

The libev extension allows a context to attach to a `ev_loop`.  The event loop can then be run like any other application using libev via `ev_run` and expect getdns callbacks to fire.

 - Extension library: `libgetdns_ext_ev.[shared_lib_ext]`
 - Extension header: `getdns_ext_libev.h`


Build-in Event Loop
-----------------------

The library has an built in event loop that can be used if none of the extensions for external event loops are used.  The library will execute requests and dispatch callbacks with a call to `getdns_context_run(getdns_context *context)`.  If an event loop extension is used, this will run the extension's eventloop.

Non-blocking processing of callbacks can be performed with `getdns_context_get_num_pending_requests` and `getdns_context_process_async`; See below:

```
/* Run the context's event loop until nothing more to do */
void
getdns_context_run(getdns_context *context);

/*
 Get the number of outstanding asynchronous requests for a given context as well as the the amount of time until the next timeout.
 The next_timeout struct can be NULL.  If supplied and the number of outstanding requests is > 0, then the timeout represents the relative time until the next timeout.
*/
uint32_t getdns_context_get_num_pending_requests(getdns_context* context, struct timeval* next_timeout);

/*
 Inform the context to process its outstanding requests.  Users should call this when either a timeout has occurred or the file descriptor signals that it is ready.
 User callbacks are fired during this call.
*/
getdns_return_t getdns_context_process_async(getdns_context* context);
```


Custom Event Loop Integrations
------------------------------

The event loop integrations above all leverage the same event loop extension API provided by this implementation.  The mechanism is exposed to developers who wish to integrate their own event loop.

### Types

```
/*
 A callback to indicate that a timeout has occurred
*/
typedef void (*getdns_eventloop_callback) (void* userarg);

/*
 Data provided to the extension when scheduling an event
*/
typedef struct getdns_eventloop_event {
        void *userarg;
        getdns_eventloop_callback read_cb;
        getdns_eventloop_callback write_cb;
        getdns_eventloop_callback timeout_cb;

        /* Pointer to the underlying event 
         * that the eventloop extension will create and free.
         */
        void *ev;
} getdns_eventloop_event;

typedef struct getdns_eventloop_vmt getdns_eventloop_vmt;
typedef struct getdns_eventloop {
        getdns_eventloop_vmt *vmt;
} getdns_eventloop;

/* A prototype for a method having no arguments and not return value. */
typedef void (*getdns_eventloop_noargs)(getdns_eventloop *loop);

/* Call the extension to schedule an event
 *
 * The getdns_eventloop_event must be provided by the caller with the callbacks
 * and userarg therein already supplied (by the caller). This function will set
 * the ev pointer (in the getdns_eventloop_event) to refer to the underlying
 * (extension) event.
 */
typedef getdns_return_t (*getdns_eventloop_schedule)(getdns_eventloop *loop,
    int fd, uint64_t timeout, getdns_eventloop_event *ev);

/* Call the extension to clean a scheduled event */
typedef getdns_return_t (*getdns_eventloop_clear)
    (getdns_eventloop *loop, getdns_eventloop_event *ev);

typedef void (*getdns_eventloop_run_once)(getdns_eventloop *loop,int blocking);

 /* Virtual Method Table */
struct getdns_eventloop_vmt {
        getdns_eventloop_noargs     cleanup;
        getdns_eventloop_schedule   schedule;
        getdns_eventloop_clear      clear;
        getdns_eventloop_noargs     run;
        getdns_eventloop_run_once   run_once;
};
```

### getdns_context event loop extension functions

The following are functions used by the extension entry point to attach to a particular context.

```
/* set an event loop extension on the context */
getdns_return_t
getdns_context_set_eventloop(getdns_context* context,
    getdns_eventloop *eventloop);

/* detach the eventloop from the context */
getdns_return_t
getdns_context_detach_eventloop(getdns_context *context);

```

### Examples

To get a sense of how the API is used, the integrations are available in source under src/extension.
