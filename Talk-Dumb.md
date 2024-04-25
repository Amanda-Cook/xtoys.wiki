# Talk Dumb
Originally inspired by audio scripts by [Mind Erasure](https://www.patreon.com/minderaser/about)

The concept is that the user should 'babble', or simply speak without stopping. Thinking and complex words should be avoided.


## Design
* Captures any words spoken by the Speech Recognition block, and evaluates them for complexity
* Speaking simple words activates your toy, starting from a low intensity. As words are progressively spoken, then intensity is increased in 5% intervals
* Stopping speech for more than a short time stops the toy and resets the intensity
* Speaking 'complex' words applies a shock and also stops the toy and resets intensity
* Variable controls for punishments, progression scaling, and the amount of time the user can pause their speech


## Design Details

* Controlled by the a global trigger where the Speech Recognition block recognizes any two words. This invokes custom javascript
* Start Actions: Stop all toys. Set intensity to 0.
* Stop Actions: Stop all punishments

### Global Trigger
The trigger uses the Speech Recognition block to recognize any two words matching a Regex pattern of `([a-z0-9']*) ([a-z0-9']*)`

This trigger invokes the javascript function updateTrackedWords2 and passes both words in as parameters

I made a few observations about the Speech Recognition Block in general
1. Global trigger for a single word was not fast enough, and words would frequently be missed
2. Speech recognition with current pattern occasionally duplicates a word at the end of a sentence
3. Speech recognition occasionally inserts the word 'period' at the end of a sentence
4. Speech recognition may insert the word 'mark' after saying 'question'
5. Speech recognition may insert the word 'point' after saying 'exclamation'
6. Spoken numbers are often recognized as `30` instead of `thirty`. Numbers from 1-9 are generally recognized as text e.g. 'nine'
7. If an apostrophe is not included in the regex, contractions only are captured as the final letters. For example `what's` would be captured as `s` 

### JavaScript

This is split into 2 functions to evaluate the complexity of the words spoken updateTrackedWords2 and scoreWord

**updateTrackedWords2**
updateTrackedWords2 includes (now commented) debug code that would display the words that are captured as well as the regex used in the evaluation function. 

updateTrackedWords2 passes each unique word from the captured pair to the scoreWord function for evaluation. This behavior was intentionally chosen as
1. The chosen regex and Speech Recognition block duplicates the last word of a sentence much more frequently than is what would be expected in spoken language.
2. In the case where two identical words are spoken back to back e.g. "there there", the script 'missing' a single word has little if any adverse impact
3. Slightly less rewarding for the user to speak a single word repeatedly

**scoreWord**
Evaluates the relative 'complexity' of a word. The score is intended to be the number of syllables in the word OR for numbers, the number of digits + 1. So '9' would have a complexity of 2 while '19' would have a complexity of 3.

Syllables are **approximated** by counting non-consecutive vowels. There are countless exceptions, so this was intended to be a 'good enough' solution. A dictionary would be a more comprehensively correct way to determine this, but I had concerns that it may not be performant.

If the word spoken exceeds the complexity threshold set by the user, then the punishment job is invoked

Otherwise (when the word is not complex) AND the total number of words spoken exceeds 5* the current intensity * the progression scaling factor, increase the intensity by 5%.

Then if the word was not complex, execute the Main (pleasure) job, restarting it. 

### Main Job
This is intended to be continually re-invoked by the javascript scoring function. So it's second step will only trigger when the user stops speaking.

1. Activate the user's toy at the current intensity level (set during the scoring function in the javascript). Continue after the Pause Limit time has been reached.
2. Stop the user's toy and reset the intensity to 0.

### Punish Job
A single step job to apply a shock with a length and duration randomly chosen between the minimums and maximums specified, deactivate toys, and rest the intensity to 0.


## Future Enhancements
* Add prompts that direct the user to be silent or to speak about a subject (first iteration will be ~15 topics)
* Expand the list of topics to ~150
* Add facial detection for pauses - direction for silence may include keeping one's mouth open