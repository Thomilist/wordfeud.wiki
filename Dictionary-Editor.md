The dictionary editor is a tool which facilitates the creation, editing and deletion of dictionaries. To create a dictionary, the user supplies a list of words and defines the letter pool, saving the dictionary under a name that can then be found in the settings menu.

## Launcher

![dictionary editor launcher](https://github.com/Thomilist/wordfeud/blob/main/docs/images/dictionary_editor_launcher.png)

When opening the dictionary editor, the user is first presented with a small dialog - the dictionary editor "launcher". The user can choose one of five different actions and, when applicable, can choose one of the existing dictionaries.

Choosing "Create new" disables the dictionary selection, since no dictionary is required when starting from scratch. This will launch the editor with no word source specified and with a blank letter pool.

With "Open copy of existing", it is of course necessary to specify which dictionary to copy. The editor will fill out the word source(s) and the letter pool with the exact same contents as the specified dictionary, but the name will be different to avoid overwriting the original.

Selecting "Edit existing" works the same way as "Open copy of existing", except the name of the source is used without modification. This means that saving this dictionary will overwrite the original. 

Using "Export existing", the editor will not be launched. Instead, the user will be prompted to choose a directory, which the files of the specified dictionary will be copied into. These files will be placed in a subdirectory named the same as the source dictionary, which will be created if it does not already exist. Exporting will _not_ overwrite existing files. 

Finally, "Delete existing" is used when a dictionary should be permanently removed. This cannot be undone, so be careful!

If all dictionaries are deleted, the program instead loads a few internally-stored dictionaries to ensure the game remains playable. In this case, only the "Create new" and "Export existing" options are available from the dictionary editor launcher.

## Editor

![dictionary editor](https://github.com/Thomilist/wordfeud/blob/main/docs/images/dictionary_editor.png)

The editor is split into three panes for the word list, letter pool and dictionary name respectively.

### Word list

#### Word list source

The word list source is what defines the valid words. It must be a single plain text file (.txt) containing one word per line. Duplicate words are allowed, since they will only be included once. To specify the file, simply click on the [...] button to the right of the input line and select the file via the dialog. The word list source is mandatory.

#### Biased words source

The list of biased words defines the words that AI-controlled players are more likely to play than other words. This can add a bit of "personality" to the AI opponent. As with the word list source, the biased words must be contained in a single plain text file (.txt) with one word per line. Duplicate words are still allowed, and any words present in the biased words source are also included in the main word list. Again, the [...] button is used to select the source file. Biased words are optional, and the source file can be deselected again using the "Clear" button.

### Letter pool

The letter pool defines which tiles are available. An entry in the letter pool is characterised by three properties: text, count and points.

The text is typically one character (usually a letter), but it can be multiple. It is printed on the middle of the tile and is used to form words when the tile is placed on the board. If the text field is completely empty, the tile becomes a wildcard tile, which will prompt the user to pick a letter from all the other entries in the pool.

The count defines how many instances of the tile should be added to the pool. For a comfortable playing experience, letters that appear in many words should be plentiful, whereas less frequently used letters should be added in a more limited amount.

Finally, the points determine the value of a tile. Typically, common letters are worth few points, whereas rarer and harder-to-use letters have a higher value. Wildcard tiles are traditionally worth zero points, but this is not mandatory. The points value is drawn in the top right corner of the tile unless it is zero, in which case it is hidden. Negative values are also allowed, but are not used in the official letter pools.

To add a tile to the letter pool, the form should be filled out with the desired values for text, count and points. An example of the tile is drawn next to the form, and clicking the "Add to Pool" button will add an entry to the letter pool with the specified properties. Duplicates of any sort are allowed, be it the same text with different counts or points values, or even completely identical entries, and they will all be added to the letter pool.

Removing tiles from the letter pool is done by first selecting one or more entries in the table, then clicking the "Remove Selected" button. An entry is considered selected if any space in its column is highlighted.

To help the user evaluate the quality and completeness of a dictionary, the editor shows a bit of information about the letter pool being edited. The entries (columns) in the table are counted, and both the total count and the number of unique entries is shown. The number of unique letters excluding wildcards is also shown. This count corresponds to the number of options shown when a player places a wildcard tile. Additionally, the counts for all the entries are summed up and shown in total, as well as in wildcard and normal (non-wildcard) terms. Finally, the points values for all the tiles are summed up, and the average tile points value is displayed alongside the total.

### Dictionary name

The dictionary name determines the path that the dictionary is saved to and the name it is displayed with. This means that saving with a name that is already in use will overwrite the existing dictionary. The editor will indicate if a name in use below the input line.

When launching with "Create new" or "Open copy of existing", the editor ensures that a unique name is suggested. With "Edit existing", the name of the selected dictionary is used without modification. However, the name can be changed at will, and it is the dictionary name - not the launch mode - that determines the save path and whether or not overwriting occurs.

## Raw files

The dictionary editor exists because the program is fairly strict about file names and content formats, but the underlying dictionary files can be accessed directly if need be. The dictionaries are located within the installation directory under `resources/dictionaries/`. 

For a dictionary to be considered valid, a few conditions must be met. First, there must exist a directory with the name of the dictionary. Second, this directory _must_ contain at least two files: the word list and the letter list. Optionally, the biased words may also be present here. The file names must follow a strict naming scheme. For the word list, letter list and biased words list, the file names should be the name of the dictionary followed by `-words.txt`, `-letters.csv` and `-biased-words.txt` respectively. For the English dictionary, this corresponds to the following file structure:

```
<installation directory>
├── wordfeud.exe
└── resources
    └── dictionaries
        └── English
            ├── English-biased-words.txt
            ├── English-letters.csv
            └── English-words.txt
```

The lists of words and biased words both follow the same format: plain text (.txt) with a single word per line. Order is irrelevant, and duplicates are allowed. The biased words are intended to be a subset of the main word list, but this is not required, since all biased words are automatically loaded into the main word list as well. The program does not distinguish between lower and upper case letters, since all words are converted to full upper case when loaded. An excerpt from the included English word list is shown here:

```
...
driftwood
drighten
drightin
drygoodsman
dryhouse
drying
dryinid
dryish
drily
dryly
drill
drillability
...
```

The letter list is a plain text file formatted as comma-separated values (.csv). Each line corresponds to one entry in the letter pool specification, with the format being `text,count,points`. All letter text should be uppercase, and the count and points values should be integers. The count must be at least 1, but the points can be any integer, though extreme values may not display properly. There must be exactly three columns (two commas) for a line to be counted towards the letter pool. Duplicate entries are allowed, and they will all be added.

To add 5 tiles with the letter D with a value of 2, the line `D,5,2` should be used. To add 2 wildcard tiles with a value of 0, the line `,2,0` should be used, leaving the `text` portion completely empty. The default English letter list is as follows:

```
A,10,1
B,2,4
C,2,4
D,5,2
E,12,1
F,2,4
G,3,3
H,3,4
I,9,1
J,1,10
K,1,5
L,4,1
M,2,3
N,6,1
O,7,1
P,2,4
Q,1,10
R,6,1
S,5,1
T,7,1
U,4,2
V,2,4
W,2,4
X,1,8
Y,2,4
Z,1,10
,2,0
```