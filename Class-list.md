This page's goal is to provide a comprehensive list of the useful C++ classes within this project.\
Please do note that every function and property in this page is declared as public in the code, unless explicitly stated.

# Structures
## [FWord](https://github.com/keycube/k3Shooter/blob/main/Source/k3Shooter/Public/Word.h#L14)
FWord was made to simply hold a single word in a DataTable row and allow it to be manipulated by other classes later.
### Properties
#### `FString Word`
The word held by the FWord struct. Default is `""`.
## [FWordList](https://github.com/keycube/k3Shooter/blob/main/Source/k3Shooter/Public/Word.h#L29)
FWordList, as its name suggests, is made to hold multiple `FWord`s, however it should only hold `FWord`s of the same length.
### Properties
#### `UDataTable* WordList`
The data table holding the `FWord`s. No check is made to ensure this Data Table actually holds `FWord`s.
#### `int WordLength`
The length of all the `FWord`s in `WordList`. Again, no check is made to ensure this - such an operation would be quite expensive anyways.
## [FWave](https://github.com/keycube/k3Shooter/blob/main/Source/k3Shooter/Public/Wave.h#L14)
FWave represents a pre-entered Wave of enemies, meaning this structure is only used when data is manually entered and insterted in a data table.
### Properties
#### `TArray<TSubclassOf<Ak3ShooterEnemyBase>> Enemies`
The enemies that will spawn in the wave, in order.
#### `float MinimumTimeToSpawn`
and 
#### `float MaximumTimeToSpawn`
are used to determine the time between enemies spawn.
## [FEnemy](https://github.com/keycube/k3Shooter/blob/main/Source/k3Shooter/Public/Wave.h#L32)
This class is used as a "wrapper" to EnemyBase to allow an arbitrary points value on an enemy, which will be used in the procedural wave generation once the pre-entered `FWave`s run out.
### Properties
#### `TSubclassOf<Ak3ShooterEnemyBase> Enemy`
The enemy to spawn in the wave.
#### `float Points`
How much points the enemy is worth. This is not used at all when calculating score, only when doing calculations for procedural wave generation.
# Classes
## [k3ShooterGameInstance](https://github.com/keycube/k3Shooter/blob/main/Source/k3Shooter/k3ShooterGameInstance.h)
The base class for the Game Instance. It allows easy access to the word database by other classes.
### Functions
#### `void PopulateList(TArray<FWordList> ListOfFWordList)`
Fills up the database from a list of [FWordList](#FWordList), which is most likely going to be a DataTable.\
#### `FString GetRandomWordOfLength(int length)`
Returns a random word in the database with the corresponding length.
### Properties
#### `TArray<FWordList> WordLists`
The word database itself. While freely accessible, it's recommended to use [GetRandomWordOfLength](#fstring-getrandomwordoflengthint-length) instead.\
Other properties are values that need to be preserved through level transitions.

