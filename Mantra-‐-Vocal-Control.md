# Mantra - Vocal Control

A fairly straightforward script. Speak your mantra, and your toy buzzes. The intensity and duration are influenced by how loudly you speak.

This was written more as a tech demo to determine how the Sound Level block could effectively influence intensity and duration. 

Rather than use the sound level at the tail end of a phrase, this script uses the loudest sound within the last 1 second (captured in 0.2 second intervals) to estimate how loudly someone was speaking.

From my testing, using the sound level after the speech recognition block triggers captures a value significantly less than expected. Ideally, an average sound level would be taken, but the current speech recognition block doesn't define when the user started speaking.

## Design
* Reward the user for speaking their mantra. 
* Minimum and maximum durations and intensities can be individually set and are randomly chosen, but reduced if the user is not speaking at the loudest known volume
* User volume is captured through the use of a rolling 1 second buffer

## Design Details

* Controlled by the 'Main' job. There are no global triggers
* Start Actions: Set internal variables. Begin 'Main' job, Begin 'SoundLevelCapture' job
* Stop Actions: Stop all toys

### Sound Level Capture Job
A rolling buffer to capture how loudly the user is speaking. Capturing the sound level when the speech recognition block recognizes the mantra tends to capture a very low volume, so this job continuously runs to capture multiple sample points 

1. Capture the current sound level and store this in the variable t1. Continue to the next step in 0.2 seconds
2. Capture the current sound level and store this in the variable t2. Continue to the next step in 0.2 seconds
3. Capture the current sound level and store this in the variable t3. Continue to the next step in 0.2 seconds
4. Capture the current sound level and store this in the variable t4. Continue to the next step in 0.2 seconds
5. Capture the current sound level and store this in the variable t5. Continue to the **first** step in 0.2 seconds

### Main Job
Main control loop. 

Times and intensities are scaled to how loud the user spoke and the available range for variance. For example, if the pleasure intensity level minimum is set to 50% and the maximum is 100%, the range is 50%. If the user's captured volume was 80%, the the pleasure intensity that will be used would be selected from 50%-90%. The duration of the toy activation is treated in the same way.

0. Start 
4. Pleasure Init (Step is entered when mantra is spoken) - Stop punishment. 

    Calculate user's voice level - From the buffer, the loudest sound level is compared to the quietest and loudest captured during the entire session. If the captured sound level **is** the quietest or the loudest, those variables are updated to reflect this. Then the current sound level is compared to the range seen throughout the session, the resulting percentage is the scaling factor used for rewards and punishments as described previously. For example, over the session, the user's captured volume level ranged between 20% and 100% and in this particular instance, they spoke at 60% and a scaling factor of 52% would be used. The calculation would be the equivalent of 1 - ((currentVolume - sessionMinimum) / (sessionMaximum - sessionMinimum)). In the case where the sessionMinimum and sessionMaximum are the same, then 100% is used.

    Calculate the reward intensity and duration

5. Pleasure. Perform all of the below. Continue to START after the reward duration determined in the previous step.


## Future Enhancements
* None planned. Functionality in this script was merged into Mantra