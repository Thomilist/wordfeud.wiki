This section is provided for the curious minds who would like to understand a little bit more about what goes on behind the scenes.

# The dictionary

At the heart of any word game is the dictionary, and `Thomilist/wordfeud` is no exception. However, to cover a full language, such a dictionary needs to be massive. Indeed, the English dictionary used in `Thomilist/wordfeud` contains more than 370,000 unique words. That raises an important question: How do you scan the entire dictionary to find out if a word is valid while maintaining a responsive user experience? 

The answer: You don't. Well, you *do* maintain a responsive user experience, of course, but with the right choice of data structure, dictionary iteration can be all but eliminated. Introducing the [*hash table*](https://en.wikipedia.org/wiki/Hash_table): By using a hashing function on the words in order to produce their indices, their positions in the dictionary are given away by the words themselves. Some iteration may still occur if multiple words yield the same value from the hashing function, but this takes vanishingly little time to sift through compared to the full dictionary.

Populating the hash table with words does take a short moment, however. In fact, at program startup, the vast majority of the time is spent doing exactly that. Of course, the little bit of extra time spent hashing every word at startup is well worth it for the major performance gains the entire rest of the session.

# Player AI

Internally, the AI is referred to as _Player AI_. It is built on top of the normal _Player_ class, which already holds the name, score, hand and much more. Player AI then handles communication with the game, as well as packaging the work that will be carried out by a set of _Player AI Workers_ to figure out the best play.

## Finding the best play

At its core, Player AI only has one job: to find the best play. There are at least a few different approaches to this problem. One approach could be to filter out words from the dictionary based on the letters available, and then figure out which of the remaining possibilities fit on the board. Another approach is to simply evaluate all possible combinations of letters and placements. 

But what makes a play the *best*? Is it simply the amount of points it yields here and now? Should there be value assigned to the act of spending more letters so that you cycle through more letters, leaving fewer for your opponent? And what about assessing future possibilities? Should the AI keep track of which letters have been played, thereby knowing more about what's left in the letter pool? Should it sacrifice points here and now in favour of setting up for a higher value play on a future turn? Should it consider the opponent's options as well and try to mitigate these? 

These and more are all questions worth asking when designing a Wordfeud AI, but they should be held up against tangible design goals. For Player AI, these were the following:

1. It must be a strong opponent; it should beat the average player handily.
2. It must be fast; turns should be measured in seconds, not minutes, and a full game of AI vs. AI should be concluded in only a few minutes at most.
3. It must be error-free; invalid plays, softlocks and hardlocks are not acceptable and should never occur.
4. It does not have to be perfect; it is okay disregard pieces of information, to miss the "best" play (if this is even possible to define objectively), and to lose to top-level players or a perfect opponent.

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

    findPlayRecursively(space + 1)

    space.removeLetter(letter)
    letter.markAvailable()
    return
}
```

### Optimisations

The basic algorithm is not particularly efficient. It completely disregards the positions of existing letters on the board, and frequently attempts to validate words that are obviously invalid from placement alone. This means a lot of irrelevant spaces are tried, and for every attempt, an expensive placement check is carried out. Should the placement check pass, collection and validation of all the words is also a costly affair. This all results in very long turn times, often more than a minute long even for simple plays.

When the aim is to reduce computation time, there are (in very broad terms) two options: make the code do less, or throw more hardware at the problem. As it turns out, Player AI has obvious steps to take down both paths. Let's first start by doing less, since these optimisations will benefit all users regardless of hardware.

#### Skipping irrelevant lines

In the actual code, iterating over all the spaces on the board is done by first iterating over the two directions (horisontal and vertical), then iterating over the lines that align with these directions (from index 0 to 14), and finally iterating within these lines (again from index 0 to 14 since the board is a perfect square). 

In many cases, some lines on the board will be completely irrelevant, as no matter how many letters are placed in any position along them, the placement will be invalid. An example of such a case can be seen on the picture below, where the irrelevant lines have been marked with red:

![irrelevant_lines](https://github.com/Thomilist/wordfeud/blob/main/docs/images/irrelevant_lines.png)

Finding the irrelevant lines is trivial: If there is no letter on or adjacent to the line, and if the start space is not on the line, then the line is irrelevant. It can then be skipped entirely when iterating over the lines on the board, saving countless meaningless checks. 

#### Pre-validating placements

A human player can place letters wherever they please, so for them, the placement checks need to be rigorous. However, the placement habits of Player AI can be restricted and well-defined, so it should be possible to get away with a less thorough placement check here, or perhaps no placement check at all. After all, if it can be guaranteed that an invalid placement will never occur, why even check?

The original algorithm is actually already close to achieving this goal. Iterating in only one direction at a time, the proposed letters will always be contained within the same line, and since the algorithm only skips over spaces that already have letters on them, the proposals are guaranteed to be contiguous as well. This leaves only one requirement unmet: connection to the start space, either directly or through other letters. 

To fulfill the final requirement, the board is first run through what has here been called a _touch evaluation_. Every space on the board is assigned a touch value, either 0 or 1. When no letters have been placed, this assignment is trivial: the start space is assigned 1, and every other space is assigned 0. However, slightly more effort is required for touch evaluations of more developed boards. In these cases, every space on the board is iterated over, and for each one, its neighbouring spaces are checked. If any of the evaluated space's neighbouring spaces contain a letter, the evaluated space is assigned the touch value 1. Otherwise, it is assigned 0. This is perhaps more easily understood with a picture, as seen below:

![touch evaluation](https://github.com/Thomilist/wordfeud/blob/main/docs/images/touch_evaluation.png)

On the picture, spaces with touch value 1 have been marked, with touch value 0 being omitted for clarity. The result is a board perhaps more reminiscent of Minesweeper than Wordfeud. The touch evaluation is used in the algorithm right after a letter is placed, but before the proposed play is evaluated. The algorithm keeps track of a touch score, and whenever a letter is placed, the touch value of the space it is placed on is added to the touch score. If the score is greater than 0, that then means the proposal is connected to the start, either directly or through other letters, and only then is the proposal evaluated. Correspondingly, the touch value is subtracted from the touch score again once the letter is removed.

In addition to this, the touch evaluation is also used at an earlier stage of the algorithm to determine if a position is even relevant at all. While irrelevant lines have been filtered out already, there may still be spaces within the relevant lines which, based on placement rules and the number of available tiles, cannot yield a valid play if a word is started from there. To identify these irrelevant spaces within a line, the algorithm looks at each position together with the next spaces in the line until the spaces considered are equal in number to the available tiles in hand. If none of these spaces have a touch score of 1, the position is deemed irrelevant and no word forming attempts will start on it. Naturally, this check is performed independently for the two directions (horisontal and vertical).

#### Exiting word evaluation early

This optimisation, while much simpler than the others, is still very beneficial to the performance of the algorithm. Originally, the placement validation and word evaluation were developed with human players in mind. Here, performance is not critical, as evaluation is only trigged when proposing or unproposing a letter, or when pressing the play button. In the latter case, all words have to be evaluated, even if one is found invalid, since the game in this case displays a list of invalid words to the player. Therefore, the evaluation was implemented in a very simple, step-by-step manner: first check the placement, then find all the new words, and finally validate and score the words.

However, with the algorithm's brute-force approach, it only matters if any word is invalid, not how many or which ones. This means the evaluation can be optimised by simply reordering the operations: When finding the new words, each word should be validated immediately. As soon as a word is found to be invalid, the evaluation is aborted, and computation time is saved.

#### Avoiding duplicate lookups

Although all the tiles are unique in memory, some of them share key values. Many letters are represented more than once in the letter pool, but in terms of forming words, multiple instances of the same letter are all the same. With this in mind, yet another optimisation can be made. 

To cover all combinations, Player AI iterates over all the letters in hand recursively. This is necessary for a hand where all letters are unique, but as soon as duplicate letters are introduced, many of the dictionary lookups become redundant. To avoid these, all tried combinations at every recursion depth are logged in a [*hash table*](https://en.wikipedia.org/wiki/Hash_table), chosen here for its speed of insertion and retrieval, and because its lack of particular order is of no concern to this purpose. Before attempting validation or recursing further, whatever combination of letters is currently built up is tried against this hash table. If found, that means the combination has already been tried, and any further building upon it is cancelled, since no matter how the remaining letters are added, they will not yield a new combination.

Perhaps the most impactful result of this optimisation is felt when wildcard letters are involved. Since these can and, during Player AI computation, will assume every possible letter, they are guaranteed to act as duplicates to every other letter in hand. Avoiding duplicate dictionary lookups therefore yields a massive and much needed speedup with wildcard letters in hand.

#### More efficient implementations

Running less work through the same algorithms is one way to save time, but replacing an algorithm with a more efficient one, while typically less obvious to spot and more difficult to implement, is just as valid. An example of this is found in the word finding algorithm, which is run immediately after a successful placement check to determine which new words have been formed by a proposal.

In the original implementation, the word finding algorithm iterated over every line on the board, looking through the line one space at a time. When a letter was found, it would be noted, and every successive letter would be appended to the note. Once an empty space or the far edge of the board was reached, it would check if any of the noted letters were proposed this turn. If so, a new word was found. If not, and if there was more board left in the line, it would continue searching for a new word further down the line. Otherwise, it would simply return without finding a new word.

Once again, filtering out irrelevant lines was an obvious optimisation to make, with the only relevant lines being the ones containing a proposed letter, but the word finding algorithm was still needlessly inefficient. After all, the positions of the proposed letters are known in advance, so why not simply start looking from the proposed letters themselves rather than searching through entire lines? For this to work, the algorithm must look in all four directions from the proposed letters, searching left and right to potentially find a horisontal word, and above and below for a vertical word. To implement this, a [double-ended queue](https://en.wikipedia.org/wiki/Double-ended_queue) was used, allowing letters to be appended to both the front and back efficiently. Like before, the search is stopped when an empty space of the edge of the board is found, but with this implementation, it is no longer necessary to check if the word contains a proposed letter (it always does), and there is never a need to continue the search after the bounds of the word have been found. Of course, to save a bit more time and avoid including the same word multiple times, the algorithm should only be run on _one_ of the letters when searching in the direction _along_ the proposal.

#### Parallelisation

This is where doing less in the code ends and throwing more hardware at the problem begins. In computation, _parallelisation_ is the act of splitting up work into smaller chunks, which can then be executed in parallel. This is often also referred to as _multithreading_, since each chunk of work is assigned to its own thread to be run by the processor. For certain types of work and with modern, multi-core CPUs, this can result in major speedups. This is exactly the case for Player AI and its use cases.

A key to parallelisation is that each chunk of work should be independent of the others. This allows them to run in any order or indeed completely in parallel. Code constructs such as `for` loops can be obvious candidates for this, and Player AI is packed full of them. Before getting started, however, it is worth thinking about what type of hardware Player AI is targeting. Spawning a new thread for every loop iteration in the algorithm would result in many thousand threads, requiring a substantial supercomputer to run all of them in parallel. Additionally, many of the threads would have relatively little work to do, meaning the overhead of packaging and distributing the work, as well as creating and cleaning up the threads themselves, would become a significant burden - not to mention the increased memory footprint of all the distributed work. Considering the comparatively modest thread counts of CPUs found in personal computers, less aggressive threading appears to be the better option. 

A simple way to split the work is to divide it into one package for every line on the board. With 15 rows and 15 columns, this results in up to 30 threads. Skipping irrelevant lines reduces this number somewhat, particularly early in the game, but there will often still be significantly more than the 4-12 threads found in many contemporary personal computers. However, it is likely that only some of the threads will have a lot of work to do, so spreading the work over up to 30 threads means it will still be decently parallelised after some of the threads finish early. 

##### A classic parallelisation pitfall

As mentioned earlier, it is critical that the different threads can work independently of each other. Not only should they not depend on each other's results, care should also be taken to avoid classic errors such as [data races](https://en.wikipedia.org/wiki/Race_condition#Data_race). It is perfectly safe to perform any number of reads at once, but simultaneous writes are not thread-safe, nor is it safe to read and write at the same time. Unfortunately, initial parallelisation efforts with `Thomilist/wordfeud` missed one such error. 

For context, the letters used in the program are all stored in one central location. To "move" them, pointers to this data storage are passed around. For complex objects, this is more efficient than copying them around, but it demands greater care from the programmer to avoid erroneous memory handling. With normal letters, this is not an issue. Their data is read-only, so any number of threads can work with them at once. However, the same cannot be said for wildcard letters. For a wildcard letter to be used in a play, its text must be set, which means writing to its data. To avoid locking wildcard letters to a certain value, the wildcard text used in a potential play is saved in a separate location to be read later when Player AI places the wildcard.

Enter the data race: The different Player AI Workers are all using the same letters, so when wildcard letters come into play, they are all writing to the same one when trying out different combinations. This means that in the time it takes for one thread to validate a word after constructing it, another thread could change the wildcard text, scrambling the word and interfering with validation. A few scenarios are possible here:

1. An invalidly constructed word has the wildcard text changed before evaluation, but remains invalid.
2. A validly constructed word becomes invalid before evaluation, meaning Player AI misses a potential play.
3. An invalidly constructed word becomes valid before evaluation, giving Player AI an extra chance to spot a potential play.
4. A validly constructed and evaluated word has the wildcard text changed before saving the play, meaning Player AI now saves a different (and potentially invalid) word.
5. A wildcard letter is used in two words at the same time, and the wildcard text is changed between evaluation of the two words. The first word is valid with the original wildcard text, while the second word is valid with the changed text. Player AI therefore considers it valid and saves a potentially invalid play.
6. Multiple threads write to the same wildcard letter at the exact same time, leading to undefined results.

Scenario 1 is likely to be the most common outcome, and it also has no effect on the game. Scenarios 2 and 3 technically do influence the game slightly, but with how many potential plays are available on a given turn, it is unlikely to be noticeable. Scenarios 4 and 5 can both cause Player AI to attempt to lock in an invalid play, leading to a softlock. Scenario 6 can cause... well, [anything](https://en.wikipedia.org/wiki/Undefined_behavior) really, including a program crash.

The inconsistent nature of the symptoms made the problem difficult to track down. Player AI would work perfectly fine with only normal letters, and would appear to be working correctly most of the time with wildcards. However, it would occasionally make an invalid play, and in very rare cases, the game would crash. Initially unable to find the root cause, but having identified scenario 4, a workaround was implemented. This workaround would cycle through all possible values for the wildcard text at the moment the play was locked in, stopping on a value that yielded a valid result. The workaround was built on the assumption that the proposed play had a valid state during evaluation, and was simply saved incorrectly. This did negate the symptoms of scenario 4, but 5 and 6 remained problematic. 

With the workaround yielding unsatisfactory results, a proper solution was the only option, but this required a more thorough investigation of the problem. Tracking wildcard variables long before the more visible symptoms would take effect, it was found that some variables would change their state frequently and at seemingly random times. Having ruled out logic errors, a data race involving the wildcard letters was left as the most probable cause.

To _actually_ fix the problem, inspiration was taken from the parts of the program that had been working correctly all along. Specifically, the normal letters. With these being read-only, they had caused no issues before or after parallelisation. Implementing wildcard letters in a read-only manner could therefore be a solution that would avoid problematic data races. To do so, the letter pool was modified. At initialisation, the letter pool would perform an additional step for each wildcard letter in the pool: the addition of a set of letters containing one of each normal letter, but with a points value of 0. When Player AI would then deal with a wildcard letter, it would iterate over the wildcard's corresponding set of normal letters rather than modifying the wildcard itself. This avoids concurrent writes, eliminating all six erroneous scenarios. At proposal lock-in, Player AI would simply swap the blank wildcard in hand with the one pointed to in the set of normal letters, placing the normal letter instead. 

## Difficulty

There are many ways to implement variable difficulty. Should you provide Player AI with a reduced dictionary? Maybe cap the amount of points it is allowed to score in a single turn? Randomly filter out some of the valid plays, or filter them out based on criteria such as word length or points value? Or perhaps skip iterations to miss some of the plays in the first place? As was the case with the overarching Player AI algorithm, these design choices should be held up against a set of design goals:

1. Minimal performance overhead; turn time should not be noticeably increased.
2. No rule breaking; no modified points calculations or validity checks.
3. Same high difficulty at the highest setting.
4. Easily beatable at the lowest difficulty.
5. Gradual increase in difficulty across intermediate settings from lowest to highest difficulty.

The third goal is very easy to meet: simply disable any difficulty modifications on the highest setting. The remaining goals are a different story, however. 

Explicit difficulty settings in video games are often done in one of two ways: named options (e.g. Easy, Medium, Hard, Expert) or a numeric scale. With named options, the relations between the different difficulties is not very strict, only implying that some are harder than others. This is useful if the difficulties are implemented in terms that can be difficult to quantify, such as with different moves or new gear. On the other hand, using a numeric scale for difficulty lends itself well to implementations that are more gradual and purely numeric. This can be used when scaling elements such as health bars and damage values, or for behaviour controlled by mathematical equations.

The named options would be suitable if Player AI had unique elements to its algorithm that could be toggled on and off, such as lookahead or consideration for the letter pool and the opponent's options. Since this is not the case, and Player AI only runs a brute-force search, the numeric scale seems fitting as a basis for the difficulty options. This would also facilitate the fifth design goal rather well. 

The decision is made to have ten steps on the difficulty scale. The intent is to have enough different difficulties that most players should be able to find a fitting opponent, but not so many that they can be difficult to tell apart. Internally, these are givens the numbers 1 to 10. 

The next step is to figure out where to implement the difficulty scaling. This can have significant implications regarding the first design goal of minimal performance overhead. Skipping some of the iterations of the search on lower difficulties would certainly fulfill the performance requirement, but this is not closely related to the actual words found, and may be difficult to tune as a result. Another place to step in is at the moment a new best play has been found, but before it is saved. Here, the words and their points values are directly accessible for algorithmic tuning, and any code added here would only run in the few iterations that actually find a new best play, resulting in only a small performance penalty. This seems like a good place to start.

To introduce some variability and make Player AI still feel dynamic at lower difficulties, weighted randomness could be used. The first difficulty implementations used a very basic algorithm: Produce a random number from 1 to 10, and compare it to the difficulty setting, which also ranges from 1 to 10. If the difficulty value is equal to or higher than the random number, the newly found best play is kept.

This initial implementation does work, but it does not meet the design goals. Notably, the different difficulties are very close in "skill", and the lowest difficulty, although it tends to score slightly fewer points than the highest setting, is still very hard to beat. Perhaps a more intelligent solution is required? 

To Player AI, what makes a play good is the points value. Weighting the randomness with both the difficulty value _and_ the points value could therefore yield improved results. But how aggressively should the randomness with weighted? Given that the typical game dictionary contains hundreds of thousands of words, probably very aggressively. With this in mind, a new equation is proposed:

$$
{\mathrm{{ref}}{\left({{{d}},{{p}}}\right)}}={{\frac{{d}^{2}}{{1}+{p}}}\cdot{1000}}
$$

The equation above is used to calculate a reference value based on the difficulty setting `d` and the points value `p`. Higher difficulty and lower points value both contribute to a higher reference value, whereas lower difficulties and higher points values quickly diminish the reference value. The reference value is then compared to a randomly generated number, and if the reference value is higher, the newly found best play is kept. This means that high points value plays are less likely to be kept, but higher difficulties have an increased chance to keep any given play.

From testing, a range of randomly generated numbers from 0 to 50,000 was found to be suitable to create enough disparity between difficulties, since this means only very few plays are kept, particularly on the lowest difficulties. The reasoning behind the large random range and the multiplication by 1,000 in the reference value calculating is that this achieves good resolution while relying strictly on integer operations, as these generally perform better than floating point operations.

To visualise the reference value scaling in relation to points values and difficulty settings, they have been plotted on the chart below. Do note that the vertical axis tops out at only 10,000, while the random range is five times greater. Additionally, the reference value for difficulty 10 is not used, since the highest difficulty excludes the difficulty scaling entirely, resulting in the highest possible value play.

![difficulty](https://github.com/Thomilist/wordfeud/blob/main/docs/images/difficulty.png)

Given that the highest difficulty setting produces the best plays that Player AI can possibly do, it makes sense to present the difficulty options as percentages, with the highest setting being 100%. The lowest difficulty setting then becomes 10%.

In the code, the difficulty scaling is applied in the `updateBestPlay` function in [PlayerAIWorker.cpp](https://github.com/Thomilist/wordfeud/blob/main/src/PlayerAIWorker.cpp#L334).

# A lesson in forward thinking

Early in development, when Player AI was merely a small note on the mental roadmap, there was only a single _Board_ class. This class therefore held all functionality regarding not only the contents of the board, but also its rendering and user interaction. Validation and evaluation of plays, however, was handled by the overarching _Game_ class. This was all fine in the early stages when the game only supported human players, but trouble arose when Player AI came to be.

See, Player AI needed a board to "experiment" on and a way to evaluate these experiments. However, this board should not be rendered, nor should a user be able to interact with it, and, ideally, the evaluation methods should be available without the baggage of all the game logic. The first problem was solved by splitting the board class into two: the base class _VirtualBoard_ and, inheriting from it, _RenderedBoard_. The former would hold the contents of the board, as well as all the "backstage" functionality, while the latter would handle rendering and user interaction. This also facilitated a neat solution to the second problem: By giving VirtualBoard access to the game's dictionary, the evaluation methods could be moved out of the Game class and into VirtualBoard. This also avoided code duplication, since VirtualBoard's evaluation methods would be available to the overarching Game. Player AI could now contain its own board to experiment on, complete with all the required content and with all the functions needed to manipulate its state and evaluate plays, but without rendering anything to the screen or handling user input. 

While not particularly groundbreaking, the redesign process served as a lesson in forward thinking. Had Player AI's implementation been detailed earlier, the design could have been made more accommodating from the beginning.

# Recycling

Reusing the same code for things that might appear to be unrelated is [a bit of a joke](https://www.reddit.com/r/ProgrammerHumor/comments/138exid/helicopter_helicopter/) in game development, but like with many good jokes, it's not entirely untrue.

For `Thomilist/wordfeud`, this is particularly relevant when it comes to the boards. Obviously, what the player considers _the board_ is implemented with a board class - RenderedBoard specifically, since it needs to be visible and interactive. However, that's not the only "board" that the player sees. When you think about it, the player's hand is really just a 1x7 board, right? In fact, there is nothing in the code that wouldn't work with a hand of arbitrary dimensions. 

And how about the so-called _selection_? When the player selects a letter, it should follow the mouse. However, the Letter class is very basic; it merely contains the letter's text, type and value, and has nothing to do with rendering. For this, the _RenderedTile_, a subcomponent of the RenderedBoard, is used, as it is this component which is responsible for the rendering of letters. A single RenderedTile always follows the mouse, and, ironically, most of it isn't actually rendered at all! The black and dark grey background that is visible on the board and in the hand isn't shown for the selection, so it is only visible at all when a letter is "placed" on it. 

Finally, the [Qt framework](https://www.qt.io/product/framework) that is used in this project provides a convenient way to store settings persistently with its [QSettings class](https://doc.qt.io/qt-5/qsettings.html). Of course, `Thomilist/wordfeud` uses this to store the game's settings, but why stop at settings? Who says it can't be used to store other things as well? So yeah, have you ever wondered where the high scores are stored? They're stored alongside the game's settings, either in the registry (Windows) or in a hidden-away config file. Perhaps it's not _pretty_, but the user isn't supposed to see it anyways.