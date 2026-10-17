## Caching hooks
Starting with version 2.4.0, if your mod is incompatible with lightmap or sky color caching because, for example, it changes  gamma dynamically, you can add a hook that tells BadOptimizations when it needs to update it instead of adding a hard incompatibility with the optimizations.

First, make a class that implements `java.util.function.BooleanSupplier`: 
```java
import java.util.function.BooleanSupplier:
public class BadOptimizationsHook implements BooleanSupplier {
  // Class must have a public empty constructor!
  public BadOptimizationsHook() {}

  // This method will be called up to once per tick
  // If it returns true, the lightmap/skycolor will update immediately
  @Override
  public boolean getAsBoolean() {
    return ...;
  }
}
```

For example, a fullbright mod might write something like this:
```java
static boolean didChangeFullbright;
@Override
public boolean getAsBoolean() {
  if(didChangeFullbright) {
    didChangeFullbright = false;
    return true;
  }
  return false;
}
```
Then when the user toggles fullbright, it'd change `didChangeFullbright` to true from somewhere else.

Now decide what type of hook this is. `lightmap` hooks will be called for the lightmap, `skycolor` hooks will be called for the sky color and `common` hooks will be called for both the lightmap and sky color.  
(Note: `skycolor` has no effect in Minecraft 1.21.11+ because the optimization isn't present in those versions)

<details open>
<summary>fabric.mod.json</summary>

At the end of your `fabric.mod.json`, add a `custom` section. In that section, add an object named `badoptimizations:cache_hooks` that contains `common`, `lightmap`, and/or a `skycolor` entry that points to the hook class.
```json
{
  ...
  "custom": {
    "badoptimizations:cache_hooks": {
      "common": "com.example.examplemod.BadOptimizationsCommonHook",
      "lightmap": "com.example.examplemod.BadOptimizationsLightmapHook",
      "skycolor": "com.example.examplemod.BadOptimizationsSkycolorHook"
    }
  }
}
```

</details>

<details open>
<summary>(neo)forge.mods.toml</summary>

At the end of your `mods.toml` or `neoforge.mods.toml` file, add a `badoptimizations:cache_hooks` section. In that section, add a `common`, `lightmap`, and/or `skycolor` entry that points to the hook class.
```toml
...
["badoptimizations:cache_hooks"]
common = "com.example.examplemod.BadOptimizationsCommonHook"
lightmap = "com.example.examplemod.BadOptimizationsLightmapHook"
skycolor = "com.example.examplemod.BadOptimizationsSkycolorHook"
```

</details>

If done correctly, you should see this in your logs: 
```
[main/INFO] [BadOptimizations/]: Mod {} added a {type} caching hook: {class}
```

> [!WARNING]
> Don't make a caching hook that always returns true. Otherwise, there's no purpose over just [marking your mod as incompatible](https://github.com/imthosea/BadOptimizations/wiki/Marking-your-mod-as-incompatible-with-a-BadOptimizations-option).

Users can choose to ignore hooks by enabling `ignore_mod_cache_hooks` in their config.