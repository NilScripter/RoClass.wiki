## Summary
In this page, you will learn how to manipulate default behaviors of classes.  You will also learn use cases for these.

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
In conclusion, to override your class' behavior

## Class Behaviors
These are the class behaviors:
* strictValidation
* beforeGet
* beforeSet
* new
* init

## strictValidation
 