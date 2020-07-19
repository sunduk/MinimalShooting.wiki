Most of games have their own player character. You can move it by keyboard or mouse on PC game, touch system on mobile platform.
Even if you plan to make for mobile platform only, you should implement the keyboard controller while developing.

In this chapter you will learn.
- The Player GameObject structure.
- How to move a player character using various input systems.

# The Player GameObject
As you know, a GameObject is an single object that can be running in Unity engine. If you want to see something on the scene you should make a GameObject first. You can attach components to it. Then you will get your character to be shown on the screen.
The GameObject is very important at the game programming in Unity. You can attach many other components to it. As you launch the game, Unity engine executes the each components of the GameObject. It's like a composition of classes to make various features.

Launch the Unity editor and double click the **PlayScene** file in _MinimalShooting/Scenes_ folder.

You can see the Player GameObject in the scene hierarchy.

![](https://user-images.githubusercontent.com/438767/87870757-10382f00-c9e6-11ea-9b21-73235d01da35.png)

This GameObject has many components. Transform, Rigidbody, Player, SimpleMovmenet. A component means a class. So, I can say that there are many classes attached to the Player GameObject.

Open the SimpleMovmenet class by double click it. It's over a hundred lines of codes, it's not a small but don't worry I will explain it step by step.

Let's look into an Update method. It works very simple, just call the Movement method.

```c#
void Update()
{
    Movement();
}
```

In the Movement method, we can see four types of controller supported. Each controller types have their own method to implement it. The last line we call CalmpBoundary method. It prevents the player go outside of the screen.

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
    // Make the speed same for each direction straight and diagonal.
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

There are no functions that you expected. Where is it? What is GameControllerSetting? In the very very small project you can write the codes into single class. But as the project bigger it gives you a hell of the structure. It gives you a lot of strange bugs also. The SimpleMovement class only implement about the movement of player. The receive of the input device is not a role of it. I thought it would be better if the input function was in another class. The GameController and UI system implement it, and the SimpleMovement class simply takes  the entered value.

This is called Separation of Concerns. You can google it to get more information. It's a very big subject to deal with here. 

Look at the first line of code.
```c#
Vector3 input = Vector3.ClampMagnitude(GameControllerSetting.Instance.keyboardController.InputVector, 1.0f);
```

GameControllerSetting.Instance.keyboardController.InputVector means that the input variables from the keyboard. If the user pressed WASD or arrow keys 
the InputVector will convert the entered value to the Vector3. We need only two values of it, because we plan to make a top view style game. So, we use only x and z value. The y value is always zero, ignore it.

Someone asked me that why you use x and z value instead of x and y. I prefer to work in XZ plane. It is more suitable in 3d game engine. If you plan to change it to 3d view someday, this system will be much easier to work on.

Vector3.ClampMagnitude(..., 1.0f) function ensures that the vector size does not exceed 1. In some top-view shooting games, diagonal movement is faster than straight line speeds.

If you pressed a right arrow key, the InputVector like this.

```c#
InputVector = (1, 0, 0)
```

If you pressed a right and a up arrow key at the same time, then the InputVector looks like this.

```c#
InputVector = (1, 0, 1)
```

Because of the vector size of this is bigger than the above one, the result is faster than the straight line movement. That's why we have to clamp the size of the InputVector to 1. If you prefer different speed each case, use the InputVector as it is.

```c#
Vector3 velocity = input * this.keyboardMovementSpeed;
transform.position += Time.deltaTime * velocity;
```

Next lines are easy. It calculates the velocity and apply it to the transform.
