For more information about the structure of what is possible with the Minecraft helpers, please head over to [the injector wiki](https://github.com/dieterblancke/endoy-helpers/wiki/Injectors).

# Spigot
Below you can find how to initialize a plugin on Spigot servers:
```java
    @Override
    public void onEnable()
    {
        this.endoyApplication = SpigotEndoyApplication.forPlugin( this );
    }
```

# BungeeCord
Below you can find how to initialize a plugin on BungeeCord servers:
```java
    @Override
    public void onEnable()
    {
        this.endoyApplication = BungeeEndoyApplication.forPlugin( this );
    }
```

# Velocity
Below you can find how to initialize a plugin on Velocity servers:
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