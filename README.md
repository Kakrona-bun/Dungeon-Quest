# Dungeon-Quest
DUNGEON QUEST
ITM 201 Java Programming I

Group members: Bun Kakrona and Pha Lina

ABOUT THE GAME
Dungeon Quest is a single-player console adventure. Explore two fixed maps,
collect a key, fight monsters and defeat the Professor on each map. Find
each map's exit to advance, and escape the second map to win.

REQUIREMENTS
- A Java Development Kit (JDK) that includes javac and java.
- The source file DungeonQuest.java.
- A terminal or a Java IDE such as IntelliJ IDEA.

The public class is named DungeonQuest, so the source file must be named
DungeonQuest.java. If the downloaded filename contains (3), rename it before
compiling. Keep the Java file and this README in the same project folder.

COMPILE AND RUN IN A TERMINAL
1. Open a terminal in the folder containing DungeonQuest.java.
2. Compile the source file:

   javac DungeonQuest.java

   On systems where the shell expands wildcards, javac *.java also compiles
   all Java source files in the folder. In PowerShell, if javac *.java does
   not expand, use javac (Get-ChildItem -Name *.java) or the command above.
3. Run the game:

   java DungeonQuest

A successful javac command normally prints no output and creates a
DungeonQuest.class file. Java source files are the files needed for
submission; the class file is generated when the source is compiled.

RUN IN INTELLIJ IDEA
Open a Java project with a JDK configured. Place DungeonQuest.java in the
source folder, then click the green Run button beside the main method.
Type commands in the Run window and press Enter after every command.

EXPLORATION CONTROLS
W - move up
A - move left
S - move down
D - move right
P - use a potion
Q - quit

Enter one character and press Enter. Uppercase and lowercase commands work.
The program rejects a blank line, multiple characters, and invalid movement
commands. Walking into a wall leaves the player in the same position.

COMBAT CONTROLS
F - fight
R - run back to the previous square
P - use a potion

Walking onto a monster or boss starts a fight. The player attacks first;
if the enemy survives, it attacks back. Damage is random. If you run away,
the enemy remains on the map and starts at full HP in the next encounter.
Potion use does not give the enemy a turn. Q is an exploration command and
is not a combat option. Use F, R or P while in combat.

MAP SYMBOLS
@  Player                 #  Wall
.  Empty floor            M  Monster
B  Boss / Professor       P  Potion
K  Key                    S  Sword
E  Exit

HOW TO SEE THE FEATURES
- Move around with W/A/S/D. Try walking into # to see the wall check.
- Walk onto P to collect a potion. When your HP is below 100, press P to
  restore up to 30 HP; your HP cannot go above 100.
- Walk onto M to fight a monster. Try R to run, or F until the fight ends.
  The monster begins each encounter with 25 HP.
- On each map, collect K and defeat B to unlock E. The boss has 50 HP.
  Defeating the boss on map 1 and entering E loads map 2. Keys and boss
  status reset for map 2; HP, potions and the sword carry over.
- Map 2 contains S, a sword. After collecting it, attacks use a higher
  random damage range against monsters and bosses.
- On map 2, collect its key, defeat its boss and enter E to win.

The game ends if HP reaches zero. No outside libraries or data files are
required; the program uses Java's Scanner and Math.
