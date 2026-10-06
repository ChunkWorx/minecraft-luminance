**Light that moves.** A torch in your hand lights the ground around you, a dropped glowstone glows on
the floor, a burning mob lights its surroundings, and a blaze glows. It's client only: the server
needs nothing.

![A torch in hand at night](img/torch.webp)

![The same torch without Luminance](img/torch-off.webp)

## What glows

- **Held items:** torches, lanterns, glowstone, sea lanterns, shroomlights and any other block that
  gives light, in either hand. A torch's light goes out under water; a sea lantern's doesn't.
- **Dropped items:** the same, lying on the ground.
- **Anything on fire.**
- **Glowing mobs and things:** blazes, magma cubes, glow squid, allays, fireballs, spectral arrows,
  primed TNT, end crystals, glow item frames.
- **The pack's mods:** [Vanilla Wheels](/wiki/vanilla-wheels)' headlights cast a beam down the road, a
  torch or lantern on a [Backpacks+](/wiki/backpacks-plus) mount lights you up, and so does one in your
  [Quick Slot](/wiki/quick-slot).

Two lights together give the brighter one, never the sum.

![A dropped glowstone](img/glowstone.webp)

![A burning cow](img/burning.webp)

## Settings

`config/luminance-client.toml`: turn it off, change how far away sources count (64 blocks) or how many
count at once (the nearest 64), or switch off held items, dropped items, burning things or mobs.

**With Complementary shaders:** the shader has its own "Dynamic Handheld Lighting", which lights *your*
torch a second time. Turning the shader's off is better, since Luminance lights every player's torch.
