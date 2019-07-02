## Summary
In this page, you will learn how to make values accessible inside and outside of your class.

## Important Notes
* Make sure you are careful with what you make public. 
* Public values are accessible by *everything*

## Making Values Public
To make values public, you must do `class.foo = bar`

    local RoClass = require(game.ReplicatedStorage.RoClass)
    local product = RoClass.new {
        Price = 0;
    }
    
    function product:buy(item)
       -- buy logic
       print(self.getPrice()) 
    end


## Reasons to make this method public
* We want another class (maybe a customer) to be able to buy items
* Using get and set methods are redundant.  You don't need to replace the buy method, and you don't need to do getbuy() to call it

## Clarifications
* Since this feature uses the `__newindex` metamethod, you must do `class[VALUE_NAME] = VALUE`
* The buy method does not have the buying logic.  It only prints the price
* Since the function is considered outside of the class, you must use getters and setters to access the values.

Now, you are able to use class behaviors.

### Next Tutorial: [Class Behaviors](https://github.com/NilScripter/RoClass/wiki/RoClass-Behaviors) 