The `MonoSingleton<T>` class is a MonoBehaviour abstract class. It is a generic singleton implementation for MonoBehaviour objects in Unity. It's designed to allow easy singleton-like access to a MonoBehaviour.

## Summary

A Singleton MonoBehaviour (MonoSingleton) provides a globally accessible instance that is created automatically and managed by Unity's lifecycle. This singleton implementation ensures that only one instance of a type exists and allows for easy access to that instance. Furthermore, it ensures that the singleton instance persists across scenes unless specified otherwise.

## Properties

### protected virtual bool `DoNotDestroyOnLoad`

Override this property to set whether this singleton should be destroyed when a new scene is loaded.

### public static bool `ApplicationQuitting`

A flag set to true when the application is quitting. Used to avoid creating new instances.

### public static T `Instance`

Gets the instance of the singleton. Creates a new GameObject and adds the singleton instance as a component if it wasn't previously set.



## Methods

### protected abstract void  `Init()`

This method is called when the Singleton instance is created. Override it to add initialization logic.

### protected bool `SetInstanceIfNull(T instance)`

Sets the Instance if it was null. Returns whether the Instance was set. The method also calls `Init()` and if `DoNotDestroyOnLoad` is true, prevents the gameObject from being destroyed when loading a new scene.


### protected void `SetInstance(T instance)`

Sets the Instance regardless if it was previously set or not. Similar to `SetInstanceIfNull(T instance)`, but does not check if Instance was already set. The method also calls `Init()` and if `DoNotDestroyOnLoad` is true, prevents the gameObject from being destroyed when loading a new scene.

### protected virtual void `OnApplicationQuit()`

Sets `ApplicationQuitting` to true when the application is quitting.

## Use Case Examples

Suppose we are developing a game and we have a GameManager class that maintains the game's state and offers functions for game progress. This GameManager should be accessible from various points in our code and persist across different scenes.

```csharp
public class GameManager : MonoSingleton<GameManager> {

    private int score;

    protected override void Init() {
        score = 0;
    }

    public void IncrementScore(int increment) {
        score += increment;
    }

    public int GetScore() {
        return score;
    }
}
```

In another class or scene, we can access the GameManager and its properties and methods as follows:

```csharp
public class ScoreController : MonoBehaviour
{
    public void UpdateScore(int increment) {
        GameManager.Instance.IncrementScore(increment);
    }

    public void DisplayScore() {
        Debug.Log($"Current Score: {GameManager.Instance.GetScore()}");
    }
}
```

In this example, we are leveraging the singleton nature of our GameManager. No matter where or when we call `GameManager.Instance`, we're accessing the same GameManager instance throughout our game.

A different case can be when we want a specific `GameManager` in the initial scene with specific values. In another testing scene, we may not care about those initial values so it's fine to use the `GameManager` that gets generated with default values. We can ensure that the instance with the specific values only gets created once and no new instances are created in the test scene by using `SetInstanceIfNull(this)` in the `Awake()` method:

```csharp
public class GameManager : MonoSingleton<GameManager> {

    private int score;

    protected override void Init() {
        score = 0;
    }

    private void Awake() {
        SetInstanceIfNull(this);
    }

    public void IncrementScore(int increment) {
        score += increment;
    }

    public int GetScore() {
        return score;
    }
}
```

Here, `SetInstanceIfNull(this)` ensures that this specific `GameManager` only becomes the singleton instance if no other instance has been set. This way, we can control the initialization of our `MonoSingleton` instances more granely.

