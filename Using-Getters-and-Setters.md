## Summary
You will be able to learn how to access private values using getters and setters and how to edit them

## Getters and Setters
Getters are methods of a class that you can use to access values.
In contrast, setters are methods that can change values in a class.

## Using Getters and Setters
Getters and Setters are public, which means that you can use it outside of the class.
For example:

    local RoClass = require(game.ReplicatedStorage.RoClass)
    local monster = RoClass:Extend()
    monster:SetPrivateValues({
        Health = 0;
        Name = "";
    })

    local newMonster = monster.new()
    print(newMonster.getName()) --> ""
    print(newMonster.getHealth()) --> 0

    newMonster.setName("NewMonster")
    newMonster.setHealth(100)

## Clarifications
* After the `get` or `set`, you must type the exact name of the property (for example, I have a property called dmg, you must type getdmg or setdmg)

## Editing Getter and Setter starters
RoClass has handy properties called `Getter` and `Setter`.  These properties handle which word you want to use before using a getter or setter.

For example:
    RoClass.Getter = "Get"
    RoClass.Setter = "Set"

    local class = RoClass:Extend()
    class:SetPrivateValues({SomeValue = 10;})

    local object = class.new()
    print(object.GetSomeValue()) -- Now, you must write 'Get', not 'get'
    object.SetSomeValue(15) -- Now, you must write 'Set', not 'set'

## Tips
* Only override these properties once
* Stay consistent with your getter and setter names
* Instead of overriding through scripts, you could manually override it through the `RoClass` module
