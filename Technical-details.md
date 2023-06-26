This section is provided for the curious minds who would like to understand a little bit more about what goes on behind the scenes.

# Player AI

Internally, the AI is referred to as _Player AI_. It is built on top of the normal _Player_ class, which already holds the name, score, hand and much more. Player AI then handles communication with the game, as well as packaging the work that will be carried out by a set of _Player AI Workers_ to figure out the best play.

## Finding the best play

At its core, Player AI only has one job: to find the best play. There are at least a few different approaches to this problem. One approach could be to filter out words from the dictionary based on the letters available, and then figure out which of the remaining possibilities fit on the board. Another approach is to simply evaluate all possible combinations of letters and placements. 

But what makes a play the *best*? Is it simply the amount of points it yields here and now? Should there be value assigned to the act of spending more letters so that you cycle through more letters, leaving fewer for your opponent? And what about assessing future possibilities? Should the AI keep track of which letters have been played, thereby knowing more about what's left in the letter pool? Should it sacrifice points here and now in favour of setting up for a higher value play on a future turn? Should it consider the opponent's options as well and try to mitigate these? 

These and more are all questions worth asking when designing a Wordfeud AI, but they should be held up against tangible design goals. For Player AI, these were the following:

- It must be a strong opponent; it should beat the average player handily.
- It must be fast; turns should be measured in seconds, not minutes, and a full game of AI vs. AI should be concluded in only a few minutes.
- It must be error-free; invalid plays, softlocks and hardlocks are not acceptable and should never occur.
- It does not have to be perfect; it is okay disregard pieces of information, to miss the "best" play (if this is even possible to define objectively), and to lose to top-level players or a perfect opponent.

### Algorithm

The algorithm chosen for Player AI is based on the brute-force approach mentioned earlier, where every combination of letters and placements is evaluated in search of the highest value play here and now. Future concerns are disregarded completely. This approach was chosen for its algorithmic simplicity, allowing for functioning and correct code to be written and understood with less difficulty. Had it proven not to live up to the stated design goals, a different approach would have been considered.

To cover every possibility, the algorithm iterates over every space twice: once horisontally and once vertically. This means every space will be tried as the starting point of a word in both directions. On this space, the algorithm checks if the space is out of bounds or if there is already a letter placed here. If those checks pass, the algorithm then iterates over the available letters in hand. For each of the available letters, it will place it on the current space, mark it as unavailable in the hand, evaluate the proposed play, and then finally invoke itself recursively on the next tile in the line - this time with one fewer letter available to iterate over. An additional iteration step is inserted for wildcard letters to allow them to assume every possible value. When the call stack is finally unwound, every combination of letters has been evaluated, and the best play starting on this space and going in the chosen direction has been found. Repeat for both directions and every space, and this covers the entire board.

Pseudocode describing the algorithm can be seen below. The real code is available in [PlayerAIWorker.cpp](https://github.com/Thomilist/wordfeud/blob/main/src/PlayerAIWorker.cpp#L154).

```
for (direction in {horisontal, vertical})
{
    for (space in board)
    {
        findPlayRecursively(space)
    }
}

findPlayRecursively(space)
{
    if (space.outOfBounds())
    {
        return
    }

    if (space.isOccupied())
    {
        findPlayRecursively(space + 1)
        return
    }

    for (letter in hand)
    {
        if (letter is unavailable)
        {
            continue
        }
        
        if (letter is wildcard)
        {
            for (value in alphabet)
            {
                letter = value
                tryLetterAndRecurse(letter, space)
            }
        }
        else
        {
            tryLetterAndRecurse(letter, space)
        }
    }
}

tryLetterAndRecurse(letter, space)
{
    space.placeLetter(letter)
    letter.markUnavailable()
    evaluateProposedPlay()

    tryLetter(space + 1)

    space.removeLetter(letter)
    letter.markAvailable()
    return
}
```

### Optimisations

The basic algorithm is not particularly efficient. It completely disregards the positions of existing letters on the board, and frequently attempts to validate words that are obviously invalid from placement alone. This means a lot of irrelevant spaces are tried, and for every attempt, an expensive placement check is carried out. Should the placement check pass, collection and validation of all the words is also a costly affair. This all results in very long turn times, often more than a minute long even for simple plays.

When the aim is to reduce computation time, there are (in very broad terms) two options: make the code do less, or throw more hardware at the problem. As it turns out, Player AI has obvious steps to take down both paths. Let's first start by doing less, since these optimisations will benefit all users regardless of hardware.

#### Ignoring irrelevant lines

In the actual code, iterating over all the spaces on the board is done by first iterating over the two directions (horisontal and vertical), then iterating over the lines that align with these directions (from index 0 to 14), and finally iterating within these lines (again from index 0 to 14 since the board is a perfect square). 

In many cases, some lines on the board will be completely irrelevant, as no matter how many letters are placed in any position along them, the placement will be invalid. An example of such a case can be seen on the picture below, where the irrelevant lines have been marked with red:

![irrelevant_lines](https://github.com/Thomilist/wordfeud/assets/66553086/125adc68-f197-48ef-917b-dfdf8e1563d9)

Finding the irrelevant lines is trivial: If there is no letter on or adjacent to the line, and if the start space is not on the line, then the line is irrelevant. It can then be skipped entirely when iterating over the lines on the board, saving countless meaningless checks. 

#### Pre-validating placements

#### Exiting word evaluation early

#### More efficient implementations

## Difficulty

# Boards

