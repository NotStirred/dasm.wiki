
A redirect set describes how a method or class should be changed when a transform is applied. It can contain any number
of [[containers|Containers]]


More information is available in the [javadoc for @RedirectSet](https://github.com/NotStirred/dasm/blob/master/src/api/java/io/github/notstirred/dasm/api/annotations/redirect/sets/RedirectSet.java)

> [!CAUTION]
> Redirect sets cannot be referenced at runtime, any attempt to access them or any of their inner classes will result in `NoClassDefFoundError` or similar.

#### Example:

```java
@RedirectSet
interface MainSet {
    // Define containers and redirects here
}
```