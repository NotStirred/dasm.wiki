In simple terms DASM allows you to apply a defined set of changes to a method (or class), optionally you can choose to create a new
method (or class) instead of overwriting the existing one.

There are two key DASM concepts, the **Redirect** and the **Transform**:

- A **Redirect** allows you to specify a how a method should be changed
- A **Transform** tells DASM to apply a set of redirects to a target method (or duplicate it)

> [!IMPORTANT]
> DASM acts on **bytecode**, in which methods and fields are referenced not just by name but by their exact parameters/type.
>
> As a result if you have a field `private Foo foo;` and want to redirect it to `private Bar bar;` both a 
> [field redirect](#field-redirects) from `foo` -> `bar` **and** a [type redirect](#type-redirects) from `Foo` -> `Bar`
> are required. The same applies to method names and method parameters etc.
>
> Otherwise the bytecode will reference `bar` as if it had type `Foo` which makes no sense,

