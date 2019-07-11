## Summary
You will learn how to take advantage of RoClass's `Signal` class.  You will also learn how to make signals to mimic roblox connections (including changed events)

## Using Signal
You are able to use the Signal module by doing `RoClass.Signal` (this is quite different from `require(RoClass.Signal)` since Signal is a value of the RoClass class)

## Signal Functions/Methods

### Signal.new
The constructor for the Signal class.  Creates a new signal. Internally does Lua OOP (not RoClass as it would make Signal into horrible spaghetti code).

### Signal:Connect
Similar to `event:Connect`, you must pass a function that will be called every time `Signal:Fire` is called. Returns
a connection with a Disconnect method.  You can also do `Signal:connect`. Internally, the function you pass is added to its own whitelist. 

### Connection:Disconnect
Disconnects the connection.  Internally, `Signal` removes the function from itself. You can also do `Signal:disconnect()`

### Signal:Wait
Similar to `event:Wait`, it will yield the current thread until the `Signal:Fire` method has been called.  You can also do `Signal:wait`

### Signal:Fire
Takes all events, calls their functions with the arguments from the `Signal:Fire` method onto the events' functions.  You can also do `Signal:fire`

### Signal:Destroy
Removes all the information in our `Signal` class.  You can also do `Signal:destroy()`

## Creating Changed Events
Using the `beforeSet`, we can detect whenever our property has changed.  We can combine signals with `beforeSet` to achieve changed events.

## Example Code
Here, we are creating class with a private value called Value.  Whenever Value changes, we call the `Signal:Fire` method

     local valueChanged = RoClass.Signal.new()
     local class = RoClass.new {
         _classBehavior = {
             beforeSet = function(property, oldValue, newValue)
                 if property == "Value" then
                    valueChanged:Fire(newValue)
                end

                return true
             end
         }

         Value = 0;
     }
    
    class.ValueChanged = valueChanged

    local object = class.new()
    object.ValueChanged:Connect(function(newValue)
       print(newValue, "from ValueChanged Signal")
    end)

    object.setValue(5)

Output
**5 from ValueChanged Signal**

## Tips
* Using beforeSet and Signals, you can make Changed events
* Before using while loops with classes, think whether you can use signals
* Put your signals outside of your class (like in the example), then make it a public value of a class
* Make your signals public values.  It looks nicer that way