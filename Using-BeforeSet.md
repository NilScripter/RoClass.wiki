## Summary
In this page, you will learn how to use `Class:BeforeSet` and how to secure your classes with it.

## class:BeforeSet
A function called before a setter function.  This function takes three arguments: the property in which you are setting, the old value, and the new value. You can return a boolean, which states whether you can the setter on a property. You don't have to manually check if you are setting `_classBehavior`.

Let's say we have a person class.  We also want to modify the age.  First, we need to think of some properties that come with it.

* `typeof(Age)` must be a number
* The `newAge - previousAge` must be equal to 1
* The current day must be the same day as the person's birthday

     
      local currentDay = "07/02/2019"

      local person = RoClass:Extend()
      person:SetPrivateValues({
          Age = 0;
          Birthday = "";
      })
      
      function person:BeforeSet(property, oldValue, newValue)
           if property == "Age" then
               if not type(newValue) == type(oldValue) then
                  return false
               end
                  
               if newValue - oldValue ~= 1 then
                   return false
               end

               if not self.getBirthday() == currentDay then
                   return false
               end 
                  
               return true
           end
          return true
       end

      local person1 = person.new()
      person1.setBirthday("07/02/19")
      person1.setAge(1) -- Works since 1 is a number, the currentDay is the same as person1's birthday, and 1-0 = 1.


      -- Whenever a setter does not pass through 'class:BeforeSet', the changes you want to make will not occur
      currentDay = "07/03/19"
      person1.setAge("NOPE!") -- Doesn't work since it is a string
 
      person1.setAge(5) -- Doesn't work since 5 - 1 = 4, not 1

      person1.setAge(2) -- Doesn't work since the current day is not the same day as person1's birthday