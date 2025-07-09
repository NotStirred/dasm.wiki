In transformed methods `@FieldRedirect` replaces **usages** of one field with another

More information is available in the [javadoc for @FieldRedirect](https://github.com/NotStirred/dasm/blob/master/src/api/java/io/github/notstirred/dasm/api/annotations/redirect/redirects/FieldRedirect.java)

- **Only field names may be changed by a field redirect.** To change its type see [type redirects](#type-redirects)
- Fields are matched by their name and descriptor

A method redirect that changes calls to `Foo#fooField` to `Bar#barField`.

The field redirect renames the field accessed, the [type redirect](#type-redirects) changes the owning class.
```java
@TypeRedirect(from = @Ref(Foo.class), to = @Ref(Bar.class))
abstract class Foo_to_Bar {
    @FieldRedirect("foo:I")
    private int barField;
}
``