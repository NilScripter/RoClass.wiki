## Summary
In this page, you will learn how to create basic classes.

## Creating Classes
Here, we will be creating a class.

    local RoClass = require(game.ReplicatedStorage.RoClass)
    local class = RoClass:Extend()
    class:SetPrivateProperties({
        SomeRandomValue = 5;
    })

    local object = class.new()

## Explanation
On the first line of our snippet, we are requiring RoClass.
The second line will call the `RoClass:Extend` method. This method is used to create a class.
On the third line, we are calling a method of the extended class called `class:SetPrivateProperties`.  This method takes a dictionary parameter. In the dictionary, you can put values.
On the final line, we are calling `class.new`.  It will create an object of our extended class.

* Any value in the dictionary parameter of `class:SetPrivateProperties` is considered private 
* RoClass internally sets up the `new` constructor for you

## Private Values
Like said before, anything in the table parameter is private, meaning you cannot access these values directly from the class.

    -- assuming you have the above code written
    print(object.SomeRandomValue)

## Determining RoClass errors
In the output(after executing the above code snippet), it would say
#### [ROCLASS ERROR] Cannot access SomeRandomValue, a private value of a class

There are three errors: `[ROCLASS ERROR]`, `[ROCLASS DEPRECATION]`, and `[ROCLASS BETA]`

### [ROCLASS ERROR]
* An error from the RoClass module itself
* Usually shown whenever trying to access a private value or a non-existent value
* Stops the current thread

### [ROCLASS DEPRECATION]
* A warning from the RoClass module itself
* Usually shown whenever trying to access values that are not maintained or recommended
* Does not stop the current thread

### [ROCLASS BETA]
* A warning from the RoClass module itself
* Shown whenever using the beta RoClass
* Does not stop the current thread