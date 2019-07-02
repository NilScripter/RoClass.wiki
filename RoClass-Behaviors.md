## Summary
In this page, you will learn how to manipulate default behaviors of classes.  You will also learn use cases for these.

## Note
* You cannot use getters and setters on `_classBehavior` on default.

## Overriding Class Behaviors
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
* className

## strictValidation
Before using setter functions, whenever strictValidation is set to true, it will check if the type of what you are setting to is the same as the type of the old value.

For example:

    local human = RoClass.new {
        _classBehavior = {
            strictValidation = true;
        };
        IsHungry = false;
    }

    local being = human.new()
    being.setIsHungry("shouldFail") -- This won't work since you are passing a string, not a boolean

This should error since the original value is a boolean, but the value we are setting to is a string.

## inheritFrom
This class behavior is used to do inheritance, which will be explained later

## beforeGet
A function called before a getter function.  This function takes one argument: the property in which you are getting
You should use this function whenever you need to.  You can return a boolean, which states whether you can use getters. You must manually check if you are getting `_classBehavior`

Let's say we have a vault.  Let's also say we have a criminal class.  We don't want our criminal to access the vault.  Assume that the criminals are the only people to be able to manipulate with this vault.

First, we need to disable getting what is inside our vault.  Our criminals could easily do this to access the items:
`vault.getItems()`

    local vault = RoClass.new {
        Items = {}; -- Some type of table

        _classBehavior = {
            beforeGet = function(property)
                if property == "_classBehavior then
                    return false -- We don't want the criminals to modify 'beforeGet'
                end

                if property == "Items" then
                   return false -- The criminals are getting our items, don't let them
                end

                return true -- We are getting something else.
            end;
        };
    }
    
    local bankVault = vault.new()
    print(bankVault.getItems()) -- Doesn't work since we disabled getting the vault's items

## beforeSet
A function called before a setter function.  This function takes three arguments: the property in which you are setting, the old value, and the new value. You can return a boolean, which states whether you can the setter on a property. You must manually check if you are setting `_classBehavior`.

Let's say we have a person class.  We also want to modify the age.  First, we need to think of some properties that come with it.

* `type(Age)` must be a number (although we can let strictValidation do that for us)
* The `newAge - previousAge` must be equal to 1
* The current day must be the same day as the person's birthday

    local currentDay = "07/02/2019"

    local person 
    person = RoClass.new {
        Age = 0;
        Birthday = "";
        _classBehavior = {
            beforeSet = function(property, oldValue, newValue)
               if property == "_classBehavior" then
                  return false
               end

               if property == "Age" then
                  if not type(newValue) == type(oldValue) then
                     return false
                  end
                  
                  if newValue - oldValue ~= 1 then
                      return false
                  end

                  if not person.getBirthday() == currentDay then
                     return false
                  end 
                  
                  return true
               end
            end
 
            return true
        }
    }

    local person1 = person.new()
    person1.setBirthday("07/02/19")
    person1.setAge(1) -- Works since 1 is a number, the currentDay is the same as person1's birthday, and 1-0 = 1.


    -- Whenever a setter does not pass through 'beforeSet', the changes you want to make will not occur
    currentDay = "07/03/19"
    person1.setAge("NOPE!") -- Doesn't work since it is a string
 
    person1.setAge(5) -- Doesn't work since 5 - 1 = 4, not 1

    person1.setAge(2) -- Doesn't work since the current day is not the same day as person1's birthday    

## new
This function is called whenever you are constructing a class.  The first argument is `self`, which is the dictionary you pass to `RoClass.new`.  You can add as many arguments as possible, as long as you pass them whenever constructing the class.

For example:
    local class = RoClass.new {
        num = 0;
        _classBehavior = {
            new = function(self, num) 
                self.num = num end
            end
        }
    }

    local object = class.new(5) -- new in _classBehavior is called and you passed the 'num' parameter
 
## init
This function is called before the `new` function.  Its first argument is `self`, like said before, the dictionary you pass to `RoClass.new`.  You can't add any extra parameters to this function.

For example:
    local class = RoClass.new {
        _classBehavior = {
            init = function(self)
               print(self)
            end
        }
    }
    
    -- Now it will print the table
    local object = class.new()

## className
className is a string.  This is meant to help you debug your code.  Whenever you see RoClass errors, you will see which class it is coming from, thanks to className

### Next Tutorial: [Inheritance]()