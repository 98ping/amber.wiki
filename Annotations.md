When using annotations inside of amber, we can break them down into different categories.

# Path Annotations

These annotations are used to tell amber where to put things inside of your configuration files. An example of a path annotation is:
```kotlin
@Path("customers")
```
or
```kotlin
@Intrinsic
```
You need to have a path annotation in order for your function to be proxied over to the resource container and pulled from. The YAML file for this type of annotation looks like:
```yml
customers:
  bob: "Hello"
```
and for intrinsic pathways:
```
bob: "Hello"
``