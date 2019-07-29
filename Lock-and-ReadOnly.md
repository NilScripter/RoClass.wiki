## Summary
In this page, you will learn how to lock properties and also make them readonly

## Locked Properties
Locked values are properties that you cannot get and set.

## ReadOnly Properties
ReadOnly values are properties you can get (or read), but you cannot set them.

## Code Implementation

``` lua
local class = RoClass:Extend()
class:SetPrivateValues({
    LockedValue = "You cannot access me";
    ReadOnlyValue = "You can access me, but you can't change me";
    MutableValue = "You can access and change me";
})

class:SetLocked("LockedValue") -- In ':SetLocked' you pass a string which states which property you want to lock
class:SetReadOnly("ReadOnlyValue") -- In ':SetReadOnly' you pass a string which states which property you want to make readonly

local object = class.new()
pcall(print, object.getLockedValue()) -- nil
pcall(object.setLockedValue, "Haha!") -- Nothing happens
    
print(object.getReadOnlyValue()) -- "You can access me, but you can't change me"
pcall(object.setReadOnlyValue, "I can change you!") -- Nothing happens
```
## Clarifications
* Normally, you would expect setting a readonly or locked value to error.  However, this is not the case.

## Tips
* Whenever setting a readonly or locked value, always wrap it in `pcall` since the behavior may change.  It may throw a RoClass error
* If you only use a value internally (in your class only), you should probably lock it
* If you don't want a value in your class to change, you should probably make it readonly
* You should be avoiding cases like the example above. You should know which properties you are locking or making readonly.
    