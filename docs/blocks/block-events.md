---
title: Block Events
description: Block events trigger when certain conditions are met. Creators can hook into these events to modify the game world when events are triggered.
category: General
nav_order: 8
tags:
    - scripting
license: true
mentions:
    - SirLich
    - solvedDev
    - yanasakana
    - MedicalJewel105
    - aexer0e
    - SmokeyStack
    - TheDoctor15
    - XxPoggyisLitxX
    - TheItsNameless
    - ThomasOrs
    - QuazChick
    - VactricaKing
    - BlazeDrake
---

:::tip FORMAT VERSION 1.26.70
Using the latest format version when creating custom blocks provides access to fresh features and improvements.
The wiki aims to share up-to-date information about custom blocks, and currently targets format version 1.26.70.
:::

## Registering Custom Components

Block events trigger when certain conditions are met and can be "listened" to in **custom components** which are registered in scripts before the world is loaded.

Within each custom component, event handler functions (such as [`beforeOnPlayerPlace()`{lang=js}](#before-player-place)) are listed to configure what you want to happen when each event is triggered.

_This example prevents the player from placing the block if they aren't in creative mode:_

<CodeHeader path="BP/scripts/creativeModeOnly.js" />

```js
import { system, GameMode } from "@minecraft/server"; // Must be version 2.0.0 or higher

/** @type {import("@minecraft/server").BlockCustomComponent} */
const BlockCreativeModeOnlyComponent = {
    beforeOnPlayerPlace(event) {
        const gameMode = event.player?.getGameMode();

        if (gameMode !== GameMode.Creative) {
            event.cancel = true;
        }
    },
};

system.beforeEvents.startup.subscribe(({ blockComponentRegistry }) => {
    blockComponentRegistry.registerCustomComponent(
        "wiki:creative_mode_only",
        BlockCreativeModeOnlyComponent
    );
});
```

## Applying Custom Components

To bind a custom component to a block, simply list it in the `components` of your block JSON.

Like any normal component, custom components can be added and removed based on the block's [permutation](/blocks/block-permutations).

_Requires format version [1.21.90](/blocks/block-format-history#_1-21-90) or later._

<CodeHeader breadcrumbs="minecraft:block/components" />

```json
"wiki:creative_mode_only": {}
```

## List of Events

### Before Player Place

Called before a player places the block, preventing the client-side placement of the block.

<CodeHeader breadcrumbs="BlockCustomComponent" />

```js
beforeOnPlayerPlace(event) {
    event.block // Block impacted by this event. This is the block that will be replaced.
    event.cancel // If set to true, cancels the block place event.
    event.dimension // Dimension that contains the block.
    event.face // The block face that was placed onto.
    event.permutationToPlace // The block permutation that will be placed. Can be changed to place a different permutation instead.
    event.player // The player that is placing this block. May be undefined.
}
```

### Block State Change

Called whenever the block permutation is changed to another permutation of the same block type.

<CodeHeader breadcrumbs="BlockCustomComponent" />

```js
onBlockStateChange(event) {
    event.block // Block impacted by this event. This is the block after it was replaced by the new permutation.
    event.dimension // Dimension that contains the block.
    event.previousPermutation // Permutation of the replaced block.
}
```

### Break

Called whenever the block is removed from the world, including when replaced via commands.

<CodeHeader breadcrumbs="BlockCustomComponent" />

```js
onBreak(event) {
    event.block // Block impacted by this event. This is the block after it has been broken.
    event.dimension // Dimension that contains the block.
    event.blockDestructionSource // The block that broke the block (such as an extended piston). May be undefined.
    event.brokenBlockPermutation // Permutation of the block before it was broken.
    event.entitySource // The entity that broke the block. May be undefined.
}
```

### Entity

Called when an entity executes an event on the block.

Events can be triggered by the `execute_event_on_home_block` entity event response or by vanilla entity components (see [vanilla entity events](#vanilla-entity-events)).
Events will not necessarily be received by this hook in the same tick that the entity requests for the event to be executed.

<CodeHeader breadcrumbs="BlockCustomComponent" />

```js
onEntity(event) {
    event.block // Block impacted by this event.
    event.blockPermutation // The permutation of the block when it was originally affected by the entity.
    event.dimension // Dimension that contains the block.
    event.entitySource // The entity that executed the event on the block.
    event.name // The name of the event executed by the entity. May be custom or one of the vanilla events listed below.
}
```

#### Vanilla Entity Events

| Event Name             | Required Entity Component          | Description                                       |
| ---------------------- | ---------------------------------- | ------------------------------------------------- |
| `"on_escape"`{lang=js} | `minecraft:behavior.avoid_block`   | Executed after the entity escapes from the block. |
| `"on_home"`{lang=js}   | `minecraft:behavior.go_home`       | Executed after the entity reaches the block.      |
| `"on_place"`{lang=js}  | `minecraft:behavior.place_block`   | Executed after the entity places the block.       |
| `"on_reach"`{lang=js}  | `minecraft:behavior.move_to_block` | Executed after the entity reaches the block.      |
| `"on_take"`{lang=js}   | `minecraft:behavior.take_block`    | Executed after the entity takes the block.        |

#### Custom Dog Example

<CodeHeader path="BP/entities/dog.json" breadcrumbs="minecraft:entity" />

```json
"components": {
    // The dog's home will be set to its kennel
    "minecraft:home": {
        "restriction_radius": 32,
        "restriction_type": "random_movement",
        "home_block_types": ["wiki:kennel", "wiki:large_kennel"]
    }
},
"events": {
    // Event that can be triggered to make this dog's kennel bigger
    "wiki:upgrade_kennel": {
        "execute_event_on_home_block": {
            "event": "wiki:on_upgrade"
        }
    }
}
```

<CodeHeader breadcrumbs="BlockKennelComponent" />

```js
onEntity({ name, block }) {
    if (name === "wiki:on_upgrade") {
        // Upgrade regular kennel to large kennel
        block.setType("wiki:large_kennel");
    }
}
```

### Entity Fall On

:::tip DEPENDENCIES
The entity fall on event requires the [`minecraft:entity_fall_on`](/blocks/block-components#entity-fall-on) component to be active on your block to trigger.

The entity fall on event requires the [`minecraft:collision_box`](/blocks/block-components#collision-box) component to be taller than `3.2`{lang=json} pixels on the Y-axis in order to trigger.
:::

Called when an entity falls on the block.

<CodeHeader breadcrumbs="minecraft:block/components" />

```json
"minecraft:entity_fall_on": {
    "min_fall_distance": 5 // The minimum distance an entity must fall to trigger this event (optional).
}
```

<CodeHeader breadcrumbs="BlockCustomComponent" />

```js
onEntityFallOn(event) {
    event.block // Block impacted by this event.
    event.dimension // Dimension that contains the block.
    event.entity // The entity that stepped on the block. May be undefined.
    event.fallDistance // The distance that the entity fell before landing.
}
```

### Named Tick

Called when the block receives a named [scheduled tick](/blocks/block-ticking#scheduled-ticks).

<CodeHeader breadcrumbs="BlockCustomComponent" />

```js
onNamedTick(event) {
    event.block // Block impacted by this event.
    event.dimension // Dimension that contains the block.
    event.name // Name of the scheduled tick.
    event.isMine() // Returns whether this pack scheduled the tick.
}
```

### Neighbor Changed

Called when the permutation of an adjacent block changes.

<CodeHeader breadcrumbs="BlockCustomComponent" />

```js
onNeighborChanged(event) {
    event.block // Block impacted by this event.
    event.dimension // Dimension that contains the block.
    event.getChanges() // Returns an array of changes.
}
```

### Place

Called when the block is placed or [snowlogged](/blocks/block-colocation#snowlogging).

<CodeHeader breadcrumbs="BlockCustomComponent" />

```js
onPlace(event) {
    event.block // Block impacted by this event. This will be a snow layer if the block was snowlogged.
    event.dimension // Dimension that contains the block.
    event.previousBlock // Permutation of the replaced block.
}
```

### Player Break

Called when the player breaks the block.

<CodeHeader breadcrumbs="BlockCustomComponent" />

```js
onPlayerBreak(event) {
    event.block // Block impacted by this event. This is the block after it has been broken.
    event.brokenBlockPermutation // Permutation of the block before it was broken.
    event.dimension // Dimension that contains the block.
    event.player // The player that broke the block. May be undefined.
}
```

### Player Interact

:::danger EMPTY BUCKETS
The `onPlayerInteract` hook is not called when the player interacts with the block using an empty bucket.
:::

Called when the player interacts with / uses the block.

<CodeHeader breadcrumbs="BlockCustomComponent" />

```js
onPlayerInteract(event) {
    event.block // Block impacted by this event.
    event.dimension // Dimension that contains the block.
    event.face // The block face that was interacted with.
    event.faceLocation // Location relative to the bottom north-west corner of the block that the player interacted with.
    event.player // The player that interacted with the block. May be undefined.
}
```

### Random Tick

Triggered on every random tick, allowing for behavior like random crop growth.

<CodeHeader breadcrumbs="BlockCustomComponent" />

```js
onRandomTick(event) {
    event.block // Block impacted by this event.
    event.dimension // Dimension that contains the block.
}
```

### Redstone Update

:::tip DEPENDENCY
The redstone update event requires the [`minecraft:redstone_consumer`](/blocks/block-components#redstone-consumer) component to be active on your block to trigger.
:::

Triggers every time the block receives a redstone update.

This happens in the following situations:

-   The block is placed
-   The chunk containing the block is loaded
-   The redstone power level of the block changes

<CodeHeader breadcrumbs="minecraft:block/components" />

```json
"minecraft:redstone_consumer": {
    "min_power": 5 // The minimum power level needed to trigger this event.
}
```

<CodeHeader breadcrumbs="BlockCustomComponent" />

```js
onRedstoneUpdate(event) {
    event.block // Block impacted by this event.
    event.dimension // Dimension that contains the block.
    event.powerLevel // The redstone power level received by the block.
}
```

### Step Off

:::tip DEPENDENCY
The step off event requires the [`minecraft:collision_box`](/blocks/block-components#collision-box) component to be taller than `3.2`{lang=json} pixels on the Y-axis in order to trigger.
:::

Called when an entity steps off the block.

<CodeHeader breadcrumbs="BlockCustomComponent" />

```js
onStepOff(event) {
    event.block // Block impacted by this event.
    event.dimension // Dimension that contains the block.
    event.entity // The entity that stepped on the block. May be undefined.
}
```

### Step On

:::tip DEPENDENCY
The step on event requires the [`minecraft:collision_box`](/blocks/block-components#collision-box) component to be taller than `3.2`{lang=json} pixels on the Y-axis in order to trigger.
:::

Called when an entity steps onto the block.

<CodeHeader breadcrumbs="BlockCustomComponent" />

```js
onStepOn(event) {
    event.block // Block impacted by this event.
    event.dimension // Dimension that contains the block.
    event.entity // The entity that stepped on the block. May be undefined.
}
```

### Tick

:::tip DEPENDENCY
The tick event requires the [`minecraft:tick`](/blocks/block-components#tick) component to be active on your block to trigger.
:::

Triggers between X and Y amount of ticks inside `interval_range` of the block's [`minecraft:tick`](/blocks/block-components#tick) component.

<CodeHeader breadcrumbs="minecraft:block/components" />

```json
"minecraft:tick": {
    "interval_range": [10, 20],
    "looping": true
}
```

<CodeHeader breadcrumbs="BlockCustomComponent" />

```js
onTick(event) {
    event.block // Block impacted by this event.
    event.dimension // Dimension that contains the block.
}
```
