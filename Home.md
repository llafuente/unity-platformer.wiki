Moving platforms use Raycast to detect passengers. If the moving platform is big, you need to increase the ray count to a number big enough that the minimum width of the player could be covered anytime.

If the character is not moving while above a MovingPlatform check
* MovingPlatform.skinWidth > Character.skinWidth
* Check the passenger mask contain the Character layer.
* You have enough rays