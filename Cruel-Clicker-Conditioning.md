# Cruel Clicker Conditioning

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
This function will determine which (if any) of the reward or punishment jobs are invoked based on a combination of random chance AND settings for {AllowMultipleStimuli} and {AllowNullStimuli}. The combination of those settings are executed as independent paths.

Variables for rewardDie and punishmentDie are independently set to a value between 0 (inclusive) and 1 (exclusive)
1. AllowMultipleStimuli =="Multiple Allowed" && AllowNullStimuli == "Enabled"
Compare the result of {rewardDie} to {RewardChance}. If the former is less, then invoke the Reward Job.
Compare the result of {punishDie} to {PunishmentChance}. If the former is less, then invoke the Punish Job.

2. AllowMultipleStimuli =="Multiple Allowed" && AllowNullStimuli == "Disabled"
Compare the result of {rewardDie} to {RewardChance} AND {punishDie} to {PunishmentChance}. When neither die exceeds its respective chance, then invoke the respective Reward or Punishment Job having the smaller difference. In the case where both are exactly the same difference apart, invoke both.

Otherwise, do both of the following:
Compare the result of {rewardDie} to {RewardChance}. If the former is less, then invoke the Reward Job.
Compare the result of {punishDie} to {PunishmentChance}. If the former is less, then invoke the Punish Job.

3. AllowMultipleStimuli =="Single Only" && AllowNullStimuli == "Enabled"
Compare the result of {rewardDie} to {RewardChance}. If the former is less, then invoke the Reward Job.
Otherwise, compare the result of {punishDie} to {PunishmentChance}. If the former is less, then invoke the Punish Job.

4. AllowMultipleStimuli =="Single Only" && AllowNullStimuli == "Disabled"
Compare the result of {rewardDie} to {RewardChance}. If the former is less, then invoke the Reward Job.
Otherwise, Invoke the Punish Job.


## Future Enhancements
* In the AllowMultipleStimuli =="Single Only" && AllowNullStimuli == "Disabled" path, update the logic to consider the difference between each respective die and chance rather than prioritizing the RewardChance
* In the AllowMultipleStimuli =="Multiple Allowed" && AllowNullStimuli == "Disabled" path, consider increasing the range used when determining whether to invoke both the Reward and Punishment Jobs