# Overview

This mod modifies some power generating and consuming buildings to optimize power usage. It also adds some UI surgar to the existing components.

Features overview:
* Ironteeth Engines load automatically go up and down to minimize the wood consumption while providing enough power supply.
* Engines only charge batteries up to 90% of the least discharged battery. After that, the engines start saving the wood.
* Irontheeth charging station consumes power only when charging a bot. In teh idle state it's not taking power.
* All powered attractions work and consume power only if there is at least one attendee. Unoccupied attractions don't take power.
* All powered manufactures go into power saving mode if they cannot make product. In the power saving mode the consumption is only 10% of the nominal building power.
* [UI] Mechanical nodes (thafts, generators, etc) show extra information about batteries status.

## Automatic engines start/stop

In the vanilla game, the engines stop only if the is no power demand in the network. If there is at least one consumer, then all the engines will be working, regardless to the real power demand. SmartPower improves this logic. Now, all unnecessary engines will stop burning wood and producing power. However, they will not turn off, i.e. they will still be requiring a worker. In case of demand goes up, some of stopped engines will start to cover the increase. If the demand raises at a big spike, then it's possible to get a shortage for a second or two. This can be resolved by adding batteries. Even one battery will be able to cover such spikes.

Checkout [this video](https://www.youtube.com/watch?v=QkpdcSCoNKA) to see how it works.

## Battery charging

To make the power balancing logic more efficient, the engines now charge batteries only up to 90% of the capacity of the least discharged battery. If there is at least one battery below 90% in the network, then all the available engines will be running to have it charged ASAP. However, once all batteries are above 90%, the smart logic kicks in and only the engines that cover the network demand will be running. Such approach allows efficiently capturing the excess power in the network.

A single engine can give either 400hp or 0hp, and the smart logic ensures there is no power shortage. So, if the demand is 100hp, then there will be one engine running and the excess power will be 300hp. This power will get captured by the batteries. Another source of the excess power could be the water wheels.

## Idle charging stations

In the vanilla game, the chargers always take 50hp of power, even if they are not used. It significantly impacts the ability to plan bots network. With SmartPower, the charges will only be taking power when they are actually charging a bot. Thus, it's now possible to build the chargers "just in case". Regardless to how many of them were built, they will take as much power as needed to charge the bots and not more.

TBD - add image