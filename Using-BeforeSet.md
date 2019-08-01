## Summary
In this page, you will learn how to utilize `Class:BeforeSet` to secure your classes.

## class:BeforeSet
`class:BeforeSet` is called before a setter function.  This function takes three arguments: the property in which you are setting, the old value, and the new value. You can return a boolean, which states whether you can call the setter on a property.

Let's say we have a person class.  We also want to modify the age.  First, we need to think of some properties that come with it.

* `typeof(newAge)` must be a number
* `typeof(oldAge)` must be equal to `typeof(newAge)`
* `newAge - previousAge` must be equal to 1
* The current day must be the same as the person's birthday

``` lua     
local currentDay = "07/02/19" -- mm:dd:yy (month/day/year)

local person = RoClass:Extend()
person:SetPrivateValues({
   Age = 0;
   Birthday = "";
})
      
function person:BeforeSet(property, oldValue, newValue)
     -- make sure that we are modifying our person's age
     if property == "Age" then
        -- does our oldValue and newValue have the same type? 
        if not typeof(newValue) == typeof(oldValue) then
             -- cancel request
             return false
        end
        
        -- is our newValue a number?
        if not typeof(newValue) == "number" then
            return false
        end
       
        -- is newValue - oldValue equal to 1    
        if newValue - oldValue ~= 1 then
             return false
        end
        
        -- is it our person's birthday
        if not self.getBirthday() == currentDay then
           return false
        end 
    end
    
    -- we are good to go! our values have been validated.
    return true
end

local person1 = person.new()
person1.setBirthday("07/02/19")
person1.setAge(1) -- Works since 1 is a number, the currentDay is the same as person1's birthday, and 1 - 0 = 1.

-- Whenever a setter does not pass through 'class:BeforeSet', the changes you want to make will not occur
currentDay = "07/03/19"
person1.setAge("NOPE!") -- Doesn't work since it is a string
person1.setAge(5) -- Doesn't work since 5 - 1 = 4, not 1
person1.setAge(2) -- Doesn't work since the current day is not the same day as person1's birthday
```