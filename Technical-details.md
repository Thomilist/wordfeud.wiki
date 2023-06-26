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



### Optimisations

## Difficulty

# Boards

