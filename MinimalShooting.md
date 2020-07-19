Welcome to the MinimalShooting wiki!

This document has some detailed information about the MinimalShooting source code.

If you have learned the basic grammar of C# and Unity but you can't make a game, then this project would be a good starting point to achieve it.

Required knowledge
- Basic C# grammar
- Basic Unity usage
- Basic understanding of GameObject in Unity engine
- Basic understanding of UGUI system in Unity engine

Development environment
- Unity 2019.3.15f1 Personal
- Visual studio or any other code editor

# Table of contents
- [Project overview](#project-overview)
- Player movement
- Implement weapon systems
- Spawn enemies randomly
- Enemy movement
- Collision detection
- Restart the game
- Congratulation!

# Project overview
This is a small game that made using Unity. You can move a player character, shoot to the enemies like other space-shooter games.
Even if you have learned C# grammar, it is very difficult to make a game.

In this project there are some basic skills about game programming.
- How to move player by keyboard or touch system.
- How to shoot the bullet.
- How to move enemies automatically. When do they appear? When do they disappear?
- How to determine the game is over?

This project is very small but you will get the basic work flow of the game programming.

Let's start!


# Player movement
Most of games have their own player character. You can move it by keyboard or mouse on PC game, touch system on mobile platform.
Even if you plan to make for mobile platform only, you should implement the keyboard controller while developing.

In this chapter you will learn.
- The Player GameObject structure.
- How to move a player character using various input systems.

## The Player GameObject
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

### Keyboard movement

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

There are no functions that you expected. Where is it? What is GameControllerSetting? In the very very small project you can write the code into Player class. But as the project bigger it gives you a hell of the structure. It gives you a lot of strange bugs also. The SimpleMovement class only implement about the movement of player. The receive of the input device is not a role of it. I thought it would be better if the input function was in another class. The GameController and UI system implement it, and the SimpleMovement class simply takes  the entered value.

This is called Separation of Concerns. You can google it to get more information. It's a very big subject to deal with here. 
