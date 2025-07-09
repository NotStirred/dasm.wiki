In transformed methods `@MethodRedirect` replaces **usages** of one method with another

More information is available in the [javadoc for method redirect](https://github.com/NotStirred/dasm/blob/master/src/api/java/io/github/notstirred/dasm/api/annotations/redirect/redirects/MethodRedirect.java)

- **Only method names may be changed by a method redirect.** To change its parameter or return types
  see [type redirects](#type-redirects)
- Methods are matched by their name and descriptor
- Method Redirects must occur within a container in which they are valid (See the `Valid Redirects` section of the
  javadoc on `TypeRedirect`,
  `InterOwnerContainer`, and `IntraOwnerContainer`

#### Example:

A method redirect that changes calls to `Foo#foo()` to `Bar#bar()`.

The method redirect renames the method invoked, the [type redirect](#type-redirects) changes the owning class.
```java
@TypeRedirect(from = @Ref(Foo.class), to = @Ref(Bar.class))
abstract class Foo_to_Bar {
    @MethodRedirect("foo()V")
    private native void bar();
}
```