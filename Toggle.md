# Creating your first Toggle

// This section doesn't exist yet. Check the VRCFury README for simple details.

# Toggle Sets

There are several ways in VRCFury to create "toggle sets" -- multiple toggles that work together to control outfits, skins, materials, etc on your avatar.

## Solution 1: Create multiple toggles with Exclusive Tags

You could create a separate VRCFury Toggle for each outfit, giving them each a separate path in your menu. Then, in the `Options` section for each toggle, give enable `Exclusive Tags` and type the same string into each one. This will cause the outfits to turn each other off -- ensuring that only one will be active in your menu at a time.

The benefit to this solution is that each outfit can have its own descriptive name in your menu, making it more user-friendly.

For advanced outfits (such as a mixture of tops, bottoms, and full-body outfits), you can give multiple Exclusive Tags to a single toggle. For example, your tops could have the exclusive tag `tops`, bottoms have the exclusive tag `bottoms`, and then the full-body outfits would have the tag `tops,bottoms`, causing the full body outfits to automatically turn off all of the tops and bottoms when activated.

## Solution 2: Create a Slider

You can use VRCFury to create a single slider wheel, used to select between all of your outfits / materials. Currently, this requires creating an animation clip with one frame for each outfit / material. Then, create a VRCFury Toggle, enable `Use Slider Wheel` in the `Options` menu, then add your animation clip as the Toggle Action.