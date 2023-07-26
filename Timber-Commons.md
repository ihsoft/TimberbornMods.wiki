# Overview

This mod allows other mods to create custom buildings that add, drop or move water.

## Water simulation extension

A universal utility class that injects itself into the game's water simulation layer and runs custom water moving logic inside the main physics thread.

The custom behavior is described via [`WaterMover`](https://github.com/ihsoft/TimberbornMods/blob/main/TimberCommons/WaterService/DirectWaterServiceAccessor.cs). Add an instance to the [`DirectWaterServiceAccessor`] and the logic will start affecting the water flow. Read more info in the relevant xml docs.

The mover can be setup in three modes:

* _Water dump_. It will be dropping the specified amounts of water at the output tile.
* _Water consumer_. It will be taking the specified amounts of water from the input tile.
* _Water mover_. It will be taking water from the input and dropping it at the output. Based on the settings, it can simulate a free water flow (valve mode) or forcibly move water, regardless to the level differences (pump mode).

See example of the usage in the [`WaterVlave`](https://github.com/ihsoft/TimberbornMods/blob/main/TimberCommons/WaterValveComponent/WaterValve.cs) component that implements a configurable one way water valve.