#Text Adventure Wiki

This file is located at C++/TextAdventureHardcore and is a huge WIP.

---
##Navigating

To navigate around, use the commands E, W, S, and N to go in the cardinal directions. You may use Medkits to heal your health as you travel.

You will come across many different places above ground: Forests, Swamps, Deserts, Cave Entrances, and Glades. 

Each, with the exception of Glades and Cave Entrances, are roamed by monsters. If you enter a tile with a monster, than you are forced into combat. 

You may venture down into the underground at Cave Entrances.

Glades are where you get quests. 

However, the underground has different areas: Caverns, Tunnels, Caves, and Stairways.

All of these, with the exception of Stairways, are roamed by monsters. If you enter a tile with a monster, you are forced into combat. As you go deeper, the enemies are harder.

You may either travel up or down with Stairways.

##Combat

Once you enter a tile with a monster, you enter combat. You cannot run, and must fight until either you or your enemy is slain.

To fight, you can either use a Big Slash, Quick Slash, Dodge, or Medkit. 

Big Slash deals more damage, but has a higher chance of missing.

Quick Slash deals less damage, but has a lower chance of missing.

Dodge has a chance of blocking all damage.

Medkit uses a medkit from your inventory, and restores your health to 1000.

When you kill an enemy, you either loot armor or a medkit off of them. Armor increases your defense by one. 

You block the amount of damage on every attack equal to your defense.

##Quests

The main quest is to defeat the boss at (99, 99, 0), although you can pick up side quests on the way.

##AI

The AI that I (Zach) Created is the file AIVersion.cpp, it plays fairly well, only dying when it can't survive. 