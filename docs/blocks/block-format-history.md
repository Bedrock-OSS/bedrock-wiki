---
title: Block Format History
description: A list of all the changes to the data-driven block format over each Minecraft version.
category: Documentation
outline_depth: 2
license: true
mentions:
    - QuazChick
    - IllagerCaptain
---

:::info <Label color="green">Versioned</Label> CHANGES
The file's `format_version` field must be updated for versioned changes to take effect.
:::

:::info <Tag name="experimental" /> CHANGES
An experiment must be enabled in your world for experimental changes to take effect.
:::

## 1.26.70

### Components

-   Released `minecraft:enchantment_power_transmitter` from experimental
-   Released `minecraft:neighbor_change` from experimental
-   Released `minecraft:vibration_properties` from experimental

<Label color="green">Versioned</Label>

-   Updated `minecraft:collision_box`
    -   Released support from `min`/`max` box objects from experimental
    -   Removed support for `origin`/`size` box objects
    -   Increased the maximum number of boxes from 16 to 32
    -   No longer accepts an empty array
-   Updated `minecraft:destructible_by_mining`
    -   Renamed `seconds_to_destroy` parameter to `base_time_to_destroy`

<Tag name="experimental" />
<Label color="blue">Upcoming Creator Features</Label>

-   Updated `minecraft:block_entity`
    -   Updated `container` parameter
        -   Added `show_ui_on_interaction` parameter which determines whether interacting with the block opens the container UI.
        -   By default, this is set to `true`{lang=json}.
-   Added `minecraft:climbable`
    -   Allows entities to climb the block like a Ladder or Vines.
    -   Contains `can_climb` which determines whether the block can be climbed.
    -   Contains `can_hold_position_while_sneaking` which determines whether sneaking prevents falling when on the block.

<Tag name="experimental" />
<Label color="yellow">Voxel Shape Features</Label>
<Label color="green">Versioned</Label>

-   Updated `minecraft:collision_box`
    -   Can now be defined as a voxel shape identifier string rather than an array of box objects.

## 1.26.60

### Components

<Label color="green">Versioned</Label>

-   Updated `minecraft:collision_box`
    -   Now only accepts an array and no longer accepts a single box object.

<Tag name="experimental" />
<Label color="blue">Upcoming Creator Features</Label>
<Label color="green">Versioned</Label>

-   Added `minecraft:enchantment_power_transmitter`
    -   Determines whether Enchanting Tables separated from a Bookshelf by this block are still able to receive enchantment power.
    -   By default, blocks do not transmit enchantment power.
-   Added `minecraft:neighbor_change`
    -   Triggers the `onNeighborChanged()`{lang=js} custom component event hook after adjacent blocks change permutation.
    -   Contains `neighbor_directions` which determines the directions in which changes are observed.
        -   Defined as an array of directions which may include `"all"`{lang=json}, `"down"`{lang=json}, `"up"`{lang=json}, `"north"`{lang=json}, `"south"`{lang=json}, `"west"`{lang=json} and `"east"`{lang=json}.
        -   By default, changes in all directions are observed.
-   Added `minecraft:vibration_properties`
    -   Contains `dampen_vibrations` which determines whether the block prevents vibrations caused by contact with the block.
    -   Contains `occlude_vibrations` which determines whether the block prevents vibrations from passing through it.
-   Updated `minecraft:collision_box`
    -   Box objects may now also be defined using the `min`/`max` vector range format used by voxel shapes.

<Tag name="experimental" />
<Label color="blue">Upcoming Creator Features</Label>

-   Updated `minecraft:block_entity`
    -   Added `entity_storage` parameter which determines whether the block can store entities as data contained in the block via scripts.
    -   Updated `container` parameter
        -   Added `title` parameter which determines the localization key used for the heading of the container UI.
        -   When this parameter is omitted, no text is displayed.

## 1.26.50

### Traits

-   Updated `minecraft:multi_block`
    -   Released horizontal multi-blocks from experimental.
    -   No longer prevents the `minecraft:block_entity` component from being defined.

### Components

-   Released `minecraft:block_entity` from experimental
-   Released `minecraft:sound` from experimental

<Tag name="experimental" />
<Label color="blue">Upcoming Creator Features</Label>

-   Updated `minecraft:block_entity`
    -   Added `container` parameter which gives the block an inventory that can be accessed by interacting with the block.
        -   Other methods of container access (e.g. hopper siphoning) are not supported.
        -   The contents of the container will be dropped when the block is destroyed.
        -   This parameter cannot be defined at the same time as the `minecraft:crafting_table` component.
        -   Contains `slot_count` which is the number of slots (`1-54`{lang=js}) in the container.

## 1.26.40

### Traits

-   Released `minecraft:multi_block` from experimental
-   Updated `minecraft:multi_block`
    -   Now prevents the `minecraft:connection` and `minecraft:placement_position` traits from being defined.
    -   Now prevents the `minecraft:placement_direction` trait from having `enabled_states` other than `"minecraft:cardinal_direction"`{lang=json} defined.
    -   Now prevents the `minecraft:geometry` component from having `n_way_visual_rotation` defined.
    -   Now prevents the `minecraft:block_entity` component from being defined.
-   Updated `minecraft:placement_direction`
    -   Updated `enabled_states` parameter
        -   Released `"minecraft:sixteen_way_rotation"`{lang=json} value from experimental
    -   The `y_rotation_offset` parameter can now be defined when `"minecraft:sixteen_way_rotation"`{lang=json} is an enabled state.

<Tag name="experimental" />
<Label color="blue">Upcoming Creator Features</Label>

-   Updated `minecraft:multi_block`
    -   Updated `direction` parameter to support horizontal directions (`"north"`{lang=json}, `"south"`{lang=json}, `"west"`{lang=json} and `"east"`{lang=json}).
    -   If the `direction` parameter is set to a horizontal direction and the block has the `minecraft:cardinal_direction` state enabled, the parts of the multi-block will be placed in the direction of that state.

### Components

-   Released `minecraft:instrument_sound` from experimental
-   Updated `minecraft:geometry`
    -   Released `n_way_visual_rotation` parameter from experimental

<Tag name="experimental" />
<Label color="blue">Upcoming Creator Features</Label>

-   Added `minecraft:sound`
    -   Contains `sound` which determines the sounds that the block makes, such as the mining sound, step on sound, breaking sound, and placement sound.
        -   This parameter is equivalent to the `sound` parameter in `RP/blocks.json`.
        -   Unlike `RP/blocks.json`, this component can be used to specify different sounds for different block permutations.
        -   Definitions in `RP/blocks.json` override the value set here.

## 1.26.30

### Traits

<Tag name="experimental" />
<Label color="blue">Upcoming Creator Features</Label>

-   Updated `minecraft:multi_block`
    -   Now also prevents the `minecraft:precipitation_interactions` component from being defined within the `permutations` array.
-   Updated `minecraft:placement_direction`
    -   Updated `enabled_states` parameter
        -   Added `"minecraft:sixteen_way_rotation"`{lang=json} as a valid value.
        -   This state did not support the `y_rotation_offset` parameter until the following version.

### Components

-   The `minecraft:geometry` and `minecraft:material_instances` components can once again be defined individually within `permutations` entries.
    -   This change resolves [MCPE-238086](https://bugs.mojang.com/browse/MCPE-238086).
-   Updated `minecraft:flammable`
    -   Added `lava_flammable` parameter which determines when fire can spread to the block from lava.
    -   Can be set to `"always"`{lang=json} or `"never"`{lang=json} (default).
-   Updated `minecraft:geometry`
    -   Released `culling_shape` parameter from experimental
-   Updated `minecraft:precipitation_interactions`
    -   Updated `precipitation_behavior` parameter
        -   Renamed `"snow_log_no_collision"`{lang=json} value to `"snowlogging"`{lang=json}
        -   Released `"snowlogging"`{lang=json} value from experimental

<Tag name="experimental" />
<Label color="blue">Upcoming Creator Features</Label>

-   Added `minecraft:block_entity`
    -   Associates a block entity with the block which is used to store additional data beyond the block's [permutation](/blocks/block-permutations) and [queued ticks](/blocks/block-components#tick).
    -   Contains `dynamic_properties` which determines whether dynamic properties may be added to the block using scripts.
-   Added `minecraft:instrument_sound`
    -   Determines the sound played when a Note Block is placed above or below the block.
    -   Contains `"up"`{lang=json} which determines the instrument heard when the Note Block is placed above the block.
        -   By default, this is set to `"note.harp"`{lang=json}.
    -   Contains `"down"`{lang=json} which determines the instrument heard when the Note Block is placed below the block.
        -   This sound overrides the sound of blocks placed below the Note Block.
        -   By default, this is set to `"note.none"`{lang=json}.
    -   Only the following vanilla instrument sounds are allowed: `"note.banjo"`{lang=json}, `"note.bassattack"`{lang=json}, `"note.bd"`{lang=json}, `"note.bell"`{lang=json}, `"note.bit"`{lang=json}, `"note.chime"`{lang=json}, `"note.cow_bell"`{lang=json}, `"note.creeper"`{lang=json}, `"note.didgeridoo"`{lang=json}, `"note.enderdragon"`{lang=json}, `"note.flute"`{lang=json}, `"note.guitar"`{lang=json}, `"note.harp"`{lang=json}, `"note.hat"`{lang=json}, `"note.iron_xylophone"`{lang=json}, `"note.none"`{lang=json}, `"note.piglin"`{lang=json}, `"note.pling"`{lang=json}, `"note.skeleton"`{lang=json}, `"note.snare"`{lang=json}, `"note.trumpet"`{lang=json}, `"note.trumpet_exposed"`{lang=json}, `"note.trumpet_oxidized"`{lang=json}, `"note.trumpet_weathered"`{lang=json}, `"note.witherskeleton"`{lang=json}, `"note.xylophone"`{lang=json} and `"note.zombie"`{lang=json}.
-   Updated `minecraft:geometry`
    -   Added `n_way_visual_rotation` parameter which can be used to rotate the geometry based on block states.
        -   It is defined as an object where keys are axes (`x`, `y` or `z`) and values are state names (e.g. `"minecraft:sixteen_way_rotation"`{lang=json}).
        -   This parameter may only be used from within the root `components` object, not within `permutations` entries.
        -   The interval between the rotation of each state value is 360° divided by the number of valid values the referenced state has.
            -   For example, a `y` parameter referencing a state with 4 values would rotate the geometry in multiples of 90°, with each rotation facing a cardinal direction.
            -   The default state value is always associated with a rotation of 0° from south.

## 1.26.20

### Traits

<Tag name="experimental" />
<Label color="blue">Upcoming Creator Features</Label>

-   Updated `minecraft:multi_block`
    -   Now also prevents the `minecraft:random_offset` and `minecraft:replaceable` components from being defined within the `permutations` array.

### Components

<Label color="green">Versioned</Label>

-   Added `minecraft:tags`
    -   Lists the tags applied to the block.
    -   Replaces `tag:*` components.
-   Released `minecraft:chest_obstruction` from experimental
-   Removed the ability to apply tags using `tag:*`
-   Updated `minecraft:flower_pottable`
    -   Blocks in flower pots are now displayed 2 pixels lower to match vanilla.
-   Updated `minecraft:material_instances`
    -   Removed boolean support from the `ambient_occlusion` instance parameter.
    -   This parameter may now only be defined as a float.
-   Updated `minecraft:placement_filter`
    -   The `allowed_faces` condition parameter no longer accepts values of `"all"`{lang=json} or `"side"`{lang=json}.
-   Updated `minecraft:redstone_producer`
    -   May no longer be defined in the `permutations` array without also being defined in the root `components` object.
-   The `minecraft:geometry` and `minecraft:material_instances` components can no longer be defined individually within `permutations` entries.
    -   This change was not intentional and has been reverted in 1.26.30 ([MCPE-238086](https://bugs.mojang.com/browse/MCPE-238086)).

<Tag name="experimental" />
<Label color="blue">Upcoming Creator Features</Label>

-   Updated `minecraft:precipitation_interactions`
    -   Updated `precipitation_behavior` parameter
        -   Added `"snow_log_no_collision"`{lang=json} as a valid value, which allows the block to be submerged in layers of snow.
        -   Requires the `minecraft:collision_box` component to be set to `false`{lang=json}.

## 1.26.10

### Traits

<Tag name="experimental" />
<Label color="blue">Upcoming Creator Features</Label>

-   Added `minecraft:multi_block`
    -   Causes the block to be treated as a multi-block made up of multiple parts.
    -   Allows the `minecraft:multi_block_part` state to be enabled via the `enabled_states` array.
    -   Contains `direction` which determines the direction in which parts of the multi-block are placed.
        -   May be set to `"up"`{lang=json} or `"down"`{lang=json}.
    -   Contains `parts` which determines the number of blocks (2-4) that make up the multi-block.
        -   This determines how many blocks are placed as well as the range of valid values for the `minecraft:multi_block_part` state.
    -   Prevents the `minecraft:movable` and `minecraft:placement_filter` components from being defined within the `permutations` array.
    -   Requires the `minecraft:movable` component to be defined with a `movement_type` of `"popped"`{lang=json} or `"immovable"`{lang=json}.

### Components

<Tag name="experimental" />
<Label color="blue">Upcoming Creator Features</Label>

-   Added `minecraft:chest_obstruction`
    -   Determines when the opening of chests placed below the block should be obstructed.
    -   May be set to `"always"`{lang=json}, `"shape"`{lang=json} (default) or `"never"`{lang=json}.
    -   Prior to format version 1.26.10, chest obstruction was based on whether a vanilla full block geometry was used with the `opaque` render method.

## 1.26.0

### Traits

<Label color="green">Versioned</Label>

-   Released `minecraft:connection` from experimental
-   Updated `minecraft:placement_direction`
    -   Released `blocks_to_corner_with` parameter from experimental
    -   Updated `enabled_states` parameter
        -   Released `"minecraft:corner_and_cardinal_direction"`{lang=json} value from experimental

### Components

-   Updated `minecraft:collision_box`
    -   Released array support from experimental
    -   Released extended bounds from experimental
-   Updated `minecraft:geometry`
    -   Added backwards compatibility mapping for `"minecraft:geometry.full_block"`{lang=json} identifier.
        -   In format versions prior to `1.26.0`, `"minecraft:geometry.full_block"`{lang=json} will be treated as `"minecraft:geometry.full_block_v1"`{lang=json}.
-   Updated `minecraft:liquid_detection`
    -   Added `use_liquid_clipping` detection rule parameter which determines whether liquid contained in the block is visually clipped based on the block's encompassing collider (the smallest box containing all [collision boxes](/blocks/block-components#collision-box)).
        -   In format versions prior to `1.26.0`, the default value is `true`{lang=json}.
        -   In format versions of `1.26.0` and higher, the default value is `false`{lang=json}.
-   Updated `minecraft:material_instances`
    -   Released `alpha_masked_tint` instance parameter from experimental
-   Updated `minecraft:redstone_consumer`
    -   Renamed `propogates_power` parameter to `propagates_power`

<Label color="green">Versioned</Label>

-   Released `minecraft:connection_rule` from experimental
-   Released `minecraft:leashable` from experimental
-   Released `minecraft:support` from experimental
-   Released `minecraft:redstone_consumer` from experimental

## 1.21.130

### Traits

<Tag name="experimental" />
<Label color="blue">Upcoming Creator Features</Label>

-   Added `minecraft:connection`

    -   Allows for fence-like connection permutations.
    -   Can be used to enable the following boolean states by including `"minecraft:cardinal_connections"`{lang=json} in the `enabled_states` array:
        -   `minecraft:connection_north`
        -   `minecraft:connection_east`
        -   `minecraft:connection_south`
        -   `minecraft:connection_west`

-   Updated `minecraft:placement_direction`
    -   The following changes require the file's `use_beta_features` field to be set to `true`{lang=json} while experimental.
    -   Added `blocks_to_corner_with` parameter which is an array of [block descriptors](/documentation/shared-constructs#block-descriptors) specifying the blocks that may affect the `minecraft:corner` state.
    -   Updated `enabled_states` parameter
        -   Added `"minecraft:corner_and_cardinal_direction"`{lang=json} as a valid value, which can be used to replicate stair rotation and cornering, enabling the following states:
            -   `minecraft:cardinal_direction`
            -   `minecraft:corner`

### Components

-   Released `minecraft:precipitation_interactions` from experimental

<Tag name="experimental" />
<Label color="blue">Upcoming Creator Features</Label>

-   Added `minecraft:connection_rule`
    -   Determines whether other blocks such as fences and walls can connect to the block.
    -   Contains `accepts_connections_from` which may be set to one of the following values:
        -   `"all"`{lang=json} (default) allows any block to connect to the block.
        -   `"only_fences"`{lang=json} only allows fences to connect to the block, preventing other blocks such as walls and glass panes from connecting.
        -   `"none"`{lang=json} prevents all blocks from connecting.
    -   Contains `enabled_directions` which lists the cardinal directions from which other blocks can connect to the block.
        -   By default, blocks can connect from any cardinal direction.
-   Added `minecraft:leashable`
    -   Allows leads to be attached to the block like fences.
    -   Contains `offset` which determines the position of the middle of the knot relative to the bottom middle of the block.
-   Added `minecraft:redstone_consumer`
    -   Allows the block to respond to redstone power via custom components.
    -   Contains `min_power` which determines the minimum power level (0-15) required to trigger the `onRedstoneUpdate` custom component event hook.
    -   Contains `propogates_power` which determines whether this block conducts redstone power to adjacent blocks.
        -   Note that the spelling of this parameter is incorrect (it is corrected to `propagates_power` in 1.26.0).
        -   This parameter is set to `false`{lang=json} by default and overrides the `redstone_conductor` parameter of the [redstone conductivity](/blocks/block-components#redstone-conductivity) component.
            -   This allows the block to counterintuitively have properties of a redstone conductor while not actually conducting redstone.
-   Added `minecraft:support`
    -   Defines the block's ability to support other blocks that are attached to it.
    -   Contains `shape` which may be set to `"fence"`{lang=json} or `"stair"`{lang=json}.
-   Updated `minecraft:collision_box`
    -   Can now be defined as an array of multiple boxes.
    -   Boxes can now extend up to 8 pixels above the block unit on the Y-axis.
-   Updated `minecraft:material_instances`
    -   Removed redundant `emissive` instance parameter

## 1.21.120

### Components

-   Released `minecraft:embedded_visual` from experimental
-   Released `minecraft:flower_pottable` from experimental
-   Released `minecraft:redstone_producer` from experimental
-   Updated `minecraft:material_instances`
    -   Released [texture variation](/blocks/block-texture-variation) support for `texture` instance parameter from experimental.

<Tag name="experimental" />
<Label color="blue">Upcoming Creator Features</Label>
<Label color="green">Versioned</Label>

-   Added `minecraft:precipitation_interactions`
    -   Determines how this block interacts with precipitation (rain and snow).
    -   Contains `precipitation_behavior` which can be one of the following values:
        -   `obstruct_rain_accumulate_snow` (default) prevents rain from passing through the block, instead splashing on top of it and causes snow layers to build up above the block if it is snowing.
        -   `obstruct_rain` prevents rain from passing through the block, instead splashing on top of it.
        -   `none` allows rain and snow to pass through the block.
-   Updated `minecraft:material_instances`
    -   Added `alpha_masked_tint` instance parameter which determines whether the intensity of the tint applied by [tint methods](/blocks/block-tinting#tint-methods) should be based on the alpha channel of the texture.
        -   This requires a `tint_method` to be specified (that is not `none`) as well as a `render_method` of `opaque`.
    -   Added `emissive` instance parameter which determines whether faces using the material instance should have no shading (disabling face dimming and ambient occlusion).
        -   Note that this parameter does not cause faces to be displayed at full brightness at all times.

## 1.21.110

### Components

<Tag name="experimental" />
<Label color="blue">Upcoming Creator Features</Label>

-   Added `minecraft:embedded_visual`
    -   Determines how this block is displayed when in a Flower Pot.
    -   Contains `geometry` which determines the displayed geometry component.
    -   Contains `material_instances` which determines the displayed material instances component.
-   Added `minecraft:flower_pottable`
    -   An empty object which allows this block to be placed in a Flower Pot.
-   Added `minecraft:redstone_producer`
    -   Causes the block to produce redstone power.
    -   Contains `power` which determines the power level produced by the block as an integer (0-15).
    -   Contains `connected_faces` which determines which directions power is produced in.
        -   Defined as an array of faces which may include `down`, `up`, `north`, `south`, `west` and `east`.
        -   By default, all faces are connected.
    -   Contains `strongly_powered_face` which determines the direction where strong power is produced.
        -   If strong power is received by a [redstone conductor](/blocks/block-components#redstone-conductivity), blocks surrounding the conductor will be powered (connected to the circuit).
        -   By default, no face is strongly powered.
    -   Contains `transform_relative` which determines whether face directions should be relative to the `rotation` value in the [transformation](/blocks/block-components#transformation) component.
        -   By default, faces are not transform-relative.

<Tag name="experimental" />
<Label color="blue">Upcoming Creator Features</Label>
<Label color="green">Versioned</Label>

-   Updated `minecraft:material_instances`
    -   Updated `texture` instance parameter to support [texture variation](/blocks/block-texture-variation).
    -   In previous format versions, the first variation of the referenced atlas entry would always be selected.

## 1.21.100

### Components

-   Updated `minecraft:destruction_particles`
    -   Released `particle_count` parameter from experimental
-   Updated `minecraft:geometry`
    -   Released `uv_lock` parameter from experimental

<Label color="green">Versioned</Label>

-   Released `minecraft:movable` from experimental
-   Released `minecraft:random_offset` from experimental

## 1.21.90

### Components

-   Updated `minecraft:geometry`
    -   Released `culling_layer` parameter from experimental
-   Updated `minecraft:material_instances`
    -   Updated the `*` instance to be optional.

<Label color="green">Versioned</Label>

-   Removed `minecraft:custom_components`

    -   Custom components should now be applied in the same way as vanilla components, as entries in the `components` object:

        <CodeHeader breadcrumbs="minecraft:block" />

        ```json
        "components": {
            "minecraft:friction": 0.4,
            "wiki:custom_component": {
                "parameter": "value"
            }
        }
        ```

<Tag name="experimental" />
<Label color="blue">Upcoming Creator Features</Label>

-   Added `minecraft:movable`
    -   Determines how a block can be moved by pistons.
    -   Contains `movement_type` which can be one of the following values: `immovable`, `popped`, `push` or `push_pull` (default).
    -   Contains `sticky` which can be set to `same` to replicate Slime/Honey Block functionality.
-   Added `minecraft:random_offset`
    -   Causes a random offset to be applied to the block based on its position in the world
    -   Affects the block's collision box, selection box and geometry.
    -   Contains `x`, `y` and `z` which determine the possible offsets via the following parameters:
        -   `range` which is a [range object](/documentation/shared-constructs#range-objects) that determines how large offsets can be on each axis.
        -   `steps` which determines how many equally-spaced random values can be chosen across the `range`.
            -   A value of `0` means that any value within the `range` can be used.

<Tag name="experimental" />
<Label color="blue">Upcoming Creator Features</Label>
<Label color="green">Versioned</Label>

-   Updated `minecraft:destruction_particles`
    -   Added `particle_count` parameter which determines how many particles are created when the block is destroyed (0-255).
    -   By default, 100 particles are created.
-   Updated `minecraft:geometry`
    -   Added `uv_lock` parameter which determines whether UVs should be locked to their original rotation when rotation from the [transformation](/blocks/block-components#transformation) component is applied.

## 1.21.80

### Components

-   Released `minecraft:destruction_particles` from experimental
-   Updated `minecraft:destruction_particles`
    -   Updated the `texture` parameter to be optional.
    -   By default, particles will use the texture of the `down` material instance (or `*` if not specified).
-   Updated `minecraft:map_color`
    -   Released `tint_method` parameter from experimental
-   Updated `minecraft:material_instances`
    -   Updated `render_method` instance parameter, adding 3 new render methods:
        -   `alpha_test_to_opaque` renders faces with `alpha_test` when they're within half the render distance, and `opaque` when they're far away.
        -   `alpha_test_single_sided_to_opaque` renders faces with `alpha_test_single_sided` when they're within half the render distance, and `opaque` when they're far away.
        -   `blend_to_opaque` renders faces with `blend` when they're within half the render distance, and `opaque` when they're far away.
    -   Released `isotropic` instance parameter from experimental
    -   Released `tint_method` instance parameter from experimental

<Tag name="experimental" />
<Label color="blue">Upcoming Creator Features</Label>

-   Updated `minecraft:geometry`
    -   Added `culling_layer` parameter which determines the culling layer identifier to be checked for by the [`same_culling_layer`](/blocks/block-culling#same-culling-layer) culling rule condition.
        -   Culling layer identifiers should take the form `<namespace>:culling_layer.<name>`.
        -   When using the `minecraft` namespace, the only allowed culling layer identifiers are `minecraft:culling_layer.undefined` and `minecraft:culling_layer.leaves`.

<Tag name="experimental" />
<Label color="red">Custom Components V2</Label>
<Label color="green">Versioned</Label>

-   Removed `minecraft:custom_components`
    -   Custom components should now be applied in the same way as vanilla components, as entries in the `components` object.

## 1.21.70

### Components

-   Added `minecraft:replaceable`
    -   An empty object which allows this block to be replaced by attempting to place another block in its position.
    -   Does not allow the block to be replaced by a block of the same permutation.
-   Updated `minecraft:map_color`
    -   Can now be defined as an object containing the following parameters:
        -   `color` which is the base HEX string color of this block on a map.

<Tag name="experimental" />
<Label color="blue">Upcoming Creator Features</Label>

-   Updated `minecraft:map_color`
    -   Added `tint_method` parameter which allows the `color` to be tinted based on the biome the block is in.
-   Updated `minecraft:material_instances`
    -   Added `isotropic` instance parameter which determines whether face UVs should randomly rotate based on the block's position in the world.
    -   Added `tint_method` instance parameter which causes the `texture` to be tinted based on the biome the block is placed in, which is always `plains` when an item.

<Tag name="experimental" />
<Label color="blue">Upcoming Creator Features</Label>
<Label color="green">Versioned</Label>

-   Added `minecraft:destruction_particles`
    -   Determines the appearance of the particles created when hitting, destroying, stepping on and falling onto blocks.
    -   Contains `texture` which specifies the texture atlas shortname to use from `RP/textures/terrain_texture.json`.
    -   Contains `tint_method` which causes the `texture` to be tinted based on the biome the block is placed in.

## 1.21.60

### Description

<Label color="green">Versioned</Label>

-   Updated `menu_category`
    -   Updated `group` parameter to require a namespace e.g. `minecraft:itemGroup.name.concrete`

### Components

<Label color="green">Versioned</Label>

-   Released `minecraft:item_visual` from experimental
-   Released `minecraft:liquid_detection` from experimental
-   Updated `minecraft:material_instances`
    -   Released float value support for `ambient_occlusion` from experimental

## 1.21.50

### Components

-   Updated `minecraft:destructible_by_mining`
    -   Released `item_specific_speeds` parameter from experimental

<Tag name="experimental" />
<Label color="blue">Upcoming Creator Features</Label>

-   Added `minecraft:item_visual`
    -   Determines how this block is displayed as an item.
    -   Contains `geometry` which determines the displayed geometry component.
    -   Contains `material_instances` which determines the displayed material instances component.
-   Added `minecraft:liquid_detection`
    -   Determines how this blocks behaves with different types of liquid.
    -   Contains `detection_rules` which each contain the following parameters:
        -   `liquid_type` determines which type of liquid this rule applies to. Currently only `water` is supported.
        -   `can_contain_liquid` determines whether the liquid type can occupy the same space as this block e.g., waterlogging.
        -   `on_liquid_touches` determines what happens when the liquid type flows into the block.
        -   `stops_liquid_flowing_from_direction` determines an array of directions that the liquid cannot flow out of this block from.
-   Updated `minecraft:material_instances`
    -   Updated `ambient_occlusion` instance parameter to support a float which determines ambient occlusion intensity (0.0-10.0).

## 1.21.40

### Components

<Label color="green">Versioned</Label>

-   Released `minecraft:redstone_conductivity` from experimental

## 1.21.30

### Components

<Tag name="experimental" />
<Label color="blue">Upcoming Creator Features</Label>

-   Added `minecraft:redstone_conductivity`
    -   Contains `redstone_conductor` which determines whether this block conducts redstone.
    -   Contains `allows_wire_to_step_down` which determines whether redstone wire can travel down the side of this block.

<Tag name="experimental" />
<Label color="blue">Upcoming Creator Features</Label>
<Label color="green">Versioned</Label>

-   Updated `minecraft:destructible_by_mining`
    -   Added `item_specific_speeds` which determines the `destroy_speed` for each `item` descriptor in an array.

## 1.21.10

### Components

<Label color="green">Versioned</Label>

-   Released `minecraft:custom_components` from experimental
-   Released `minecraft:entity_fall_on` from experimental
-   Released `minecraft:tick` from experimental

## 1.21.0

### Components

<Label color="green">Versioned</Label>

-   Updated `minecraft:transformation`
    -   Added `scale_pivot` parameter
    -   Added `rotation_pivot` parameter

## 1.20.80

<Tag name="experimental" />
<Label color="red">Holiday Creator Features</Label>
<Label color="green">Versioned</Label>

-   Removed `events`

### Components

<Tag name="experimental" />
<Label color="yellow">Beta APIs</Label>

-   Added `minecraft:custom_components`
    -   Lists all the custom components that should be applied to this block.
-   Added `minecraft:entity_fall_on`
    -   Contains `min_fall_distance` which determines the minimum distance an entity must fall to trigger the entity fall on event.
-   Renamed `minecraft:queued_ticking` to `minecraft:tick`
    -   Removed `on_tick` parameter

<Tag name="experimental" />
<Label color="red">Holiday Creator Features</Label>
<Label color="green">Versioned</Label>

-   Removed `minecraft:on_fall_on` trigger
-   Removed `minecraft:on_interact` trigger
-   Removed `minecraft:on_placed` trigger
-   Removed `minecraft:on_player_destroyed` trigger
-   Removed `minecraft:on_player_placing` trigger
-   Removed `minecraft:on_step_off` trigger
-   Removed `minecraft:on_step_on` trigger
-   Removed `minecraft:random_ticking` trigger

### Events

<Tag name="experimental" />
<Label color="red">Holiday Creator Features</Label>
<Label color="green">Versioned</Label>

-   Removed `add_mob_effect` response
-   Removed `damage` response
-   Removed `decrement_stack` response
-   Removed `die` response
-   Removed `play_effect` response
-   Removed `play_sound` response
-   Removed `remove_mob_effect` response
-   Removed `run_command` response
-   Removed `set_block` response
-   Removed `set_block_at_pos` response
-   Removed `set_block_state` response
-   Removed `spawn_loot` response
-   Removed `swing` response
-   Removed `teleport` response
-   Removed `transform` response
-   Removed `trigger` response

## 1.20.60

### Components

-   Updated `minecraft:geometry`
    -   Added `culling` parameter which determines which culling rules to apply to this block's model.

<Tag name="experimental" />
<Label color="red">Holiday Creator Features</Label>
<Label color="green">Versioned</Label>

-   Removed `minecraft:unit_cube`

## 1.20.20

### Description

-   Released `traits` from experimental

### Traits

<Label color="green">Versioned</Label>

-   Released `minecraft:placement_direction` from experimental
-   Released `minecraft:placement_position` from experimental

## 1.20.10

### Description

-   Renamed `properties` to `states`

### Components

-   Updated `minecraft:geometry`
    -   Added Molang permutation condition support to `bone_visibility` entries.

### Events

<Tag name="experimental" />
<Label color="red">Holiday Creator Features</Label>

-   Renamed `set_block_property` response to `set_block_state`

## 1.20.0

### Description

<Tag name="experimental" />
<Label color="blue">Upcoming Creator Features</Label>

-   Added `traits`
    -   Block traits are shortcuts for creators to add vanilla states and value setters to data-driven blocks.

### Traits

<Tag name="experimental" />
<Label color="blue">Upcoming Creator Features</Label>

-   Added `minecraft:placement_direction`
    -   Can enable the states `minecraft:cardinal_direction` and `minecraft:facing_direction`.
-   Added `minecraft:placement_position`
    -   Can enable the states `minecraft:block_face` and `minecraft:vertical_half`.

## 1.19.80

### Components

<Label color="green">Versioned</Label>

-   Added `minecraft:transformation`
    -   Contains `rotation`, `scale` and `translation` which determine the transformation of the block's model and collisions.
-   Updated `minecraft:geometry`
    -   Added `bone_visibility` parameter which determines whether the cubes of bones are visible based on boolean values.

<Tag name="experimental" />
<Label color="red">Holiday Creator Features</Label>

-   Removed `minecraft:part_visibility`

## 1.19.70

### Description

-   Released `properties` from experimental

### Permutations

-   Released from experimental
-   Blocks will now fail to load if a `condition` parameter is not a valid Molang permutation condition.

## 1.19.60

### Components

<Label color="green">Versioned</Label>

-   Released `minecraft:display_name` from experimental
-   Released `minecraft:placement_filter` from experimental
-   Released `minecraft:selection_box` from experimental

## 1.19.50

### Components

<Label color="green">Versioned</Label>

-   Released `minecraft:crafting_table` from experimental
-   Released `minecraft:collision_box` from experimental

<Tag name="experimental" />
<Label color="red">Holiday Creator Features</Label>

-   Removed `minecraft:breathability`

## 1.19.40

### Description

-   Updated `menu_category`
    -   Added `is_hidden_in_commands` parameter which determines whether the block is treated as invalid when used in commands.

### Components

<Label color="green">Versioned</Label>

-   Released `minecraft:geometry` from experimental
-   Released `minecraft:material_instances` from experimental

## 1.19.30

### Description

-   Added `menu_category`
    -   Contains `category` which determines which tab this block is placed into.
    -   Contains `group` which determines which other items this block is grouped with.

### Components

<Tag name="experimental" />
<Label color="red">Holiday Creator Features</Label>

-   Removed `minecraft:creative_category`
-   Updated `minecraft:display_name`
    -   No longer prepends `tile.` and no longer appends `.name` to the given display name.

## 1.19.20

### Components

<Label color="green">Versioned</Label>

-   Renamed `minecraft:block_light_emission` to `minecraft:light_emission`
    -   Now determines emitted light in integer light levels (0-15) rather than decimal (0.0-1.0).
-   Replaced `minecraft:destroy_time` with `minecraft:destructible_by_mining`
    -   Setting to `false` prevents the block from being destroyed through mining.
    -   Setting to `true` allows the block to be mined and destroyed instantly.
    -   Setting to an object allows `seconds_to_destroy` to be determined.
-   Replaced `minecraft:explosion_resistance` with `minecraft:destructible_by_explosion`
    -   Setting to `false` prevents the block from being destroyed through explosion.
    -   Setting to `true` allows the block to be destroyed through explosion easily.
    -   Setting to an object allows `explosion_resistance` to be determined.
-   Value of `minecraft:friction` now represents movement resistance instead of movement.

<Tag name="experimental" />
<Label color="red">Holiday Creator Features</Label>

-   Removed `minecraft:unwalkable`
-   Renamed `minecraft:aim_collision` to `minecraft:selection_box`

## 1.19.10

### Components

<Label color="green">Versioned</Label>

-   Renamed `minecraft:block_light_filter` to `minecraft:light_dampening`
-   Updated `minecraft:flammable`
    -   Can now be set to a boolean, with `false` meaning the block is non-flammable and `true` using the default flammability values.
    -   Renamed `flame_odds` parameter to `catch_chance_modifier`
    -   Renamed `burn_odds` parameter to `destroy_chance_modifier`

<Tag name="experimental" />
<Label color="red">Holiday Creator Features</Label>

-   Renamed `minecraft:block_collision` to `minecraft:collision_box`
-   Updated `minecraft:crafting_table`
    -   Renamed `custom_description` parameter to `table_name`
    -   Removed `grid_size` parameter
-   Renamed `minecraft:ticking` to `minecraft:queued_ticking`
    -   Replaced `range` parameter with `interval_range` which is now measured in ticks rather than seconds.

<Tag name="experimental" />
<Label color="blue">Upcoming Creator Features</Label>

-   Updated `minecraft:part_visibility`
    -   Renamed `rules` parameter to `conditions`

## 1.18.30

### Components

<Tag name="experimental" />
<Label color="red">Holiday Creator Features</Label>

-   Removed `minecraft:breakonpush`
-   Removed `minecraft:immovable`
-   Removed `minecraft:onlypistonpush`
-   Removed `minecraft:preventsjumping`

## 1.18.10

### Components

<Label color="green">Versioned</Label>

-   Renamed `minecraft:block_light_absorption` to `minecraft:block_light_filter`

<Tag name="experimental" />
<Label color="red">Holiday Creator Features</Label>

-   Renamed `minecraft:entity_collision` to `minecraft:block_collision`
-   Renamed `minecraft:pick_collision` to `minecraft:aim_collision`

## 1.18.0

### Components

<Tag name="experimental" />
<Label color="red">Holiday Creator Features</Label>

-   Added `minecraft:crafting_table`
    -   Contains `crafting_tags` which determines which recipes are supported by tag.
    -   Contains `custom_description` which will be displayed in the UI instead of "Crafting Table".
    -   Contains `grid_size` which determines how many slots across and down the crafting grid is. The only supported value is `3`.

## 1.17.30

### Components

<Tag name="experimental" />
<Label color="blue">Upcoming Creator Features</Label>

-   Added `minecraft:part_visibility`
    -   Determines whether direct children of bones in a model are visible based on molang permutation conditions.

## 1.17.20

### Components

<Tag name="experimental" />
<Label color="red">Holiday Creator Features</Label>

-   Added `minecraft:creative_category`
    -   Determines where this block appears in the creative menu.

## 1.16.210

### Events

<Tag name="experimental" />
<Label color="red">Holiday Creator Features</Label>

-   Updated `decrement_stack` response
    -   Added `ignore_game_mode` parameter which determines whether the stack will be decremented when the player is in creative mode.

## 1.16.100

<Tag name="experimental" />
<Label color="red">Holiday Creator Features</Label>
<Label color="green">Versioned</Label>

-   Added `events`

### Description

-   Removed `is_experimental`
-   Removed `register_to_creative_menu`

### Components

<Tag name="experimental" />
<Label color="red">Holiday Creator Features</Label>
<Label color="green">Versioned</Label>

-   Added `minecraft:breakonpush`
    -   Determines whether this block will break when a piston attempts to push it.
-   Added `minecraft:breathability`
    -   Determines whether the block causes suffocation (`solid`) or is breathable (`air`).
-   Added `minecraft:display_name`
    -   Determines a localization id for this block which will be used in the format `tile.<id>.name`.
-   Added `minecraft:entity_collision`
    -   Determines the entity collision box of this block.
    -   Can be set to false to remove the collision completely.
    -   Contains `origin` which determines the starting position of the box.
    -   Contains `size` which determines the dimensions of the box from the `origin`.
-   Added `minecraft:geometry`
    -   Defines the geometry identifier that this block should use as its model.
-   Added `minecraft:immovable`
    -   Determines whether this block is immovable by pistons.
-   Added `minecraft:material_instances`
    -   Contains rendering configuration for use with the `minecraft:geometry` or `minecraft:unit_cube` components.
-   Added `minecraft:on_fall_on` trigger
-   Added `minecraft:on_interact` trigger
-   Added `minecraft:on_placed` trigger
-   Added `minecraft:on_player_destroyed` trigger
-   Added `minecraft:on_player_placing` trigger
-   Added `minecraft:on_step_off` trigger
-   Added `minecraft:on_step_on` trigger
-   Added `minecraft:onlypistonpush`
    -   Determines whether this block can only be pushed by pistons and not pulled by sticky pistons.
-   Added `minecraft:pick_collision`
    -   Determines the player selection bounds for this block.
    -   Can be set to false to remove the collision completely.
    -   Contains `origin` which determines the starting position of the box.
    -   Contains `size` which determines the dimensions of the box from the `origin`.
-   Added `minecraft:placement_filter`
    -   Determines where the block can be placed by the player and survive without popping off.
    -   Contains `conditions` of which at least one must match.
    -   Each condition may contain `allowed_faces` and/or `block_filter`.
-   Added `minecraft:preventsjumping`
    -   Determines whether entities have limited jumping abilities when on this block.
-   Added `minecraft:random_ticking` trigger
-   Added `minecraft:rotation`
    -   Rotates this block's collision boxes and model by axis-aligned angles.
-   Added `minecraft:ticking`
    -   Determines the interval at which this block will tick, with pending tick data saved.
    -   Contains `looping` which determines whether ticking will continue indefinitely.
    -   Contains `range` which determines the random delay of the interval.
    -   Contains `on_tick` which can trigger an event when this block ticks.
-   Added `minecraft:unit_cube`
    -   Causes this block to display as a full block unit in size.
-   Added `minecraft:unwalkable`
    -   Determines whether entities should avoid walking over this block.

### Events

<Tag name="experimental" />
<Label color="red">Holiday Creator Features</Label>
<Label color="green">Versioned</Label>

-   Added `add_mob_effect` response
-   Added `damage` response
-   Added `decrement_stack` response
-   Added `die` response
-   Added `play_effect` response
-   Added `play_sound` response
-   Added `remove_mob_effect` response
-   Added `run_command` response
-   Added `set_block` response
-   Added `set_block_at_pos` response
-   Added `set_block_property` response
-   Added `spawn_loot` response
-   Added `swing` response
-   Added `teleport` response
-   Added `transform` response
-   Added `trigger` response

## 1.12.0

### Description

-   Added `identifier`
    -   Defines the identifier of the block. Must have a namespace that isn't `minecraft`.
-   Added `is_experimental`
    -   Only registers the block if the "Use Experimental Gameplay" toggle is enabled in world settings.
-   Added `register_to_creative_menu`
    -   Causes the block to appear in the "Construction" category of the creative menu.
    -   Custom blocks cannot be added to the recipe book at this time.

### Components

-   Added `minecraft:block_light_absorption`
    -   Determines how much light (in integer light levels from 0-15) will be absorbed when passing through the block.
-   Added `minecraft:block_light_emission`
    -   Determines how much light (as a float from 0.0-1.0) is emitted by this block.
-   Added `minecraft:destroy_time`
    -   Determines how long it takes to mine this block in survival or adventure mode.
-   Added `minecraft:explosion_resistance`
    -   Determines how resistant this block is to explosions.
-   Added `minecraft:flammable`
    -   Contains `burn_odds` which determines how likely this block is to be destroyed when on fire.
    -   Contains `flame_odds` which determines how likely this blocks is to catch on fire when fire is nearby.
-   Added `minecraft:friction`
    -   Determines the movement speed of entities on this block.
    -   Note that this is not a measure of resistance unlike in modern formats.
-   Added `minecraft:loot`
    -   Determines the path of the loot table that will be dropped when this block is destroyed.
    -   This component is ignored if the used tool has the "Silk Touch" enchantment.
-   Added `minecraft:map_color`
    -   Determines the color this block appears as on a map.
