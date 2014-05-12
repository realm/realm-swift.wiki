# Robust error handling

The core library does not provide much safety on operations. It is assumed that the application programmer is aware of this, and develop application with as many safe guards as it requires in order to end with a stable and robust application.

The Objective C binding is in these terms an application using the core library. We must add as much error handling as we need to make the binding as pleasant as possible. Pleasant in this context means that error messages are easy to understand and help the app developer to find bugs quickly. Moreover, we should try to craft the binding so error states will be entered on rare circumstances.

In many cases we wish to be able to switch on and off the error handling. For the typical developer, error handling is the best option but switching off the error handling will probably result in faster and smaller code.

## Exceptions 

The core library - and the C++ runtime system - throw exceptions in case of errors. We wish to catch these at runtime. To identify if a method can throw an exception, you must look at the header file of the core. Methods marked `TIGHTDB_NOEXCEPT` do not throw - any method not marked `TIGHTDB_NOEXCEPT` can throw exception and must be wrapped in a try/catch block.

The throw exception (from Objective C) should contain information which will make it easier for an app developer to locate the error. Relevant information could include:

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