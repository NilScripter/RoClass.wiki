## Summary
You will learn to utilize RoClass's `Signal` class.  You will also learn how to make signals that mimic roblox changed events

## Using Signal
You can use the Signal module by doing `RoClass.Signal` (this is quite different from `require(RoClass.Signal)` since Signal is a value of the RoClass class)

## Signal Functions/Methods
The following is the API for Signal:

### Signal.new
The constructor for the Signal class.  Creates a new signal. Internally does metatable OOP.

### Signal:Connect
Similar to `event:Connect`, you must pass a function that will be called every time `Signal:Fire` is called. Returns
a connection with a Disconnect method.  You can also do `Signal:connect`. Internally, the function you pass is added to its whitelist. 

### Connection:Disconnect
Disconnects the connection.  Internally, `Signal` removes the function from itself. You can also do `Connection:disconnect()`. Sets `Connection.Connected` to false

### Connection.Connected
A boolean which determines whether or not the Connection is connected.  Becomes false whenever you call `Connection:disconnect()`

### Signal:Wait
Similar to `event:Wait`, it will yield the current thread until the `Signal:Fire` method has been called.  You can also do `Signal:wait`.  Returns the values passed onto the func parameter of `Signal:Connect`

### Signal:Fire
Takes all events, calls their functions with the arguments from this method onto the events' functions.  You can also do `Signal:fire`

### Signal:Destroy
Removes all the information in our `Signal` class.  You can also do `Signal:destroy()`

## Creating Changed Events
Using the `BeforeSet` method, we can detect whenever a property has changed.  We can combine signals with `BeforeSet` to achieve changed events (If you don't know how to use BeforeSet, here is a tutorial on it: [BeforeSet](https://github.com/NilScripter/RoClass/wiki/Using-BeforeSet)).

## Example Code
Here, we are creating a class with a private value called 'Value'.  Whenever Value changes, we call the `Signal:Fire` method
``` lua
local function changedEvent(class, eventName, propertyChanging)
   function class:BeforeSet(property, oldValue, newValue)
       if property == propertyChanging then
           class[RoClass.Getter .. property]:Fire(newValue)
       end

       return true
    end
end

local class = RoClass:Extend()
class:SetPrivateProperties({
   Value = 0;
})
    
class.ValueChanged = RoClass.Signal.new()
changedEvent(class, "ValueChanged", "Value")

local object = class.new()
object.ValueChanged:Connect(function(newValue)
    print(newValue, "from ValueChanged Signal")
end)

object.setValue(5)
```
Output:
**5 from ValueChanged Signal**

## Tips
* Using BeforeSet and Signals, you can make Changed events
* Before using loops with classes, think whether you can use signals
* Usually, you should make signals public values.
* You can implement a function that makes Changed events for you (like in the example code)