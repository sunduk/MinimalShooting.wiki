In this chapter, you will learn.
- How to move the enemies automatically.

## Move automatically
Let's hop into the source code of the Enemy class.

```c#
void Update()
{
    MoveByType();
    ...
    ...
    CheckArea();
}
```
The _MoveByType_ method moves this enemy by its own movement type.

The _CheckArea_ method removes this game object when the enemy is out of the screen area.


```c#
/// <summary>
/// Move the transform by its movement type.
/// </summary>
void MoveByType()
{
    // The velocity is always 'current direction * speed'
    Vector3 velocity = this.direction * this.speed;

    switch (this.movementType)
    {
        case MovementType.Straight:
            {
                // Simple, move straight.
                transform.position += Time.deltaTime * velocity;
            }
            break;

        case MovementType.Zigzag:
            {
                // Move by velocity.
                transform.position += Time.deltaTime * velocity;

                Vector3 pos = transform.position;

                // How fast turn it can be.
                float rate = 3.0f;

                // Calculate x variable to move zigzag.
                float x = Mathf.Cos(Time.time * rate);

                // Cos returns -1 ~ +1, so we should multiply a radius to get the final position.
                float radius = 3.0f;
                pos.x = x * radius;

                // Apply it. x variable from Cos, other variables from the velocity.
                transform.position = pos;
            }
            break;

        case MovementType.ToPlayer:
            {
                // The velocity already sets to the player, so it is the same as the Straight formula.
                transform.position += Time.deltaTime * velocity;
            }
            break;

        case MovementType.Circle:
            {
                // Radius.
                float radius = 2.5f;

                // How fast turn it can be.
                float rate = 4.0f;
                float z = Mathf.Sin(Time.time * rate) * radius;
                float x = Mathf.Cos(Time.time * rate) * radius;
                Vector3 localCirclePosition = new Vector3(x, 0, z);

                // Calculate the body position to move down.
                this.hiddenPosition += Time.deltaTime * velocity;

                // The final position is combined with two vectors.
                // One is its own position.
                // Another is the circle position.
                transform.position = this.hiddenPosition + localCirclePosition;
            }
            break;
    }
}
```

This method moves the enemy by its movement type. There are four types of movement.

- Straight: Moves along the straight line.
- Zigzag: Moves by zigzag pattern.
- ToPlayer: Moves to the player.
- Circle: Moves as a circle.

If you have no understanding of the Trigonometry function, you would be a little difficult about this code. It is often used to calculate the position of an object. In general, the _Cos_ function returns the x position of an object. The _Sin_ function returns the y position of an object. (In this code, I had used for z position instead of y position.)


```c#
void CheckArea()
{
    // It is destroy when position is over.
    if (transform.position.z >= 20.0f ||
        transform.position.z <= -20.0f ||
        transform.position.x >= 7.0f ||
        transform.position.x <= -7.0f)
    {
        Destroy(gameObject);
    }
}
```
This method removes the object if it is outside of a screen area.

## Conclusion
Next, we will learn about collision detection. Let's go.
