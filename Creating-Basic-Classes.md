## Summary
In this page, you will learn how to create basic classes.  You will *NOT* learn how to modify any behavior yet.

## Creating Classes

Here, we will be creating a class.

    local RoClass = require(game.ReplicatedStorage.RoClass)
    local class = RoClass.new {
        someRandomValue = 5;
    }

### Some clarifications
* `RoClass.new {}` is the same thing as `RoClass.new({})`
* Anything inside the dictonary is considered private 
* The class already has a `.new` constructor created

## Private Values

Like said before, anything in the table parameter is private, meaning you cannot access these values.

    -- assuming you have the above code written
    print(class.someRandomValue)

## Determining RoClass errors
In the output(after executing the above code snippet), it would say
#### [ROCLASS ERROR] Cannot access someRandomValue, a private value of a class

### [ROCLASS ERROR]
* An error from the RoClass module itself
* Usually shown whenever trying to access a private value or a non-existent value
* Stops the current thread

### [ROCLASS DEPRECATION]
* A warning from the RoClass module itself
* Usually shown whenever trying to do behavior that is not recommended
* Does not stop the current thread

Now, you are ready to use getters and setters

### Next Tutorial: [Getters and Setters](https://github.com/NilScripter/RoClass/wiki/Using-Getters-and-Setters)