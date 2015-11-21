This section will explain how to use the User JSON api to define recipes or curve the behaviour of growthcraft beyond the basic configuration options provided.

From here on, basic understanding of how to write JSON files is needed, if you have no idea what JSON is, you probably shouldn't be reading this yet.

From this point on `$MINECRAFT` will refer to your minecraft installation directory (normally `~/.minecraft` for *nix users, and `%APPDATA%\.minecraft` for Windows)

## Heat Sources
Heat sources may be added via the `$MINECRAFT/config/growthcraft/cellar/heatsources.json`
The file's type can be defined as `Array<UserHeatSourceEntry>`

Where `UserHeatSourceEntry` is:

```
UserHeatSourceEntry {
  "mod_id": String,
  "block_name": String,
  "states": Map<Integer, Float> { 
    "metadata": Float
  }
}
```

metadata is replaced with the Block's metadata, *OR* "-1", *OR* "32767", where the latter 2 are wildcards, any value less than 0 will be treated as a wildcard.
Due to the JSON format, all keys must be `Strings`, and so metadata is written as a `String` rather than its `Integer` format.

```
# YES
"-1": 1.0f

# NO
-1: 1.0f
```

### Example
As of this writing (2015/11/21) the default entries are:

```json
[
  {
    "mod_id": "minecraft",
    "block_name": "fire",
    "states": {
      "32767": 1.0
    }
  },
  {
    "mod_id": "minecraft",
    "block_name": "flowing_lava",
    "states": {
      "32767": 0.7
    }
  },
  {
    "mod_id": "minecraft",
    "block_name": "lava",
    "states": {
      "32767": 0.7
    }
  }
]
```