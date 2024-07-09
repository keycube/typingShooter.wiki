This page's goal is to provide a comprehensive list of the useful C++ classes within this project.\
Please do note that every function and property in this page is declared as public in the code, unless explicitly stated.

## [FWord](https://github.com/keycube/k3Shooter/blob/main/Source/k3Shooter/Public/Word.h#L14)
FWord was made to FUCK


## [k3ShooterGameInstance](https://github.com/keycube/k3Shooter/blob/main/Source/k3Shooter/k3ShooterGameInstance.h)
The base class for the Game Instance. It allows easy access to the word database by other classes.
### Functions
#### `void PopulateList(TArray<FWordList> ListOfFWordList)`
Fills up the database from a list of [FWordList](##FWordList), which is most likely going to be a DataTable.\
#### `FString GetRandomWordOfLength(int length)`
Returns a random word in the database with the corresponding length.
### Properties
#### `TArray<FWordList> WordLists`
The word database itself. While freely accessible, it's recommended to use [GetRandomWordOfLength](#fstring-getrandomwordoflengthint-length) instead.\
Other properties are values that need to be preserved through level transitions.

