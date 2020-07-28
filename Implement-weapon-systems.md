In this chapter, you will learn.
- How to implement weapon systems.

## Weapons and Bullets
This is the first chapter of battle systems. Let's first look at the structure of the weapon system object and see how bullets and weapons scripts work together. Open the weapons object at the bottom of the Player object. You can see the four-game objects Weapon01, Weapon02, Weapon03, and Weapon04.

![](https://user-images.githubusercontent.com/438767/88558736-e5457f00-d066-11ea-8c05-4a3017433dec.png)

### Weapons
Each object implements its weapons. Usually, one is activated, but if you want to operate several at the same time, you can activate that much. The weapon systems fire bullets by their feature. Below is the property of it.

```c#
// weapon properties.
```

This weapon class defines the performance of it.
- Where to shot.
- How fast it can be shot.
- How many bullets to be fired at once.
- The power of bullets.

You can make various weapons to modify the above properties through the inspector.

//TDOO: weapons code.

### Bullets
Normal bullets move one direction after they had fired. If it is a missile then it will follow the target automatically. We plan to implement these two types of movements.

//TODO: normal type.

//TODO: missile type.


## Activate weapons

## Conclusion
The weapon systems are an essential part of most of the shooting games. This is the very basic implementation but you might develop more powerful weapons based on this code. Next, we will learn about our enemies. Let's go.
