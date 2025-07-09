In transformed methods `@TypeRedirect` replaces one type with another, for example you could replace `Foo` with `Bar`

More information is available in the [javadoc for @TypeRedirect](https://github.com/NotStirred/dasm/blob/master/src/api/java/io/github/notstirred/dasm/api/annotations/redirect/redirects/TypeRedirect.java)

Any methods or fields used also have their types changed. Eg:

- The method call to `doSomething(Foo)` would be changed to `doSomething(Bar)`
- Accessing fields or variables of type `Foo` is also replaced with `Bar`
- Must occur within a [redirect set](#redirect-sets)

#### Example:

A type redirect that changes all reference of `Foo` to `Bar`

```java
@TypeRedirect(from = @Ref(Foo.class), to = @Ref(Bar.class))
abstract class Foo_to_Bar { }
```