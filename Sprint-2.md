<img width="742" height="443" alt="Screenshot 2025-09-17 153220" src="https://github.com/user-attachments/assets/9cc086e1-5134-419f-99b8-146ea0bf3548" />

I had noticed what I originally thought was z fighting in random rooms, and to debug this problem, I added arrows to each room.
the addition of arrows assisted with debugging this visually, as it helped to take note of the orientation of the room spawning. This meant I could now see through a visual indicator which exits the rooms were spawning from, and noticed that an overlap of rooms was the cause of this apparent "z fighting". I then applied a detection method that checked to prevent overlapping rooms. I opted to use a simple array comparison to see if a cell is already occupied and removed that exit from the array so they would not spawn on exits that were already occupied by a room.

<img width="1074" height="362" alt="Screenshot 2025-09-28 231247" src="https://github.com/user-attachments/assets/12100daa-0933-4285-9371-a07312e2e808"/>

<img width="1677" height="388" alt="Screenshot 2025-09-28 231205" src="https://github.com/user-attachments/assets/6340ba32-a53e-4ae5-944f-79542f9b8fa2"/>

<img width="753" height="506" alt="Screenshot 2025-09-17 163121" src="https://github.com/user-attachments/assets/34a1089e-1d95-4bab-af45-a5b1dafe44c2" />

After fixing this issue with the "master" room and using this as a parent, I then created a few more rooms that were children of this that I could change to add variance in the spawning, such as a hallway and left and right exiting rooms and added them to the array. After running a few test spawns, i encountered some errors where the generated dungeon had closed itself in and exits were not able to be found. a simple solution to this error was adding another crossroads room to the array to increase the chance of having more available exits.



<img width="1239" height="527" alt="Screenshot 2025-09-18 054923" src="https://github.com/user-attachments/assets/029c8bcf-345f-4576-bcca-f81bcad3d94b"/>

I then added a wall Blueprint class to close off unused exits at the end of the completed dungeon generation.

<img width="986" height="250" alt="Screenshot 2025-09-28 230350" src="https://github.com/user-attachments/assets/694d8d9e-5da7-4638-955f-a0618a45d615" />

Although adding extra "crossroads" to the array was a great temporary solution, i opted to add an extra redundancy where the dungeon generation had a set timer that, if exceeded due to inability to find exits to place rooms would reset and regenerate the whole dungeon again from scratch.

<img width="884" height="492" alt="Screenshot 2025-09-28 235111" src="https://github.com/user-attachments/assets/dba96c98-8c11-4677-b412-cf2b451d69f9" />

