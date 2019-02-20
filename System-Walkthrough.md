In order to understand how the system works, it is first necessary to understand how the files interact with each other.

The general order is: `.htaccess` -> `src/api.php` -> `src/server.php` -> `<spec_file>` -> `<handler_file>` -> `<dao_for_the_handler>` -> `src/response.php`

# .htaccess

This file will simply route all requests to any URL the server can respond to `src/api.php`

# src/api.php

This file is responsible for setting up [dependency injection](https://en.wikipedia.org/wiki/Dependency_injection) and loading required 3rd party libraries for the rest of the API.
The actually routing and serving of data is handled via `src/server.php`

# src/server.php

This file includes local files needed to run the routes and associated handlers. It simply:
- Strips out URL params
- Gets the HTTP method (GET, POST, PUT, ...)
- Gets each handler to register its routes with the router
- Dispatches the route with params, URL and method
- Responds with a valid response if the handler succeeds, OR
- Responds with an invalid response if the handler throws any sort of Exception

**Important:** Exceptions are used to short-circuit the handling of routes, meaning that if anything throws an exception, further processing will be halted and the route will immediately evacuate with an error response (as opposed to having to continually check for errors in each method down the chain)
- This also means exceptions should be 'handled' by wrapping each exception in context-specific information and then re-throwing them

# `<spec_file>`

Before each route is actually handled, it must pass a specification check (spec for short) to ensure all params are provided and contain valid values. If a spec fails, an exception will be raised and further processing will be halted.
Specs are optional but highly encouraged to avoid unexpected exceptions and/or having to check for data further down the handler chain

# <handler_file>

This handler is generally located in `src/<route_name>/core.php`.

Each route has a 'handler' associated with it that executes code to modify data in some way. This file should also contain a way for handlers to register which routes they support (see `src/auth/core.php#registerRoutes(...)` for an example).

When a route is found and executed, the handler will be passed an array of params that can be used to fulfil the request.

## DI Notes

As we are using DI, you should **not** specify the concrete class to use as a handler, but rather an interface so that actual implementation details can be swapped as desired. The concrete class to be used should only ever appear in the `src/system.php` where we define our system config map.

# <dao_for_the_handler>

This handler is generally located in `src/<route_name>/DAO.php`.

The DAO is the last layer before interacting with some sort of external system that handles data storage, querying and interaction. Its purpose is to abstract away where data is located so that the rest of the system doesn't know or care how data gets from A to B, only that it does.

## DI Notes

As we are using DI, you should **not** specify the concrete class to use as a handler, but rather an interface so that actual implementation details can be swapped as desired. The concrete class to be used should only ever appear in the `src/system.php` where we define our system config map.

The main benefit to this is that we are able to swap out where data is stored with minimal changes to the rest of the system.
For example: If we decided to use PostgreSQL instead of MySQL, we would simply swap out the current DAO and the rest of the system would remain unchanged

# src/response.php

After the handler and DAO have successfully completed, the router will create an HTTP response of the specified type (default 200: OK) optionally with data which will be sent back to the requester.
If any part of the API fails, an error HTTP response will be returned to the requester instead (optionally with data)

Note that not all routes need to return data to the requester, some items - such as changing a password - may simply respond that something was done (foe example, 204: No Content). This also applies to error responses.
