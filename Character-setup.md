## Character Setup

### Body

#### Physics body (BoxCollider2D: used for collisions)

How much the real body extend, used to calculate collisions, raycast, etc.

#### Real body (HitBox: EnterAreas)

This is the body used to check where the character is in Ladders, Grabbables, Liquids...

#### HitBox: Recieve damage / Deal Damage

Where Character recieve or deal damage. *NOTE*: Cannot overlap.


### Actions

* GroundMovement

  Ground horizontal movement. keyboard: right-left while OnGround

  *NOTE*: Slope rules are not here, are part of PlatformCollider2D

* AirMovement

  Airborne horizontal movement. keyboard: right-left while not "OnGround"

* Jump

  Variable Jump, also handle the rest of custom jumps. keyboard: space

* Grab

  When Character enter a Grabbable area, first position player in the "desired position".

  Then Stop all movement.

  To Dismount press Down, or jump.

* Ladder

  When a Character enter a Ladder and is pressing Up/Down, start climbing the
  ladder. keyboard: up/down

  Dismount pressing left/right or jumping.

* LiquidMovement

  When a Character enter "enough" in a Liquid Liquid the liquid will
  oppose gravity and give the Bouyancy sensation.

  Character can move horizontally and exit Jumping or runnning in a slope.

* Melee

  When an action (button) is held perform and attack.

  It's basically a succession of DamageArea overtime.

* MovingPlatforms

  Fall through platforms while pressing down.

* Projectile

  Fire projectiles with given offest and difference fire modes.

* Slipping

  Slip when slope can't be climbed.

  While slipping player cannot move horizontally, it's forced down slope.

* WallStick

  Stick to walls, and perform wall-jumps.

* Push

  Push objects (Box)

  *NOTE*: Require CharacterActionGroundMovement


### Input

### DefaultInput

Keyboard and CnControls.

### AIInput

Fake input used by AI to perform actions.
This make very easy to code AI because you just need to think in key press/up,
and configure the AI the same way you main character works.