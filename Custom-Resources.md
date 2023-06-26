# Overview

This mod allows using other mods to use their local resources in the stock game methods that don't allow it naturally. Check [README](../tree/main/CustomResources/README.md) for more details.

## Using `StatusToggle`

The game can present a status icon above a gameobject. You can see them frequently in the game, e.g. when a building is flooded or disconnected from the districts. This is controlled by the `StatusToggle` game component. This is how it's usually done in the code:

```c#
sealed class CustomStatusBehavior : BaseComponent {
  StatusToggle _statusToggle;

  void Start() {
    _statusToggle = StatusToggle.CreatePriorityStatusWithFloatingIcon("Stranded", "stranded description");
    var subject = GetComponentFast<StatusSubject>();
    subject.RegisterStatus(_statusToggle);
    _statusToggle.Activate();
  }

  void OnDestroy() {
    _statusToggle.Deactivate();
  }
}
```

Originally, `CreatePriorityStatusWithFloatingIcon` accepts a sprite name that is resolved to the games folder "Sprites/StatusIcons". Thus, you can only use the standard game icons for your custom status. However, with this mod installed, it's possible to provide a full path to the custom mod sprite as the "spriteName". E.g. for the mod with asset prefix "mymod.prefix" and asset file name "MySprites", the loading of a custom sprite as status will look like this:

```c#
  _statusToggle = StatusToggle.CreatePriorityStatusWithFloatingIcon(
    "mymod.prefix/MySprites/MyCustomIcon",
    "my status description");
```

For the best results, make your custom icons in resolution 512x512 and enable mipmaps.

![image](https://github.com/ihsoft/TimberbornMods/assets/7295777/f921688d-64dd-4765-a993-747de818504c)