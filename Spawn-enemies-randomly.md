In this chapter, you will learn.
- How to spawn the enemies randomly.

## EnemySpawner
![image](https://user-images.githubusercontent.com/438767/89092633-56ca5800-d3ee-11ea-9d30-eacdf27a4c33.png)

Let's hop into the code directly.
```c#
IEnumerator SpawnLoop()
{
    // Wait for seconds before start.
    if (this.startDelay > 0.0f)
    {
        yield return new WaitForSeconds(this.startDelay);
    }

    while (true)
    {
        RunWave();

        // Wait for the next wave.
        float interval = Random.Range(this.intervalMin, this.intervalMax);
        yield return new WaitForSeconds(interval);
    }
}
```
This method goes around an infinite loop to create enemies.

```c#
void RunWave()
{
    // It determines how many enemies to be spawned on this wave.
    int count = Random.Range(this.countMin, this.countMax + 1);
    for (int i = 0; i < count; ++i)
    {
        // Pick one enemy prefab randomly.
        int enemyIndex = Random.Range(0, this.prefabEnemies.Length);

        // Instantiate it.
        Enemy enemy = GameObject.Instantiate(this.prefabEnemies[enemyIndex], transform, false);

        // Set its position.
        enemy.transform.position = GetRandomPosition();
        enemy.Wakeup();
    }
}
```
This method is the main feature of this class. You can see the comments on each line of code.

```c#
Vector3 GetRandomPosition()
{
    float x = Random.Range(-this.spawnArea.x, this.spawnArea.x);
    float y = Random.Range(-this.spawnArea.y, this.spawnArea.y);
    float z = Random.Range(-this.spawnArea.z, this.spawnArea.z);

    return transform.position + new Vector3(x, y, z);
}
```
The _GetRandomPosition_ method calculates the random position to be spawned. You might already know the _Random.Range_ method.


```c#
private void OnDrawGizmos()
{
    Vector3 leftTop = transform.position + new Vector3(-this.spawnArea.x, this.spawnArea.y, this.spawnArea.z);
    Vector3 rightTop = transform.position + new Vector3(this.spawnArea.x, this.spawnArea.y, this.spawnArea.z);
    Vector3 leftBottom = transform.position + new Vector3(-this.spawnArea.x, this.spawnArea.y, -this.spawnArea.z);
    Vector3 rightBottom = transform.position + new Vector3(this.spawnArea.x, this.spawnArea.y, -this.spawnArea.z);

    Gizmos.color = Color.red;
    Gizmos.DrawLine(leftTop, rightTop);
    Gizmos.DrawLine(rightTop, rightBottom);
    Gizmos.DrawLine(rightBottom, leftBottom);
    Gizmos.DrawLine(leftBottom, leftTop);
}
```

This method draws a rectangle on the Scene view.

![image](https://user-images.githubusercontent.com/438767/89092614-34d0d580-d3ee-11ea-8d92-0fd87ddd103f.png)

## Conclusion
Next, we will learn about the movement of an enemy. Let's go.
