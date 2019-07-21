## Summary
In this page, you will learn how to use `Class:BeforeGet` as well as its use cases

## class:BeforeGet
A function called before a getter function.  This function takes one argument: the property in which you are getting
This function has very limited use cases.  You must return a boolean, which states whether you can use getters.

Let's say we have a vault.  Let's also say we have a criminal class.  We don't want our criminal to access the vault.  Assume that the criminals are the only people to be able to manipulate with this vault.

First, we need to disable getting what is inside our vault.  Our criminals could easily do this to access the items:
`vault.getItems()`

## Solution
We must implement the `BeforeGet` method to check if we are getting the `Items` value

    local vault = RoClass:Extend()
    vault:SetPrivateProperties({
        Items = {}; -- Some type of table
    })
    
    function vault:BeforeGet(property)
        if property == "Items" then
           return false -- The criminals are getting our items, don't let them
        end

        return true -- We are getting something else.
    end;
    
    local bankVault = vault.new()
    print(bankVault.getItems()) -- Doesn't work since we disabled getting the vault's items