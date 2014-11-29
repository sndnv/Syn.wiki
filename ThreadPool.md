### Introduction:
Generic thread pool implementation with Boost ASIO.

### Description:
//TODO

### Dependencies:
Boost:
- Thread
- Uuid
- Asio
- Lexical Cast
- Smart Ptr
- Unordered

Internal:
- FileLogger

### Adapting to other projects:
The 'FileLogger' internal dependency can be easily dealt with by removing all logging function calls. This will not modify the behavior of the pool; they are there for debugging purposes only.