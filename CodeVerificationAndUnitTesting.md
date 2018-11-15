# Introduction #

Google Toolbox For Mac (GTM) is extensively unit tested. As of this writing we
have about 91% code coverage with our unit tests. We expect any submissions to
GTM to come with a complete unit test suite, testing as much functionality as is
reasonably possible. GTM has several enhancement to the standard SenTestingKit
allowing you to do UI unit testing, automated binding unit testing, log
tracking, and unit testing on the iPhone, as well as tools for doing static and
dynamic testing of your code.

# Other Code Verification Features and Utilities #

GTM has several other features for statically and dynamically verifying code
correctness, especially in debug builds. Please make sure to use these in any
code that you are contributing back to GTM.

## GTMDebugSelectorValidation ##

For objects that expect to call selectors on an anonymous object, for example a
delegate object which partially conforms to a informal protocol, we supply
`GTMAssertSelectorNilOrImplementedWithArguments` and
`GTMAssertSelectorNilOrImplementedWithReturnTypeAndArguments` in
GTMDebugSelectorValidation.h. When a delegate is assigned to your object, you
can use these macros on each of the methods that you expect the delegate to
implement to make sure that the selectors have the correct arguments/return
types. These are not compiled into release builds.

## GTMMethodCheck ##

When using categories, it can be very easy to forget to include the
implementation of a category. Let's say you had a class foo that depended on
method bar of class baz, and method bar was implemented as a member of a
category on baz. Xcode will happily link your program without you actually
having a definition for bar included in your project. The `GTM_METHOD_CHECK`
macro checks to sure baz has a definition just before main is called. This works
for both dynamic libraries, and executables.

Example of usage:

```Objective-C
@implementation foo
  GTM_METHOD_CHECK(baz, bar)
@end
```

Classes (or one of their superclasses) being checked must conform to the
NSObject protocol. We will check this, and spit out a warning if a class does
not conform to NSObject. `GTM_METHOD_CHECK` is defined in GTMMethodCheck.h and
requires you to link in GTMMethodCheck.m as well. None of this code is compiled
into release builds. See GTMNSAppleScript+Handler.m for examples of using
`GTM_METHOD_CHECK`.

## GTMTypeCasting ##

[GTMTypeCasting.h](https://github.com/google/google-toolbox-for-mac/blob/master/DebugUtils/GTMTypeCasting.h)
contains some macros for making down-casting safer in Objective C. They are
loosely based on the same cast types with similar names in C++. A typical usage
would look like this:

```Objective-C
 Bar* b = [[Bar alloc] init];
 Foo* a = GTM_STATIC_CAST(Foo, b);
```

Note that it's `GTM_STATIC_CAST(Foo, b)` and not `GTM_STATIC_CAST(Foo*, b)`.

`GTM_STATIC_CAST` runs only in debug mode, and will assert if and only if:
  * object is non nil
  * `[object isKindOfClass:[cls class]]` returns nil

otherwise it returns object.

`GTM_DYNAMIC_CAST` runs in both debug and release and will return nil if
  * object is nil
  * `[object isKindOfClass:[cls class]]` returns nil

otherwise it returns object.

Good places to use `GTM_STATIC_CAST` is anywhere that you may normally use a
straight C cast to change one Objective C type to another. Another less visible
place is when converting an `id` to a more specific Objective C type. A classic
place that this occurs is when getting the `object` from a notification.

```Objective-C
- (void)myNotificationHandler:(NSNotification *)notification {
  MyType *foo = GTM_STATIC_CAST(MyType, [notification object]);
  ...
}
```

This will help you quickly trap cases where the type of notification object has
changed.

## RunMacOSUnitTests ##

The unit tests in GTM use an enhanced script for running their unit tests that
"encourages" unit tests to fail by setting a variety of environment variables
such as zombies, MallocDebug etc. All unit test targets should use
RunMacOSUnitTests to run their unit tests as part of their build.  See
RunMacOSUnitTests.sh for details.

## Strict Compiler Warning Settings ##

We are slowly but surely tightening down on the warnings settings in GTM. These
settings will be changed in the appropriate xcconfig files. If your code stops
compiling because of a new release of GTM it will likely be because of these
warning changes. We realize in some cases that it is a pain to "work around" a
warning, but in general if a warning is flying there is usually an easy way to
fix it and in the end it leads to better code safety.

## Compile Time Asserts ##

For checking things at compile time we have `_GTMCompileAssert`. This allows us
to verify assumptions about things that the compiler knows about at compile time
such as sizes of structures. Please use this whenever applicable.
`_GTMCompileAssert` is defined in GTMDefines.h and you can see examples of it's
use in GTMGeometryUtils.h.

# Conclusion #

We are always interested in other methods of verifying our code correctness.
Please share any ideas you have with us, and we will be happy to introduce good
ones to the GTM codebase. If you see places we have missed using any of our
internal verification features, please log bugs, or even better send us patches.
If you would like us to expand on any of the above documentation please let us
know. Issues can be logged here. Please note that all of the above techniques
are opensource, and feel free to use them in your own code to improve it. QA is
an expensive commodity, and hopefully some of the code/techniques above will
allow you to develop more robust code.
