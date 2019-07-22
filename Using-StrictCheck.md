## Summary
You will learn how to make your values secure by keeping them at one type.

## StrictCheck
StrictCheck is simply a system that validates the types you are setting (typechecking, technically).

For example: I have a Vector3 property called Position.  We should make sure that we our Position property is ONLY a Vector3.  If our new position is not a Vector3, it will throw a RoClass error.

## Major Caveat
* This only works with private values!

## Code Implementation

We will call the `Class:StrictCheck` with a parameter that states which property we want to check.

    local class = RoClass:Extend()
    class:SetPrivateValues({
        Position = Vector3.new(0, 0, 0);
    })

    class:StrictCheck("Position")

    local object = class.new()
    object.setPosition(Vector3.new(0, 5, 0)) -- Works since it is a Vector3
    object.setPosition(5) -- Doesn't work since it is an integer, not a Vector3

    