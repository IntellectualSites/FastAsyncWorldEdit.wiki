> **Info:** This page is currently a work in progress. You can find the original page [here](https://wiki.intellectualsites.com/en/FastAsyncWorldEdit/Commands).
{.is-info}

> **Note:** The wiki is manually updated by our volunteers with known bugs, these are highlighted by a red box on the wiki. As such, listed bugs are may have already been fixed. For more details and the up-to-date status, please refer to the GitHub Issue Tracker.
{.is-warning}

# Command Categories

- [Basic Commands](/en/FastAsyncWorldEdit/Commands-new#basic-commands)
- [Selection](/en/FastAsyncWorldEdit/Commands-new#selection)
- [Administrative](/en/FastAsyncWorldEdit/Commands-new#administrative)
- [Navigation](/en/FastAsyncWorldEdit/Commands-new#navigation)
- [Analysis](/en/FastAsyncWorldEdit/Commands-new#analysis)
- [Geometric](/en/FastAsyncWorldEdit/Commands-new#geometric)
- [Biomes](/en/FastAsyncWorldEdit/Commands-new#biomes)
- [Nature](/en/FastAsyncWorldEdit/Commands-new#nature)

# Command Syntax

The command syntax provides an overview of the valid arguments a command takes in. The command syntax is located in the description of all commands.

Example: `//fill <pattern> <radius> [depth] [direction]`

- `<...>` = required argument
- `[...]` = optional argument (the specifically default value you find in the linked detail side)

# Direction Argument

A lot of commands use a `[direction]` argument. You can choose on of the follow directions:

## cardinal points
- `north` or `n`
- `east` or `e`
- `south` or `s`
- `west` or `w`

## relative from your position / point of view
- `up` or `u`
- `down` or `d`
- `forward` or `f` = `me` or `m`
- `back` or `b`
- `left` or `l`
- `right` or `r`

(Without your input, the default direction argument `forward` is used.)

# Command Table

The `/fawe` command prefix can be used interchangeably with the following aliases:

- `/fastasyncworldedit ...`
- `/worldedit ...`
- `/we ...`

## Basic Commands

| Command | Description | more details
|-------------------------------------------------------|--------------------------------------------------|-----------------------------|
`/fawe help [<command>] [-p <page>]` | Display help for the FAWE commands | [here](/en/FastAsyncWorldEdit/Commands-new/Basic-Commands#help)
`//confirm` | Confirm command for some FAWE actions | [here](/en/FastAsyncWorldEdit/Commands-new/Basic-Commands#confirm)

## Selection

| Command | Description | more details
|-------------------------------------------------------|--------------------------------------------------|-----------------------------|
`//sel [selection-type]` | Remove your selection or change the selection-type | [here](/en/FastAsyncWorldEdit/Commands-new/Selection#sel)
`//wand` | Get the selection tool-item | [here](/en/FastAsyncWorldEdit/Commands-new/Selection#wand)
`//pos1 [coordinates]` and `//pos2 [coordinates]` | Set the selection corner | [here](/en/FastAsyncWorldEdit/Commands-new/Selection#pos)
`//hpos1` and `//hpos2` | Set the selection corner | [here](/en/FastAsyncWorldEdit/Commands-new/Selection#hpos)
`//chunk [x,z coordinates] [-s] [-c]` | Select a chunk | [here](/en/FastAsyncWorldEdit/Commands-new/Selection#chunk)
`//shift <amount> [direction]` | Expand a selection in all directions | [here](/en/FastAsyncWorldEdit/Commands-new/Selection#shift)
`//inset <amount> [-h] [-v]` | Contract a selection in all directions | [here](/en/FastAsyncWorldEdit/Commands-new/Selection#inset)
`//outset <amount> [-h] [-v]` | Expand a selection in all directions | [here](/en/FastAsyncWorldEdit/Commands-new/Selection#outset)
`//contract <amount> [reverse-amount] [direction]` | Contract a selection along all vertices | [here](/en/FastAsyncWorldEdit/Commands-new/Selection#contract)
`//expand <'vert' or amount> [reverse-amount] [direction]` | Expand a selection in along all vertices | [here](/en/FastAsyncWorldEdit/Commands-new/Selection#expand)

## Administrative

| Command | Description | more details
|-------------------------------------------------------|--------------------------------------------------|-----------------------------|
`/fawe threads` | Print all thread stacks | [here](/en/FastAsyncWorldEdit/Commands-new/Administrative#threads)
`/fawe version` | Print out the used FAWE version | [here](/en/FastAsyncWorldEdit/Commands-new/Administrative#version)
`/fawe reload` | Reload the plugin with the last configuration | [here](/en/FastAsyncWorldEdit/Commands-new/Administrative#reload)
`/fawe tz <timezone>` | Set your timezone for snapshots | [here](/en/FastAsyncWorldEdit/Commands-new/Administrative#timezone)
`/fawe debugpaste` | Upload some basic information about your server for <br> faster technical  support | [here](/en/FastAsyncWorldEdit/Commands-new/Administrative#debugpaste)
`/fawe wea` | Bypass the region restrictions | [here](/en/FastAsyncWorldEdit/Commands-new/Administrative#wea)

## Navigation

| Command | Description | more details
|-------------------------------------------------------|--------------------------------------------------|-----------------------------|
`//jumpto [world,x,y,z]` | Teleports you to a specific position | [here](/en/FastAsyncWorldEdit/Commands-new/Navigation#jumpto)
`//unstuck` | Escape from being stuck inside a block | [here](/en/FastAsyncWorldEdit/Commands-new/Navigation#unstuck)
`//thru` | Pass through walls in front of you | [here](/en/FastAsyncWorldEdit/Commands-new/Navigation#thru)
`//ascend [amount of floors]` | Go up a floor | [here](/en/FastAsyncWorldEdit/Commands-new/Navigation#ascend)
`//descend [amount of floors]` | Go down a floor | [here](/en/FastAsyncWorldEdit/Commands-new/Navigation#descend)
`//up <distance> [-f] [-g]` | Go upwards some distance | [here](/en/FastAsyncWorldEdit/Commands-new/Navigation#up)
`//ceil [clearance] [-f] [-g]` | Go upwards under a ceiling | [here](/en/FastAsyncWorldEdit/Commands-new/Navigation#ceil)

## Analysis

| Command | Description | more details
|-------------------------------------------------------|--------------------------------------------------|-----------------------------|
`//nbtinfo` | Diplay NBT information for a block in a user friendly format | [here](/en/FastAsyncWorldEdit/Commands-new/Analysis#nbtinfo)
`//chunkinfo` | Gets the information about the chunk you are inside | [here](/en/FastAsyncWorldEdit/Commands-new/Analysis#chunkinfo)
`//distr [-c] [-d] [-p <page>]` | Gets the distribution of blocks in the selection / clipboard | [here](/en/FastAsyncWorldEdit/Commands-new/Analysis#distr)
`//count <block>` | Get the count of a certain type of block in a selection | [here](/en/FastAsyncWorldEdit/Commands-new/Analysis#count)
`//size [-c]` | Get different measurements of the selection / clipboar | [here](/en/FastAsyncWorldEdit/Commands-new/Analysis#size)

## Geometric

| Command | Description | more details
|-------------------------------------------------------|--------------------------------------------------|-----------------------------|
`//fill <pattern> <radius> [depth] [direction]` | Fill a hole with a half circle | [here](/en/FastAsyncWorldEdit/Commands-new/Geometric#fill)
`//removenear <block> [size]` | Remove blocks near you | [here](/en/FastAsyncWorldEdit/Commands-new/Geometric#removenear)

## Biomes

| Command | Description | more details
|-------------------------------------------------------|--------------------------------------------------|-----------------------------|
`//biomelist [-p <page>]` | Get a list of all available biomes | [here](/en/FastAsyncWorldEdit/Commands-new/Biomes#nbtinfo)
`//biomeinfo [-p] [-t]` | Display the biome of a block / region | [here](/en/FastAsyncWorldEdit/Commands-new/Biomes#biomeinfo)
`//setbiome <biome> [-p]` | Set the biome of the region | [here](/en/FastAsyncWorldEdit/Commands-new/Biomes#setbiome)

## Nature

| Command | Description | more details
|-------------------------------------------------------|--------------------------------------------------|-----------------------------|
`//drain <radius> [-w] [-p]` | Remove the water from a pool around you | [here](/en/FastAsyncWorldEdit/Commands-new/Nature#drain)
`//fixwater <radius>` | Generate or fix a water see | [here](/en/FastAsyncWorldEdit/Commands-new/Nature#fixwater)
`//fixlava <radius>` | Generate or fix a lava see | [here](/en/FastAsyncWorldEdit/Commands-new/Nature#fixlava)
`//snow [radius]` | Generate snow in a radius | [here](/en/FastAsyncWorldEdit/Commands-new/Nature#snow)
`//thaw [radius]` | Melt snow in a radius | [here](/en/FastAsyncWorldEdit/Commands-new/Nature#thaw)