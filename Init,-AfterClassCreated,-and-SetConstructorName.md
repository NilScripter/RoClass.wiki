## Summary
In this page, you will learn how to use `Init` to change your initializer function, use `AfterClassCreated` to modify the arguments passed to your constructor, and use `SetConstructorName` to change your constructor name.

## AfterClassCreated
This function is called whenever you are constructing a class.  The first (implicit) argument is `self`, which is the dictionary you pass to `RoClass:SetPrivateProperties`.  You can infinitely add arguments, as long as you pass them whenever constructing the class.

For example:
``` lua   
local class = RoClass:Extend()
class:SetPrivateValues({
   Number = 0;
})
    
function class:AfterClassCreated(number)
   self.Number = number
end

local object = class.new(5) -- new in class:SetClassBehavior is called and you passed the 'number' parameter
``` 

## SetConstructorName
Including modifying `:AfterClassCreated`, you can modify the constructor name using `:SetConstructorName`.
*NOTE: There is not many usecases for :SetConstructorName*

## Implementation
``` lua
local class = RoClass:Extend()
class:SetConstructorName("Extend") -- let's use RoClass's constructor name

-- You can't call .new anymore since you changed the ConstructorName
local object = class.Extend()
```
## Init
This function is called before the `AfterClassCreated` method.  Its first (implicit) argument is `self`, the dictionary you pass to `RoClass:SetPrivateProperties`.  You can't add extra parameters to this function.

For example:
``` lua
local class = RoClass:Extend()
function class:Init()
    print(self)
end

-- Now it will print the table
local object = class.new()
```

## Tips
* You should use `:Init` to modify your values (for example: using `:SetLocked`)
* You should use `:AfterClassCreated` to modify your constructor arguments and set your values (including default values)