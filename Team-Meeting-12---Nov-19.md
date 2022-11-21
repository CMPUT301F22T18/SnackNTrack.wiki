# Team Meeting 12 - November 19, 2022
## Attendees
- [x] Areeba
- [x] Casper
- [x] Charlotte
- [x] Duc
- [x] Mark
- [x] Purna

# Standup Progress/Updates, Difficulties
* Areeba - working on finishing MealPlan
	* Meal Plan implementation
	* Adding DB integration
		* Talked w/ Casper about using RecipeListAdapter and its listener
		* Still unsure w/StorageAdapter, will talk w/Duc about it
* Charlotte - working on ShoppingList
	* More work on ShoppingList
	* Tests on MealPlan is done
* Duc - working on authentication
	* Syncing authorization between app and database
		* Requires more testing
	* Organizing change in code organization, dividng by module (e.g. View, Controller)
		* Make sure to put your class in appropiate folders; use Android Studio refactoring features
* Purna - working on turning StorageActivity into StorageFragment
	* Working on it
	* Asked about UI redesign
* Mark - working on images, ingredients for recipe
	* Image chooser added
	* Unsure about ingredients (of recipe) list;working on getting storage adapter to work
		* Can reuse adapters; delete/add handled in own activity
* Casper - working on sorting recipes in RecipeList
	* Have got some progress fixing RecipeListFragment
	* Will be working this weekend about it; note that `issues/91` branch is not `develop`