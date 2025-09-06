# The purpose of the C Binding layer
This library works for both C and C++. But for some functionality it is optimal to rely on already provided, OS independent implementations of functions like a Mutex or a Thread creation system. To also simplify development some features of the C++ default library are wrapped in C Bindings or re-implemented for C. 

# Why some elements are re-implemented and not wrapped
Some classes provided by the C++ default library cannot easily be wrapped for C because they use templates. Nothing remotely similar to templates exists in C, so those elements must be re-implemented from ground up or a more complicated wrapper structure must be created. 

# List of C++ classes bound by the library
- Mutex
- String
- Thread
- Vector