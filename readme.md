# Python Context / Dunder Methods Reference

| Method | Description |
|--------|-------------|
| **`__abstractmethods__`** | Set of abstract methods defined in an abstract base class (ABC). |
| **`__annotations__`** | Stores type hints/annotations for class attributes or function parameters. |
| **`__class__`** | Returns the class of the object. |
| **`__delattr__`** | Called when deleting an attribute with `del obj.attr`. |
| **`__dict__`** | A dictionary holding the object’s (writable) attributes. |
| **`__dir__`** | Defines what `dir(obj)` returns (list of attributes). |
| **`__doc__`** | The docstring of the class, method, or function. |
| **`__eq__`** | Called to implement equality `obj1 == obj2`. |
| **`__firstlineno__`** | Line number in source code where the object (like a function/class) is defined. |
| **`__format__`** | Called by `format(obj, spec)` and `f-strings`. |
| **`__ge__`** | Called for greater than or equal `obj1 >= obj2`. |
| **`__getattribute__`** | Defines behavior when accessing attributes (`obj.attr`). |
| **`__getstate__`** | Used for object serialization (e.g., `pickle`), returns state to be serialized. |
| **`__gt__`** | Called for greater than `obj1 > obj2`. |
| **`__hash__`** | Defines hash value of the object (used in sets, dict keys). |
| **`__init__`** | Constructor, called when creating a new instance. |
| **`__init_subclass__`** | Hook called when a class is subclassed, often used in frameworks/metaclasses. |
| **`__le__`** | Implements <= (less than or equal). |
| **`__lt__`** | Implements < (less than). |
| **`__module__`** | Name of the module in which the class is defined. |
| **`__ne__`** | Implements != (not equal). |
| **`__new__`** | Responsible for creating a new instance before `__init__` is called. |
| **`__reduce__`** | Helper for object serialization (pickling), defines how to reduce the object. |
| **`__reduce_ex__`** | Extended version of `__reduce__` with protocol awareness. |
| **`__repr__`** | Official string representation of an object (`repr(obj)`). |
| **`__setattr__`** | Called when setting an attribute (`obj.attr = value`). |
| **`__sizeof__`** | Returns the memory size of the object in bytes. |
| **`__slots__`** | Defines a fixed set of attributes to optimize memory usage. |
| **`__static_attributes__`** | Holds static/class-level attributes (rarely used directly). |
| **`__str__`** | Informal string representation of an object (`str(obj)` or `print(obj)`). |
| **`__subclasshook__`** | Defines behavior for `issubclass()` checks in abstract base classes. |
| **`__weakref__`** | List of weak references to the object (if it supports weak refs). |
| **`_abc_impl`** | Internal helper for Abstract Base Classes (ABC) to manage registration/caching. |
| **`_finalize_state`** | Internal cleanup method (implementation-specific, often in gRPC internals). |
| **`_request_deserializer`** | gRPC internal: function to deserialize incoming requests. |
| **`_rpc_event`** | gRPC internal: represents low-level RPC event state. |
| **`_state`** | gRPC internal: holds RPC state (active/cancelled/finished). |
| **`abort`** | gRPC: Immediately terminate the RPC with a given status code and message. |
| **`abort_with_status`** | gRPC: Abort the RPC with a rich `grpc.Status` object. |
| **`add_callback`** | gRPC: Add a function to be called when the RPC finishes. |
| **`auth_context`** | gRPC: Returns authentication-related metadata (e.g., SSL certs, peer identity). |
| **`cancel`** | gRPC: Cancel the RPC from the server side. |
|---------------------|-------------|
| **`code`** | Gets the status code for the RPC (e.g., `grpc.StatusCode.OK`). |
| **`details`** | Gets the status details (human-readable error message). |
| **`disable_next_message_compression`** | Disables compression for the next message sent to the client. |
| **`invocation_metadata`** | Returns metadata (headers) sent by the client. |
| **`is_active`** | Returns `True` if the RPC is still active and not cancelled. |
| **`peer`** | Returns a string identifying the peer (e.g., client IP/port). |
| **`peer_identities`** | Returns authentication-related identities of the peer (e.g., certificates). |
| **`peer_identity_key`** | Returns the primary identity key used for authentication. |
| **`send_initial_metadata`** | Sends initial metadata (headers) to the client. |
| **`set_code`** | Sets the final status code for the RPC before completion. |
| **`set_compression`** | Sets the compression algorithm for messages in this RPC. |
| **`set_details`** | Sets human-readable error details for the RPC status. |
| **`set_trailing_metadata`** | Sets metadata to be sent at the end of the RPC. |
| **`time_remaining`** | Returns the time (in seconds) until the RPC deadline expires. |
| **`trailing_metadata`** | Returns metadata set by the server to be sent at the end of the RPC. |
