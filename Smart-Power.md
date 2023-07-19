# Overview

This mod modifies some power generating and consuming buildings to optimize power usage. It also adds some UI sugar to the existing components.

Features overview:
* Ironteeth Engines load automatically go up and down to minimize the wood consumption while providing enough power supply.
* Engines will charge batteries in a specified range for 10%/35% up to 65%/90% of the charge. The exact setting can be defined per engine.
* Irontheeth charging station consumes power only when charging a bot. In the idle state it's not taking power.
* All powered attractions work and consume power only if there is at least one attendee. Unoccupied attractions don't take power.
* All powered manufactures go into power saving mode if they cannot make product. In the power saving mode the consumption is only 10% of the nominal building power.
* [UI] Mechanical nodes (thafts, generators, etc) show extra information about batteries status.

![image](https://github.com/ihsoft/TimberbornMods/assets/7295777/0ebd3546-9bb4-45f2-9952-dca027ed35e4)
![image](https://github.com/ihsoft/TimberbornMods/assets/7295777/79715868-4c0d-4bfb-833b-06481e9ae7d9)

## Automatic engines start/stop

In the vanilla game, the engines stop only if the is no power demand in the network. If there is at least one consumer, then all the engines will be working, regardless to the real power demand. `SmartPower` improves this logic. Now, all unnecessary engines will stop burning wood and producing power. However, they will not turn off, i.e. they will still be requiring a worker. In case of demand goes up, some of the stopped engines will start to cover the increase. If the demand raises at a big spike, then it's possible to get a shortage for a second or two. This can be resolved by adding batteries. Even one battery will be able to cover such spikes.

Checkout [this video](https://www.youtube.com/watch?v=QkpdcSCoNKA) to see how it works (old demo, no new control features).

### Edge case: no active consumers in the network

There is a trick, though. The smart logic creates an edge case: if all the consumers in the network are idle and don't create a demand, then all engines will stop. In this case, the game will assume the network is not powered, and all the connected buildings will be assumed to be unpowered too. And if the building is unpowered, then it will never be attended by a worker and never will start consuming power. Thus, the engines will never start. Dead end? No!

There are two ways to solve this problem:
1. Add a battery to the network. As well as the battery has even a small charge, the network will be assumed powered. And when any demand appear, the engines will start and cover it. As well as they will charge the battery.
2. In the early game, when making battery is too expensive, some of the engines can be set into mode "always on". It's enough to have just one such engine per network, but you can set multiple to optimize power generation in your specific case.

![image](https://github.com/ihsoft/TimberbornMods/assets/7295777/2010707a-c2a2-450d-91e9-1733c829a323)

## Battery charging

To make the power balancing logic more efficient, the engines now charge batteries only up to 90% of the capacity of the least discharged battery. If there is at least one battery below 90% in the network, then all the available engines will be running to have it charged ASAP. However, once all batteries are above 90%, the smart logic kicks in and only the engines that cover the network demand will be running. Such approach allows efficiently capturing the excess power in the network.

As an example: a single engine can give either 400hp or 0hp, and the smart logic ensures there is no power shortage. So, if the demand is 100hp, then there will be one engine running and the excess power will be 300hp. This power will get captured by the batteries. Another source of the excess power could be the water wheels.

On the bright side, it's now possible to see the battery charging state! Check it out [here](#ui-sugar-batteries-charge-stat).

## Idle charging stations

In the vanilla game, the chargers always take 50hp of power, even if they are not used. It significantly impacts the ability to plan bots network. With `SmartPower`, the charges will only be taking power when they are actually charging a bot. Thus, it's now possible to build the chargers "just in case". Regardless to how many of them were built, they will take as much power as needed to charge the bots and not more.

![image](https://github.com/ihsoft/TimberbornMods/assets/7295777/279d1f65-cc21-484b-a3b2-a0d7025ace02)

## Idle powered attractions

In the vanilla game, the attractions are consuming power 24h a day once connected to the network. However, they are actually used only a part of the day. Usually, it's the end of the day after the work shift is over. With `SmartPower`, the attractions only work if there is at least one attendee.

This logic applies to all attractions, both the stock game ones (mud bath, carousel) and the ones created in mods (like Ferris Wheel).

![image](https://github.com/ihsoft/TimberbornMods/assets/7295777/cb33c05e-9502-4646-add2-f95f4437122d)

## Power saving mode in manufactures

In the vanilla game, if a building needs power to make products, then it always consumes it at the highest level. The are only few cases when such building doesn't take power: no worker assigned and worker is off the working hours. However, there are many more cases when the building is actually does nothing, but the power is still consumed. `SmartPower` covers this gap. if the building cannot make product, then it's brought to the _power saving mode_. In this mode it consumes only 10% of the nominal power. E.g. if _Smelter_ cannot make metal blocks, then it consumes only 20hp instead of the full 200hp.

The following cases are currently recognized and turn the building into the power saving mode:
* _No workers at workplace_. Triggers when an assigned worker during the working hours has left the building for any need. E.g. the worker may be delivering the required ingredients or moving out the product.
* _Missing ingerdients_. Triggers if there is not enough ingredients to start the production.
* _Fuel has ran out_. Triggers if the recipe requires fuel, and there is not enough fuel in the reserve.
* _Too much products_. Triggers when there is no more space in the inventory for the products.

The building in the saving mode gets a special icon in the right panel, and a badge that describes the condition will be added below the power consumption stat.

![image](https://github.com/ihsoft/TimberbornMods/assets/7295777/e4db4855-d18d-429a-b92c-d167f90ffa3c)

## UI sugar: Batteries charge stat

The vanilla game doesn't let checking the total capacity and charge of the batteries in the network. `SmartPower` adds extra information to the network status section that shows the total capacity/charge of the batteries, as well as the current in/out flow and the expected life/charge time.

![image](https://github.com/ihsoft/TimberbornMods/assets/7295777/f50cdb95-e69c-44c5-b685-30386018f02f)