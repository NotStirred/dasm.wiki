At its core DASM is a java templating library that uses code *not written* as a template _**as a template**_.

There are two key DASM concepts, the **Redirect** and the **Transform**:

- A **Redirect** allows you to specify a how a method should be changed
- A **Transform** tells DASM to apply a set of redirects to a target

> [!IMPORTANT]
> DASM acts on **bytecode**, in which methods and fields are referenced not just by name but by their exact parameters/type.
>
> As a result if you have a field `private Foo foo;` and want to redirect it to `private Bar bar;` both a 
> [field redirect](#field-redirects) from `foo` -> `bar` **and** a [type redirect](#type-redirects) from `Foo` -> `Bar`
> are required. The same applies to method names and method parameters etc.
>
> Otherwise the bytecode will reference `bar` as if it had type `Foo` which makes no sense

---

### Intro
First see [[this Quick Example|A-Quick-Example]]

### Full Docs

#### Redirects
- [[Redirect Sets|Redirect-Sets]]
- [[Containers|Containers]]
- [[Type Redirects|Type-Redirects]]
- [[Method Redirects|Method-Redirects]]
- [[Field Redirects|Field-Redirects]]
- [[Field To Method Redirects|Field-To-Method-Redirects]]
- [[Constructor To Factory Redirects|Constructor-To-Factory-Redirects]]

#### Transforms
- [[Method Transforms|Method-Transforms]]
- [[Class Transforms|Class-Transforms]]