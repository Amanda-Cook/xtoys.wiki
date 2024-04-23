Welcome to the xtoys wiki!

Some notes on the projects I've built.

***

# ## Mantra - Punishments and Intermittent Rewards
Originally inspired by [stapapap's Clicker Tease](https://xtoys.app/teases/-Mw5qWhq4RnMxJ4R3OHq)

I liked the idea of progressive training, but wanted it to be based on something the user did in order to reinforce feedback. Mix of positive and negative rewards and punishments. The basic concept is to speak a mantra and receive a reward, failing to do so applies a punishment.

I wanted this to be fairly versatile, so I've included a lot of ways to turn on and off individual components.

This was also my first script, so it's probably not as straightforward as it could have been.

## ### Design
* Two types of rewards for speaking a mantra, toy activation and a spoken phrase. Speaking the mantra also stops any punishments
* Rewards can be configured to be only occasionally applied, slowly dropping from 100% to a floor
* Two types of punishment for failing to speak a mantra within the expected time period, repeated shock administration and a spoken phrase
* Individual controls are available to disable spoken phrases for rewards and punishments. For punishments, the phrase can be limited to a single utterance
* Minimum and maximum durations and intensities can be individually set and can be randomly chosen AND also be affected by the user's volume
* User volume is captured through the use of a rolling 1 second buffer

## ### Design Details

* Controlled by the 'Main' job. There are no global triggers
* Start Actions: Set internal variables. Begin 'Main' job, Begin 'SoundLevelCapture' job
* Stop Actions: Stop all toys and punishments

### Sound Level Capture Job
A rolling buffer to capture how loudly the user is speaking. Capturing the sound level when the speech recognition block recognizes the mantra tends to capture a very low volume, so this job continuously runs to capture multiple sample points 

1. Capture the current sound level and store this in the variable t1. Continue to the next step in 0.2 seconds
2. Capture the current sound level and store this in the variable t2. Continue to the next step in 0.2 seconds
3. Capture the current sound level and store this in the variable t3. Continue to the next step in 0.2 seconds
4. Capture the current sound level and store this in the variable t4. Continue to the next step in 0.2 seconds
5. Capture the current sound level and store this in the variable t5. Continue to the **first** step in 0.2 seconds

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