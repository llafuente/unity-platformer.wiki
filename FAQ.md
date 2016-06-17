### Compilation errors

See [External libraries](#external-libraries)
Just disable some `#def`

### I see some null access at the begining.

`Setup` prefab is mandatory. Did you forget it?

If you dont use our project settings, most probably caused by
`UpdateManager` being initialized after other scripts.

See <a href="#execution-order">Usage - Execution Order</a> for instructions.

### Moving platforms

Moving platforms use Raycast to detect passengers. If the moving platform is big, you need to increase the ray count to a number big enough that the minimum width of the player could be covered anytime.

If the character is not moving while above a MovingPlatform check
* MovingPlatform.skinWidth > Character.skinWidth
* Check the passenger mask contain the Character layer.
* You have enough rays