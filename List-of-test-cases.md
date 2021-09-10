| Test Case ID | Name | Description | Requirement ID |
|--------------|------|-------------|----------------|
|    TC_01     | testAddRecipe() | Verify that only three recipes may be added to the Coffee Maker | R_02 |
|    TC_02     | testAddDuplicateRecipe() | Verify that each recipe name must be unique in the recipe list | R_02 |
|    TC_03     | testDeleteRecipe() | Verify that deleted recipe has gone from the Coffee Maker | R_03 |
|    TC_04     | testDeleteRecipeWhenRecipeBookIsEmpty() | Verify that error not occur when try to delete recipe from empty book, but return null instead | R_03 |
|    TC_05     | testDeleteRecipeWithNegativeIndexRecipeToDelete() | Verify that error not occur when try to delete recipe with negive index target, but return null instead  | R_03 |
|    TC_06     | testDeleteRecipeWithOutOfBoundIndexRecipeToDelete() | Verify that error not occur when try to delete recipe with out of bound index target, but return null instead  | R_03 |
|    TC_07     | testEditRecipe() | Verify that when user enter the new recipe information (Recipe object). A recipe name may not be changed | R_04 |
|    TC_08     | testEditRecipeWhenRecipeBookIsEmpty() | Verify that error not occur when try to edit recipe from empty book, but return null instead | R_04 |
|    TC_09     | testEditRecipeWithNegativeIndexRecipeToEdit() | Verify that error not occur when try to edit recipe with negive index target, but return null instead | R_04 |
|    TC_10     | testEditRecipeWithOutOfBoundIndexRecipeToEdit() | Verify that error not occur when try to delete recipe with out of bound index target, but return null instead | R_04 |
|    TC_11     | testAddInventory() | Verify that can add inventory with well-formed quantities (positive integer)| R_05 |
|    TC_12     | testAddInventoryException() | Verify that we get an error (InventoryException) when we add inventory with malformed quantities (i.e., a negative quantity and a non-numeric string) | R_05 |
|    TC_13     | testCheckInventory() | Verify that the units of each item in the inventory are displayed | R_06 |
|    TC_14     | testMakeCoffeePaidMoreThanPrice() | Verify that we get the correct change back when we paying more than beverage cost | R_07 |
|    TC_15     | testMakeCoffeePaidEqualPrice() | Verify that we will not receive any change when we paying equal to beverage cost | R_07 |
|    TC_16     | testMakeCoffeePaidLessThanPrice() | Verify that we get the money back when we paying less than beverage cost | R_07 |
|    TC_17     | testMakeCoffeeWithNegativeIndexRecipeToPurchase() | Verify that error not occur when try to buy the beverage with negive index target, but we get the money back instead. | R_07 |
|    TC_18     | testMakeCoffeeWithOutOfBoundRecipeToPurchase() | Verify that error not occur when try to buy the beverage with out of bound index target, but we get the money back instead. | R_07 |
|    TC_19     | testMakeCoffeeWhenInventoryNotEnough() | Verify that we get the money back. if the coffee maker has no ingredient enough | R_07 |
|    TC_20     | testCheckInventoryWhenPurchaseBeverage() | Verify that when the user purchase beverage the ingredient in inventory should decrease with require ingredient in recipe | R_07 |
|    TC_21     | testMakeCoffeeWithNullRecipe() | Verify that when select the null recipe return the money back | R_07 |
|    TC_22     | testSetChocolate() | Try to set chocolate with various value (negative, zero, positive) | |
|    TC_23     | testAddChocolateWithNotNumber() | Passing string that can't convert to int to addChocolate() | |
|    TC_24     | testAddChocolateWithNegativeNumber() | Passing negative value to addChocolate() | |
|    TC_25     | testAddChocolateWithPositiveNumber() | Passing positive value to addChocolate() | |
|    TC_26     | testSetCoffee() | Try to set coffee with various value (negative, zero, positive) | |
|    TC_27     | testAddCoffeeWithNotNumber() | Passing string that can't convert to int to addCoffee() | |
|    TC_28     | testAddCoffeeWithNegativeNumber() | Passing negative value to addCoffee() | |
|    TC_29     | testAddCoffeeWithPositiveNumber() | Passing positive value to addCoffee() | |
|    TC_30     | testSetMilk() | Try to set milk with various value (negative, zero, positive) | |
|    TC_31     | testAddMilkWithNotNumber() | Passing string that can't convert to int to addMilk() | |
|    TC_32     | testAddMilkWithNegativeNumber() | Passing negative value to addMilk() | |
|    TC_33     | testAddMilkWithPositiveNumber() | Passing positive value to addMilk() | |
|    TC_34     | testSetSugar() | Try to set sugar with various value (negative, zero, positive) | |
|    TC_35     | testAddSugarWithNotNumber() | Passing string that can't convert to int to addSugar() | |
|    TC_36     | testAddSugarWithNegativeNumber() | Passing negative value to addSugar() | |
|    TC_37     | testAddSugarWithPositiveNumber() | Passing positive value to addSugar() | |
|    TC_38     | testEnoughIngredientsWithHardRecipe() | If some ingredient in inventory is not enough to make the coffee, it should return false, otherwise is true | |
|    TC_39     | testSetChocolateWithNotNumber() | Given a string that cannot convert to a number to setAmtChocolate() then raise an error. | |
|    TC_40     | testSetChocolateWithNegativeNumber() | Given a negative number to setAmtChocolate() then raise an error | |
|    TC_41     | testSetChocolateWithPositiveNumber() | Given a position number to setAmtChocolate() | |
|    TC_42     | testSetCoffeeWithNotNumber() | Given a string that cannot convert to a number to setAmtCoffee() then raise an error | |
|    TC_43     | testSetCoffeeWithNegativeNumber() | Given a negative number to setAmtCoffee() then raise an error | |
|    TC_44     | testSetCoffeeWithPositiveNumber() | Given a position number to setAmtCoffee() | |
|    TC_45     | testSetMilkWithNotNumber() | Given a string that cannot convert to a number to setAmtMilk() | |
|    TC_46     | testSetMilkWithNegativeNumber() | Given a negative number to setAmtMilk() then raise an error | |
|    TC_47     | testSetMilkWithPositiveNumber() | Given a positive number to setAmtMilk() | |
|    TC_48     | testSetSugarWithNotNumber() | Given a string that cannot convert to a number to setAmtSugar() then raise an error | |
|    TC_49     | testSetSugarWithNegativeNumber() | Given a negative number to setAmtSugar() | |
|    TC_50     | testSetSugarWithPositiveNumber() | Given a positive number to setAmtSugar() | |
|    TC_51     | testSetPriceWithNotNumber() | Given a string that cannot convert to a number to setPrice() then raise an error | |
|    TC_52     | testSetPriceWithNegativeNumber() | Given a negative number to setPrice() then raise an error | |
|    TC_53     | testSetPriceWithPositiveNumber() | Given a positive number to setPrice() | |
|    TC_54     | testSetNameWithNull() | Given a null to setName() | |
|    TC_55     | testSetNameWithString() | Given a command name as a String to setName() | |
|    TC_56     | testToString() | Test toString() that show properly | |
|    TC_57     | testHashCode() | If recipe is equal hashCode will be the same, if it's not hashCode between two Recipe is different | |
|    TC_58     | testEqualButNotTheSameClass() | Given string object to compare with Recipe object | |
|    TC_59     | testEqualWithNameNull() | Test equal with recipe name is null | |
|    TC_60     | testPurchaseBeverageEnoughIngredientEnoughMoneyByMock() | Test make coffee when has enough ingredient and has enough money | |
|    TC_61     | testPurchaseBeverageEnoughIngredientNotEnoughMoneyByMock() | Test make coffee when has enough ingredient but not has enough money | |
|    TC_62     | testPurchaseBeverageNotEnoughIngredientEnoughMoneyByMock() | Test make coffee when ingredient not enough but has enough money | |
|    TC_63     | testPurchaseBeverageNotEnoughIngredientNotEnoughMoneyByMock() | Test make coffee when ingredient and money not enough | |
|    TC_64     | testInventoryWhenPurchaseBeverageByMock() | When user purchase beverage the ingredient in inventory should decrease with require ingredient in recipe | |
|    TC_65     | testNumberOfTimeGetMethodCalled() | verify that the getAmtChocolate(), getAmtCoffee(), getAmtMilk(), and getPrice() methods are being called once for the selected recipe and zero times for the other recipes | |

