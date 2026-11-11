# Overview

This mod allows assigning a set of rules on the buildings and objects. The rules execute logic "If This Then That" (a.k.a. IFTTT). Each rule has a condition to check and an action to execute if the condition evaluates to "true". The automation engine allows creating any conditions and any actions. The system can easily be extended with extra conditions and actions as needed.

To keep the UI simple, a selection tool is implemented that applies a set of rules (a template) on the selected objects. It keeps UI simple, but limits the available options. However, you can adjust the templates or create your own variants via the `ToolSpecification` files.

## Integration with other mods

Advanced Automation 4.12.0 for Timberborn 1.1 lets mods expose signals and actions through `AutomationHooks*.json`
configuration files. These appear in the rule constructor with their provider's origin, and actions can have multiple
arguments. They can also be used directly in scripts as `Mods.<ProviderId>.*`.

Moddable Weathers support is included: enable both mods to use `Mods.ModdableWeathers.Season`, without a separate
integration mod. See the [scripting reference](Automation-(scripting)#signals-and-actions-from-other-mods) for using
these capabilities, or [Integrating other mods](Automation-(integrations)) for adding them to a mod.

## Currently supported rules

### Dynamite drill down

![image](https://github.com/ihsoft/TimberbornMods/assets/7295777/605bab0d-19d3-4780-b073-799fa4169b27)

Template that automatically detonates a dynamite and places a new one at the same place. It can be handy when doing massive terraforming.

![image](https://github.com/ihsoft/TimberbornMods/assets/7295777/943b3792-1cc0-4ac2-9ffc-e2b4ba90373d)

### Pause/resume buildings based on the current weather season

![image](https://github.com/ihsoft/TimberbornMods/assets/7295777/9b594041-24fa-47d3-9791-691ce5dc20b6)

It's especially useful for the water pumps.

![image](https://github.com/ihsoft/TimberbornMods/assets/7295777/6c6f1d47-f4b1-4968-85e6-0f504227379d)

### Set floodgate heights based on the current weather season

![image](https://github.com/ihsoft/TimberbornMods/assets/7295777/1f4e845f-19df-4b02-abad-02fb09b80be4)

Any height can be configured, but the current templates set only covers the basic cases.

![image](https://github.com/ihsoft/TimberbornMods/assets/7295777/5407cd42-dec2-4424-8e00-86bd52a8934d)

### Storage emptying

![image](https://github.com/ihsoft/TimberbornMods/assets/7295777/3f5050e4-1ea0-4ab9-9aa1-b3037a751d1d)

If the output stock goes above the defined threshold, then the building is turned into the "emptying mode". In this mode, all the available workers, including the ones from the idle buildings, will rush to help moving the good out of the building. This way it's possible to achieve 100% efficiency at the water pump.

![image](https://github.com/ihsoft/TimberbornMods/assets/7295777/a328e0bf-66e6-4364-ba0c-19c6e1c120cf)
