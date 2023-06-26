The goal of the game is to score points by placing letters on the board to form words. Two players take turns to play their letters, and once the game ends, the player with the most points wins.

# Interface

![interface](https://github.com/Thomilist/wordfeud/assets/66553086/031baa1a-8fa1-4785-81fd-d1ea7ed20459)

As shown on the picture above, the interface can be divided into seven elements:

1. Menu bar
2. Header
3. Board
4. Proposed play display
5. Hand
6. Buttons
7. Letter pool display

Now that these have been named, we can move on to more detailed explanations with greater ease.

# Header

The header contains a bit of information about the ongoing game. Each players name and score is displayed at the sides, with an indication below the score showing whose turn it is. In the middle, the header also displays information about the last turn - which player made what play and for how many points.

# Tiles and letters

There are two types of tile: _normal_ and _wildcard_. Normal tiles represent a single letter, and they are labeled with a points value in the top right corner. 

![normal letter](https://github.com/Thomilist/wordfeud/assets/66553086/055d1324-9504-442b-9c3f-2379b8bdc47a)

On the other hand, wildcard tiles do not represent a specific letter. Instead, the tile is drawn blank. When placed on the board, it will prompt the player to choose which letter the tile will represent. Placing a wildcard tile back in the hand will unset the letter. Wildcards are very flexible, but the downside is that they have a value of 0 points.

![wildcard letter](https://github.com/Thomilist/wordfeud/assets/66553086/3c9c4a27-ec09-4dd6-bd91-8872d7ca8418)

In a typical game, the majority of the tiles will be of the normal, fixed-letter variety, while only a couple of wildcard tiles will be present.

# The hand

Each player has a hand with seven spaces for tiles. At the start of a player's turn, letters will be drawn at random from the letter pool and added to the player's hand until either the hand is full or the letter pool is empty. The letter pool display at the bottom right of the interface shows how many letters remain to be drawn. 

Tiles can also be moved around in the hand. Left-clicking on a tile will _select_ it, and it will now follow the mouse. With a tile selected, left-clicking on an empty space will place it in that space. Alternatively, left-clicking on another tile will place the selected tile in its place, instead selecting the other tile. Another way to move tiles around is to use the _shuffle_ button. Pressing the shuffle button will randomly reorder the tiles in hand. This can help identify potential words that can be made.

If the player is not happy with the tiles in hand, and there are still tiles remaining in the letter pool, the _swap_ button can be used. Pressing the swap button enters swap mode, and left-clicking on the tiles in hand will now mark or unmark them for swapping. Marked tiles have a red cross drawn over them. In swap mode, two new buttons are available: _confirm_ and _cancel_. If at least one tile is marked for swapping, pressing the confirm button will return the marked tiles to the letter pool, and then randomly draw tiles to fill up their spaces. Swap mode is then exited, and the player's turn is ended. Pressing cancel will instead exit swap mode without swapping any tiles and without ending turn.

# The board

The board is where the magic happens. It is here that letters are placed to form words, and words are converted into points. The board has 225 spaces arranged in a 15x15 grid. Most of the spaces are dark grey and have no special effects, but a few of the spaces are different. In the middle of the board is the light grey _start_ space. The first word to be placed must cover the start space, but aside from that, it has no additional effects. Then there are more colourful spaces with _modifiers_, which can greatly contribute to a player's score if used well. We will get back to the modifiers in a moment.

Placing tiles on the board works the same way as in the hand. Select a tile from the hand by left-clicking on it, and place it on the board by left-clicking again on an empty space on the board. This tile is now considered _proposed_ and will be drawn slightly darker. Like tiles in the hand, proposed tiles are still free to be selected and moved around, and left-clicking on a proposed tile with a tile already selected will switch them around. Proposed tiles can also be returned to the hand, either manually or by using the _clear_ button. When at least one tile is proposed, the clear button becomes available, and pressing it will return all proposed tiles to the hand.

With one or more tiles proposed, the _play_ button is available. Pressing the play button will attempt to validate the words formed by the proposed tiles, and, if successful, will calculate the points value of the play and lock the proposed letters in place. The player's turn is then ended, and the newly-locked tiles will be drawn with a yellow tint until the end of the next turn, at which point they will return to their original white colouring.

# Word validation

For a play to be accepted, its placement must be valid, and any and all words formed must be found in the game's dictionary. 

The placement rules dictate that the proposed tiles may only be placed in a single line, either horisontally or vertically. Additionally, the placement must be contiguous - no empty spaces are allowed between proposed tiles, but mixing proposed and previously-placed tiles is allowed. The placement must also be in direct contact (horisontally or vertically, but not diagonally) with previously-placed tiles, or, if no tiles have been placed yet, the placement must cover the start space. 

Words are formed horisontally from left to right and vertically from top to bottom, but not diagonally. Every proposed tile will attempt to form new words with the tiles it is in direct contact with, both horisontally and vertically; along the proposal and across it. Single-letter words are not counted unless it is the first word to be played (meaning only a single tile is placed on the start space). 

Every word formed with the proposed tiles, both along and across the proposal, is looked up in the dictionary, and only if all proposed words are found in the game's dictionary is the play accepted.

In addition to running when a player locks in a play, the validation check is also performed every time a tile is proposed or unproposed. The result of the validation is shown on the proposed play display. If the display shows _invalid_, the proposal did not pass validation. Pressing the play button will reveal why the proposal failed in more detail, either informing the player about invalid placement or, if the placement is valid, invalid words.

# Points calculation

Every letter included in the proposed words, both proposed and already placed, is counted towards the points calculation. Since proposed letters can each create up to two new words (horisontally and vertically), their value can count twice. 

The modifiers on the board affect the points calculation. These modifiers are _double letter_ (DL), _triple letter_ (TL), _double word_ (DW) and _triple word_ (TW). A modifier is applied if a play is locked in with a tile proposed on top of it. A modifier can only apply on a single turn, and will thus have no effect under previously-placed tiles. However, under proposed tiles, the modifier is applied once for every word the tile is used in (so up to two times). The letter modifiers (DL and TL) are applied before word modifiers (DW and TW). As the names would suggest, double and triple letter modifiers will double or triple the points value of the letters proposed on top of them. Double and triple word modifiers, on the other hand, either double or triple the value of the entire words proposed on them. The modifiers are multiplicative, so a word spanning across two double word modifiers will have its points value multiplied by four. 

An additional 40 points is awarded if a player successfully uses all seven letters from the hand on a single turn. 

To help the player decide on their plays, the proposed play display will show the points value of the current proposal if it is found to be valid. 

## Ending the game

There are two ways for the game to end. The first option is if three turns in a row are passed. This would typically be the case if neither player can find a valid play and the letter pool is empty, meaning swapping is not an option. The second option is if the letter pool is empty and a player empties their hand. 

When the game ends, each player has the combined value of the letters in their hand substracted from their total score. This same amount is then added to the opponent's hand if theirs is empty. Then, the player with the highest score wins the game - or a draw is declared if the scores are equal.

# Menu items

The menu bar in the top left corner of the program contains a few different items, ranging from settings and high scores to help and updates.

## Game

The _game_ menu holds menu items related to the gameplay.

### New game

Shortcut: `F2`

Selecting this menu item will start a new game. If a game is already in progress, it will be interrupted, and its results will not be saved.

### Records

Shortcut: `F3`

This menu item will open a dialog to display the highest scores that have been set. The dialog is split into three tabs: one for scores set by human players, one for AI, and one for both combined. Only the 50 best scores from humans and 50 from AI are saved, meaning up to 100 scores can be present on the combined leaderboard.

### Settings

Shortcut: `Esc`

The game settings are accessed through this menu item. Here you can choose the dictionary and associated letter pool to use, edit player names, adjust AI difficulty and more. Some of the cosmetic settings can be applied mid-game, but most settings only take effect from the start of a new game.

## Help

Aside from help, this is the place to go for those curious about the program itself.

### View help

Shortcut: `F1`

Opens the help page in a web browser. You probably already know this, since you're reading that exact help page right now.

### Check for updates

This menu item can be used to manually trigger an update check. The program will check the [releases](https://github.com/Thomilist/wordfeud/releases) here on GitHub, and a dialog box will inform the user if there is newer release available and provide a link to the release page if there is. It is not necessary to run this check manually, since it is performed automatically at program startup if no check has occurred in the preceding 24 hours.

### Open on GitHub

Selecting this item will open [`Thomilist/wordfeud`](https://github.com/Thomilist/wordfeud) here on GitHub. If you're curious about the inner workings of the game, then there's no better place to look!