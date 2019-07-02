## Summary
In this page, you will learn how to manipulate default behaviors of classes.  You will also learn use cases for these.

## Note
* You cannot use getters and setters on `_classBehavior`

## How to override your class' behavior
In the code below, you will notice that we have `_classBehavior` in our code

    local RoClass = require(game.ReplicatedStorage.RoClass)
    local human = RoClass.new {
        _classBehavior = {};
        isHungry = false;
        hungerLevel = 0;
    }

    local being = human.new()

However, this does nothing as it will find the behaviors that don't exist and put their default values.

## Class Behaviors
These are the class behaviors:
* strictValidation
* inheritFrom
* beforeGet
* beforeSet
* new
* init

## strictValidation
Before using setter functions, whenever strictValidation is set to true, it will check if the type of what you are setting to is the same as the type of the old value.

For example:
    local RoClass = require(game.ReplicatedStorage.RoClass)
    local human = RoClass.new {
        _classBehavior = {
            strictValidation = true;
        };
        IsHungry = false;
        HungerLevel = 0;
    }

    local being = human.new()
    being.setIsHungry("shouldFail")

This should error since the original value is a boolean, but the value we are setting to is a string.

## inheritFrom
This class behavior is used to do inheritance, which will be explained later

## beforeGet

 