# The Word List

Every typing game needs a word list to work with.<br>
In this case, the list comes from [UNIX words](https://en.wikipedia.org/wiki/Words_(Unix)), and was externally split into multiple files, one per word length, for a total of 23 files. <br>
The first one only has individual letters, and the last one only has a single word, `electroencephalographic`.
<br>
The 23 files were originally text files, but were converted into CSV files with only their number as the first parameter, like so: 
```csv
1,abandonment
2,abasement's
...
11220,Zsigmondy's
```
This allows us to use them in Unreal as [Data Tables](https://dev.epicgames.com/documentation/en-us/unreal-engine/data-driven-gameplay-elements-in-unreal-engine?application_version=5.4), a more convenient way to store data.<br>
Splitting the word list into multiple data tables has the main advantage of not having to load everything compared to a combine word list.<br>
In our case, the words in-game are obtained from the [`GetRandomWordOfLength`](https://github.com/keycube/k3Shooter/blob/main/Source/k3Shooter/k3ShooterGameInstance.cpp#L10) function in the GameInstance. The GameInstance needs to be populated with some Data Tables first, and that's where we can choose which ones we want.<br>
![image](https://github.com/keycube/k3Shooter/assets/46047705/500e10bb-00ba-4461-9f45-27ce0803943d)