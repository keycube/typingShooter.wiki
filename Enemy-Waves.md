# Wave flow
Enemies come in waves during which enemies will spawn in quick succession. After each wave, the player has 30 seconds to take a break or buy items in the shop. This break time can also be skipped.\
A wave usually goes as such:
```mermaid
graph TD;
  start([Start])--> spawntime{Is it time to<br>spawn an enemy?}
  spawntime-->|Yes| spawnenemy[Fetch enemy<br>and spawn it] 
  spawntime-->|No| wait[Wait]
  wait --> spawntime
  spawnenemy-->allspawned{Is there any<br>enemy left to fetch?}
  allspawned-->|Yes| spawntime
  allspawned-->|No| alldead{Is there any enemy<br>left on the field?}
  alldead-->|No| eee([End<br>Start of break time])
  alldead-->|Yes| wait2[Wait]
  wait2-->alldead
```
# Pre-entered waves
TODO
![image](https://github.com/user-attachments/assets/ed5b9801-328f-41c2-b5f1-c7c89bc3af8b)
# Generated waves
TODO