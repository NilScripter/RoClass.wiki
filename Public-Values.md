## Summary
In this page, you will learn how to make values accessible inside and outside of your class.

## Important Notes
* Make sure you are careful with what you make public. 
* Public values are accessible by *everything*

## Making Values Public
To make values public, you must use dot notation. (for example `class.foo = bar`).  You can also make values public another way: `function class:foo() end`

    local RoClass = require(game.ReplicatedStorage.RoClass)
    local product = RoClass:Extend()
    product:SetPrivateProperties({
        Price = 0;
    })
    
    function product:buy()
       -- buy logic
       print("Price:", self.getPrice()) 
    end

    local newProduct = product.new()
    newProduct.setPrice(50)
    newProduct:buy()

## Reasons to make this method public
* We want another class (maybe a customer) to be able to buy items
* Using get and set methods are redundant.  You don't need to replace the buy method, and you don't need to do `getbuy()` to call it

## Clarifications
* The buy method does not have the buying logic.  It only prints the price
* Since the method is considered outside of the class, you must use getters and setters to access the private values.
* You cannot directly call getters and setters from the class, however, with the power of the implicit `self` argument, you can use getters and setters

## Without Public Values
Let us create the same product class without public values.

    local product = RoClass:Extend() 
    product:SetPrivateValues({
        Price = 0;
        Buy = function(self)
            print("Price:", self.getPrice()) 
        end
    })

    local newProduct = product.new()
    newProduct.setPrice(50)
    newProduct.getBuy()(newProduct)

## Downsides
* You must use a `getBuy` function, which doesn't make your code look readable
* You must always 'fill in' the self parameter since it is not a method