# Developer API

## Maven/Gradle Setup

### Maven
```xml
<repository>
    <id>zeta-repo</id>
    <url>https://repo.zetamc.pro/repository/maven-public/</url>
</repository>

<dependency>
    <groupId>me.pacdev</groupId>
    <artifactId>zeta-hordes</artifactId>
    <version>1.4.0</version>
    <scope>provided</scope>
</dependency>
```

### Gradle
```groovy
repositories {
    maven { url 'https://repo.zetamc.pro/repository/maven-public/' }
}

dependencies {
    compileOnly 'me.pacdev:zeta-hordes:1.4.0'
}
```

## Example Usage
```java
public class Example extends JavaPlugin {
    private ZetaHordes zetaHordes;

    @Override
    public void onEnable() {
        zetaHordes = (ZetaHordes) Bukkit.getPluginManager().getPlugin("ZETA-Hordes");
        if (zetaHordes == null) {
            getLogger().severe("ZETA-Hordes not found!");
            return;
        }
        
        // Access the API
        CustomZombieManager zombieManager = zetaHordes.getZombieManager();
        AFKManager afkManager = zetaHordes.getAFKManager();
    }
}
```