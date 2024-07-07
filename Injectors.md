
# General knowledge
Currently, the available injectable types are:

- @Command (WIP, doesn't register actual commands yet)
- @Component
- @Configuration
- @Listeners
- @Manager
- @Service


Once a class is annotated with one of these annotations AND it's in a subpackage of your main plugin class, it will be automatically instantiated and injected into any other components that request the class.

These can request a class to be injected in two ways:
- constructor injection, when an injectable class is requested in a constructor, we will try to inject it
- @Inject annotation on a field that is of an injectable type, these will be injected after all injectable types have been instantiated.

@Inject could be used to create what is known as "circular dependencies", where two services import each other, this is not possible to achieve using constructor injection and will result in an exception being thrown.


# PostConstruct
Each injectable class can have methods that are annotated with @PostConstruct _(these methods are required to have 0 parameters)_, these will be executed after all injectable types have been injected (so after the @Inject fields have been injected) AND after configuration properties have been injected.

This could be useful to run some one-time logic that is specific to the class you are in and should be ran on startup, though you could also do this in the constructor.


# Configurations
## Configuration classes
It is possible to create a class that uses the `@Configuration` annotation while also giving it a file path, this then represents a config file in the plugin's data folder for the given file path.

Each config value should then be annotated using @Value, by default @Value will use the field name as the path while converting the camel case to a dash-based property path (so `thisIsATest` will turn into `this-is-a-test`).
Comments can be added to the same value fields as well by using `@Comment("this is a single line comment` or `@Comment({"This is the first line", "and the second line"})`. These will always be added as a block comment.


It's also possible to have sections in the configs like follows:
```java
@Data
@Configuration( filePath = "config.yml" )
public class Config
{

    @Value
    private DatabaseConfig database = new DatabaseConfig();

    @Data
    @ConfigurationSection
    public static class DatabaseConfig
    {

        @Value
        @Comment( "The URL to connect to the database in the following format: 'jdbc:mysql://host:port/database'" )
        private String url = "jdbc:mysql://localhost:3306/database";

        @Value
        @Comment( "The username to connect to the database" )
        private String username = "username";

        @Value
        @Comment( "The password to connect to the database" )
        private String password = "password";

    }
}
```


## Field injections
Besides creating config objects, it's also possible to just inject single fields into constructor parameters or class fields by using the same `@Value` annotation, this will go to the file `config.yml` and is currently not changeable.

An example could be as follows, this example takes a String from the property `testing` in the `config.yml` file:
```java
private final String test;

public TestClass( @Value( path = "testing" ) String test )
{
    this.test = test;
}
```

# Tasks
Similarly to Spring, it's possible to register a one-off or repeating task using the `@Task` annotation. This annotation can be added to methods, **please do note that these methods should be inside one of the injectable components**. If they are not, they will be ignored.

It's possible to run tasks by using either a cron or a fixed and/or initial delay with a timeunit. Cron expressions are parsed using the spring syntax, of which you can find more information on [their javadoc](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/scheduling/support/CronExpression.html#parse(java.lang.String)).

**Task methods must be public! Otherwise an exception will occur.**

For more info, see some examples below:
```java
// runs a task at minute 0, second 0 of every hour of every day of the month of every month of the year and of every day of the week (see javadoc above for explanation)
@Task( cron = "0 0 * * * *" )
public void idkwhattocallit()
{
    // do stuff
}
```

```java
// runs a task 1 minute after startup and repeats it every 5 minutes after that (asynchronously, see note below for more info about that)
@Task( initialDelay = 1, fixedDelay = 5, timeUnit = TimeUnit.MINUTES, async = true )
public void idkwhattocallit()
{
    // do stuff
}
```

Note: _Tasks can be set to run asynchronously by using the `async` flag, though this only really has effect in Spigot-based servers since it always runs asynchronously on VelocityPowered and BungeeCord servers._


# Listeners
By adding the `@Listeners` annotation to a class, we will automatically create an instance of the class and register any listeners that are inside it, nothing more, nothing less 😅.

_Please be aware that the methods inside of the listener should still be annotated using their respective annotations (such as `@EventHandler` or `@Subscribe`), or else they will not work._


# Conditionals
It's also possible to conditionally load in injectables, currently it's only supported to have a conditonal based off of a configuration property          like the following:

```java
@Manager
@ConditionalOnConfigProperty( propertyPath = "hello", havingValue = "world", matchIfMissing = true )
public class MyManager
{
    // do your stuff :)
}
```

By default, the `ConditionalOnConfigProperty` annotation will go to the `config.yml` file and use `YAML`, though these can be changed by setting the `filePath` and `fileType` options respectively.

It's also possible to set the `matchIfMissing` flag to true (default is false), this means that this injectable will be loaded if either the configuration file does not exist or the property does not exist inside the configuration file.


# Manually registering injectables
It's possible to manually register classes to be up for injection by using the `registerInjectable` method on the Injector.

You can access the injector through the `getInjector` method on your `EndoyApplication` instance or by injecting it into an injectable (Component for example).


**It is important to do this BEFORE calling the inject method of the EndoyApplication instance, else it will not recognise your custom classes as injectables.**