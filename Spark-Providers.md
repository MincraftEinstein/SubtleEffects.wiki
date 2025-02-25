## Setup

Spark providers allow resource packs to add, remove, and otherwise customize spark particles for blocks. To start,
create a new JSON file in the `assets/{namespace}/subtle_effects/spark_providers` folder. Next, inside the file create a
list called `states`.

```json
{
  "states": [
  ]
}
```

This list is where you provide the block states that this provider will spawn sparks for. States are made up of two
parts, the block id, and an optional list of properties that the block must match. Any unspecified properties will be
ignored. For example, campfires have a `waterlogged` property, since it is not specified in the file below it will be
ignored and sparks will spawn whether the campfire is waterlogged or not.

Note: The property value Must be surrounded by quotation marks

```json
{
  "states": [
    {
      "name": "minecraft:campfire",
      "properties": {
        "lit": "true"
      }
    }
  ]
}
```

## Options

Options are an optional element for customizing the color and behavior of sparks. If omitted, the provider will do
nothing, making for an easy way to remove providers added by other packs/mods. To do so, put the provider in the same
namespace with the same file name as an existing provider and load your pack above the other.

Options require that you define a preset type in order for the game to know how to spawn the particles. This can be any
of

| Name         | Requirements                                            |
|--------------|---------------------------------------------------------|
| `campfire`   | N/A                                                     |
| `fire`       | The block inherits from the `BaseFireBlock` class       |
| `torch`      | N/A                                                     |
| `wall_torch` | The block has the horizontal `facing` property          |
| `candle`     | The block inherits from the `AbstractCandleBlock` class |
| `lantern`    | N/A                                                     |
| `furnace`    | The block has the horizontal `facing` property          |
| `custom`     | N/A                                                     |

```json
{
  "states": [],
  "options": {
    "preset": "campfire"
  }
}
```

Additionally, you can add a list called `colors`, which takes either an array of exactly three floats or a decimal
representation of a color, from which a random color will be selected for every particle.
Both entry types can even be used simultaneously.
May also be a string of either `soul` or `default`

If the preset is set to `custom` then the following additional elements can also be added

`count` An integer or [Int Provider](https://minecraft.wiki/w/Configured_feature/int_provider)
specifying the number of particles spawned at a time

`spark` The [Spark Type](#Spark_Type) to use.

`chance` A float from 0 to 1 of the chance that particles will be spawn during a random game tick

<a name="Spark_Type"></a>**Spark Types**

| Name         |                                  |
|--------------|----------------------------------|
| `short_life` | Floats up. Lasts about 1 second  |
| `long_life`  | Floats up. Lasts about 2 seconds |
| `floating`   | Will float in the air            |
| `metal`      | Has gravity                      |

`box` An element containing two lists of exactly three doubles. Each double represents the XYZ coordinates in blocks,
relative to the spawning block, that will be used for the start and end positions of the box that the particles are
spawned in. To specify pixels, multiply the number of pixels you want times 0.0625, which is the result of dividing 1 by
16 pixels, 1 being a single block and 16 being the default number of pixels in block.

```json
{
  "states": [],
  "options": {
    "preset": "custom",
    "box": {
      "min": [0, 0, 0],
      "max": [1, 1, 1]
    }
  }
}
```

<br>

`velocity` A list of exactly three doubles used for the particle velocity
