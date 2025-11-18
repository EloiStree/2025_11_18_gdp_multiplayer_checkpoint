# 2025_11_18_gdp_multiplayer_checkpoint

I’m building a system to create a multiplayer checkpoint race for drones.

For teaching or single-player, making a basic checkpoint system is easy:
You simply check whether a **Node** exists and trigger a signal when its state changes.
See [https://github.com/EloiStree/2025_11_18_gdp_single_player_checkpoint](https://github.com/EloiStree/2025_11_18_gdp_single_player_checkpoint/tree/main)

What I want is the ability to support **split-screen races** or **ghost races**.
The aim is to have 4-64 drones competing in the same screen.
4-8-12-16 are humans playing on the same TV.
16-64 are code of a classroom executed at the same time.

### Example race rules

* Players have 10–30 seconds to complete the race.
* Any player who doesn’t hit a required checkpoint within the time limit is eliminated.
* After that, we compare the high scores.

### Technical approach

Using the IID format that my game already uses, I need to associate each player’s **Node3D** with the *current* and *previous* checkpoints.
This allows me to detect whether the player passed through the spherical checkpoint zone in the map.
Then I check and store this using the player’s **integer network ID**.

