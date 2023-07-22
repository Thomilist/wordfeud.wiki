The dictionary editor is a tool which facilitates the creation, editing and deletion of dictionaries. To create a dictionary, the user supplies a list of words and defines the letter pool, saving the dictionary under a name that can then be found in the settings menu.

## Launcher

![dictionary editor launcher](https://github.com/Thomilist/wordfeud/blob/main/docs/images/dictionary_editor_launcher.png)

When opening the dictionary editor, the user is first presented with a small dialog - the dictionary editor "launcher". The user can choose one of four different actions and, when applicable, can choose one of the existing dictionaries.

Choosing "Create new" disables the dictionary selection, since no dictionary is required when starting from scratch. This will launch the editor with no word source specified and with a blank letter pool.

With "Open copy of existing", it is of course necessary to specify which dictionary to copy. The editor will fill out the word source(s) and the letter pool with the exact same contents as the specified dictionary, but the name will be different to avoid overwriting the original.

Selecting "Edit existing" works the same way as "Open copy of existing", except the name of the source is used without modification. This means that saving this dictionary will overwrite the original. 

Finally, "Delete existing" is used when a dictionary should be permanently removed. This cannot be undone, so be careful!

## Editor

![dictionary editor](https://github.com/Thomilist/wordfeud/blob/main/docs/images/dictionary_editor.png)

The editor is split into three panes for the word list, letter pool and dictionary name respectively.

### Word list

#### Word list source

The word list source is what defines the valid words. It must be a single plain text file (.txt) containing one word per line. Duplicate words are allowed, since they will only be included once. To specify the file, simply click on the [...] button to the right of the input line and select the file via the dialog. The word list source is mandatory.

#### Biased words source

The list of biased words defines the words that AI-controlled players are more likely to play than other words. This can add a bit of "personality" to the AI opponent. As with the word list source, the biased words must be contained in a single plain text file (.txt) with one word per line. Duplicate words are still allowed, and any words present in the biased words source are also included in the main word list. Again, the [...] button is used to select the source file. Biased words are optional, and the source file can be deselected again using the "Clear" button.

### Letter pool



### Dictionary name

The dictionary name determines the path that the dictionary is saved to and the name it is displayed with. This means that saving with a name that is already in use will overwrite the existing dictionary. The editor will indicate if a name in use below the input line.

When launching with "Create new" or "Open copy of existing", the editor ensures that a unique name is suggested. With "Edit existing", the name of the selected dictionary is used without modification. However, the name can be changed at will, and it is the dictionary name - not the launch mode - that determines the save path and whether or not overwriting occurs.

## Raw files