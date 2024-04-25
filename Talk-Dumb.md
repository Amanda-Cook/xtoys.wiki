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

Otherwise (when the word is not complex) AND  the total number of words spoken exceeds 5* the current intensity * 

### Main Job
Main control loop. **Each step can 'skip' to the 'Pleasure Init' step when the mantra is spoken**

When volume based control is used, times and intensities are scaled to how loud the user spoke and the available range for variance. For example, if the punishment intensity level minimum is set to 50% and the maximum is 100% the range is 50%. If the user's captured volume was 80%, then the punishment intensity that will be used will instead be selected from 60%-100%. Time between punishments is treated in the same way.

The inverse is used for rewards. For example, if the pleasure intensity level minimum is set to 50% and the maximum is 100%, the range is 50%. If the user's captured volume was 80%, the the pleasure intensity that will be used would be selected from 50%-90%. The time to speak a mantra is treated in a similar way.

0. Start - Disable all toys, Calculate ranges used for voice control (Maximum less Minimum of the respective variable), Calculate time to speak mantra. Continue to the next step in .1 seconds
1. Wait for mantra - No actions, Continue to next step after the time to speak the mantra expires
2. Punish - Play the punishment text if applicable, and administer a shock based on variable ranges and calculations from step 1. Continue to next step based on chosen punishment length
3. Punish Pause - Stop Shocks. Set state that vocal punishment was administered. Continue to **previous step** based on variable ranges and calculation for pause time
4. Pleasure Init (Step is entered when mantra is spoken) - Stop punishment. 

    Calculate user's voice level - From the buffer, the loudest sound level is compared to the quietest and loudest captured during the entire session. If the captured sound level **is** the quietest or the loudest, those variables are updated to reflect this. Then the current sound level is compared to the range seen throughout the session, the resulting percentage is the scaling factor used for rewards and punishments as described previously. For example, over the session, the user's captured volume level ranged between 20% and 100% and in this particular instance, they spoke at 60% and a scaling factor of 52% would be used. The calculation would be the equivalent of 1 - ((currentVolume - sessionMinimum) / (sessionMaximum - sessionMinimum)). In the case where the sessionMinimum and sessionMaximum are the same, then 100% is used.

    Calculate whether a reward should be administered - Choose a value from 0% to 100%, and if that value is less than the current likelihood, then it should be given.

    Calculate the reward intensity and duration

5. Pleasure. Perform all of the below. Continue to START after the reward duration determined in the previous step.

    If either the Enable Vocal Reward is enabled OR (Vocal Reward is set to intermittent AND the prior step determined a reward should be administered) then speak the Vocal Reward text

    If either the Enable Pleasure Reward is enabled OR (Pleasure Reward is set to intermittent AND the prior step determined a reward should be administered) then activate the user's toy.

    If Frequency Decrease is enabled AND either reward type is set to intermittent then decrease the frequency percent of the rewards. Decrease to a value no less than the RewardFrequencyFloor 

## Future Enhancements
* Add a clicker noise as an option instead of or in addition to a vocal reward
* Update the SoundCapture and associated logic - Add more sample points and choose the median volume level in order to avoid capturing infrequent but loud noises like a cough or a physically dropped object