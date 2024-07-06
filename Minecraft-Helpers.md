For more information about the structure of what is possible with the Minecraft helpers, please head over to [the injector wiki](https://github.com/dieterblancke/endoy-helpers/wiki/Injectors).

# Spigot
```java
    @Override
    public void onEnable()
    {
        this.endoyApplication = SpigotEndoyApplication.forPlugin( this );
    }
```

# BungeeCord
```java
    @Override
    public void onEnable()
    {
        this.endoyApplication = BungeeEndoyApplication.forPlugin( this );
    }
```

# Velocity
To initialize a plugin on Velocity servers, you must use the following code in your `ProxyInitializeEvent`:

```java
    private final ProxyServer proxyServer;
    private final File dataFolder;
    private EndoyApplication endoyApplication;

    @Inject
    public YourPlugin( ProxyServer proxyServer,
                       @DataDirectory Path dataDirectory)
    {
        this.proxyServer = proxyServer;
        this.dataFolder = dataDirectory.toFile();
    }

    @Subscribe
    public void onProxyInitialization( ProxyInitializeEvent event )
    {
        thisendoyApplication = VelocityEndoyApplication.forPlugin( this, this.proxyServer, this.dataFolder );
    }
```