# Clicker Conditioning

Push a button or wait to receive stimuli

The intent is to train a conditioned response

## Design
* Deliver randomly pleasure, a shock, both, or neither along with a clicker sound.

## Design Details

* Controlled by a global trigger and the AutoCLick job. The first checks for a button press and triggers the Click job, and the second is started when the script begins. Each job (Click and AutoClick) plays the Clicker sound and after 2 seconds invokes the rollOdds javascript function which in turn may invoke the Reward or Punish jobs.

* Start Actions: Stop all toys, Begin AutoClick job, set isSpeaking flag to FALSE
* Stop Actions: Stop all toys

### Click Job
1. Plays the click sound. Continues after 2 seconds
2. Invokes the rollOdds javascript function

### AutoClick Job
1. If the Autoclick functionality is enabled, then after the {AutoClickerDelay} seconds play the clicker sound and continue
2. Wait for 2 seconds and continue
3. If the Autoclick functionality is enabled, invoke the rollOdds javascript function. Continue this job from the first step.

### Reward Job
1. Activate the reward toy at {PhysicalRewardIntensity} intensity. Continue after {PhysicalRewardDuration} seconds
2. Stop the toy

### Punish Job
1. Activate the punish toy at {PunishmentIntensity} intensity. Continue after {PunishmentDuration} seconds
2. Stop the toy

### rollOdds JavaScript Function


## Future Enhancements
* Review behavior of rollOdds function