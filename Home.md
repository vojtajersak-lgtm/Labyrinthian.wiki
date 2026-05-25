<html><body>
<!--StartFragment--><h1 dir="auto">Labyrinthian - Project Wiki</h1><p dir="auto">Welcome to the official Wiki for <strong>Labyrinthian</strong>, a 2D top-view pixel-art dungeon crawler developed as a JavaFX university project.</p><p dir="auto">This page provides a quick, basic overview of how to get the game running, how to control your character, and how to play. For the complete, detailed documentation -including extensive breakdowns of item mechanics, enemy AI behaviors, and specific design details -please refer to the full <a target="_blank" rel="noopener noreferrer nofollow" href="https://gitlab.fel.cvut.cz/B252_B0B36PJV/jersavoj/-/raw/main/Labyrinthian_user_manual.pdf?ref_type=heads&amp;inline=true"><strong>Labyrinthian User Manual PDF</strong></a>. You can also find all the relevant project documentation:<a target="_blank" rel="noopener noreferrer nofollow" href="https://gitlab.fel.cvut.cz/B252_B0B36PJV/jersavoj/-/raw/main/Labyrinthian_Technical_Documentation.pdf?ref_type=heads&amp;inline=true"> Labyrinthian Technical Documentation</a> and a detailed image of the <a target="_blank" rel="noopener noreferrer nofollow" href="https://gitlab.fel.cvut.cz/B252_B0B36PJV/jersavoj/-/blob/main/Labyrinthian.png?ref_type=heads">class diagram.</a></p><h2 dir="auto"><gl-emoji data-name="video_game" title="video game" data-unicode-version="6.0">🎮</gl-emoji> Game Overview</h2><p dir="auto">In <em>Labyrinthian</em>, you spawn in the top-left corner of a randomly generated maze. Your main objective is to explore the layout, locate the boss arena positioned right in the center, and defeat or pacify the boss to spawn an exit portal leading to the next floor.</p><p dir="auto">The game consists of a <strong>5-level base campaign</strong>, after which you can challenge your skills in an <strong>Endless Mode</strong> where enemies continuously scale in health and damage.</p><h2 dir="auto"><gl-emoji data-name="tools" title="hammer and wrench" data-unicode-version="7.0">🛠️</gl-emoji> Requirements &amp; Quick Start</h2><h3 dir="auto">Prerequisites</h3><p dir="auto">Before launching the game from your terminal, ensure your environment meets the following requirements:</p><ul dir="auto" bullet="*"><li dir="auto"><p dir="auto"><strong>Java:</strong> Runtime Environment (JRE) version <strong>21 or newer</strong>. *</p></li><li dir="auto"><p dir="auto"><strong>Apache Maven:</strong> Installed and properly configured in your system's environment path.</p></li></ul><h3 dir="auto">Command Line Launch Options</h3><p dir="auto">Navigate to the root directory of the project (where your <code>pom.xml</code> is located) and execute one of the following commands depending on your desired logging level:</p><ul dir="auto" bullet="*"><li dir="auto"><p dir="auto">Standard Play (Loggers Disabled by Default): <code>mvn javafx:run</code></p></li><li dir="auto"><p dir="auto">Basic Logging (Tracks core game processes): <code>mvn javafx:run -DlogLevel=INFO</code></p></li><li dir="auto"><p dir="auto">Debug Logging (Shows detailed entity state logs for development): <code>mvn javafx:run -DlogLevel=DEBUG</code></p></li></ul><h2 dir="auto"><gl-emoji data-name="joystick" title="joystick" data-unicode-version="7.0">🕹️</gl-emoji> Controls &amp; HUD Quick Reference</h2><h3 dir="auto">Keyboard Controls</h3><p dir="auto">The game relies entirely on keyboard inputs for movement and combat actions, while menus are navigated using left mouse clicks.</p><div><div>
Action | Key Input
-- | --
Movement | W (Up), S (Down), A (Left), D (Right)
Attack | SPACEBAR (Must be pressed individually for each swing)
Interact | E (Pick up items, talk to NPCs, attempt Boss transformation)
Use Item | Q (Uses the currently active item slot)
Delete Item | F (Discards the item in your active slot)
Select Slot | 1 to 5 (Sets the corresponding inventory slot as active)
Pause Menu | ESC

</div></div><h3 dir="auto">Head-Up Display (HUD)</h3><ul dir="auto" bullet="*"><li dir="auto"><p dir="auto"><strong>Health:</strong> Visible in the top-left corner. Every full heart represents <strong>2 Health Points (HP)</strong>, and a half-heart represents <strong>1 HP</strong>.</p></li><li dir="auto"><p dir="auto"><strong>Inventory:</strong> Located at the bottom-center. It features <strong>1 permanent weapon slot</strong> (always active) and <strong>5 consumable item slots</strong>. Your currently selected item slot is highlighted by a <strong>thick yellow border</strong>.</p></li></ul><h2 dir="auto"><gl-emoji data-name="crossed_swords" title="crossed swords" data-unicode-version="8.0">⚔️</gl-emoji> Basic Mechanics Cheat Sheet</h2><h3 dir="auto"><gl-emoji data-name="school_satchel" title="backpack" data-unicode-version="6.0">🎒</gl-emoji> Items &amp; Weapons</h3><p dir="auto">Items drop randomly when you destroy the <strong>clay pots</strong> scattered across dead ends of the maze.</p><ul dir="auto" bullet="*"><li dir="auto"><p dir="auto"><strong>Consumables:</strong> Range from terrain-modifying tools like the <em>CO2 Laser</em> (cuts through hedge walls) and <em>Rusty POGO stick</em> (jumps walls at the cost of self-damage) , to utility helpers like the <em>Yarn ball</em> (draws a red path behind you).</p></li><li dir="auto"><p dir="auto"><strong>Weapons:</strong> You start with a basic <em>Sword</em> that levels up and gains damage as you kill enemies. Breaking pots might yield the legendary <em>Ultimate Obliterator</em>, which grants infinite damage but permanently restricts your maximum health to 1 HP (half a heart).</p></li></ul><h3 dir="auto"><gl-emoji data-name="space_invader" title="alien monster" data-unicode-version="6.0">👾</gl-emoji> Enemies &amp; The Boss</h3><ul dir="auto" bullet="*"><li dir="auto"><p dir="auto"><strong>Common Enemies:</strong> Each floor spawns <strong>5 enemies</strong> outside the central arena. If you enter their line of sight, they chase you; if you kill them, you choose a permanent upgrade (+1 Max Heart or Sword Upgrade).</p></li><li dir="auto"><p dir="auto"><strong>The Boss:</strong> Found in the center arena. It fires a deadly 5-projectile cone at long range and unleashes a circular exploding Area of Effect (AOE) attack if you get too close.</p></li><li dir="auto"><p dir="auto"><strong>Alternative Resolution:</strong> Instead of slaying the boss, you can stand close and use a <em>SN-1C.K.E.R.S experimental bar</em>. This has a <strong>10% chance</strong> to peacefully transform the boss into a friendly NPC, letting you bypass the fight entirely.</p></li></ul><h3 dir="auto"><gl-emoji data-name="trophy" title="trophy" data-unicode-version="6.0">🏆</gl-emoji> Scoring Formula</h3><p dir="auto">Your score increases based on your actions and how fast you complete the layout (<span dir="">n</span> represents the current level number):</p><ul dir="auto" bullet="*"><li dir="auto"><p dir="auto"><strong>Kill Standard Enemy:</strong> <span dir="">+500 </span>* n</p></li><li dir="auto"><p dir="auto"><strong>Kill the Boss:</strong> <span dir="">+5000 </span>* n</p></li><li dir="auto"><p dir="auto"><strong>Transform the Boss:</strong> <span dir="">+10000 </span>* n</p></li><li dir="auto"><p dir="auto"><strong>Time Bonus:</strong> <span dir="">+50</span> for every single second saved if finished under <span dir="">150</span> seconds.</p></li></ul><blockquote dir="auto" multiline="false"><p dir="auto"><gl-emoji data-name="book" title="open book" data-unicode-version="6.0">📖</gl-emoji> <strong>Looking for more details?</strong> &gt; For exact descriptions of all effects (like the <em>Blinding stew</em> buffs) , menu layouts , or detailed survival strategies, open the <a target="_blank" rel="noopener noreferrer nofollow" href="https://gitlab.fel.cvut.cz/B252_B0B36PJV/jersavoj/-/raw/main/Labyrinthian_user_manual.pdf?ref_type=heads&amp;inline=true"><strong>Labyrinthian User Manual PDF</strong></a> included in this repository.</p></blockquote><!--EndFragment-->
</body>
</html># Labyrinthian - Project Wiki

Welcome to the official Wiki for **Labyrinthian**, a 2D top-view pixel-art dungeon crawler developed as a JavaFX university project.

This page provides a quick, basic overview of how to get the game running, how to control your character, and how to play. For the complete, detailed documentation -including extensive breakdowns of item mechanics, enemy AI behaviors, and specific design details -please refer to the full [**Labyrinthian User Manual PDF**](https://gitlab.fel.cvut.cz/B252_B0B36PJV/jersavoj/-/raw/main/Labyrinthian_user_manual.pdf?ref_type=heads&inline=true). You can also find all the relevant project documentation:[ Labyrinthian Technical Documentation](https://gitlab.fel.cvut.cz/B252_B0B36PJV/jersavoj/-/raw/main/Labyrinthian_Technical_Documentation.pdf?ref_type=heads&inline=true) and a detailed image of the [class diagram.](https://gitlab.fel.cvut.cz/B252_B0B36PJV/jersavoj/-/blob/main/Labyrinthian.png?ref_type=heads)

## :video_game: Game Overview

In _Labyrinthian_, you spawn in the top-left corner of a randomly generated maze. Your main objective is to explore the layout, locate the boss arena positioned right in the center, and defeat or pacify the boss to spawn an exit portal leading to the next floor.

The game consists of a **5-level base campaign**, after which you can challenge your skills in an **Endless Mode** where enemies continuously scale in health and damage.

## :tools: Requirements & Quick Start

### Prerequisites

Before launching the game from your terminal, ensure your environment meets the following requirements:

* **Java:** Runtime Environment (JRE) version **21 or newer**. \*
* **Apache Maven:** Installed and properly configured in your system's environment path.

### Command Line Launch Options

Navigate to the root directory of the project (where your `pom.xml` is located) and execute one of the following commands depending on your desired logging level:

* Standard Play (Loggers Disabled by Default): `mvn javafx:run`
* Basic Logging (Tracks core game processes): `mvn javafx:run -DlogLevel=INFO`
* Debug Logging (Shows detailed entity state logs for development): `mvn javafx:run -DlogLevel=DEBUG`

## :joystick: Controls & HUD Quick Reference

### Keyboard Controls

The game relies entirely on keyboard inputs for movement and combat actions, while menus are navigated using left mouse clicks.

<table>
<tr>
<td>

**Action**
</td>
<td>

**Key Input**
</td>
</tr>
<tr>
<td>

**Movement**
</td>
<td>

`W` (Up), `S` (Down), `A` (Left), `D` (Right)
</td>
</tr>
<tr>
<td>

**Attack**
</td>
<td>

`SPACEBAR` _(Must be pressed individually for each swing)_
</td>
</tr>
<tr>
<td>

**Interact**
</td>
<td>

`E` _(Pick up items, talk to NPCs, attempt Boss transformation)_
</td>
</tr>
<tr>
<td>

**Use Item**
</td>
<td>

`Q` _(Uses the currently active item slot)_
</td>
</tr>
<tr>
<td>

**Delete Item**
</td>
<td>

`F` _(Discards the item in your active slot)_
</td>
</tr>
<tr>
<td>

**Select Slot**
</td>
<td>

`1 `to `5` _(Sets the corresponding inventory slot as active)_
</td>
</tr>
<tr>
<td>

**Pause Menu**
</td>
<td>

`ESC`
</td>
</tr>
</table>

### Head-Up Display (HUD)

* **Health:** Visible in the top-left corner. Every full heart represents **2 Health Points (HP)**, and a half-heart represents **1 HP**.
* **Inventory:** Located at the bottom-center. It features **1 permanent weapon slot** (always active) and **5 consumable item slots**. Your currently selected item slot is highlighted by a **thick yellow border**.

## :crossed_swords: Basic Mechanics Cheat Sheet

### :school_satchel: Items & Weapons

Items drop randomly when you destroy the **clay pots** scattered across dead ends of the maze.

* **Consumables:** Range from terrain-modifying tools like the _CO2 Laser_ (cuts through hedge walls) and _Rusty POGO stick_ (jumps walls at the cost of self-damage) , to utility helpers like the _Yarn ball_ (draws a red path behind you).
* **Weapons:** You start with a basic _Sword_ that levels up and gains damage as you kill enemies. Breaking pots might yield the legendary _Ultimate Obliterator_, which grants infinite damage but permanently restricts your maximum health to 1 HP (half a heart).

### :space_invader: Enemies & The Boss

* **Common Enemies:** Each floor spawns **5 enemies** outside the central arena. If you enter their line of sight, they chase you; if you kill them, you choose a permanent upgrade (+1 Max Heart or Sword Upgrade).
* **The Boss:** Found in the center arena. It fires a deadly 5-projectile cone at long range and unleashes a circular exploding Area of Effect (AOE) attack if you get too close.
* **Alternative Resolution:** Instead of slaying the boss, you can stand close and use a _SN-1C.K.E.R.S experimental bar_. This has a **10% chance** to peacefully transform the boss into a friendly NPC, letting you bypass the fight entirely.

### :trophy: Scoring Formula

Your score increases based on your actions and how fast you complete the layout (<span dir="">n</span> represents the current level number):

* **Kill Standard Enemy:** <span dir="">+500 </span>\* n
* **Kill the Boss:** <span dir="">+5000 </span>\* n
* **Transform the Boss:** <span dir="">+10000 </span>\* n
* **Time Bonus:** <span dir="">+50</span> for every single second saved if finished under <span dir="">150</span> seconds.

> :book: **Looking for more details?** \> For exact descriptions of all effects (like the _Blinding stew_ buffs) , menu layouts , or detailed survival strategies, open the [**Labyrinthian User Manual PDF**](https://gitlab.fel.cvut.cz/B252_B0B36PJV/jersavoj/-/raw/main/Labyrinthian_user_manual.pdf?ref_type=heads&inline=true) included in this repository.Labyrinthian - Project WikiWelcome to the official Wiki for Labyrinthian, a 2D top-view pixel-art dungeon crawler developed as a JavaFX university project.This page provides a quick, basic overview of how to get the game running, how to control your character, and how to play. For the complete, detailed documentation -including extensive breakdowns of item mechanics, enemy AI behaviors, and specific design details -please refer to the full [Labyrinthian User Manual PDF](https://gitlab.fel.cvut.cz/B252_B0B36PJV/jersavoj/-/raw/main/Labyrinthian_user_manual.pdf?ref_type=heads&inline=true). You can also find all the relevant project documentation:[ Labyrinthian Technical Documentation](https://gitlab.fel.cvut.cz/B252_B0B36PJV/jersavoj/-/raw/main/Labyrinthian_Technical_Documentation.pdf?ref_type=heads&inline=true) and a detailed image of the [class diagram.](https://gitlab.fel.cvut.cz/B252_B0B36PJV/jersavoj/-/blob/main/Labyrinthian.png?ref_type=heads)🎮 Game OverviewIn Labyrinthian, you spawn in the top-left corner of a randomly generated maze. Your main objective is to explore the layout, locate the boss arena positioned right in the center, and defeat or pacify the boss to spawn an exit portal leading to the next floor.The game consists of a 5-level base campaign, after which you can challenge your skills in an Endless Mode where enemies continuously scale in health and damage.🛠️ Requirements & Quick StartPrerequisitesBefore launching the game from your terminal, ensure your environment meets the following requirements:Java: Runtime Environment (JRE) version 21 or newer. *Apache Maven: Installed and properly configured in your system's environment path.Command Line Launch OptionsNavigate to the root directory of the project (where your pom.xml is located) and execute one of the following commands depending on your desired logging level:Standard Play (Loggers Disabled by Default): mvn javafx:runBasic Logging (Tracks core game processes): mvn javafx:run -DlogLevel=INFODebug Logging (Shows detailed entity state logs for development): mvn javafx:run -DlogLevel=DEBUG🕹️ Controls & HUD Quick ReferenceKeyboard ControlsThe game relies entirely on keyboard inputs for movement and combat actions, while menus are navigated using left mouse clicks.ActionKey InputMovementW (Up), S (Down), A (Left), D (Right)AttackSPACEBAR (Must be pressed individually for each swing)InteractE (Pick up items, talk to NPCs, attempt Boss transformation)Use ItemQ (Uses the currently active item slot)Delete ItemF (Discards the item in your active slot)Select Slot1 to 5 (Sets the corresponding inventory slot as active)Pause MenuESCHead-Up Display (HUD)Health: Visible in the top-left corner. Every full heart represents 2 Health Points (HP), and a half-heart represents 1 HP.Inventory: Located at the bottom-center. It features 1 permanent weapon slot (always active) and 5 consumable item slots. Your currently selected item slot is highlighted by a thick yellow border.⚔️ Basic Mechanics Cheat Sheet🎒 Items & WeaponsItems drop randomly when you destroy the clay pots scattered across dead ends of the maze.Consumables: Range from terrain-modifying tools like the CO2 Laser (cuts through hedge walls) and Rusty POGO stick (jumps walls at the cost of self-damage) , to utility helpers like the Yarn ball (draws a red path behind you).Weapons: You start with a basic Sword that levels up and gains damage as you kill enemies. Breaking pots might yield the legendary Ultimate Obliterator, which grants infinite damage but permanently restricts your maximum health to 1 HP (half a heart).👾 Enemies & The BossCommon Enemies: Each floor spawns 5 enemies outside the central arena. If you enter their line of sight, they chase you; if you kill them, you choose a permanent upgrade (+1 Max Heart or Sword Upgrade).The Boss: Found in the center arena. It fires a deadly 5-projectile cone at long range and unleashes a circular exploding Area of Effect (AOE) attack if you get too close.Alternative Resolution: Instead of slaying the boss, you can stand close and use a SN-1C.K.E.R.S experimental bar. This has a 10% chance to peacefully transform the boss into a friendly NPC, letting you bypass the fight entirely.🏆 Scoring FormulaYour score increases based on your actions and how fast you complete the layout (n represents the current level number):Kill Standard Enemy: +500 * nKill the Boss: +5000 * nTransform the Boss: +10000 * nTime Bonus: +50 for every single second saved if finished under 150 seconds.📖 Looking for more details? > For exact descriptions of all effects (like the Blinding stew buffs) , menu layouts , or detailed survival strategies, open the [Labyrinthian User Manual PDF](https://gitlab.fel.cvut.cz/B252_B0B36PJV/jersavoj/-/raw/main/Labyrinthian_user_manual.pdf?ref_type=heads&inline=true) included in this repository.
