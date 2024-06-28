# Clicker Conditioning

Click a button or speak a mantra and get rewarded in 3 ways: toy activation, a spoken reward phrase, and a clicker sound is played.

The intent is to train a conditioned response 

## Design
* Reward the user when a button is pressed or their mantra is spoken 
* The user's mantra, and rewards are defined in control variables

## Design Details

* Controlled by the 2 global triggers. The first checks for a button press, and the second is triggered on speech recognition. Each speaks a reward phrase (button press activates the RewardSpeech job), plays the clicker sound, and starts the Main (pleasure) job. If the Automatic Clicker is enabled, the AutoClick job executes the same activities.
* Start Actions: Stop all toys, Begin AutoClick job, set isSpeaking flag to FALSE
* Stop Actions: Stop all toys

### Main Job
1. Activates the user's toy at the intensity (defined in a variable). Continues after a variable defined duration
2. Stops the user's toy

### AutoClick Job
1. If the Autoclick functionality is enabled, then after the {AutoClickerDelay} seconds play the clicker sound, activate the user's toy, and start the RewardSpeech job as per the global trigger. Repeat this job.

### RewardSpeech Job
1. If the isSpeaking flag is TRUE, then stop the job. Otherwise, set the flag to true, speak the ButtonRewardText and continue to the next step.
2. After rewardSpeechLength seconds, set the isSpeaking flag to FALSE and stop the job

## Future Enhancements
* Likely any enhancements will be created as separate scripts
* Add a progressive reward scheme, so that there's a chance for the toy activation to be skipped or for the reward phrase not to be spoken. Odds of each reward would change throughout the session
* ~~Add option for punishment association rather than a reward association~~ This is now implemented as [Cruel Clicker Conditioning](https://github.com/Amanda-Cook/xtoys/wiki/Cruel-Clicker-Conditioning)