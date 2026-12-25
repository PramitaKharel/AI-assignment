**Vacuum Cleaning Agent**
**1. Theory**
The Vacuum Cleaning Agent is an example of an Artificial Intelligence (AI) program. It demonstrates how an intelligent agent senses its environment, makes decisions, performs actions, and achieves a goal.

In this program, we create a 10 × 10 room in which some cells are clean and some are dirty. The vacuum cleaner moves through every cell and cleans the dirty cells.

**2. Working Principle**
- The room is represented using a 10×10 matrix.
- 0 represents a clean room and 1 represents a dirty room.
- The vacuum cleaner starts at a random position.
- It senses the room condition.
- If the room is dirty, it cleans the room and increases the cleaning cost by 2.
- It moves to the next cell and continues until all rooms are checked.

**3. Output**
10
10
1
Initial Room Condition:
[1, 0, 1, 0, 1, 1, 1, 1, 0, 1]
[0, 0, 1, 1, 1, 1, 1, 1, 0, 0]
[1, 1, 0, 1, 1, 1, 1, 1, 0, 1]
[1, 1, 0, 1, 1, 1, 1, 1, 1, 0]
[0, 0, 1, 1, 1, 1, 0, 1, 1, 0]
[0, 0, 0, 0, 0, 0, 1, 0, 1, 0]
[1, 0, 1, 1, 0, 0, 1, 1, 1, 0]
[0, 0, 1, 0, 1, 0, 1, 0, 0, 1]
[1, 0, 0, 1, 0, 1, 0, 0, 0, 0]
[0, 1, 0, 0, 1, 1, 0, 0, 1, 1]
Initialize the position of vacuum cleaner (8, 1)
Room already clean: (8, 1)
Room already clean: (9, 1)
Cleaning room: (0, 2)
Cleaning room: (1, 2)
Room already clean: (2, 2)
Cleaning room: (3, 2)
Cleaning room: (4, 2)
Cleaning room: (5, 2)
Cleaning room: (6, 2)
Cleaning room: (7, 2)
Room already clean: (8, 2)
Cleaning room: (9, 2)
Cleaning room: (0, 3)
Cleaning room: (1, 3)
Room already clean: (2, 3)
Cleaning room: (3, 3)
Cleaning room: (4, 3)
Cleaning room: (5, 3)
Cleaning room: (6, 3)
Cleaning room: (7, 3)
Cleaning room: (8, 3)
Room already clean: (9, 3)
Room already clean: (0, 4)
Room already clean: (1, 4)
Cleaning room: (2, 4)
Cleaning room: (3, 4)
Cleaning room: (4, 4)
Cleaning room: (5, 4)
Room already clean: (6, 4)
Cleaning room: (7, 4)
Cleaning room: (8, 4)
Room already clean: (9, 4)
Room already clean: (0, 5)
Room already clean: (1, 5)
Room already clean: (2, 5)
Room already clean: (3, 5)
Room already clean: (4, 5)
Room already clean: (5, 5)
Cleaning room: (6, 5)
Room already clean: (7, 5)
Cleaning room: (8, 5)
Room already clean: (9, 5)
Cleaning room: (0, 6)
Room already clean: (1, 6)
Cleaning room: (2, 6)
Cleaning room: (3, 6)
Room already clean: (4, 6)
Room already clean: (5, 6)
Cleaning room: (6, 6)
Cleaning room: (7, 6)
Cleaning room: (8, 6)
Room already clean: (9, 6)
Room already clean: (0, 7)
Room already clean: (1, 7)
Cleaning room: (2, 7)
Room already clean: (3, 7)
Cleaning room: (4, 7)
Room already clean: (5, 7)
Cleaning room: (6, 7)
Room already clean: (7, 7)
Room already clean: (8, 7)
Cleaning room: (9, 7)
Cleaning room: (0, 8)
Room already clean: (1, 8)
Room already clean: (2, 8)
Cleaning room: (3, 8)
Room already clean: (4, 8)
Cleaning room: (5, 8)
Room already clean: (6, 8)
Room already clean: (7, 8)
Room already clean: (8, 8)
Room already clean: (9, 8)
Room already clean: (0, 9)
Cleaning room: (1, 9)
Room already clean: (2, 9)
Room already clean: (3, 9)
Cleaning room: (4, 9)
Cleaning room: (5, 9)
Room already clean: (6, 9)
Room already clean: (7, 9)
Cleaning room: (8, 9)
Cleaning room: (9, 9)
Cleaning room: (0, 0)
Room already clean: (1, 0)
Cleaning room: (2, 0)
Room already clean: (3, 0)
Cleaning room: (4, 0)
Cleaning room: (5, 0)
Cleaning room: (6, 0)
Cleaning room: (7, 0)
Room already clean: (8, 0)
Cleaning room: (9, 0)
Room already clean: (0, 1)
Room already clean: (1, 1)
Cleaning room: (2, 1)
Cleaning room: (3, 1)
Cleaning room: (4, 1)
Cleaning room: (5, 1)
Cleaning room: (6, 1)
Cleaning room: (7, 1)

Final Room Condition:
[0, 0, 0, 0, 0, 0, 0, 0, 0, 0]
[0, 0, 0, 0, 0, 0, 0, 0, 0, 0]
[0, 0, 0, 0, 0, 0, 0, 0, 0, 0]
[0, 0, 0, 0, 0, 0, 0, 0, 0, 0]
[0, 0, 0, 0, 0, 0, 0, 0, 0, 0]
[0, 0, 0, 0, 0, 0, 0, 0, 0, 0]
[0, 0, 0, 0, 0, 0, 0, 0, 0, 0]
[0, 0, 0, 0, 0, 0, 0, 0, 0, 0]
[0, 0, 0, 0, 0, 0, 0, 0, 0, 0]
[0, 0, 0, 0, 0, 0, 0, 0, 0, 0]

Total Cleaning Cost: 110
All rooms are clean!

**4. Conclusion**
Thus, the vacuum cleaning agent was successfully implemented using Python. It senses the room condition, cleans dirty rooms, and calculates the total cleaning cost.
