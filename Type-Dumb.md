# Type Dumb
Adapted from Mumble's [Vibrate after Writing Words (Unique Intensities)](https://xtoys.app/scripts/-NLLi_Y1Lekx9_RO0Cbm) script.

The intent is to train the user to look less smart when typing online

Punish the user for typing long words, using certain letters, or trying to edit their text
Reward the user for typing specific phrases

Rewards and punishments are **not** mutually exclusive.

## Design
* Captures key presses and evaluates what has been typed so far against an expected phrase


## Design Details

* Controlled by the a global trigger where the Keyboard Monitor block recognizes any press. This invokes the custom javascript function onKeyPressed
* Start Actions: Execute the javascript function updateTrackedWords to initialize variables and select a phrase
* Stop Actions: Stop all toys and punishments

### Global Trigger
The trigger uses the Keyboard Monitor block to recognize any key press. The function onKeyPress is called and the key that was captured is passed to the function.

### JavaScript

**updateTrackedWords**
From a list of new-line separated phrases, this function chooses one at random. This function then strips out any non-handled characters from the phrase as the phrases are user-defined and may use characters that the script does not properly handle e.g. characters that require shift/function keys such as !@#$.

Initialization variables are then set.
The chosen phrase is shown to the user in the script's block.

**onKeyPress**
Determines if the correct key is pressed, the current word is finished (by either a space or return), or whether any complexity or editing rules have been violated.

1. If the current word is completed (by either a space or return), reset the character count to 0
2. If the total keypresses exceeds a variable defined threshold, invoke the Punish job
3. If user attempted to edit text, invoke the Punish job
4. If the user typed a disallowed letter, invoke the Punish job
5. If the user typed the expected letter AND this completes the phrase, invoke the Vibrate job and call the updateTrackedWords function to choose a new phrase
6. If the user typed the expected letter AND the phrase is not yet complete, determine the next expected letter by calling the findNextValidLetter function.
7. If the user typed an incorrect letter, the user must resume typing the phrase from the beginning.

For 2-7 above, show the status towards typing the current phrase to the user along with a functional description e.g. "Correct Letter", "Incorrect Letter - Start Over"

**findNextValidLetter**
Determine the next non-disallowed letter from the current phrase

### Vibrate Job
Reward the user for successfully typing their phrase
1. Play reward phrase if enabled, and play instructions for typing the next phrase if enabled, and activate the user's toy randomly selected between intensity minimum and maximum they chose. Continue after a randomly selected time between the duration minimum and maximum they chose.
2. Stop the toy and stop the job.

### Punish Job
A single step job to apply a shock with a length and duration randomly chosen between the minimums and maximums specified. If enabled a vocal punishment is spoken.


## Future Enhancements
* Add option to select phrases in sequential order rather than random selection
* Add support for an extended character set. Currently only `(0-9 a-zA-Z)` are supported. 
* Add support for case sensitivity 
* Add support for additional editing keys. The only editing keys recognized are Backspace and ArrowLeft
* Randomizing and hiding the disallowed letters from the user on a per session basis

