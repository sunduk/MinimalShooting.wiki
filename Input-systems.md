In this chapter you will learn.
- How to implement a keyboard controller
- How to implement a virtual joystick controller
- How to implement a touch and drag controller

## Keyboard controller

![](https://user-images.githubusercontent.com/438767/87944170-02fc6c80-cada-11ea-9ad0-e1a4f37e8d2f.png)

Open the ControllerUI object of the PlayScene hierarchy. There are four game objects, each objects implement their own feature.
At first, we'll look at the keyboard controller.

```c#
public class KeyboardController : MonoBehaviour
{
    private Vector3 _inputVector;
    public Vector3 InputVector
    {
        get
        {
            return _inputVector;
        }
    }


    void Update()
    {
        float h = Input.GetAxisRaw("Horizontal");
        float v = Input.GetAxisRaw("Vertical");

        this._inputVector = new Vector3(h, 0.0f, v);
    }
}
```

This is the source code for the keyboard controller.

The _inputVector contains the information which keyboard has been pressed.
Left and right are stored at x and up and down at z.

Look at the Update method. The first two lines are code that gets keyboard input from the engine.
The third line of code convert the keyboard status to Vector3 type. As the result, we can get the keyboard status from the variable.

You can use Input.GetAxis method instead of Input.GetAxisRaw method. The two methods are little different. The first one returns the value 0 to 1. Increases from 0 to 1 by the amount of time you press and hold the keyboard.

The second method returns 0 or 1. It just determines whether you pressed it or not. We used the second method here because we need only 0 or 1. If you want an accelerated movement, the first method is also a good choice.


## Virtual joystick controller

![](https://user-images.githubusercontent.com/438767/87947913-fcbcbf00-cade-11ea-906c-fb52ca80b5f3.png)

The joystick controller is configured like this. Scripts that implement the joystick function itself and sticks that move with input from the user exists.


![](https://user-images.githubusercontent.com/438767/87948447-a8fea580-cadf-11ea-82a5-592065e041af.png)

There are four variables on the inspector.
- Canvas : The Canvas object to render UI on the screen.
- Joystick Type : Fixed / Floating
- Image Bg : The background image of this joystick.
- Image Joystick : The knob image of this joystick.

In the Unity engine, the Canvas object is the top object of the ui element. Every UI element have their own Canvas object to render on the screen. You can create multiple Canvas objects, but creating too many of it is not good for performance or management.

There are two types of joystick. The first one is the Fixed type that game user cannot move its position. The second one is the Floating type. It is a form that can be moved and operated by the user.

![](https://user-images.githubusercontent.com/438767/87950779-b23d4180-cae2-11ea-9807-fda83d4e3d41.png)


The virtual joystick is implemented by processing three UI events. The OnPinterDown method is called when a finger is placed on the screen.
Then the OnDrag method is called when a finger is moving on the screen. Finally, the OnPointerUp method is called when it is off from the screen.

I have found useful source code to implement it. Here is the Github link. https://github.com/maydinunlu/virtual-joystick-unity

(Thanks to maydinunlu)

Most of the code is about transforming UI coordinates. It seems a little difficult to understand at once. In fact, I couldn't clearly understand of how it works. But I added the feature that that can be floating it and had modified it a little bug. Although, the UGUI variable names are unfamiliar to me but its logic work-flow was easy to understand.

(Horizontal controller is almost the same. So, I'll skip it without explaining it.)


## Touch and Drag controller
I think this input system is the most interested thing of all. It has been using on mobile shooting game for a long time. This object is configured like this.

![](https://user-images.githubusercontent.com/438767/88070542-c306b980-cbad-11ea-852a-5e9b49c6d569.png)

The Point object follows the movement of the finger. You can see the blue circle image above. The Image component of the TouchDragController object defines the area where the finger can move. So, it has nothing to render. You can also hide the blue circle by disable the Point game object. But it still works well. Because it's just for showing.

This code is similarities with joystick codes. This controller handles three UI events that I mentioned above.


## Connect the input systems with the player
Let's combine all together. All these input systems have the variable InputVector. As you had seen above, it contains the information which direction to be moved our player. We have to send the information to the player to move. Let's hop into the code.

### GameControllerSetting
To send the InputVector to the player object, they have to know each other. The player object should get the reference of each controller, or controllers should get the reference of the player object. If they didn't know each other, they need an another object to transmit the data. I have implemented it by using an another object. It's name is GameControllerSetting.

The GameControllerSetting is a singleton object that can be access everywhere. It contains references of each controller. The player object would access it to get the InputVector of controllers.

```c#
public class GameControllerSetting : SingletonMonobehaviour<GameControllerSetting>
{
    [Header("Controller")]
    public ControllerType controllerType;


    //--------------------------------------
    // Joystick.
    [Header("----- Joystick -----")]
    public VirtualJoystick joystick;

    // If this variable is false, the player always look at front direction.
    public bool lookAtByDirection = true;
    // It is activated when lookAtByDirection sets true.
    public float turnSpeed = 7.0f;
    //--------------------------------------


    //--------------------------------------
    // Horizontal Drag.
    [Header("----- Horizontal Drag -----")]
    public HorizontalDragArea horizonJoystick;

    // The speed will be ignored when this variable is true.
    public bool allowTeleport = false;
    //--------------------------------------


    //--------------------------------------
    // Touch And Drag.
    [Header("----- Touch And Drag -----")]
    public TouchDragController touchDragController;
    public bool onlyXMovement;
    //--------------------------------------


    //--------------------------------------
    // Keyboard control.
    [Header("----- Keyboard -----")]
    public KeyboardController keyboardController;
    //--------------------------------------
}
```

## Conclusion
We've got finished to learn the input systems of this project. These systems are fit on mobile platforms, also it will be useful on PC platform during development process. Next chapter we'll get into the battle systems. It'll be very interesting. Let's go.