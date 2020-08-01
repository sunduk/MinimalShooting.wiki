In this chapter, you will learn.
- How to detect collisions

## Collision between bullets and enemies
![image](https://user-images.githubusercontent.com/438767/89093480-c98b0180-d3f5-11ea-9339-c9d13e71ccee.png)

Open one enemy prefab in the above path. Double click it or press the Enter key.

![image](https://user-images.githubusercontent.com/438767/89093578-b88ec000-d3f6-11ea-9dc2-33d0ce5a4c21.png)

There is a _BoxCollider_ component in the Cube object. Because we will use the _OnTriggerEnter_ method, make sure that the _IsTrigger_ variable is checked.

The EnemyClision component is immediately below.

```c#
/// <summary>
/// EnemyCollision
/// This class implements collision between enemies and player's bullets.
/// </summary>
public class EnemyCollision : MonoBehaviour
{
    private void OnTriggerEnter(Collider other)
    {
        if (other.CompareTag("PlayerBullet"))
        {
            OnDamage(other.transform.position);

            // Destroy bullet.
            Destroy(other.gameObject);
        }
    }


    void OnDamage(Vector3 collisionPoint)
    {
        GetComponentInParent<Enemy>().OnDamage(collisionPoint);
    }
}
```

The _OnTriggerEnter_ method to be called when the enemy has collided the bullet of a player. It is called automatically by the Engine.

The _other_ parameter of this method means a bullet object because this class is attached to an Enemy object. You should compare the tag for the object provided through the parameter. Depending on the implementation, It could be a different object instead of the bullet.

If the object has _PlayerBullet_ tag, it executes the _OnDamage_ method to attack to the enemy. Let's look into the _Enemy_ class.

```c#
/// <summary>
/// When the enemy gets damaged.
/// </summary>
/// <param name="collisionPoint"></param>
public void OnDamage(Vector3 collisionPoint)
{
    // Knockback.
    //Vector3 pos = transform.position;
    //pos.z += 0.2f;
    //transform.position = pos;

    // Instantiate the damage effect.
    GameObject.Instantiate(this.prefabDamage, collisionPoint, Quaternion.identity);

    // Blink the object.
    if (GetComponentInChildren<MaterialChanger>() != null)
    {
        GetComponentInChildren<MaterialChanger>().enabled = true;
    }

    // Decrease current hp.
    --this.currentHp;

    // If the current hp is less than zero, it will be destroyed.
    if (this.currentHp <= 0.0f)
    {
        DestroyNow();
    }
}
```

If you want to Knockback, remove the three comments at the first.


## Collision between enemies and the player

![image](https://user-images.githubusercontent.com/438767/89093936-9b0f2580-d3f9-11ea-968f-125efed35a31.png)

```c#
/// <summary>
/// PlayerCollision
/// This class implements collision between enemies and player.
/// </summary>
public class PlayerCollision : MonoBehaviour
{
    private void OnTriggerEnter(Collider other)
    {
        if (other.CompareTag("EnemyBullet"))
        {
            OnDamage(other.transform.position);

            // Destroy the bullet.
            Destroy(other.gameObject);
        }
        else if (other.CompareTag("Enemy"))
        {
            OnDamage(other.transform.position);

            // Destroy the enemy.
            other.GetComponentInParent<Enemy>().DestroyNow();
        }
    }


    void OnDamage(Vector3 collisionPoint)
    {
        GetComponentInParent<Player>().DestroyNow();
    }
}
```

This code is almost the same as the code of the EnemyCollision.


## Conclusion

