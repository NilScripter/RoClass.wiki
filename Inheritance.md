## Summary
In this page, you will learn how to make your class inherit from another class.  In addition, you will learn an alternative to inheritance.

## Using Inheritance
First, we must create two classes.
In this example, we are creating a living being class.  Then, we are creating an alien class. In this case,
the `livingBeing` is the super class of the `alien` class

    local livingBeing = RoClass.new {
        privateValue = "this is a private value";
    }

    livingBeing.publicValue = "this is a public value";

    local alien = RoClass.new {
        _classBehavior = {
            inheritClass = livingBeing;
        };
       UFO = workspace.Baseplate; -- Let's assume you have Baseplate in the Workspace service
    }

You may also notice that we have an `inheritClass` value in our alien class.
Let's create objects

    local newLivingBeing = livingBeing.new()
    print(livingBeing.getprivateValue())
    print(livingBeing.publicValue)
    
    local newAlien = alien.new()
    print(newAlien.getUFO())

    print(newAlien.getprivateValue()) -- Doesn't work
    print(newAlien.publicValue) -- Works

To make values by the superclass accessible to the subclass, you must make them public.  Unfortunately, there is no way to create protected values.

## Alternatives to Inheritance
The one major caveat to RoClass inheritance is that you cannot create protected values, which can be useful in development with classes.

Let's take the same example and try not using inheritance
    
    local livingBeing = RoClass.new {
        privateValue = "this is a private value";
    }

    livingBeing.publicValue = "this is a public value";

    local alien = RoClass.new {
       UFO = workspace.Baseplate; -- Let's assume you have Baseplate in the Workspace service
    }
    alien.livingBeingObject = livingBeing.new()
    
    local newAlien = alien.new()
    print(newAlien.getUFO())

    print(newAlien.livingBeingObject.getprivateValue()) -- works since we have direct access to the livingBeing object
    print(newAlien.livingBeingObject.publicValue)



    
    