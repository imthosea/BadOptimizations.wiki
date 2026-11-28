## BadOptimizations incompatibilities
These incompatibilities are built-in:
- `enable_entity_renderer_caching` -> incompatible with `twilightforest`, `bedrockskinutility`, and `lazyyyyy`
- `enable_block_entity_renderer_caching` -> incompatible with `lazyyyyy`
- `enable_sky_color_caching` -> incompatible with `polytone`
- `enable_lightmap_caching` -> incompatible with `polytone`
- `enable_entity_flag_caching` -> incompatible with `biomeswevegone` and `performant`
- `enable_remove_redundant_fov_calculations` -> incompatible with `camera_lock_on`

If you have any of those mods installed, those options will automatically be disabled (your config will remain the same).  
If you need to, you can ignore all incompatibilities by setting `ignore_mod_incompatibilities` to `true` in your badoptimizations config.

BadOptimizations 2.3.0 adds a way for other mods to mark themselves as incompatible with specific options.
<details open>
<summary>fabric.mod.json</summary>

At the end of your `fabric.mod.json`, add a `custom` section. In that section, add an array named `badoptimizations:incompatibilities` with a list of incompatible options.
```json
{
  ...
  "custom": {
    "badoptimizations:incompatibilities": [
      "enable_entity_renderer_caching",
      "enable_remove_redundant_fov_calculations"
    ]
  }
}
```

</details>

<details open>
<summary>(neoforge.)mods.toml</summary>

At the end of your `mods.toml` or `neoforge.mods.toml` file, add a `badoptimizations:incompatibilities` section. In that section, add an array named `options` with a list of incompatible options.
```toml
...
["badoptimizations:incompatibilities"]
options = [
    "enable_entity_renderer_caching",
    "enable_remove_redundant_fov_calculations"
]
```

</details>

If done correctly, you should see this in your logs: 
```
[main/INFO] [BadOptimizations/]: Disabling enable_entity_renderer_caching because mod "mymod" marks itself as incompatible with it (external)
[main/INFO] [BadOptimizations/]: Disabling enable_remove_redundant_fov_calculations because mod "mymod" marks itself as incompatible with it (external)
```

If your mod is incompatible with either lightmap or sky color caching, consider [adding a hook](https://github.com/imthosea/BadOptimizations/wiki/Adding-lightmap-or-skycolor-caching-hooks) instead of an incompatibility.

You can a list of options [here](https://github.com/imthosea/BadOptimizations/blob/main/versionCommon/resources/bo-config-template.txt) and which mixins they correspond to [here](https://github.com/imthosea/BadOptimizations/blob/src/1.20.6-1.12.8/commonSrc/me/thosea/badoptimizations/mixin/BOMixinPlugin.java).  