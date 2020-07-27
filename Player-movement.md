Most of the games have their player character. You can move it by keyboard or mouse on the PC game, touch system on the mobile platform.
Even if you plan to make for the mobile platform only, you should implement the keyboard controller while developing.

In this chapter, you will learn.
- The Player GameObject structure.
- How to move a player character using various input systems.

## The Player GameObject
As you know, a GameObject is a single object that can be run in the Unity engine. If you want to see something on the scene you should make a GameObject first. You can attach components to it. Then you will get your character to be shown on the screen.
The GameObject is very important to the game programming in Unity. You can attach many other components to it. As you launch the game, the Unity engine executes each component of the GameObject. It's like a composition of classes to make various features.

Open the project and double click the **PlayScene** file in _MinimalShooting/Scenes_ folder.

You can see the Player GameObject in the scene hierarchy.

![](https://user-images.githubusercontent.com/438767/87870757-10382f00-c9e6-11ea-9b21-73235d01da35.png)

This GameObject has many components. Transform, Rigidbody, Player, SimpleMovmenet. A component means a class. So, I can say that there are many classes attached to the Player GameObject.

Open the SimpleMovmenet class by double click it. It's over a hundred lines of codes, it's not a small but don't worry I will explain it step by step.

Let's look into an Update method. It works very simply, just call the Movement method.

```c#
void Update()
{
    Movement();
}
```

In the Movement method, we can see four types of controllers are supported. Each controller type has its implementation. The last line we call CalmpBoundary method. It prevents the player goes outside of the screen.

```c#
void Movement()
{
    switch (GameControllerSetting.Instance.controllerType)
    {
        case ControllerType.Keyboard:
            KeyboardMovement();
            break;

        case ControllerType.VirtualJoystick:
            JoystickMovement();
            break;

        case ControllerType.VirtualJoystickHorizontal:
            HorizontalJoystickMovement();
            break;

        case ControllerType.TouchAndDrag:
            TouchAndDragMovement();
            break;
    }

    ClampBoundary();
}
```

Now, let's hop into each movement features.

## Keyboard movement

```c#
void KeyboardMovement()
{
    // Make the speed the same for each direction straight and diagonal.
    Vector3 input = Vector3.ClampMagnitude(GameControllerSetting.Instance.keyboardController.InputVector, 1.0f);
    Vector3 velocity = input * this.keyboardMovementSpeed;
    transform.position += Time.deltaTime * velocity;
}
```

This is the keyboard movement method. You might expect some codes like this.

```c#
Input.GetKeyDown(KeyCode.Up);
or
Input.GetAsix(...)
```

There are no functions that you expected. Where is it? What is GameControllerSetting? In a very very small project, you can write the codes into a single class. But as the project bigger it gives you a hell of the structure. It gives you a lot of strange bugs also. The SimpleMovement class only implements the movement of the player. The recipient of the input from a device is not a role of it. I thought it would be better if the input functions were in another class. The GameController and UI system implement it, and the SimpleMovement class simply takes the entered value.

This is called Separation of Concerns. You can google it to get more information. It's a very big subject to deal with here. 

Look at the first line of code.
```c#
Vector3 input = Vector3.ClampMagnitude(GameControllerSetting.Instance.keyboardController.InputVector, 1.0f);
```

_GameControllerSetting.Instance.keyboardController.InputVector_ means that the input variable from the keyboard. If the user pressed WASD or arrow keys, 
the InputVector will convert the entered value to the Vector3. We need only two values of it because we plan to make a top view style game. So, we use only x and z values. The y value is always zero, ignore it.

Someone asked me that why you use x and z value instead of x and y. I prefer to work in the XZ plane. It is more suitable for a 3d game engine. If you plan to change it to 3d view someday, this system will be much easier to work on.

Vector3.ClampMagnitude(..., 1.0f) function ensures that the vector size does not exceed 1. In some top-view shooting games, diagonal movement is faster than straight-line speeds.

If you pressed a right arrow key, the InputVector like this.

```c#
InputVector = (1, 0, 0)
```

If you pressed a right and an up arrow key at the same time, then the InputVector looks like this.

```c#
InputVector = (1, 0, 1)
```

Because of the vector size of this is bigger than the above one, the result is faster than the straight-line movement. That's why we have to clamp the size of the InputVector to 1. If you prefer different speeds in each case, use the InputVector as it is.

```c#
Vector3 velocity = input * this.keyboardMovementSpeed;
transform.position += Time.deltaTime * velocity;
```

The next lines are easy. It calculates the velocity and applies it to the transform.


## Virtual joystick movement
The JoystickMovement method implements movement by a virtual joystick on the game screen.

![](https://user-images.githubusercontent.com/438767/87873746-dfb0bf00-c9fe-11ea-8914-676fb39fcba2.gif)

You've probably seen it a lot in other mobile games.

```c#
void JoystickMovement()
{
    Vector3 velocity = GameControllerSetting.Instance.joystick.InputVector * this.joystickMovementSpeed;
    transform.position = transform.position + Time.deltaTime * velocity;

    if (GameControllerSetting.Instance.lookAtByDirection)
    {
        if (velocity.magnitude > 0)
        {
            Quaternion to = Quaternion.LookRotation(velocity.normalized);
            transform.localRotation = Quaternion.Slerp(transform.localRotation, to, Time.deltaTime * GameControllerSetting.Instance.turnSpeed);
        }
    }
}
```

The joystick input processing is simple. If you move the joystick, the value will go straight to the InputVector, so you only need to multiply the speed. See the next line the variable lookAtByDirection. It causes the player to rotate around the direction the joystick moves like this.

![](https://user-images.githubusercontent.com/438767/87873994-1daee280-ca01-11ea-85a2-7b4ff9cc23a1.gif)

This should only work when there is the movement of the joystick, so check the magnitude. The next code calculates the rotation where the player should look at. Finally, we call Quaternion.Slerp to rotate in the direction we want. Slerp means Spherical Linear Interpolation. It's a very big subject to deal with here. I don't understand perfectly about it either, but I just have been using it to rotate something.

Interpolation means calculating the value of between A and B. It is used for game programming a lot, such as character movements, visual effects, moving cameras, and so on. I only know the spherical means that using a spherical instead of a line to interpolate it. Sorry for my fool explanation.


## TouchAndDrag movement

![](https://user-images.githubusercontent.com/438767/87874389-6b791a00-ca04-11ea-8741-6f354f5146cd.gif)

TouchAndDrag system is very useful for the mobile device.

```c#
void TouchAndDragMovement()
{
    if (GameControllerSetting.Instance.touchDragController.touchState == TouchDragController.TouchState.PointerDown)
    {
        Vector3 touchPosition = GameControllerSetting.Instance.touchDragController.touchPosition;
        Vector3 myPosition = transform.position;
        myPosition.y = 0;

        this.firstTouchDistance = (myPosition - touchPosition);
    }
    else if (GameControllerSetting.Instance.touchDragController.touchState == TouchDragController.TouchState.PointerDrag)
    {
        Vector3 input = GameControllerSetting.Instance.touchDragController.InputVector;
        Vector3 myPosition = transform.position;
        Vector3 newPosition = input + this.firstTouchDistance;

        if (GameControllerSetting.Instance.onlyXMovement)
        {
            newPosition.z = myPosition.z;
        }
        transform.position = newPosition;
    }
}
```

The code looks a bit complicated, but the principle is simple. Remember the position when you start the touch and move the player when you drag.

Find the distance between the touch position and the player from the PointerDown state. Then add the distance from the drag position in the PointerDrag state to calculate the new coordinate. It's not difficult if you just know how to add vectors. If you don't know how to add vectors, it's a very easy concept, so make sure to learn it through Google Search. It will be very useful for game programming.

_If you can read Korean text, it will be helpful to understand it if you see the lecture by mine below._

_[The basic math for 3d game programming](https://lee-seokhyun.gitbook.io/workspace/client/easy-mathematics/3d)_

The next statement implements movement limitations. If you want to move the player only horizontally, make onlyXMovement true. Then only the x-value is used, and the z-value uses the value currently owned by the player, so it will only move left and right. I'm not sure whether this is a useful feature or not. I put it in because I think I might use it someday.


## Horizontally joystick movement

This movement type is almost the same as the TouchAndDrag movement type. One difference is that this type only moves left and right. As you saw above, this feature is also included in the TouchAndDrag type. The TouchAndDrag moves based on the touched position, but this type is different from that it immediately moves to the touched position. Alternatively, you can move smoothly there.

![](https://user-images.githubusercontent.com/438767/87875524-ac752c80-ca0c-11ea-9ef9-2ab51c869646.gif)

```c#
void HorizontalJoystickMovement()
{
    Vector3 targetPosition = GameControllerSetting.Instance.horizonJoystick.InputVector;
    Vector3 myPosition = transform.position;

    targetPosition.y = myPosition.y;
    targetPosition.z = myPosition.z;

    if (GameControllerSetting.Instance.allowTeleport)
    {
        myPosition.x = targetPosition.x;
        transform.position = myPosition;
    }
    else
    {
        Vector3 velocity = Vector3.zero;

        if ((targetPosition - myPosition).magnitude < 0.1f)
        {
            velocity = Vector3.zero;
        }
        else
        {
            velocity = (targetPosition - myPosition).normalized * this.joystickMovementSpeed;
        }

        if (GameControllerSetting.Instance.horizonJoystick.isStop)
        {
            velocity = Vector3.zero;
        }

        transform.position = transform.position + Time.deltaTime * velocity;
    }
}
```

If the allowTeleport sets true, the player moves immediately to the current touched position. It's very easy to understand because you just have to put the target position in place.

The next code block shows how to move to the touched position smoothly. Obtain a velocity vector to move to the touched position. Then move by the velocity. 

But what does this code mean?

```c#
if ((targetPosition - myPosition).magnitude < 0.1f)
{
    velocity = Vector3.zero;
}
```

This code prevents tremors when the movement is very small. As the touched position and the player's position become very close, the player will be quickly moving back and forth from side to side. This is even worse on mobile devices. So when it happens, set the velocity to zero, so it doesn't move.

The next code block shows how to calculate the velocity.

```c#
else
{
    velocity = (targetPosition - myPosition).normalized * this.joystickMovementSpeed;
}
```

The velocity is calculated by multiplying direction and speed.

```c#
if (GameControllerSetting.Instance.horizonJoystick.isStop)
{
    velocity = Vector3.zero;
}
```

This is the code to stop moving when you release your fingers from the screen. I'll explain how to detect it in the _Input system_ chapter.

```c#
transform.position = transform.position + Time.deltaTime * velocity;
```

The final line! It's the same as other implementation.


## Clamp boundary
This is the last code of the Movement method.

```c#
void ClampBoundary()
{
    Vector3 pos = transform.position;
    pos.x = Mathf.Clamp(pos.x, -5.0f, 5.0f);
    pos.z = Mathf.Clamp(pos.z, -9.5f, 9.5f);
    transform.position = pos;
}
```

If without this, the player will go outside of the screen.

## Conclusion
In this chapter, we looked at the movement of the player. Next, we'll learn how to make an input system using UGUI and how to link it to the player.