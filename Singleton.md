## Summary

`Singleton<T>` is an abstract class used to implement the Singleton pattern. Singleton ensures that a class has only one instance during the application's lifecycle, providing a global point of access to this instance.


## Remarks

The Singleton pattern is a popular design pattern with many use cases. It is beneficial when exactly one object is needed to coordinate actions across the system. For example, an object that represents the preferences of a user or system settings would be best implemented as a Singleton.

The `Singleton<T>` class has an `Instance` property that provides access to the single instance of the class and an `Init` method, which should be overridden to provide custom initialization logic.

## Methods

### protected abstract void `Init()`;

The `Init` method is an abstract method, intended to be overridden by the concrete Singleton classes. The method is automatically called once during the creation of the Singleton instance.

This method is where one-time setup code should be placed. It's useful for any initializations that need to happen once and stay the same throughout the lifetime of the instance.

## Properties

### public static T `Instance`

Returns the single instance of the `Singleton<T>`. If the instance has not been created yet, it will instantiate a new one and call the `Init` method before returning it. The `Instance` property is static, meaning it can be accessed without creating an object of the Singleton class.

## Example

Here's an example of how to use the `Singleton<T>` class to create a `GameManager` Singleton that initializes the game state:

```csharp
public class GameManager : Singleton<GameManager>
{
    private int score;

    protected override void Init()
    {
        score = 0;
        // More game state setup here...
    }

    public void IncreaseScore(int amount)
    {
        score += amount;
    }
}
```

In this example, `GameManager.Instance` can be accessed from any other part of the game to manage the game's state.

