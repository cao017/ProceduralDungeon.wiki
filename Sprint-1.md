
I will be utilising Unreal Engine version 5.4.4 and begin by creating a 3rd person template, as it offers more initial flexibility for player controls in the testing phase. As it is just a test of the dungeon systems, i will just be using keyboard controls as player control. Options for future game builds, such as which POV to use or whether we want to be able to port this to touch controls, such as phone/iPad, will not be factored into this build, as it will just be a test of the procedural dungeon generation itself.

Inside the Event Graph, I set up a loop to generate rooms on begin play that will use an integer to decide how many rooms to spawn, and another randomiser to pick directions with the room counter as an easily adjustable integer to allow future changes to the room count if the use case requires.
<img width="733" height="208" alt="Screenshot 2025-09-17 153440" src="https://github.com/user-attachments/assets/3c2ce693-e664-4a4a-b7a2-877abb30551a" />
<img width="1054" height="293" alt="Screenshot 2025-09-17 153454" src="https://github.com/user-attachments/assets/1bf66251-7efe-4e95-8d9a-01a91b5937b8" />
<img width="1458" height="200" alt="Screenshot 2025-09-17 154355" src="https://github.com/user-attachments/assets/9b9a7edf-a8ce-42cf-a507-9d6d3b1b5659" />

I then created an initial room that was a simple crossroad of 3 exits that would allow for multiple directions/exits to spawn from. This initial room enabled modularity in that it could be reused and changed later to create a basis for other room variations, as it would still have exits lined up for other iterations, such as hallways etc.
this was enough to begin testing/debugging the project, and after a few generations, I had noticed a few issues, such as incorrect lining up of exit points, and what appeared to be z-fighting on occasion, which I will continue to solve in the second sprint.

<img width="962" height="597" alt="Screenshot 2025-09-17 153646" src="https://github.com/user-attachments/assets/b66a4015-014b-4264-86fe-7ebae76701e2" />