_NOTE_. This document is updated occasionally as new features are introduced into the mod. However, the documentation is always a bit behind, and the newest features may not be captured yet.  
To learn about the latest features, try applying all templates in the game and check the created rules via the Rules Editor dialog.

This document was last updated for Advanced Automation [`4.12.0`](https://github.com/ihsoft/TimberbornMods/blob/Automation_4.12.0/Automation/CHANGELOG.md) (Timberborn 1.1) and [`4.0.11`](https://github.com/ihsoft/TimberbornMods/blob/update-1.0/Automation/CHANGELOG.md) (Timberborn 1.0) on `November 10th, 2026`.

## Version compatibility

* **Timberborn 1.1**: Advanced Automation `4.12.0` includes the current scripting and rule-constructor features,
  including the `ThrottlingValve.*` actions.
* **Timberborn 1.0**: Advanced Automation `4.0.11` backports the feature set from versions `4.8.0` through `4.10.0`
  and provides the `ThrottlingValve.*` actions through Timberborn 1.0's internal `Valve` component.
  The resource-priority actions, `FarmHouse.SetMode`, and per-resource readiness signals added in `4.11.0`
  are not included in this Timberborn 1.0 release.
  The declarative mod integrations and built-in Moddable Weathers integration added in `4.12.0` are also not included.

# Overview

The mod supports two kinds of rules: **pre-built** and **scripted**.  
The first kind is made for very specific purposes and should be considered "internal". Scripted rules are composed by users via a simple scripting language. These rules allow you to set up conditions and actions that can be changed during the game. This document explains the scripting concepts, operators, and available functions.

# Main Concepts of the Scripting Approach

- **Signals**: These provide string or numeric values. They are primarily used in conditions but can also serve as parameters in actions. When a signal value changes, any associated rule is re-evaluated; if the condition is `true`, the action executes.
- **Scope**: Signals can be **global** (e.g., weather changes), **bound to a specific building** (e.g., inventory levels), or limited to a **district** (e.g., population counts).
- **Actions**: Rules belong to buildings. Most actions affect that building: for example, a floodgate has a `SetHeight` action, which would not be applicable to a stockpile. Mod integrations can also expose global actions that operate on a shared service rather than the rule's building.
- **Execution**: Conditions are checked only when a referenced signal changes. They are not checked on a regular timed interval.
- **Custom Signals**: Users can publish their own global signals, which support aggregation (min, max, sum, etc.) when multiple buildings emit the same signal name.

When creating scripts manually, ensure the script is compatible with the target building type, or it will fail to compile. Scripts can be created via the visual constructor or written manually for complex logic in the Rules Editor.

![image](https://github.com/user-attachments/assets/178d42eb-2017-4be8-b692-8149bbf3e56a)

# Script Syntax

The mod originally used [Lisp syntax](https://en.wikipedia.org/wiki/Lisp_(programming_language)), which is still used internally for templates. The UI currently defaults to Python syntax for a more human-friendly experience. You can switch the default in mod settings or override the syntax for a specific script using a prefix: `#PY` for Python or `#LP` for Lisp.

_NOTE_. Syntax overrides only work within the UI editor.

<details>
<summary>Examples</summary>

- `#LP (eq Weather.Season 'DroughtWeather')` parses as Lisp regardless of global settings.
- `#PY Weather.Season == 'DroughtWeather'` parses as Python regardless of global settings.
</details>

**Rule Structure:**
- **Condition**: Must contain at least one **signal**. It consists of one or more logical operators.
- **Action**: A single action statement executed when the condition evaluates to `true`.

## Arguments

An argument is any element that returns a value.

* **String constants**: Must be enclosed in single or double quotes (e.g., `'MapleSyrup'`). Use `\"` or `\'` to escape quotes. If you use double quotes for the literal, single quotes inside do not need escaping (e.g., `"test'test"`).
* **Number constants**: Real numbers with two-digit fixed precision (e.g., `1.23`). Values are rounded (e.g., `1.234` becomes `1.23`, while `1.235` becomes `1.24`).
* **Runtime values**: Values returned by functions, operators, or signals.

_NOTE_. Every mathematical operation is rounded to two decimal places. Keep this in mind for complex calculations.

<details>
<summary>Examples</summary>

- `123/100` results in `1.23`.
- `1235/1000` is rounded to `1.24`.
- The constant `1.235` is accepted but stored as `1.24`.
</details>

## Operators

Operators manipulate the _arguments_. They define how to derive a value from the provided arguments. The absolute majority of operators have two arguments (binary operators). However, there are a few that have only one argument (unary operators).

## Conditions

This is a set of operators that are used for condition checking.

### Binary operators

As the name implies, there are always exactly _two_ arguments. Any values are accepted, but keep in mind that a proper condition must reference at least one signal. Otherwise, it will never be called: no signal means no callback on change.

Binary operators accept _values_ (math operators or functions) and return a _boolean result_. The boolean result can be used either as the output for the rule condition or as input to a logical operator. It cannot be used for anything else.

### Comparison operators

This type of operator is _binary_. They require exactly two number or string arguments. The arguments can be any _value type_: a _function_, a _signal_, or another _operator_ that returns a number or a string.

The following comparison operators are supported:

* `==` — is equal to. Applies to numbers and strings.
* `!=` — is not equal to. Applies to numbers and strings.
* `>` — is greater than. Only works for numeric values.
* `>=` — is greater than or equal to. Only works for numeric values.
* `<` — is less than. Only works for numeric values.
* `<=` — is less than or equal to. Only works for numeric values.

<details>
<summary>Examples</summary>

_NOTE_. All numeric values in scripts are _real numbers_, but their precision is limited to two digits after the decimal point. This may have side effects that you do not expect.

- `1.23 == 123/100` evaluates to `true`.
- `1.24 == 123/100` evaluates to `false`.
- `1.24 == 1235/1000` evaluates to `true`, because `1.235` is rounded to `1.24` before comparison.
- `Weather.Season == 'DroughtWeather'` evaluates to `true` when the season changes to DroughtWeather.
- `'DroughtWeather' == 'DroughtWeather'` is a syntactically valid but **invalid** rule condition, because it contains no signal.
- `Weather.Season == Weather.Season` always evaluates to `true` and can be used to react to any season change.

</details>

### Boolean operators

There are three supported boolean operators: `and`, `or`, and `not`. The first two are binary, while the last one is unary and negates its argument.

Operators have a precedence order, which affects how expressions are evaluated.

Python syntax supports _parentheses_. Lisp syntax does not require them due to its structure.

<details>
<summary>Examples</summary>

- `1 == 1 and 2 == 3 and 3 == 3` evaluates to `false`.
- `1 == 1 and (2 == 3 or 3 == 3)` evaluates to `true`.
- `1 == 1 and 2 == 3 or 3 == 3` evaluates to `true`.
- `2 > 1 and 3 >= 3` evaluates to `true`.
- `2 == 2 and not (3 != 3)` evaluates to `true`.

</details>

## Mathematical operators

All math operators work with _real number_ arguments. Every argument and result is limited to at most two digits after the decimal point (fixed precision).

The supported operators are:

- `arg1 + arg2` — addition.
- `arg1 - arg2` — subtraction.
- `arg1 * arg2` — multiplication.
- `arg1 / arg2` — division.
- `arg1 % arg2` - remainder after division.

Operator precedence follows standard arithmetic rules. Parentheses are supported.

`arg1 % arg2` returns the remainder after division. It supports fractional operands: `5.5 % 2` returns `1.5`.
`%` has the same precedence as `*` and `/`; these operators are evaluated from left to right.
A nonzero remainder has the sign of the left operand: `-5 % 3` returns `-2`, while `5 % -3` returns `2`.
This differs from Python's modulo behavior for negative operands. Use a nonzero right operand.

<details>
<summary>Remainder examples</summary>

- `21 % 5` returns `1`.
- `21 % 5 * 3` returns `3`; `21 % (5 * 3)` returns `6`.
- `Time.Day % 3 == 0` is true on days divisible by three and is re-evaluated when `Time.Day` changes.
- In Lisp syntax, use `(mod arg1 arg2)`. For example, `(mod 550 200)` returns raw value `150`, equivalent to `5.5 % 2` returning `1.5` in Python syntax.
</details>

## Mathematical functions

If you need aggregation logic, you can use functions:

- `min(arg1, arg2, ...)` — returns the minimum value.
- `max(arg1, arg2, ...)` — returns the maximum value.
- `round(arg1)` — rounds to the nearest integer.

<details>
<summary>Examples</summary>

- `round(1 - 0.4)`. Subtracts `0.4` from `1.0`, which gives the result `0.6`. Then, the result is rounded to the nearest integer: `1`. Thus, the result of this statement is value `1.0`.
- `round(0.4)`. Rounds `0.4` to the nearest integer: `0`. Thus, the result of this statement is value `0`.
- `min(0, 0 - 1, 2)`. Gives value `0`: `min(0, -1.0, 2.0)`.
- `1 / 0`. Results in a script execution error: division by zero. The game won't crash, but the rule will get permanently disabled.
</details>

## Signals

The signals are represented as _properties_ in Python. For example `Weather.Season`. They provide a value and also re-notify the rule when the value changes.

Signals can return either _a number_ or _a string_ value, but the same signal never deals with both types. The values are enforced at the compilation time and checked during the execution.

- If the result is _string_, then the set of possible values is predetermined. And it is usually not too big.
- If the result is _number_, then the allowed range of values may be applied.

Normally, signals are only executed on the finished buildings (the construction has completed). The conditions and actions can be assigned to an unfinished building, but the condition will not start executing until the state changes. However, there are some signals that are designed to trigger while the building is not yet finished. Such signals have string `OnUnfinished` in the name. Be careful when using them, since the action will be executed at an unfinished building, which may result in an unexpected behavior. For example, the `Pause` action on an unfinished building will pause the construction site, not the building.

### Global signals

Global signals happen at the level of the whole settlement. They don't depend on a building or a district.

With Moddable Weathers enabled, Advanced Automation 4.12.0 also provides `Mods.ModdableWeathers.Season`.
It returns the current weather ID from that mod; the constructor lists the installed weather choices by their localized names.
No separate integration mod is needed. This signal is independent of `Weather.Season`: existing rules using an extended
`Weather.Season` are not migrated automatically. Select the new signal and the appropriate weather in those rules.

| Signal name                  | Description                                                                                                                                                                                                     |
|------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `Debug.Ticker`               | Triggers on every game tick and returns a monotonically increasing numeric value. The game must be unpaused. A higher game speed results in a higher rate of signal triggering.                                 |
| `Science.Points`             | Triggers when the available science points amount changes. Returns the current science points amount as a positive _integer_.                                                                                    |
| `Signals.<CustomSignalName>` | Triggers when action `Signals.Set()` is executed (see below). Returns the value of custom signal `<CustomSignalName>`. Only numbers can be returned and the value range checking is not applied to such values. |
| `Time.Day`                   | Triggers when a new day starts. Returns the current day number as a positive _integer_.                                                                                                                         |
| `Time.MinuteOfDay`           | Triggers when the in-game time of day enters a new 10-minute bucket. Returns the minute of the day as an _integer_ in range `0` - `1430`.                                                                        |
| `Time.WorkingHours`          | Triggers when the settlement switches between working hours and off hours, or when the working-hours schedule changes. Returns either `Working` or `OffHours`.                                                   |
| `Weather.Season`             | Triggers when the weather season changes and returns a string that represents the current season. The default values are: `DroughtWeather`, `BadtideWeather`, and `TemperateWeather`. Other mods may add more.  |

<details>
<summary>Examples</summary>

- `Weather.Season == 'DroughtWeather'`. Triggers when the weather season changes to DroughtWeather.
- `Signals.MySignal > 0`. Triggers when custom signal `MySignal` changes to a value more than 0.
- `Time.MinuteOfDay >= 360 and Time.MinuteOfDay < 720`. Triggers every 10 in-game minutes while the current time is between 06:00 and 12:00.
- `Time.WorkingHours == 'OffHours'`. Triggers when working hours end or when the schedule changes while the settlement is already off hours.
</details>

#### Signals and actions from other mods

Since 4.12.0, mods can expose signals and actions through declarative integration files. Their script names have the form
`Mods.<ProviderId>.<SignalId>` or `Mods.<ProviderId>.<ActionId>(...)`. The rule editor shows the provider ID as their origin.
They are distinct from user-defined `Signals.*`, which are published by `Signals.Set()`.

Availability depends on the enabled mods and their integration configuration. A signal or action can be global or limited
to buildings with the required component. Actions may have several arguments; the constructor provides a separate control
for each argument. Script syntax remains the usual `Action(arg1, arg2, ...)`.

For example, condition `Mods.ModdableWeathers.Season == Mods.ModdableWeathers.Season` with action
`Debug.LogStr(Mods.ModdableWeathers.Season)` logs the current weather ID whenever this signal changes.
To react to one particular weather, select it in the constructor instead of guessing its ID.

Mod authors: see [Integrating other mods](Automation-(integrations)) for packaging, a real configuration example,
and the signal notification contract.

#### Custom signals concept

Custom signals are a way to pass data between buildings to construct rules that depend on different buildings. Unlike the regular signals, the script triggers the custom signals via action `Signals.Set()`. You can create a custom signal on any building (or multiple!), and then use it in the conditions and actions of the same or other buildings.

Example:
1. On a stream gauge you can create a custom signal `WaterLevel` that will be set to the current water level:

   _If_ `StreamGauge.Depth > 0`, _then_ `Signals.Set('WaterLevel', StreamGauge.Depth)`
2. On a pausable building (just an example), you can pause it if the water level is too high:

   _If_ `Signals.WaterLevel >= 1.0`, _then_ `Pausable.Pause()`

To learn how it may work in the game, try the "Signals templates."

![image](https://raw.githubusercontent.com/ihsoft/TimberbornMods/refs/heads/main/Automation/workshop/Slideshow/SignalsMenuDemo.jpg)

#### Custom signals aggregation

The custom signals can be aggregated via name suffixes: `.Min`, `.Max`, `.Sum`, `.Avg`, and `.Count`. The aggregation is done over all the buildings that have the signal with the same name. The aggregation is only available for numeric values. The same building can emit the same signal multiple times, but for the aggregation only the last value is used.

| Aggregator suffix                  | Description                                                                                                                                                                |
|------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `Signals.<CustomSignalName>.Min`   | Returns the minimum value of the custom signal `<CustomSignalName>` among all the buildings that set this signal. If no building has the signal, then the result is `0`.   |
| `Signals.<CustomSignalName>.Max`   | Returns the maximum value of the custom signal `<CustomSignalName>` among all the buildings that set this signal. If no building has the signal, then the result is `0`.   |
| `Signals.<CustomSignalName>.Sum`   | Returns the sum of all the custom signal `<CustomSignalName>` values among all the buildings that set this signal. If no building has the signal, then the result is `0`.  |
| `Signals.<CustomSignalName>.Avg`   | Returns the average value of the custom signal `<CustomSignalName>` among all the buildings that set this signal. If no building has the signal, then the result is `0`.   |
| `Signals.<CustomSignalName>.Count` | Returns the number of buildings that set the custom signal `<CustomSignalName>`. The value is a positive _integer_. If no building has the signal, then the result is `0`. |

<details>
<summary>Examples</summary>

- `Signals.MyCustomSignal.Min == 1.0`. Triggers when the minimum value of the custom signal `MyCustomSignal` is exactly `1`.
- `Signals.MyCustomSignal.Max > 10`. Triggers when the maximum value of the custom signal `MyCustomSignal` is greater than `10`.
- `Signals.MyCustomSignal.Count == 2`. Triggers if there are two buildings that _can_ set signal `MyCustomSignal`. The rules on those buildings don't need to actually set the signal, but they must have the action `Signals.Set` in their script. If no building can set the signal, then the result is `0`, and the condition will not trigger.
</details>

### District scoped signals

District signals are only available to the district buildings. That is, the building that require a connection to the district center (with the road).

| Signal name                          | Description                                                                                                                                                                                                                                                                        |
|--------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `District.Beavers`                   | Triggers when the number of beavers, adults and kittens, changes. Returns the current number of the beavers as a positive _integer_. If the building is not connected to any district, then the result is `0`.                                                                     |
| `District.Bots`                      | Triggers when the number of bots in the district changes. Returns the current number of the bots as a positive _integer_. If the building is not connected to any district, then the result is `0`.                                                                                |
| `District.NumberOfBeds`              | Triggers when the number of sleeping places (beds) for the beavers changes. Returns the total number of the beds as a positive _integer_. If the building is not connected to any district, then the result is `0`. The returned value is a positive _integer_.                    |
| `District.ResourceCapacity.<GoodId>` | Triggers when the total capacity of the stock in the district changes. Capacity is only counted for the stockpiles. The output inventories of production won't be counted even though they can provide the stock. If you calculate ratio, be ready to see a value more than 100%. |
| `District.ResourceStock.<GoodId>`    | Triggers when the total reserve of the stock in the district changes. The returned value includes reserves in all stockpiles and in the output inventories of the buildings.                                                                                                       |

<details>
<summary>Examples</summary>

- `District.Beavers > 0`. Triggers each time a new beaver is born.
- `District.Bots > 5`. Starts triggering when the number of bots in the district exceeds 5.
- `District.Bots > 5.01`. Fails to compile, since the argument is required to be an _integer_ value, and value `5.01` is not an integer.
- `District.ResourceStock.Gear / District.ResourceCapacity.Gear < 0.5`. Triggers when district inventory fill ratio drops below 50%. Be careful! The capacity can be 0, it will raise an error.
- `District.ResourceCapacity.Gear > 0 and District.ResourceStock.Gear / District.ResourceCapacity.Gear < 0.5`. This bulky condition will handle the zero capacity case, but you will likely need to make a counterpart rule for the case of zero capacity.
</details>

### Building signals

Per-resource readiness signals use a script-safe suffix derived from the good ID (`Collectable`) or plant template name
(`Plantable`). IDs containing only ASCII letters and digits, starting with a letter, stay unchanged. Other IDs are encoded
by `SignalNameSegment.Encode`; for example, `Mod.Crop` becomes `ModX2ECrop`. Copy the generated signal name from a rule
created in the constructor when unsure. Action string arguments use the original template name, not this encoded suffix.

For example:

- Good ID `Water`: `Collectable.Ready.Water > 0` checks for at least one ready object yielding water, on a building that can collect it. No name conversion is needed.
- A mod-defined good with ID `Mod.Crop`: `Collectable.Ready.ModX2ECrop >= 5` checks for at least five ready objects yielding that good, on a building that supports it. This is an illustrative mod ID, not a stock game resource.

Both examples count ready objects, not the number of goods those objects will yield.

| Signal name                                                             | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
|-------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `Automator.State`                                                       | Available on buildings that can transmit a stock game automation signal. Triggers when the transmitter state changes, and returns `1` when the automator is on or `0` when it is off.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| `BreedingPod.Progress`                                                  | Triggers when the breeding pod progress changes. Returns the current progress as percentile: `0.0` - `1.0`. The value normally advances in `0.01` steps and may briefly report `1.0` when a growth cycle finishes.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| `Collectable.Ready` | Returns the total number of ready objects from which the building can collect goods within its working range. Counts objects, not units of goods. |
| `Collectable.Ready.<GoodId>` | Since 4.11.0 (Timberborn 1.1). Returns the number of ready objects yielding the specified good, not the amount of their yield. Only goods the building can collect are supported. A supported good with no ready objects returns `0`. |
| `Constructable.OnUnfinished.Progress`                                   | Triggers when the construction progress advances, and returns the current progress as percentile: `0.0` - `1.0`. Once the maximum value reached, this signal stops triggering.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| `Constructable.OnUnfinished.State`                                      | Triggers when the building construction has completed. While the construction is in progress, the value of this signal is an empty _string_, and it's not triggering (obviously). When the construction is done, the value becomes "finished". This transition can happen only once in the lifetime of a building.                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| `Floodgate.Height`                                                      | Triggers when floodgate changes its height, and returns the current height setting. The value ranges from `0.0` up to maximum height of the floodgate.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| `Inventory.InputGood.<GoodId>`                                          | Returns the good amount stored as the building's inventory _input_. "InputGood" means it is the good that haulers and workers can bring into the building. It's usually an ingredient of a recipe or fuel. The `GoodId` part specifies which good is being checked. The goods must be defined in the building inventory at the moment of the script compilation or execution. Some buildings can have different goods in the inventory, based on the selection (e.g. tanks), so a successfully compiled script can fail in the future if the good selection has changed. On manufactories, current recipe ingredients can be valid input signals even when they come from the selected recipe rather than a fixed inventory list. The returned value ranges for 0 up to the maximum inventory capacity for the good. Note that for the same good the capacity can change based on the building's selection (e.g. different recipes in a workshop). |
| `Inventory.OutputGood.<GoodId>`                                         | Essentially, the same as `Inventory.InputGood`, but returns the good amount stored as the building's inventory _output_ (the product, if it is a workshop). On manufactories, current recipe products can be valid output signals even when they come from the selected recipe rather than a fixed inventory list. In the stockpiles, all goods are treated as "output" even though they can also be brought in by the haulers. A stockpile's assigned good can remain a valid output signal in Empty mode even when current capacity enumeration is hidden by the game.                                                                                                                                                                                                 |
| `Inventory.HaulingMode`                                                 | Available on storages with a hauling mode selector. Triggers when the storage hauling mode changes, and returns the current mode as a _string_: `Accept`, `Empty`, `Obtain`, or `Supply`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| `Manufactory.Recipe`                                                    | Triggers when the current manufactory recipe changes, and returns the current recipe ID as a _string_. If there is no current recipe, the returned value is an empty string.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| `Manufactory.FinishedRecipe`                                            | Triggers when the manufactory finishes a production cycle or when the current recipe changes. Returns the number of completed production cycles for the current recipe as a non-negative _integer_. The counter resets to `0` when the recipe changes.                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| `Plantable.Ready` | Returns the total number of ready planting spots within the building's working range. |
| `Plantable.Ready.<TemplateName>` | Since 4.11.0 (Timberborn 1.1). Returns the number of ready planting spots designated for the specified plant template. Only plants the building can plant are supported. A supported plant with no ready spots returns `0`. |
| `Power.Supply`, `Power.Demand`                                          | Available on buildings connected to a mechanical power network. Trigger when the current network supply or demand changes. Values are non-negative _integers_ in horsepower. If the building is not currently attached to a power graph, the result is `0`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| `Power.BatteryCharge`, `Power.BatteryCapacity`                          | Available on buildings connected to a mechanical power network. Trigger when the network battery charge or capacity changes. Values are non-negative _integers_ in power units. If the network has no batteries or no current power graph, the result is `0`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| `Power.BatteryChargeLevel`                                              | Available on buildings connected to a mechanical power network. Triggers when the network battery charge level changes. Returns the current battery charge ratio as a percentage value: `0.0` - `1.0`. If the network has no batteries or no current power graph, the result is `0`.                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| `StreamGauge.Depth`, `StreamGauge.Current`, `StreamGauge.Contamination` | Trigger when the relevant stream gauge stat changes. Contamination is a percentile value that ranges `0.0` - `1.0`. The other stats are represented with positive floats: `0.0` and above.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| `Workplace.AssignedWorkers`                                             | Triggers when the number of workers assigned to the workplace changes. Returns the current number of assigned workers as a positive _integer_.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |

<details>
<summary>Examples</summary>

- `Collectable.Ready.Water > 0`. True when the working range contains at least one ready object yielding water that the building can collect. The signal counts objects, not units of water.
- `Plantable.Ready.Pine >= 5`. True when the building has at least five ready spots designated for planting pine trees. `Pine` is the plant template name; the building must support planting it.
- `Inventory.InputGood.Plank > 100.0`. Triggers each time when the inventory changes and has more than `100` items of Planks.
- `Inventory.OutputGood.Plank == 100`. Triggers when the amount changes and the new value is exactly `100` items.
- `Inventory.HaulingMode == 'Empty'`. Triggers when the storage hauling mode changes to Empty.
- `BreedingPod.Progress >= 0.99`. Triggers when a breeding pod is almost ready.
- `Automator.State == 1`. Triggers when a stock game automation transmitter turns on.
- `Power.Demand > Power.Supply`. Triggers when the selected building's mechanical network has a power shortage.
- `Power.BatteryCapacity > 0 and Power.BatteryChargeLevel < 0.25`. Triggers when the network has batteries and their charge drops below 25%.
- `StreamGauge.Contamination > 0`. Triggers on every contamination change.
- `StreamGauge.Contamination < 1.01`. Fails to compile due to the maximum allowed value is `1.0`.
- `Manufactory.Recipe == 'LogsToPlanks'`. Triggers when the selected manufactory recipe becomes `LogsToPlanks`.
- `Manufactory.FinishedRecipe > 0`. Triggers after the manufactory has finished at least one production cycle for the current recipe.
</details>

## Actions

Action operator does the actual effect on the building. Its syntax is a Python method call: `NameOfTheAction(arg1, arg2, ...)`. Some actions have arguments, and some don't. The action argument must be _a value operator_ (for example, a constant or a signal).

Normally, the action needs to be executed as many times as the condition gets evaluated to true. However, in some scenario the action needs to be executed only once, and stop affecting the building after that. It can be achieved by making the condition more complex, or a special mechanism can be used: "run once". To use it, add suffix `.Once` to the action name. The action will be executed, and then the whole rule will be deleted.

_NOTE_. The number arguments in the actions below are in Python format, if not stated otherwise. I.e. floodgate height of "1" means "1.00".

Some actions change the same building state that the stock game automation can control. Active Advanced Automation rules with such actions may block conflicting stock automation assignment, or may be blocked by already configured stock automation.

| Action name                                                                                                                 | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
|-----------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `Collectable.SetPriority(<TemplateName>)` | Since 4.11.0 (Timberborn 1.1). Sets the prioritized gatherable resource on buildings with a gathering-priority selector. The string argument is an allowed gatherable template name, not a good ID or localized display name. An empty string clears priority. Having `Collectable.Ready` alone does not make this action available; farms use `Plantable.SetPriority` instead. |
| `Plantable.SetPriority(<TemplateName>)` | Since 4.11.0 (Timberborn 1.1). Sets the prioritized plant on planters such as farms and foresters. The string argument must be a plant template name supported by that building. An empty string clears priority. Farms share this plant priority between planting and harvesting. |
| `FarmHouse.SetMode(<Mode>)` | Since 4.11.0 (Timberborn 1.1). Sets the farm's preferred task. The string argument is `Planting` or `Harvesting`. The other task remains allowed; this is a priority, not an exclusive operating mode. |
| `Clutch.Engage()`, `Clutch.Disengage()`                                                                                     | Engages or disengages a power clutch.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| `Debug.LogStr(<StringArg>)`,`Debug.LogNum(<NumberArg>)`                                                                     | Accepts one argument of type _number_ or _string_, and writes it into the game logs. The string in the log will have a reference to the building type and location. This is a good way to test rules conditions without actual effects on the building. The number value is logged in Lisp syntax (number `100` is a `1.0` value).                                                                                                                                                                                                                                                                                                                                                                                                                   |
| `Debug.Log(<Format>, ...)`                                                                                                  | An advanced form of a logging action that is only available in the script editor mode. It allows formatting the arguments. The `Format` argument is a string literal and its syntax is equal to C# `String.Format` method. Number of placeholders in the format string must match number of arguments! This action logs numbers as floats (Python syntax).                                                                                                                                                                                                                                                                                                                                                                                           |
| `Dynamite.DetonateAndRepeat(<RepeatTimes>)`                                                                                 | Same as above, but once the dynamite exploded, a new dynamite is placed at the same location. `<RepeatTimes>` is an _integer_ number that tells how many times to repeat the place operation.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| `Dynamite.Detonate()`                                                                                                       | Detonates the dynamite. It will ensure there are no beavers or bots in 5x5 area around the dynamite. However, the nearby dynamites can automatically trigger, and for them no checking will be done.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| `FillValve.Open()`, `FillValve.Close()`, `FillValve.SetHeight(<Height>)`                                                    | Controls the target depth on a Fill Valve. `Open()` sets the target depth to the maximum supported by the building, `Close()` sets it to `0`, and `SetHeight(<Height>)` sets the target depth to the specified value. The value must be between `0.0` and the valve's maximum target depth.                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| `Floodgate.SetHeight(<Height>)`                                                                                             | Sets the floodgate to the specified value. The only argument of the action is the desired floodgate height. It must be a positive number that is less or equal to the maximum flood gate height.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| `FlowControl.Open()`, `FlowControl.Close()`                                                                                 | Opens or closes the water flow on buildings with a controllable water source regulator.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| `Gate.SetState(<State>)`                                                                                                    | Sets a gate state. `<State>` is a _string literal_: `open`, `closed`, or `automated`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| `Inventory.StartEmptying()`, `Inventory.StopEmptying()`                                                                     | Enables or disables "emptying" mode on the storage. This action is only offered on buildings that have an output inventory and no separate input goods, to avoid emptying workshop ingredients by accident.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| `Inventory.SetHaulingMode(<Mode>)`                                                                                          | Sets the storage hauling mode. `<Mode>` is a _string literal_: `Accept`, `Empty`, `Obtain`, or `Supply`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| `Lever.SetState(<State>)`                                                                                                   | Sets a lever state. `<State>` is a _string literal_: `on` or `off`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| `Manufactory.SetRecipe(<RecipeId>)`                                                                                         | Sets the manufactory recipe. The `<RecipeId>` is a _string literal_ that must be one of the recipes available for the manufactory. The recipe availability depends on the building configuration (the recipes blueprints). If the recipe is not available at the moment of action execution, then an error will be raised, and the rule will be permanently disabled.                                                                                                                                                                                                                                                                                                                                                                                |
| `Notifications.SetNoticeIcon(<Icon>, <StatusText>)`                                                                         | Shows a non-alert status on the building with a floating icon. `<Icon>` is a status icon name. `<StatusText>` is either literal text, or a localization key prefixed with `#`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| `Notifications.SetAlert(<Icon>, <StatusText>, <AlertText>)`                                                                 | Shows an alert status on the building. `<Icon>` is a status icon name. `<StatusText>` and `<AlertText>` are either literal text, or localization keys prefixed with `#`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| `Notifications.SetStatus(<Icon>, <StatusText>, <AlertText>, <NeedFloatingIcon>, <IsPriority>)`                             | Advanced manual-scripting action for creating a custom building status. `<NeedFloatingIcon>` and `<IsPriority>` are numeric booleans: `0` means false, any positive value means true. This action may not appear in the visual constructor.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| `Notifications.ClearStatus()`                                                                                               | Clears the current notification status set by the notification actions.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| `Pausable.Pause()`, `Pausable.Unpause()`                                                                                    | Pauses or resumes the building. If applied on an unfinished building, then the construction site will be paused/resumed.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `Prioritizable.SetHaulers()`, `Prioritizable.ResetHaulers()`                                                                | Sets or resets the building's mode "Prioritize building by haulers". This action will successfully set the mode even if there is no Hauling Post in the district yet. The setting will take effect when the post is built.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| `Signals.Set(<SignalName>, <Value>)`                                                                                        | Sets custom signal, specified by a string literal `<SignalName>` to float value `<Value>`. The signal with relevant name will trigger and conditions on the other buildings will be able to react. It's a way how one building can execute its rules based on the values in another building. The signal will only trigger if the new value is different from the one assigned previously.<br><br>**WARNING**. This mechanism is an easy way to create circular signals that will trigger each other indefinitely. The scripting engine can detect such cases and disable the bad rules, but troubleshooting the case may be a pain. The suggested way is enabling "verbose logging" in the mod, reproducing the problem, and then reading the logs. |
| `ThrottlingValve.Open()`, `ThrottlingValve.Close()`, `ThrottlingValve.SetFlow(<Flow>)`                                      | Controls a Throttling Valve outflow limit. `Open()` disables the limit and sets it to the maximum, `Close()` enables the limit and sets it to `0`, and `SetFlow(<Flow>)` enables the limit and sets it to the specified value. The value must be between `0.0` and the valve's maximum outflow limit.                                                                                                                                                                                                                                                                                                                                                                                  |
| `Workplace.SetWorkers(<NumWorkers>)`, `Workplace.RemoveWorkers()`                                                           | Sets the number of workers in the workshop or removes them altogether. The `<NumWorkers>` is an _integer_ that is the new number of workers. The value must be between `0` and the maximum number of workers allowed in the workshop.<br><br>Note that if all workers removed, then only the haulers will be able to bring ingredients to the workshop.                                                                                                                                                                                                                                                                                                                                                                                            |
| `Workplace.SetPriority(<Priority>)`                                                                                         | Sets the workplace priority. The `<Priority>` is a _string literal_ that is the new priority level. The supported values: `VeryLow`, `Low`, `Normal`, `High`, and `VeryHigh`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |

<details>
<summary>Examples</summary>

- `Debug.LogStr('Hello!')`. Will make a record like "[DistrictCenter.Folktails@(131, 138, 3)] [Debug Log]: Hello!"
- `Debug.LogNum(Floodgate.Height)`. Will log the current floodgate height like "[Floodgate.Folktails@(131, 138, 3)] [Debug Log]: 100", where `100` would mean `1.0` (Lisp syntax!)
- `Debug.Log('Floodgate height is: {0}', Floodgate.Height)`. Will log the current floodgate height like "[Floodgate.Folktails@(131, 138, 3)] [Debug Log]: Floodgate height is: 1.0".
- `Floodgate.SetHeight(1.23)`. Sets floodgate height to `1.23`, but only if its maximum height is 2 or higher. Otherwise, an error will be thrown.
- `Floodgate.SetHeight(Signals.MyCustomSignal)`. Sets floodgate height to the current value of the custom signal `MyCustomSignal`. In this case, the range check can't be done at parsing time, so the script will always compile, but it can fail in runtime.
- `Plantable.SetPriority('')`. Clears the plant priority on a supported planter.
- `Collectable.SetPriority('')`. Clears the gathering priority on a supported gatherer.
- `FarmHouse.SetMode('Harvesting')`. Prioritizes harvesting on a farm.
- Condition `Collectable.Ready == 0`, action `FarmHouse.SetMode('Planting')`: on a farm, prioritizes planting when there are no ready objects to harvest. A separate rule is needed to restore harvesting priority.
- `Gate.SetState('automated')`. Returns a gate to its stock automation mode.
- `Inventory.SetHaulingMode('Obtain')`. Sets a storage to Obtain mode.
- `Lever.SetState('on')`. Switches a lever on.
- `Notifications.SetAlert('IgorZ.Automation/Alarm', 'Check this building', 'Automation alert')`. Shows an alert status on the building.
- `ThrottlingValve.SetFlow(2.5)`. Sets the throttling valve outflow limit to `2.5`, but only if its maximum outflow limit allows this value.
- `Pausable.Pause.Once()`. Will pause the building and remove the rule.
</details>

__WARNING__. If you use a signal value as an argument, keep in mind that the action is __bound__ to the condition. If the condition didn't trigger, the action will not execute. That being said, if you use a signal as a value to the action, and need the action re-executed on the signal change, this signal must also be a part of the condition of the rule.

## Access operators

These operators get data from the actual game components (C# classes), assigned to the building. They're for advanced scripting, so you need to know what you're doing and which property of the game component means what. The component must exist at the building, or else a parsing error will arise.

- `getvalue(<FullPropertyName>)`. Returns value of the property. The `FullPropertyName` argument is a string literal of format `ClassName.PropertyName`, where `ClassName` is the name of the game of the component on the building, and the `PropertyName` is the name of the property to read. Supported value types: string, integer, float, and boolean. In the case of boolean, `true` is `1` value, and `false` is `0`.
- `getlen(<FullPropertyName>)` returns the number of elements in the collection, given the property is a collection (list, array ,etc.). It will fail to parse for a non-collection property.
- `getelement(<FullPropertyName>, <Index>)` returns the element of the collection at the provided `<Index>` (zero-based). If the property is not a collection or there aren't enough elements, then error is raised.

Note that in difference to signals, the access operators will __not__ notify the related condition about the property value change. Always use them in conjunction with signals.

## Some useful components and their properties

Below are the common properties that are useful in scripts and templates. It is not a complete component reference.

Remember that these properties do not trigger rules by themselves. Use them together with signals.

### Inventory

- `Inventory.Capacity` - the _total_ capacity of the building inventory. If inventory allows more than one good, the capacity will be a multiple of the number of the goods and their capacities.
- `Inventory.TotalAmountInStock` - the total amount of all goods stored in the inventory.
- `Inventory.IsFull`, `Inventory.IsEmpty` - tell if the inventory is full or empty. These are boolean values: `true` => `1`, `false` => `0`.
- `Inventory.HasAnyUnreservedStock` - tells if the inventory has any stored goods that are not reserved by haulers or workers.
- `Inventory.HasUnwantedStock` - tells if the inventory contains goods that are no longer allowed by its current configuration.
- `Inventory.InputGoods` - the full list of good IDs that the inventory can take (input).
- `Inventory.OutputGoods` - the full list of good IDs that the inventory can give (output).
- `SingleGoodAllower.AllowedGood` - the single good that is allowed on the building. It's usually a stockpile building.
- `SingleGoodAllower.HasAllowedGood` - tells if the building has any good selected for the storage. In the component, the value is boolean, but in the script it is numeric: `0` => `false`; anything else => `true`.

### Workplaces and manufactories

- `Workplace.MaxWorkers` - the maximum number of workers that can work on the building.
- `Workplace.DesiredWorkers` - the desired number of workers currently set on the building.
- `Workplace.NumberOfAssignedWorkers` - the number of workers actually assigned to the building.
- `Workplace.Understaffed`, `Workplace.Overstaffed` - tell if the workplace currently has too few or too many workers. These are boolean values.
- `Manufactory.ProductionProgress` - the current production progress: `0.0` - `1.0`.
- `Manufactory.FuelRemaining` - the current fuel progress for the active recipe: `0.0` - `1.0`.
- `Manufactory.HasFuel`, `Manufactory.HasAllIngredients`, `Manufactory.IsReadyToProduce` - boolean production state helpers.

### Power

- `MechanicalNode.NominalBatteryCharge` - the current nominal charge of a battery in power units.
- `MechanicalNode.NominalBatteryCapacity` - the current nominal battery capacity in power units.
- `MechanicalNode.NominalBatteryChargeLevel` - the battery charge ratio: `0.0` - `1.0`.
- `MechanicalNode.Powered` - tells if the mechanical network is currently powered.
- `MechanicalNode.ActiveAndPowered` - tells if the building is active and powered.
- `MechanicalNode.PowerEfficiency` - the current power efficiency of the mechanical network: `0.0` - `1.0`.

### Water

- `Floodgate.MaxHeight` - the maximum height of the floodgate.
- `FillValve.MinTargetHeight`, `FillValve.MaxTargetHeight` - the absolute target-height bounds of the Fill Valve.
- `FillValve.TargetDepth`, `FillValve.AutomationTargetDepth` - the manual and stock-automation target depths of the Fill Valve, measured from its minimum target height.
- `ThrottlingValve.MaxOutflowLimit` - the maximum outflow limit of the Throttling Valve.
- `ThrottlingValve.OutflowLimit`, `ThrottlingValve.OutflowLimitEnabled` - the current manual outflow limit and whether it is enabled.
- `WaterSourceRegulator.IsOpen`, `WaterSourceRegulator.OpenMode`, `WaterSourceRegulator.ClosedMode`, `WaterSourceRegulator.AutomatedMode` - the current state of a controllable water source regulator.

### Common building state

- `BlockObject.IsFinished`, `BlockObject.IsUnfinished` - tell if the building is finished or still under construction.
- `BlockableObject.IsUnblocked` - tells if the building is not blocked.
- `PausableBuilding.Paused` - tells if a pausable building is currently paused.
- `Emptiable.IsMarkedForEmptying` - tells if the building is currently marked for emptying.

# Preprocessor

The scripts can have statements that will be executed during parsing. The result of preprocessor statements will substitute the statement text. Then, the resulting expression will be parsed as usual. This semantics only makes sense in the [template blueprints](https://github.com/ihsoft/TimberbornMods/tree/main/ModsUnityProject/Assets/Mods/Automation/Data/Blueprints/Tools) — the preprocessor statements are executed when the template is being applied to a building, so the building gets a customized script.

The preprocessor statements are wrapped in tags `{%` and `%}`. They cannot be nested. Anything inside the tags will be attempted to be parsed and executed as the Lisp script. Python syntax is _not_ supported in preprocessor. Even with the syntax override prefix (it only works in UI editor).

Preprocessor statements can also be logical operators. In this case, the result of preprocessing is always an empty string, but the expression is required to evaluate to `true`. If not, then an error will be raised, and the rule will not be allowed to be applied to the building.

<details>
<summary>Examples</summary>

- Expression `(act Floodgate.SetHeight {% (getvalue Floodgate.MaxHeight) %})` will get transformed to `(act Floodgate.SetHeight 200)` on a floodgate of height `2.00`.
- Precondition `{% (ge (getvalue Floodgate.MaxHeight) 200) %}(act Floodgate.SetHeight 200)` will be rejected on floodgates that have max height less than 2.
</details>
