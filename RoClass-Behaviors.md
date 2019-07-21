## Summary
In this page, you will learn how to manipulate default behaviors of classes.  You will also learn use cases for these.

## Note
* You cannot use getters and setters on `_classBehavior`.

## Overriding Class Behaviors
In the code below, you will notice that we have `_classBehavior` in our code

    local RoClass = require(game.ReplicatedStorage.RoClass)
    local human = RoClass:Extend()
    human:SetClassBehavior({})
    human:SetPrivateValues({
        isHungry = false;
        hungerLevel = 0;
    })

    local being = human.new()

However, this does nothing as it will find the behaviors that don't exist and put their default values.

## Class Behaviors
There are three class behaviors:
* inheritClass
* new
* init

## inheritClass
This class behavior is used to do inheritance, which is explained in [Inheritance](https://github.com/NilScripter/RoClass/wiki/Inheritance) 

## new
This function is called whenever you are constructing a class.  The first argument is `self`, which is the dictionary you pass to `RoClass:SetPrivateProperties`.  You can add as many arguments as possible, as long as you pass them whenever constructing the class.

For example:
    
     local class = RoClass:Extend()
     class:SetPrivateValues({
       Number = 0;
     })
    
     class:SetClassBehavior({
        new = function(self, number) 
          self.Number = number
        end
      })

    local object = class.new(5) -- new in class:SetClassBehavior is called and you passed the 'number' parameter
 
## init
This function is called before the `new` function.  Its first argument is `self`, the dictionary you pass to `RoClass:SetPrivateProperties`.  You can't add any extra parameters to this function.

For example:
    local class = RoClass:Extend()
    class:SetClassBehavior({
      init = function(self)
         print(self)
      end
    })
    
    -- Now it will print the table
    local object = class.new()