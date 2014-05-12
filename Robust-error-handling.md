# Robust error handling

There are two kinds of errors, those that can be avoided by the application by using the library correctly, and those that are unavoidable either in principle or in practice. From the point of view of the core library, an avoidable error causes undefined behavior (probably a crash), while an unavoidable error causes an exception to be thrown.

A Cocoa library should have no undefined behavior, so our language binding must always check arguments and object states before calling the core library. Further more, in Cocoa, exceptions are used mostly for debugging, and are generally unsuitable for reporting errors that an application must be able to recover from. Cocoa offers `NSError` as a means to report errors from which an application must be able to recover from.

The general rule is therefore as follows: Avoidable errors must be caught by checks in the language binding, and reported to the application by throwing Objective-C exceptions. Unavoidable errors (in the form of exceptions from the core library), must be caught in the language binding and reported to the application via the `NSError` method.

The "out of memory" error is a special case. It is reported by the core library as an `std::bad_alloc` exception (since it is in the "unavoidable" category). Still, we are not prepared to add an extra `NSError` argument to all the functions that could potentially fail in this way. Instead we consider "out of memory" to be an error that applications are not going to want to recover from, which means that we can report it using an Objective-C exception. This is probably the only case where a C++ exception should be mapped to an Objective-C exception.

Since exceptions are used for debugging in Cocoa, they should provide a reasonable amount of information about the error that occurred, to make it as easy as possible for the application developer to identify the problem.

It might be useful for developers of the language binding to be able to temporarily disable the code that checks for avoidable errors, for example to measure how expensive it is.

## Exceptions 

The core library - and the C++ runtime system - throw exceptions in case of unavoidable errors. We need to catch these in the binding. To find out whether a method can throw an exception, you must look at the relevant header file in the core library. Methods marked `TIGHTDB_NOEXCEPT` do not throw - any method not marked `TIGHTDB_NOEXCEPT` can throw exception and must be wrapped in a try/catch block.

The thrown exception (from Objective C) should contain information which will make it easier for an app developer to locate the error. Relevant information could include:

* exception name
* the name of selector/method
* a descriptive message using the terminology found in the Objective C binding

In order to make it easier for the app developer to understand our exceptions, we should try to keep the number of exceptions to a minimum. A set of exceptions should be:

* Internal errors (core errors)
* Out-of-memory
* A table is unattached (what to say it when tables are not exposed to developers?)
* Has a shared descriptor (what to say it when descriptors are not exposed to developers?)
* Invalid values (e.g., trying to use an `NSString` for a float property)
* Writing to something which is read-only
* Out-of-bound or wrong property name (e.g., when doing `obj[@"age"]` and no property have the name `age`)

The try-catch code will be identical in many places, so a general solution to maximise code reuse is desirable. Two options can easily be identified:

* Old-school C macro
* Objective C function with code block

### C macro

C macros are basically just copy/paste code. The disadvantages of this approach are that binary object code will grow and it is difficult to debug for us. A try-catch macro would be something like:

    #define TRY_CATCHALL(__func) \
    try { \
        __func; \
    } \
    catch (...) { \
        @thow [NSException exceptionWithName: @"realm:internal_error" ... ];  \
    }

and calls to the core library can be wrapped as:

    TRY_CATCHALL(table.add_empty_row());

It is easy to disable the try/catch block by redefining the macros as:

    #define TRY_CATCHALL(__func) __func

Notice that we currently are using a set of C macros (see section "Current state of error handling").

### Function with code block

Objective C supports using anonymous functions or blocks as arguments to functions. This is an elegant syntax and it comes idiomatic for Objective C programmers. A try/catch block could be wrapped as:

    try_catchall(^{
        table.add_empty_row();
    });

The disadvantages of this approach are that it is difficult to disable the error handling, and it is probably slow as it requires the allocation of the anonymous function, etc.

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

Tables, subtables, and descriptors are attached to groups (in core library terminology) but can be 
unattached during certain operations. Accessing a unattached table is possible but the return is undefined. It is important that we try to prevent this from happening in the design of the Objective C API. But to be safe, we should check if a table is attached or not before accessing it. This means that every selector/method which uses a table must do at the very beginning:

    if (!table.is_attached()) {
        @thow [NSException exceptionWithName: @"realm:internal_error" ... ];
    }

Moreover, even attached tables can have undefined behaviour if the table has a shared descriptor (typically, a column of subtables). This means that before accessing a table we must check for unshared descriptors:

    if (table.has_shared_type()) {
        @thow [NSException exceptionWithName: @"realm:internal_error" ... ];
    }

Subtables are delicate entities. When a column is of the table type (subtable) all the subtables share the descriptor. This means that updates to the descriptor affects all subtables and the parent table. 

## Is query valid

As we move to `NSPredicate` it is hard to imagine that a query is invalid. When - or if - we expose the low-level query system found in core library to the app developers we must validate a query before executing it (aggregation and search methods). This can be done by declaring a simple C++ function like:

    inline void query_is_valid(Query *query)
    {
        string msg = query->validate(); // use msg in exception below
        if (msg != "") {
            @thow [NSException exceptionWithName: @"realm:internal_error" ... ];
        }
    }

## Is view attached

Similar to tables views can become unattached if the underlaying table is changed. Any selector/method which involves a view must have the following check:

    if (!view.is_attached()) {
        @thow [NSException exceptionWithName: @"realm:internal_error" ... ];
    }

## Current state of error handling

Currently, we have almost no error handling in the Objective C binding. The binding throws exceptions a number of places but primarily simply by using the `@throw` keyword. Moreover, we have a number of C macros which are used but not much: 

* `REALM_EXCEPTION_HANDLER_SETTERS`
* `REALM_EXCEPTION_ERRHANDLER`
* `REALM_EXCEPTION_HANDLER_COLUMN_INDEX_VALID`
* `REALM_EXCEPTION_HANDLER_CORE_EXCEPTION`