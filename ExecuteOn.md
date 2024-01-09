`ExecuteOn` is a versatile Component that simplifies the execution of events at different stages of a GameObject's lifecycle. It's designed to offer flexibility and ease of use in triggering UnityEvents based on common MonoBehaviour callbacks like Awake, Start, Enable, and Disable.

## ExecuteOn Types

### Awake

Gets executed on the Awake() method. This is great for initializations or heavy processes that are better executed before the game properly starts.

### Start

Gets executed on the Start() method. Perfect for initializations after your important systems in the game have already started (as they mostly start at Awake() or earlier).

### Enable

Gets executed on OnEnable(). A good use for this is when you want some functionality to be executed every time an object gets enabled, an object that can be respawned multiple times with a pool, for example.

### Disable

Get executed on OnDisable(). Following the previous example, this could be great to disable functionalities to avoid them from executing while the object is disabled, but then could be enabled again with another ExecuteOn component using the Enable type value.

### None

It never gets executed on its own, this is mostly preferable when it is dependent on another script, as the Execute() method can still be called programmatically.

## Usage

To use ExecuteOn, attach it to a GameObject and set the desired event type and UnityEvent in the Inspector. For instance, if you want a method to execute when the GameObject is enabled, set the type to Enable and attach the method to the execute event.

