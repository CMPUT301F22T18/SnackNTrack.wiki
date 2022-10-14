# In this page
1. [Tool(s) used](#tools-used)
2. [Mockups](#mockups)
    1. [Home Page](#home-page)
    2. [Storages](#storages)
    3. [Recipes](#recipes)
    4. [Meal Plans](#meal-plans)
    5. [Shopping List](#shopping-list)
3. [Storyboarding](#storyboarding)

# Tools used
* Figma

# Mockups
Related screens from the mockup in [the Figma file](https://www.figma.com/file/TzmDTkUg3adeNMLtiX0BXp/SnackNTrack?node-id=0%3A1). Interactive design can be accessed from [this link](https://www.figma.com/proto/TzmDTkUg3adeNMLtiX0BXp/SnackNTrack?node-id=5%3A69&starting-point-node-id=5%3A69).
Click on the image for full screen.
## Home Page
Used to prompt user for which screen to see when the user first open the app


![Menu (Landing Page)](https://user-images.githubusercontent.com/21103646/195920031-00fb2fbc-f1cd-470f-beb7-26e0c5fadf49.svg)


## Storages
Used for viewing the list of ingredients currently in storage, adding an ingredient to the storage, editing an ingredient's detail, deleting the ingredients from the list

[![Ingredients - All](https://user-images.githubusercontent.com/21103646/195932086-ccc95f63-3a3d-4c90-b00b-f29b6d4fd366.svg)](https://user-images.githubusercontent.com/21103646/195932086-ccc95f63-3a3d-4c90-b00b-f29b6d4fd366.svg)




## Recipes
Used for viewing the list of recipes the user made, adding a recipe, editing a recipe, deleting a recipe

[![Recipes - All](https://user-images.githubusercontent.com/21103646/195929454-adf5b650-df8c-42e9-ad1c-97a97d543353.svg)](https://user-images.githubusercontent.com/21103646/195929454-adf5b650-df8c-42e9-ad1c-97a97d543353.svg)


## Meal Plans
Used to viewing the list of meal plans the user made for each day, adding a plan, adding ingredients and recipes into the meal plans, editing a meal plan, deleting a meal plan

[![Meal PlansAll](https://user-images.githubusercontent.com/49659278/195941790-9eecb766-9466-47e7-b674-2d14d9086479.svg)](https://user-images.githubusercontent.com/49659278/195941790-9eecb766-9466-47e7-b674-2d14d9086479.svg)

## Shopping List
Used to viewing the list of missing ingredients from the storage that are necessary to fulfill a meal plan, noting an ingredient has been bought, and transferring the bought ingredients to the storage.


[![Shopping List - All](https://user-images.githubusercontent.com/21103646/195933155-2bdb58f2-ae3b-4f0d-a032-39b5c340d4cc.svg)](https://user-images.githubusercontent.com/21103646/195933155-2bdb58f2-ae3b-4f0d-a032-39b5c340d4cc.svg)


# Storyboards

## Flow Overview

Here is a flow map showing all the usage flows. At the end of each section, we detail what users can allowed to input/select where user inputs are given.

[![Flow Overview](https://user-images.githubusercontent.com/21103646/195936543-0b58b875-66c2-4266-962a-36f5e13d8c4b.png)](https://user-images.githubusercontent.com/21103646/195936543-0b58b875-66c2-4266-962a-36f5e13d8c4b.png)

## Home Page

[![Group 47 - Flow 1](https://user-images.githubusercontent.com/21103646/195944677-edbb201c-b794-40f0-88a3-d07c3869ad2e.svg)](https://user-images.githubusercontent.com/21103646/195944677-edbb201c-b794-40f0-88a3-d07c3869ad2e.svg)


## Storages

[![Ingredients Adding](https://user-images.githubusercontent.com/21103646/195939521-4d00e843-06be-4ee8-83ec-2e822827d359.png)](https://user-images.githubusercontent.com/21103646/195939521-4d00e843-06be-4ee8-83ec-2e822827d359.png)

[![Ingredients Editting and Deleting](https://user-images.githubusercontent.com/21103646/195939842-324de5b2-2e97-48b8-9e29-4c6cfe66e7b8.png)](https://user-images.githubusercontent.com/21103646/195939842-324de5b2-2e97-48b8-9e29-4c6cfe66e7b8.png)

**Viewing Ingredients user selection requirements**

* Sort by: Dropdown menu (Description, Best Before, Location, Category)

**Adding/Editing Ingredient user input requirements**
* Description: String
* Amount: only accepts integers
* Unit: Dropdown menu (packs, g, kg, mL, L)
* Category: Dropdown menu (Seasonal, Produce, Dairy/Eggs, Meat, Seafood, Snacks, Drinks, Frozen, Natural Foods, Deli, Bakery, Prepared Food, Other)
* Location: Dropdown menu (Pantry, Fridge, Freezer)
* Best Before Date: only accepts date in yyyy-mm-dd format

## Recipes

[![Recipes Adding](https://user-images.githubusercontent.com/21103646/195941601-e0ee1ba1-b352-48db-aa9c-1824267d437e.png)](https://user-images.githubusercontent.com/21103646/195941601-e0ee1ba1-b352-48db-aa9c-1824267d437e.png)


[![Recipes Editing](https://user-images.githubusercontent.com/21103646/195943322-985c08c2-e1fe-478e-b996-d5974d022680.png)](https://user-images.githubusercontent.com/21103646/195943322-985c08c2-e1fe-478e-b996-d5974d022680.png)

**Viewing Recipes user selection requirements**
* Sort by: Dropdown menu (Title, Preparation Time, Number of Servings, Category)

**Adding/Editing Recipe input requirements**
* Title: String
* Amount: only accepts integers
* Number of servings (person icon): only accepts integers, with -/+ buttons decrementing/incrementing by 1
* Preparation Time (clock icon): only accepts integers, with -/+ buttons decrementing/incrementing by 5
* Comments: String

## Meal Plans

[![Meal Plans Main](https://user-images.githubusercontent.com/21103646/195944564-732d499e-035a-450b-8080-ea363e77da12.png)](https://user-images.githubusercontent.com/21103646/195944564-732d499e-035a-450b-8080-ea363e77da12.png)

[![Meal Plans Scale](https://user-images.githubusercontent.com/21103646/195944808-eb5a01dc-286c-4cff-8cd4-ba04d0b095e2.png)](https://user-images.githubusercontent.com/21103646/195944808-eb5a01dc-286c-4cff-8cd4-ba04d0b095e2.png)


[![Meal Plan Delete](https://user-images.githubusercontent.com/21103646/195944944-48bb1cb2-e2c8-4367-9c43-fccb4d140c45.png)](https://user-images.githubusercontent.com/21103646/195944944-48bb1cb2-e2c8-4367-9c43-fccb4d140c45.png)

**Adding/Editing Meal Plan input requirements**

* Meal: String
* Number of servings (person icon): only accepts integers
* Users can add existing recipes or individual ingredients from their storage to the meal plan (both a recipe and ingredient was added in the mock-up).


## Shopping List

[![Shopping List Flow](https://user-images.githubusercontent.com/21103646/195945659-eaa86de8-5b8b-4774-90c5-fd95fff67baa.png)](https://user-images.githubusercontent.com/21103646/195945659-eaa86de8-5b8b-4774-90c5-fd95fff67baa.png)
**Viewing Shopping List user selection requirements**

* Sort by: Dropdown menu (Description, Category)
* Users do not add items/ingredients directly to shopping list. Items appear on the shopping list based on the user’s meal plans and storage (i.e., items on list are items that the user needs to buy to fulfill their meal plans).
* “Add to storages” button is usable when user checks items off their shopping list.