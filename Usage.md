## Usage

It's recommended to use the same project configuration (Tags/Layers).
But it's not necessary, `Setup` prefab allow you to configure most of
the project properties. Drop it a try it.

Then you can drop `Basic Player` and start working.
There are many test scenes to see how things are built.

Most of the components are very reusable-chainable. The best example
is IA, that it's implemented as a fake Input and depends on what
action you add you can achieve many different behaviors with no extra code.

<a name="external-libraries"></a>
### External libraries

`unity-platformer` don't require any external library, but I used in my
projects and shared the code here.

When a class require a library everything is enclosed inside `#if/endif`
that you will find in the first line.

* `CharacterAnimatorSpriter.cs`  (UP_USE_SPRITER)

  Require [SpriterDotNet](https://github.com/loodakrawa/SpriterDotNet).Unity

* `DefaultInput.cs`

  **UP_USE_CN_INPUT_MANAGER**

  Require [CnControls](https://www.assetstore.unity3d.com/en/#!/content/15233) from the UnityStore.

  **UP_USE_WII_INPUT_MANAGER**

  Require [Unity-Wiimote](https://github.com/Flafla2/Unity-Wiimote). This enable the usage of a single wiimote (no nunchuck atm)

<a name="execution-order"></a>
### Execution Order

Configuration & UpdateManager need to be executed first, as they are
Singletons, many classes rely on them being initialized first.

Go to: Edit/ProjectSettings/Script Execution Order and add them with negative
priority.

This is already done in this project, but don't forget it if you use your custom
project setting.

### Tagging

Tags can be mixed to create hybrid behaviours: like moving platforms that are
one way platforms.

This is achieved having a tag that contains both names. ex: `MovingPlatform&OneWayPlatforms`, & is not mandatory I use it for readability
purposes.

### Manual Editable

The following classes contains stuff that could be useful to edit for your game
and cannot be extended.

#### Areas.cs

Contains `Areas` Enum. Where the characters can be in.

#### States.cs

Contains `States` Enum. States the Character can be.
When you add c State remember to invalidate other states the Character can be
at the same time `Character.EnterState`& `Character.ExistState`.

This is crucial information for Animation.

#### DamageType.cs

Contains `DamageTypes` Enum.