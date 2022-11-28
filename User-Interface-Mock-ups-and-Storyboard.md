# In this page
1. [Tool(s) used](#tools-used)
2. [Storyboard](#storyboard)
3. [Mockups](#mockups)
    1. [Home Page](#home-page)
    2. [Storages](#storages)
    3. [Recipes](#recipes)
    4. [Meal Plans](#meal-plans)
    5. [Shopping List](#shopping-list)

# Tools used
* Figma

# Storyboard
Related screens from the storyboard in [the Figma file](https://www.figma.com/file/TzmDTkUg3adeNMLtiX0BXp/SnackNTrack?node-id=0%3A1). Interactive design can be accessed from [this link](https://www.figma.com/proto/TzmDTkUg3adeNMLtiX0BXp/SnackNTrack?node-id=5%3A69&starting-point-node-id=5%3A69).
Click on the image for full screen. Very high-quality image (6MB) available [here](https://user-images.githubusercontent.com/49659278/200078336-3e7d3b28-428a-4caf-ae99-35ea99527390.png).

[![Storyboard](https://user-images.githubusercontent.com/49659278/200078227-c27faefa-601c-4601-a0c6-31befdfdecb3.png)](https://user-images.githubusercontent.com/49659278/200078227-c27faefa-601c-4601-a0c6-31b
<img width="689" alt="Screen Shot 2022-11-28 at 11 56 28 AM" src="https://user-images.githubusercontent.com/38049654/204358391-868d1b7c-a697-4eb2-a25d-0c4a84c56e1f.png">
efdfdecb3.png)

# Mockups
Like the storyboard, you can click on each image to zoom in and see the flow of the app, how interactions with the app would work, and what user stories are fulfilled. At the end of each section, we detail what users can allowed to input/select where user inputs are given.

## Home Page

[![Group 47 - Flow 1](https://user-images.githubusercontent.com/21103646/195944677-edbb201c-b794-40f0-88a3-d07c3869ad2e.svg)](https://user-images.githubusercontent.com/21103646/195944677-edbb201c-b794-40f0-88a3-d07c3869ad2e.svg)


## Storages
[![Ingredients Storage](https://user-images.githubusercontent.com/49659278/200079414-3685bf1a-9da2-4143-8248-5a2672d8f28e.png)](https://user-images.githubusercontent.com/49659278/200079414-3685bf1a-9da2-4143-8248-5a2672d8f28e.png)


**Viewing Ingredients user selection requirements**

* Sort by: Dropdown menu (Description, Best Before, Location, Category)

**Adding/Editing Ingredient user input requirements**
* Description: String
* Amount: only accepts integers
* Unit: Dropdown menu (packs, g, kg, mL, L, other (user can add new units, will be prompted))
* Category: Dropdown menu (Seasonal, Produce, Dairy/Eggs, Meat, Seafood, Snacks, Drinks, Frozen, Natural Foods, Deli, Bakery, Prepared Food, other (user can add new categories, will be prompted))
* Location: Dropdown menu (Pantry, Fridge, Freezer, other (user can add new locations, will be prompted))
* Best Before Date: only accepts date in yyyy-mm-dd format

## Recipes
[![Recipes](https://user-images.githubusercontent.com/49659278/200079705-21dc8c9e-69ce-42c2-8a49-34a0800c1a69.png)](https://user-images.githubusercontent.com/49659278/200079705-21dc8c9e-69ce-42c2-8a49-34a0800c1a69.png)


**Viewing Recipes user selection requirements**
* Sort by: Dropdown menu (Title, Preparation Time, Number of Servings, Category)

**Adding/Editing Recipe input requirements**
* Title: String
* Amount: only accepts integers
* Category: Dropdown menu (Breakfast, Lunch, Dinner, other (user can add new categories, will be prompted))
* Number of servings (person icon): only accepts integers, with -/+ buttons decrementing/incrementing by 1
* Preparation Time (clock icon): only accepts integers, with -/+ buttons decrementing/incrementing by 5
* Comments: String

## Meal Plans

[![Meal Plans](https://user-images.githubusercontent.com/49659278/200079873-862ac194-322c-49b2-b46d-2c6046142211.png)](https://user-images.githubusercontent.com/49659278/200079873-862ac194-322c-49b2-b46d-2c6046142211.png)

**Adding/Editing Meal Plan input requirements**

* Meal: String
* Number of servings (person icon): only accepts integers
* Users can add existing recipes or individual ingredients from their storage to the meal plan (both a recipe and ingredient was added in the mock-up).


## Shopping List
[![Shopping List](https://user-images.githubusercontent.com/49659278/200080033-1c668796-27c5-44a9-a241-5eebc46ffd28.png)](https://user-images.githubusercontent.com/49659278/200080033-1c668796-27c5-44a9-a241-5eebc46ffd28.png)


**Viewing Shopping List user selection requirements**

* Sort by: Dropdown menu (Description, Category)
* Users do not add items/ingredients directly to shopping list. Items appear on the shopping list based on the user’s meal plans and storage (i.e., items on list are items that the user needs to buy to fulfill their meal plans).
* “Add to storages” button is usable when user checks items off their shopping list.