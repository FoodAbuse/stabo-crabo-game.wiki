# COMMENT EVERYTHING
As the above suggests, comment everything you write.
Help each other out.

# Variable / Function Privacy
* Specify the privacy of all variables
  * `private bool exampleBool;`
* Only specify function privacy when it is required to set the desired access level
  * So private voids can just be written as `void ExampleFunction()`
  * They do not have to be specified as `private void ExampleFunction()`


# Function names
* Camel-case starting with a capitalised letter
  * `public void ExampleFunction()`

# Variable names
* Camel-case starting with a lower-case letter
  *  `private int exampleIntegerVariable;`
  *  `private GameObject exampleGameObjectVariable;`

# Indentation and newline
* Each time a new set of {} brackets is used, use a new line.
* Indent within each set of {} brackets.
Follow the below example

![image](https://user-images.githubusercontent.com/127712819/227876992-ae25be81-0e4a-4198-ad4c-7b55d4c5975b.png)

![image](https://user-images.githubusercontent.com/127712819/227877031-40080c1c-8e1e-48c5-ae40-f809b8c390a7.png)

# Unity Design Philosophy
There are a number of managers in the scenes.
* UI manager - singleton
* * Manages menus and HUD
* Application manager - singleton
* * Manages save/load, and quitting
* Level Loader - singleton
* * loads scenes and manages transitions to and from them
* Game Manager - singleton STATIC
* * manages achievement tracking
* * level timing
* * level puzzles and win conditions

