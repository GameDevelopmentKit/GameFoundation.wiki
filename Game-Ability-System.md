# 1. General Introduction
* The ability system is an important system in games, especially RPG games. 
* ​​The ability system is designed in the data-driven mindset. All ability parameters are backed by data and able to be configured from the raw data.
* Highly extendable, easy to config, meet any requirements for any kind of ability. 
* Continuously working progress between game designers, VFX artists, and game programmers. 
# 2. System’s components
## 2.1. Data
* Thanks to the ability system was designed according to “data-driven” then all properties, components that make the abilities were all configured in a raw data file and not “hardcode” in the project’s source code. So game designers and VFX artists are able to modify, add or remove abilities easily without touching the source code or waiting for a new build.
* Configuration data working flow:
    * Using Google Spreadsheet to store all raw ability data. 
    * Able to update, add, or remove abilities’ parameters directly on Google Spreadsheet.
    * We will export this raw data to files under .CSV format and then import them to the  source code directly.
    * The source code has a blueprint system responsible for automatically reading CSV files and converting them into abilities data models. So we can use and interact with them easily.


![Aspose Words 265d869d-2814-4b53-b91f-1746028aed88 001](https://user-images.githubusercontent.com/88426349/173297171-e423da44-eeb4-4aaa-b955-8c7b3ac91b48.png)


## 2.2. Core ability system
### 2.2.1. System Concept

The system was designed based on the [Entity Component System](https://en.wikipedia.org/wiki/Entity_component_system) (ECS), using [Entitas](https://github.com/sschmid/Entitas-CSharp) framework. With the ECS-oriented approach, the system can be implemented, used, and extended flexibility. With input from CSV files, the system will create corresponding entities. Whenever the players activate any abilities, the system will verify the requirement to decide to activate them or not. If abilities are activated, the system will set up a “Timeline” to identify the times, moments, or requirements to apply effects to affected targets. All of them were defined in the ability data (blueprint). When the effects are activated, they will change characters’ status or spawn VFX or sounds. After finishing abilities, the system will clean all components that were created but weren’t used anymore.

Important mindset: a ability or a status effect in this system will be defined by all the components used to create it. We don't create any specific case for a ability or a status effect.

### 2.2.2. System features
* Initialize abilities entities for all characters in the game according to data.
* Verifying ability logic from server-side.
* Activating abilities from player's input.
* Set up requirements that trigger abilities' effects.
* Finding affected targets.
* Applying the effects to targets. 
* Cleaning components that aren't used anymore.

### 2.2.3. Main components
* Components:
  * Ability Components: include all essential information of abilities (name, description, cooldown, target types, etc.)
  * Ability Activated Status Components: include all activation information of abilities (caster, targets, effect pools…)
  * Ability Trigger Components: include all information about  time, requirements to activate the effects. 
  * Ability Logic Effect Components: includes information about changes in stats, damage, or status effect tags.
  * Ability Visual Effect Components: includes information about visual effects, sounds, animations, etc.
  * Stat Components: includes all stats of one character.

* Systems:
  * Ability Main Flow: validate, activate, setup ability systems
  * Common Systems: Shared systems
  * Trigger systems: Systems handle the activating of ability effects at any particular time or condition.
  * Logic Effect Systems: Including systems to calculate the amount of damage dealt, change the character's stats, buff or debuff status effects, etc. 
  * Visual Effect Systems: Including processing systems for displaying visual effects, sounds or changing animations, etc.

### 2.2.4. Ability system activity diagram

![Aspose Words 265d869d-2814-4b53-b91f-1746028aed88 002](https://user-images.githubusercontent.com/88426349/173298242-89aa32ec-c8bd-402f-965a-01210596853e.png)
      
      
## 2.3. Tools
* The Ability tool was created to visualize CSV data on the Unity engine and synchronized with the Google Spreadsheet. This tool helps Game designers and VFX artists easily create or modify an ability.
* Technical: UI Toolkits and Google Spreadsheet API
* Main features:
  * Connect to the Google Spreadsheet
  * Synchronized data between unity editor and the Google Spreadsheet
  * Create, update and delete abilities

![Aspose Words 265d869d-2814-4b53-b91f-1746028aed88 003](https://user-images.githubusercontent.com/88426349/173298536-a181cb02-2faa-4d44-b51c-4fbb75c3a225.png)
         

# 3. Workflow
* Firstly, Game Designer creates GDD for abilities. From those GDD, the Game designer defines the components required to create an ability
* Game Programmer: After receiving abilities GDD and requirements from the game designer, game developers start implementing the logic for required abilities’s components based on data-driven oriented, so after that, the game designers and VFX artists can set up some configs for abilities
* VFX Artist: Based on implemented components, VFX artists implement visuals effects and timelines for abilities based on Game Design’s requirement
* Finally, the game designers set up the logic effects for abilities and then do testing and balancing.

# 4. Demo