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
* Since this feature uses the `__newindex` metamethod, you must do `class[VALUE_NAME] = VALUE`
* The buy method does not have the buying logic.  It only prints the price
* Since the method is considered outside of the class, you must use getters and setters to access the private values.
* You cannot directly call getters and setters from the class, however, with the power of the implicit `self` argument, you can use getters and setters

## Without Public Values
Let us create the same product class without public values.

    local product 
    product = RoClass.new {
        Price = 0;
        buy = function(self)
            print("Price:", self.getPrice()) 
        end
    }

    local newProduct = product.new()
    newProduct.setPrice(50)
    newProduct.getbuy()(newProduct)

## Downsides
* You must use a `getbuy` function, which doesn't make your code look readable
* You can set the buy function, which you shouldn't be able to do
* You must always 'fill in' the self parameter since it is not a method