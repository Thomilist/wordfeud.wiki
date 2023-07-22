The settings menu can be accessed from the menu bar in the top left corner of the program under Game, then Settings. All settings are applied when the program starts, some when a new game is started, and a few can be applied from the next turn or even immediately. The settings menu is divided into five groups: a general group, a startup group, a group for AI-specific settings, and two groups of player-specific settings (one for each player).

![settings](https://github.com/Thomilist/wordfeud/blob/main/docs/images/settings.png?)

# General

## Dictionary

Applies: next game<br>
Default: `English`

This setting allows the user to choose between the available dictionaries and their associated letter pools.

## Modifier distribution

Applies: next game<br>
Default: `Default`

Here, the user can choose if the modifiers on the board should be placed according to the default distribution, or if they should be spread out randomly. In either case, the start space is always in the middle.

## Letter colouring

Applies: immediately<br>
Default: `Default`

This settings determines the colour of the letters, both in hand and on the board. By default, letters and their points value is drawn in black. Changing this settings to `Player colour` will instead colour them according to the player that drew them from the letter pool - red for player 1 and blue for player 2. This does not affect the colour of the tiles themselves, only the writing.

# Startup settings

## Dictionaries to load

Applies: next program start<br>
Default: `Danish`, `English`

This setting controls which dictionaries are loaded at program startup. Only loaded dictionaries can be use for play and in the dictionary lookup tool. Every dictionary selected here adds to the startup time, but aside from memory usage, they have no performance impact once loaded.

# AI settings

The settings found here apply to the AI in general, and not just to one instance of the AI controlling a player.

## Minimum turn time

Applies: next turn<br>
Default: `2 seconds`

This is the minimum amount of time that will pass from the start of an AI's turn until the AI starts placing tiles on the board (or swaps or passes). Some turns may be longer than this value, specifically turns near the end of the game when many tiles are on the board, and especially turns where the AI has a wildcard in hand. The delay is especially relevant near the end of the game when the AI has fewer than seven tiles in hand, since finding the best play takes much less time then.

## Letter placing delay

Applies: next turn<br>
Default: `100 ms`

This is the delay that the AI will wait between placing each tile when it has decided on its move. This delay also applies when the AI decides to swap tiles.

# Player settings

This section describes two settings groups: _Player 1_ and _Player 2_. For settings where the default choice is different between the two, the default for player 1 is denoted before the default for player 2, separated by a forward slash (`/`).

## Name

Applies: next game<br>
Default: `Player 1`/`Player 2`

Here, the user can choose the display name for each player. Names can contain alphanumeric characters, underscores and spaces, and can be up to 26 characters long. If the setting _use random name_ is set, this setting is disabled and has no effect. If the _control_ setting is set to `AI`, the name will have ` [AI]` appended to it.

## Use random name

Applies: next game<br>
Default: `false`

Enabling this setting will cause the player to pick a name randomly from a pool of names. A new game will be picked at the start of every game. 

The names are stored alongside the program installation under `<installdir>/resources/names/`. Any `.txt` file placed here will be scanned at program start, and every line of text in the files will be added to the name pool. Included with the releases are a few files with names of public figures and fictional characters from a variety of contexts. These are intended as examples, and the user is free to edit the name pool to their liking.

## Control

Applies: next game<br>
Default: `Human`/`AI`

Each player can be controlled either with the mouse (and so presumably by a human) or by the program's AI. Any combination (Human vs. Human, Human vs. AI, AI vs. Human and AI vs. AI) is valid. Human vs. AI is subtly different from AI vs. Human, since player 1 always goes first.

## AI difficulty

Applies: next game<br>
Default: `30%`

This setting adjusts the proficiency of the AI. At the highest setting, 100%, the AI will always find the play that provides the most points on any given turn. At the lowest setting, 10%, the AI will miss out on many points, locking in mostly low-value plays or even passing turns entirely. 