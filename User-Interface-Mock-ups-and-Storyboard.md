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
Related screens from the storyboard in [the Figma file](https://www.figma.com/file/8M6YSNBg2kkycXcutmdnTj/SnackNTrack-New-UI?node-id=0%3A1&t=VWFsXLp7k0ka8XeN-0). 
<img width="689" alt="Screen Shot 2022-11-28 at 11 56 28 AM" src="https://user-images.githubusercontent.com/38049654/204358927-e5ad4a36-75db-421d-badf-cd51b7667cca.png">


# Mockups
Like the storyboard, you can click on each image to zoom in and see the flow of the app, how interactions with the app would work, and what user stories are fulfilled. At the end of each section, we detail what users can allowed to input/select where user inputs are given.

## Authentication and Home Page 
<img width="956" alt="Screen Shot 2022-11-28 at 1 05 07 PM" src="https://user-images.githubusercontent.com/38049654/204370527-93706664-3d10-4fb9-93b9-09ed78ca7532.png">
The user can click on the one of the five options in the navigation bar to go the to respective section.

## Storages
<img width="950" alt="Screen Shot 2022-11-28 at 1 17 15 PM" src="https://user-images.githubusercontent.com/38049654/204372563-e8201242-957c-440c-939a-1a89fbaebeeb.png">
Add Ingredient Options:
<img width="928" alt="Screen Shot 2022-11-28 at 1 20 39 PM" src="https://user-images.githubusercontent.com/38049654/204373140-6b5e28ca-d98c-40f1-a039-53af6806c860.png">

**Viewing Ingredients user selection requirements**

* Sort by: Dropdown menu (Description, Best Before, Location, Category)

**Adding/Editing Ingredient user input requirements**
* Description: String
* Amount: only accepts integers
* Unit: menu (packs, g, kg, mL, L, other (user can add new units, will be prompted))
* Category: menu (Seasonal, Produce, Dairy/Eggs, Meat, Seafood, Snacks, Drinks, Frozen, Natural Foods, Deli, Bakery, Prepared Food, other (user can add new categories, will be prompted))
* Location: menu (Pantry, Fridge, Freezer, other (user can add new locations, will be prompted))
* Best Before Date: only accepts date in yyyy-mm-dd format

## Recipes
<img width="933" alt="Screen Shot 2022-11-28 at 1 22 38 PM" src="https://user-images.githubusercontent.com/38049654/204373466-e979a9c2-08f1-41d1-b1ea-aef8a9ff7fb1.png">

Add/Edit Options:
<img width="775" alt="Screen Shot 2022-11-28 at 1 24 53 PM" src="https://user-images.githubusercontent.com/38049654/204373863-afccece8-a098-41e3-b4ee-61e5cd519871.png">

Delete Options:

<img width="195" alt="Screen Shot 2022-11-28 at 1 26 02 PM" src="https://user-images.githubusercontent.com/38049654/204374017-69fc0acb-b5dc-47ee-8730-33b92de0ad43.png">

**Viewing Recipes user selection requirements**
* Sort by: Dropdown menu (Title, Preparation Time, Number of Servings, Category)

**Adding/Editing Recipe input requirements**
* Title: String
* Amount: only accepts integers
* Category: menu (Breakfast, Lunch, Dinner, other (user can add new categories, will be prompted))
* Number of servings (person icon): only accepts integers, with -/+ buttons decrementing/incrementing by 1
* Preparation Time (clock icon): only accepts integers, with -/+ buttons decrementing/incrementing by 5
* Comments: String

## Meal Plans
<img width="897" alt="Screen Shot 2022-11-28 at 1 26 37 PM" src="https://user-images.githubusercontent.com/38049654/204374133-6c790cfa-096b-43e5-bff3-c610c3ba430d.png">

**Adding/Editing Meal Plan input requirements**

* Meal: String
* Number of servings (person icon): only accepts integers
* Users can add existing recipes or individual ingredients from their storage to the meal plan (both a recipe and ingredient was added in the mock-up).


## Shopping List
<img width="455" alt="Screen Shot 2022-11-28 at 1 28 02 PM" src="https://user-images.githubusercontent.com/38049654/204374448-b409175f-f5f9-4bac-913d-932355c77a6a.png">

**Viewing Shopping List user selection requirements**

* Sort by: Dropdown menu (Description, Category)
* Users do not add items/ingredients directly to shopping list. Items appear on the shopping list based on the user’s meal plans and storage (i.e., items on list are items that the user needs to buy to fulfill their meal plans).
* “Add to storages” button is usable when user checks items off their shopping list.

## My Account Option
<img width="910" alt="Screen Shot 2022-11-28 at 1 28 59 PM" src="https://user-images.githubusercontent.com/38049654/204374567-ca284223-7a63-48a2-8df9-bb48e8f13898.png">
The last option in the bottom navigation bar goes to the current user account page. It contains all the custom-added values of the application.
