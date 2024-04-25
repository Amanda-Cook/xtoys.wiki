# Clicker Conditioning

Click a button or speak a mantra and get rewarded in 3 ways: toy activation, a spoken reward phrase, and a clicker sound is played.

The intent is to train a conditioned response 

## Design
* Reward the user when a button is pressed or their mantra is spoken 
* The user's mantra, and rewards are defined in control variables

## Design Details

* Controlled by the 2 global triggers. The first checks for a button press, and the second is triggered on speech recognition. Each speaks a reward phrase, plays the clicker sound, and starts the Main (pleasure) job.
* Start Actions: Stop all toys
* Stop Actions: Stop all toys

### Main Job
1. Activates the user's toy at the intensity (defined in a variable). Continues after a variable defined duration
2. Stops the user's toy

## Future Enhancements
* Likely any enhancements will be created as separate scripts
* Add a progressive reward scheme, so that there's a chance for the toy activation to be skipped or for the reward phrase not to be spoken. Odds of each reward would change throughout the session
* Create a no-action time-based option, so that rewards continue without user intervention
* Add option for punishment association rather than a reward association