---
title: State Machines
category: Scoreboard Systems
tags:
    - intermediate
mentions:
    - BedrockCommands
    - i6351
nav_order: 5
description: Understand state machines, their applications, and how to use them.
---


## Introduction:

[Sourced by the Bedrock Commands Community (BCC) Discord](https://bedrockcommands.org/)

State machines are special logic-management systems that rely on a set of states. They describe what to do in any given state, and how to switch to a different state.

:::info NOTE:
This guide requires a baseline understanding of the scoreboard command.
:::

A state machine is used when you want to run something different based on what state it is in. For instance, this can be used to have a boss do different things, to mark if a player is dead or alive, to create systems that run only once, or for animation controllers.

State machines are not just used in commands. To learn about their uses in classical programming, look [here](https://statecharts.online/chapters/01-what-is-a-state-machine.html).


## Why Use State Machines:
Without state machines, you would need to check for every condition individually, as well as track what those conditions used to be. State machines simplify this a lot because you need to keep track of less things.

In addition, using state machines makes your commands more readable and easier to debug or change later. Rather than having to go through a mountain of commands to add something, you can just add another state and the logic for that state.


## Flowcharts:
Flowcharts can be extremely helpful for visualizing state machines. Shapes such as rectangles can represent states, and arrows can be used to represent transitions between those states. Below is an image of a flowchart showing a state machine for a player's movement.

<WikiImage
    src="/assets/images/commands/state-machines/flowchart.png"
    alt="A flowchart showing a state machine for a player's movement."
    pixelated
/>

The player can freely move between standing and walking, as well as walking and running, as indicated by the arrows between those states. From any of those three states, there is an arrow from there to jumping, which means they can jump while in any of those. After jumping, the player has to fall, because that's the only arrow pointing away from jumping. After falling the player can be standing, walking, or running, because there are arrows pointing to those states. Note that a player cannot go from falling to jumping, because there is no arrow pointing from falling to jumping. There is also no arrow from standing to running (or vice versa); the player must be walking first.


## State Machine Example:

*Run the following command in chat:*

```yaml
/scoreboard objectives add wiki:state dummy
```
This command creates the objective that will be used to determine what state the entity is in.

Put these commands in command blocks:

```yaml
## Initialize Default State:
scoreboard players add @e wiki:state 0

## State 1:
execute as @e[scores={wiki:state=1}] run say This command will run only once, then reset to the default state! Put your command here.

scoreboard players reset @e[scores={wiki:state=1}] wiki:state

## State 2:
execute as @e[scores={wiki:state=2}] run say This command will run every tick until the state changes! Put your command here.

## State 3:
execute as @e[scores={wiki:state=3}] run say This command does something once, then switches to a different state and does that!

scoreboard players set @e[scores={wiki:state=3}] wiki:state 2
```
![Chain of 6 Command Blocks](/assets/images/commands/command-block-chain/6.png)

:::info NOTE:
With this example system you will have to set the state manually in chat or with another command block.
:::


## Explanation:

The first command initializes every entity’s score. This lets us target entities that are not currently in a state and assigns a default state to every entity: 0.

The commands that manage state 1 work because in the first tick, the state is 1 and so the command runs. Then, the next command resets the entity’s state. In the next tick, the state re-initializes to 0, and because it is no longer 1, the command does not run. This is an example of how a state machine can be used to make a command run only once. Note: it is crucial that the `scoreboard reset` command runs *after* the other command, otherwise the other command will never run. State 3 is very similar, but instead of resetting to the default it instead sets it to state 2.

Anything in state 2 will run every tick. This is because once an entity is in state 2, there is no command that changes or resets the state of that entity, so the command runs every single tick until it is manually changed by another command.