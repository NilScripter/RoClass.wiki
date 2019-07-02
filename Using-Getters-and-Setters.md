## Summary
You will be able to learn how to access private values using getters and setters.

## Getters and Setters
Getters are methods of a class that you can use to access values.
In contrast, setters are methods that can change a value in a class.

## Using Getters and Setters
Getters and Setters are public, which means that you can use it outside of the class.
For example:

    local RoClass = require(game.ReplicatedStorage.RoClass)
    local monster = RoClass.new {
        Health = 0;
        Name = "";
    }
    local goblin = monster.new()
    print(goblin.getName()) --> ""
    print(goblin.getHealth()) --> 0

    goblin.setName("Goblin")
    goblin.setHealth(100)

## Clarifications
* After the "get" or "set", you must type the exact name of the property (for example, I have a property called dmg, you must type getdmg or setdmg)
* You won't be able to access the values in the table

### Next Tutorial:[Public Values](https://github.com/NilScripter/RoClass/wiki/Public-Values)