## Particle Culling

- Particles not on screen will be culled (prevented from rendering)
- Completely transparent particles are also culled. This can, however, cause problems with particles from other mods,
  such as Particular's falling leaves
- Particles now have a render distance config that will prevent rendering particles a certain number of chunks away
  (defaults to 5). Certain particles will ignore this config depending on how they are spawned in the world such as
  campfire smoke

## Mob Skull Shaders

Wearing a mob skull on your head will apply the [spectator mob view](https://minecraft.wiki/w/Spectator#Mob_view)
shader.
By default, this effect is applied to the Creeper head and the Ender Dragon head, but more can be added with a resource
pack.
See [Mob Skull Shaders](Mob-Skull-Shaders)

## Changes to Name Tag Rendering

Name tags now render at the top of an entity's head when it's in bed, rather than above the entity.
This is so that it doesn't get in the way of snoring particles. This mainly affects the players and villagers, but could
affect other entities.

## Biome Color Water Particles Resource Pack

Changes the color of all vanilla water related particles to match the water color of the biome they're in.

<img alt="Biome Color Water Particles Example" height="45%" width="45%" src="images/bcwp.png">

## Biome Color Rain

Changes the rain color to match the water color of the biome your in. This does not need
the [Biome Color Water Particles Resource Pack](#biome-color-water-particles-resource-pack) enabled. If you are
experiencing issues with rain while using a shader, try disabling this feature.

<img alt="Biome Color Rain Before & After Comparison" height="45%" width="45%" src="images/biome_color_rain.png">
