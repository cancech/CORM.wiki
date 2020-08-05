# Simple CORM

The simplest form of CORM which can be, is provided by means of global functions. A global function can act as a provider, and by calling upon other providers can also be a consumer. No infrastructure needs to be built or deployed for this approach to be employed.

## Strengths

There are several advantages to this approach:

* Simplicity (the #defines provided are merely for convenience).
* Compile and link time verification to ensure that all required beans are available.
* No special glue code needs to be provided.
* All parties (functions/classes) can retrieve provided resources at will
* Extremely fast, no overhead relating to bean management.

## Weaknesses

There are plenty of drawbacks to this approach:

* Instance creation and all memory management is purely within the client code. The providing function must itself track instantiations and object life-cycles for the purpose of freeing memory, and ensuring that only the appropriate instances are created (for example if a given object should be a singleton).
* If the function providing the bean is not present in the existing include hierarchy at compilation time, the function signature must be made available (as seen in SimpleCormAdder.h). While not a big problem, it does force additional maintenance work onto the developer, with the only solution being a custom code generator (which would introduce additional complexity).
* The absolute simplicity cannot provide any form of error checking outside of compilation. This means that dependency cycles can go unnoticed and introduce unexpected bugs and/or odd behaviour.

## Conclusion

Ultimately the Simple CORM approach is a fast and easy means to achieve object/instance sharing, however it does not scale well and the simplicity of the approach translates to additional work for the end user.

The supporting Macros are all contained within simple/SimpleCorm.h, with (simple/)SimpleCorm* within the test_source directory provided to test the functionality and show examples of usage.