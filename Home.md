Papyrus Hackathon
---

### Aim
The aim of the hackathon is to introduce users to Papyrus and UML profiles through a game. For the hackathon we plan to develop 

* a UML profile that users can instantiate to model a virtual army (consisting of robots, tanks etc.) 
* a simulator that can read a pair of such models and simulate a battle between the two armies in the spirit of MIT's [Battlecode](https://www.battlecode.org/) (recording of 2017 final tournament [here](https://www.twitch.tv/videos/119778277))

[[battlecode.png]]

### The UML Profile
The profile will specify the types of units that can comprise an army as well as properties of these units (range, accuracy, health, initial location on the map etc.). In more complex versions of the game we can consider reusable formations (e.g battalions) as indicated in the sketch below and/or adding support for refining the behaviour of individual units through state machines (e.g. if my health is < 30%, change my mode to evasive).

[[model.png]]

### The simulator
Clearly, we should try to reuse as much code as possible from existing initiatives. Building on the Battlecode simulator (JVM-based) is one option but **we need the input of the community** here on potential alternatives.

More options:
* [Battle of Wesnoth](https://www.wesnoth.org/), which is a mature open source RTS with Lua APIs for scripting the AI.
* [Widelands](https://wl.widelands.org/): real-time, but it's more of a resource trading game (Settlers clone?). Uses Lua for scripting.
* [0 AD](https://play0ad.com/): still in alpha, inspired by Age of Empires. Uses JavaScript for scripting.
* [Warzone 2100](http://wz2100.net/): futuristic, uses JavaScript for scripting.

We'd need to first manually try to do a simple proof of concept of what we'd need to generate, and compare across games. Volunteers?

### Participation
If you are interested in joining this initiative, please create an issue and we'll grant you access to the repository. The team currently consists of

* Dimitris Kolovos (University of York)
* Antonio Garcia-Dominguez (Aston University)
