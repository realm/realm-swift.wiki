# Robust error handling

The core library does not provide much safety on operations. It is assumed that the application programmer is aware of this, and develop application with as many safe guards as it requires in order to end with a stable and robust application.

The Objective C binding is in these terms an application using the core library. We must add as much error handling as we need to make the binding as pleasant as possible. Pleasant in this context means that error messages are easy to understand and help the app developer to find bug quickly. Moreover, we should try to craft the binding so error states will be entered on rare circumstances.

In many cases we wish to be able to switch on and off the error handling. For the typical developer, error handling is the best option but switching off the error handling will probably result in faster and smaller code.

## Exceptions 

The core library - and the C++ runtime system - throw exceptions in case of errors. We wish to catch these at runtime. The try-catch code will be identical in much places, so a general solution to maximise code reuse is desirable. Three options can easily be identified:

* Old-school C macro
* Objective C function with code block
* C++ inline function

### C macro

### Function with code block

### Inline function


## Out-of-memory

Many core operations will allocate memory, including adding rows to a table, and creating a query. Any computing device can run out of memory, and the core library or the C++ runtime library will throw an exception. In an iOS device, the error message when `malloc` (C style allocation) runs out of memory is:

    iPhoneMiniTutorial(49981,0x1f271a8) malloc: 
    *** mach_vm_map(size=1003520) failed (error code=3)
    *** error: can't allocate region
    *** set a breakpoint in malloc_error_break to debug

Similar error messages are throws when `new` (C++ style allocation) runs out of memory. The above error message does not make it clear for the app developer where in her app it comes from but a debugging session is required in order to locate the issue.

Some app developers might subscribe to a low-memory notification. These apps might close gracefully when they receive such a notification.

We could argue that we do not wish to catch out-of-memory exception from the core library. Instead we could recommend to use the notification system. If we wish to catch the core exception, please apply the recommendation in the previous section.

## Is table attached

## Is query valid

## Is view attached