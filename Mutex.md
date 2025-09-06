# Purpose

A mutex is used to synchronize mutliple threads to prevent data races. While a mutex is locked, it cannot be locked again until it is unlocked. The thread that requested the second lock will hold and wait until the locking is possible. 

Warning: A mutex has NO TIMEOUT. If a mutex is locked, a second lock is requested, but the first lock never unlocks, then the second lock will wait forever. 

# Member elements

## C++

In C++ a mutex is just a wrapper around a [std::mutex](https://en.cppreference.com/w/cpp/thread/mutex.html). It can actually be accessed without destroying the wrapper, but it is not recommended since this is harder to port to C as using the interface provided for C++ just passes all calls to the mutex without needing an extra `.mutex` to call the functions. 

## C

In C, all that the structure contains is a single `uint8_t` named `byte` just for the purpose of the structure to compile with the Microsoft VS compiler. It has no further purpose and reading the byte results in undefined behavior, since the actual data type is [std::mutex](https://en.cppreference.com/w/cpp/thread/mutex.html). 

# Available member functions

The mutex provides an interface for both C and C++ that can be used interchangeably in C++, but not in C (only the C interface is available for C). For front-facing code, using the C interface is recommended so it is easier to switch from C++ to C.

## C++ functions

## Constructor

The constructor takes no arguments. It just initializes the underlying [std::mutex](https://en.cppreference.com/w/cpp/thread/mutex/mutex.html). 

## Destructor

The destructor is similar to the constructor as it just destructs the underlying [std::mutex](https://en.cppreference.com/w/cpp/thread/mutex.html). 

## lock

This function locks the underlying [std::mutex](https://en.cppreference.com/w/cpp/thread/mutex.html). This is used to start a synchronization sensitive section. 

Be careful as this function is not guaranteed to return in a short time, as it has to wait until other synchronization sensitive sections entered before this point was reached must first finish by using the [unlock](##unlock) function. 

## unlock

This function unlocks the underlying [std::mutex](https://en.cppreference.com/w/cpp/thread/mutex/unlock.html). This is used to end a synchronization sensitive section. 

In contrast to the [lock](##lock) function, this function, this function is guaranteed to return quickly. 

## try_lock

This function MAY lock the underlying [std::mutex](https://en.cppreference.com/w/cpp/thread/mutex/try_lock.html). In contrast to the [lock]
(##lock) function, this function will return immediately. It will return `true` if the mutex was locked successfully and `false` if the mutex is currently locked. 

## C functions

The C functions can directly mapped to the C++ functions. In contrast to the C++ functions, all functions besides the constructor will take a pointer to the mutex as a parameter. 

## mutex_Create

This function creates a new mutex. It returns a pointer to the created structure. Since the size of the mutex may change, the mutex is created on the heap and storage on the stack is not recommended. It is the same as the [Constructor](##Constructor) or the [std::mutex Constructor](https://en.cppreference.com/w/cpp/thread/mutex/mutex.html).

## mutex_Destroy

This function deletes an already existing mutex and returns the memory used for it to the operating system. This function takes in a pointer to a mutex object. This internally calls the [Destructor](##Destructor) of the mutex class and the [std::mutex Destructor](https://en.cppreference.com/w/cpp/thread/mutex/~mutex.html).

Warning: The pointer given to the function will be deleted and invalidated. DO NOT free the pointer on your own. 

## mutex_Lock

This function calls the [lock](##lock) function on the mutex object to lock the mutex. See the [lock](##lock) function for more info. 

## mutex_Unlock

This function calls the [unlock](##unlock) function on the mutex object to unlock the mutex. See the [unlock](##unlock) function for more info. 

## mutex_Try_lock

This function calls the [try_lock](##try_lock) function on the mutex object to try to lock the mutex. See the [try_lock](##try_lock) function for more info. 
