Welcome to the MinimalShooting wiki!

This document has some detailed information about the MinimalShooting source code.

If you have learned the basic grammar of C# but you can't make a game, then this project would be a good starting point to achieve it.

Required knowledge
- Basic C# grammar
- Basic Unity usage
- Basic understanding of GameObject in Unity engine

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
- Make a player GameObject
- How to move a player character using various input systems.

## The Player GameObject
As you know, a GameObject is an single object that can be running in Unity engine. If you want to see something on the scene you should make a GameObject first. You can attach components to it. Then you will get your character to be shown on the screen.
The GameObject is very important at the game programming in Unity. You can attach many other components to it. As you launch the game, Unity engine executes the each components of the GameObject. It's like a composition of classes to make various features.

Launch the Unity editor and double click the **PlayScene** file in _MinimalShooting/Scenes_ folder.

You can see the Player GameObject in the scene hierarchy.
