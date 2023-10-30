# Transformers

Amber utilizes custom type-transformers in order to allow for you to use your own objects inside of your configuration interfaces. In order to create a transformer, all you need to do is make a new class extending the `Transformer<T>` interface and supply your object.

From there you can just configure what you want to do with the inputted string. An example of this ur for URLs:

```kotlin
object URLTransformer : Transformer<URL>
{
    override fun fromString(value: String): URL
    {
       return URL(value)
    }
}
```

This allows you to use the code:
```kotlin
    @EntryName("joesWebsite")
    @Intrinsic
    @DefaultString("https://youtube.com")
    fun onJoeWebsite() : URL
```

which will return the url that is inside of the config.