## Table of Contents  
 * [06/03 (Sunday)](#0603-sunday)
 * [06/05 (Tuesday)](#0605-tuesday)
 * [06/08 (Friday)](#0608-friday)
 * [06/09 (Saturday)](#0609-saturday)
 * [06/10 (Sunday)](#0610-sunday)
 * [06/11 (Monday)](#0611-monday)

## 06/03 (Sunday):

I completed the neural network module and began running some preliminary experiments. My first few tests kept most of the settings at their defaults, while only tweaking some of the Neural Net parameters to observe their effects. I immediately noticed the following:
 * Increasing the generation population yielded better initial performance, and faster improvement. This is expected, because more members in a generation provides a greater chance for divergent behavior to emerge, which has a chance at improving upon the current best approach. This is currently set to 200 members per generation.
 * Increasing the number of neurons in the hidden layer also provided better performance, up to a point. This is also expected, as more hidden layer neurons means the network can learn more complex behaviors; but too many neurons will needlessly slow the learning process, so a balance is needed. I am currently using 2 hidden layers with 20 neurons per hidden layer.
 * Increasing the output activation threshold from 0.5 to 0.8 also improved initial performance. A higher output activation threshold means the network has to be more certain it wants to perform an action before it is executed.  The initial networks, which are essentially randomly created, tend not to be very sure of anything, so an activation threshold that is too low causes many networks to output all or most of the commands at once, resulting in a ship that just spins and fires continuously.

In each of these experiments, I noticed that progress would stagnate after about 20 generations, and fail to improve further. Upon examining the logs, it seems as though with each generation, more of the brains converged upon a single fitness value, with just the champion maintaining, or slightly improving its own fitness each breeding round. After 30 or so generations, more than 50% of the brains had a fitness value of 130.75, which is simply a spin counter-clockwise and fire continuously behavior.

Clearly, my current evolution mechanism does not promote member diversity enough. The most natural first behavior for the evolution algorithm to find is the spin and shoot brain, as its very simple, and results in a large increase in fitness score over the other starting behaviors. However, because of this, these brains easily dominate the others, and begin to monopolize the breeding pool in my current evolution scheme, and the generation is only able to progress via mutations in the champion's offspring. Furthermore, as more of the spin and shoot clones are introduced, it becomes even more likely that these brains will mate with each other and produce more clones of themselves, continuing the feedback loop.

Thus, my next step is to adjust the evolution scheme to counteract this phenomena somehow. Some potential ideas I've thought of:
 * Treating all brains with the same fitness value as a single member during breeding, to avoid a single behavior from monopolizing the breeding pool.
 * Changing the number of champions that are preserved (unmutated) between each generation.
 * Lowering the generation survivor rate, to place more of an emphasis on network exchange between previous members.
 * Having some percentage of the next generation be bred purely from non-survivors of the previous generation.
 * Setting the mutation rate higher, to encourage member diversity.

It is also possible that there is a more fundamental problem outside of the evolution mechanism. Some other brainstormed ideas are:
 * Setting the `FITNESS_MISSED_SHOT_PENALTY` very high, to discourage the blind shooting exhibited by most of the current networks.
 * Perhaps the sensors are the problem, and the ships just aren't getting warned quickly enough that they are in danger? I should try setting the max range of the sensor to something higher, or perhaps use a different output shape.

## 06/05 (Tuesday):

I ran an experiment with the `FITNESS_MISSED_SHOT_PENALTY` set extremely high, to discourage the brains from shooting at all: it succeeded at creating a brain that was decent at avoiding asteroids, producing a player that survives for about 90 seconds in 40 generations. Progress stagnated after that though, failing to progress for the remaining 30 generations before the experiment was stopped. Examining the logs showed that it had succumbed to the same issue the previous experiments experienced: by generation 50, most of the brains had the same fitness value, suggesting that the breeding pool was being monopolized by clones. The evolution scheme will have to be adjusted to increase member diversity before progress in any direction will be seen, it seems.

Discussing with others yielded some more interesting ideas:
 * Evolving two or more populations of brains independently (such as a shooting focused population, and a non-shooting evasion focused population) until they stagnate, then putting the best members together, and continuing evolution.
   * (This is a particularly exciting idea, because in the best case scenario, it means that progress can continue well beyond its normal limits, adopting the best behaviors from each, and giving the population a chance to advance itself through better combinations of the individual skills).
 * Starting with one fitness function, then switching to another fitness function after progress stagnates.
   * (This is kind of a variant on the above idea, except it challenges the existing population to adapt to a new measure of success instead of being given a set of pre-trained specialists and figuring out how to integrate with them. I suspect the above idea would perform better, but its possible two populations who have evolved so differently could be incompatible with each other, and produce children that are bad at everything: in this case, the gradual evolution promoted by the fitness function shift would output better results.)
   * (The question of how well / quickly a population that has been optimized for a certain task can adapt to a new success metric is also an interesting problem in itself).
 * Giving subsets of the population different fitness functions (so they focus on improving different skills) at the beginning, or dynamically changing / assigning fitness functions somehow.

## 06/08 (Friday):

I ran a quick experiment with `FITNESS_MISSED_SHOT_PENALTY` set at 2.0, and this also produced brains that did not shoot, similar to the previous experiment. Setting `FITNESS_MISSED_SHOT_PENALTY` to 1.0 yielded a spin and shoot champion similar to the default value of 0.5. Setting it to 1.5 produced a champion that spun and fired continuously and seemed to move toward clusters of asteroids to improve its accuracy, so perhaps a value around there is the sweet spot.

I also noticed during the 1.0 test that the brain would sometimes stop spinning to try to shoot an asteroid that was close and in front of the ship. Many times, the ship wouldn't actually stop on target though, instead stopping close to needed angle, but repeatedly missing. I suspect this is due to how the sensors are implemented: the ship only receives the distance to the nearest asteroid in 8 angle ranges around the ship. This means the brain has enough data to determine approximately when to shoot, but not enough to make the fine-tuned angle adjustments necessary to be completely accurate. Given the above observations, I should prioritize revisiting the sensors while improving the evolution mechanism.

Another approach to the current lack of diversity issue would be to intentionally make spin and shoot brains less favorable. One route is to set the reload time higher than it currently is, which would make continuous blind-fire brains less viable. Another is to find a predetermined seed that kills spin-and-shoot brains quickly, forcing generations to develop other starting behaviors.

## 06/09 (Saturday):

I changed the breeding algorithm to split the brains into buckets by fitness value, then choose a single brain at random as the representative for each bucket (for example, if a generation produced several brains with a fitness value of 130.75, they would all be bucketed together and only one of those brains would participate in the mating selection). Doing so improved member diversity significantly, and prevented the cloning scenario where a significant number of brains shared the same fitness score. Despite this, the max fitness achieved did not improve by much, and the best brain is still a spin-and-shoot with some limited dodging behavior, so there is still a lot of room for improvement. I'm going to continue testing the previously mentioned ideas before implementing the next brain type.

## 06/10 (Sunday):

I fixed a bug that was causing asteroids to split in random directions, instead of at angles slightly deviating from the original. This fix makes shooting asteroids more hazardous, as it is more likely that the new asteroids are still on a collision course with the player. This also negatively impacted the performance of most of the example brains I had saved, prompting me to recreate them.

First, I changed the evaluation scheme to use the average fitness of three unseeded simulations instead of the output of a single simulation with a predetermined seed. The result was generations whose max fitness that oscillated between ~300 and ~400, but never really progressed beyond that. Replaying the top members from each generation revealed that nearly all of them were spin and shoot brains, which suggests that the difference in scores was really just due to the different starting conditions between those runs. I believe the randomness introduced by allowing different starting conditions makes it too difficult to discern which brains are better than others. In order to get a realistic indicator of how the brain performs in all scenarios, you likely need to average a lot more than three runs; however, this would make training take too long for my purposes, so I'll continue using a single simulation with a predetermined starting configuration.

Next, I changed the champion selection mechanism, such that all members whose fitness exceeds three times the mean are preserved unmutated in the next generation instead of just the best member. Around 10 champions were chosen each round, and it resulted in a quicker progress rate, along with a higher, more steadily improving average fitness. Thus, I've decided to keep this new champion selection scheme.

Finally, I generalized the sensor method to accept an arbitrary number of directions, and created a script for running batches of experiments at a time (so that they can be run overnight for example). If all goes well, I'll have results for a good chunk of experiments tomorrow morning...

## 06/11 (Monday)

My batch script completed last night, the results of which are summarized below. All experiments were run with the default settings, except for the parameter being tested. At the time of this log entry, the key default settings are:
 * MAX_GENERATIONS = 200
 * PROGRESS_IMPROVEMENT_THRESHOLD = 1
 * MAX_GENERATIONS_WITHOUT_PROGRESS = 20
 * GENERATION_POPULATION = 200
 * GENERATION_SURVIVOR_RATE = 0.25
 * FITNESS_SCORE_WEIGHT = 1.0
 * FITNESS_RUN_TIME_WEIGHT = 5.0 / 60.0
 * FITNESS_MISSED_SHOT_PENALTY = 0.5
 * CHAMPION_SELECTION_SCHEME = PERFORMANCE
 * CHAMPION_THRESHOLD_MULTIPLIER = 2.0
 * NUM_HIDDEN_LAYERS = 2
 * HIDDEN_LAYER_SIZE = 20
 * OUTPUT_ACTIVATION_THRESHOLD = 0.8

The baseline brain created by using all the defaults has a fitness of 615, and is a spin-and-shoot brain that attempts to dodge incoming asteroids. This brain does not make any noticeable attempts to aim.

### Increasing sensor granularity

First, I tried increasing the number of directions the `n_dir` sensor looked in (for example, 8 directions would divide the sensor regions into angle ranges of size &pi;/4, whereas 16 directions would divide them into ranges of size &pi;/8). Since the sensor only returns data about the nearest asteroid for each region, doing so gives the brains more precise information about where the asteroids are relative to the ship, but risks flooding the network with too many inputs:
 * 8 directions: (Default)
 * 16 directions: Resulted in a spin-and-shoot with some dodging brain like 8 directions.
 * 24 directions: Similar behavior to the above two. This ship seems to start dodging later than the other two, but is a better and moving toward areas with fewer asteroids.
 * 32 directions: Similar behavior to the rest, except this ship never stopped moving. It also only dodged when asteroids got very close to the ship, like with 24 directions.

Although the 24 and 32 direction sensors did technically perform better than the baseline and 16 direction (max fitness of just over 700 instead of ~650), the similarity in their final behaviors indicates that no major learning difference occurred as a result of being given more precise data. In fact, the observed differences in behavior / fitness could easily be attributed to the innate randomness of the evolution process.

All of the final brains seemed to spin and shoot continuously, preferring to dodge instead of trying to shoot incoming asteroids. It would be interesting to see if more sensor directions made the brains more accurate for a ship that prioritized shooting over dodging: perhaps via an experiment where boosting is disabled and the `FITNESS_MISSED_SHOT_PENALTY` is set reasonably high.

### Changing sensor range and output shape

Next, I tried changing range and output shape of the `n_dir` sensor:
 * 400 pixels + Linear shape: (Default)
 * 400 pixels + Hyperbolic shape: Resulted in a simple spin-and-shoot brain that continuously moved to the right. The ship made no attempt to aim at or dodge incoming asteroids, and accordingly the fitness was quite low (just over 300).
 * 600 pixels + Linear shape: Resulted in a spin-and-shoot brain that tries to evade nearby asteroids, but seemed to dodge in a random direction, sometimes toward other incoming asteroids. The fitness was low (~450), but the behavior is pretty similar to the baseline.
 * 600 pixels + Hyperbolic shape: Resulted in a brain very similar to the other hyperbolic shape brain, although the fitness was quite higher (over 500), possibly by chance.

A hyperbolic (1/x) sensor output shape didn't seem like a good idea, since it encourages only taking action at the last second. Decreasing the sensor range would only reduce the information available to the ship, so I was really only expecting potential improvement from increasing the range, which didn't happen. There doesn't seem to be much benefit to changing the sensor range or output shape, given these results.

### Different activation functions

I then tried using different activation functions for non-output layers of the neural network:
 * Sigmoid: (Default)
 * RELU: Produced an interesting brain that would spin and shoot in place, but would sometimes stop spinning to either move toward or away from asteroids. The max fitness achieved was somewhat low (just under 500), but the mean was rather high (~150 instead of ~100), and the population had over 50 unique brains above 300, which might mean the population was close to improving. Definitely the most "human" looking brain so far.
 * Softplus: Produced a brain similar to the baseline that sometimes moved away from asteroids (and sometimes moved randomly)

The best RELU brain might have the most interesting behavior so far. It would definitely be worth continuing the experiment with a higher stagnation threshold to see if it can improve. Rerunning both experiments from scratch to see if they get the same results would also be useful.

### Different crossover scheme and mutation rates

Then with a different crossover scheme and mutation rates:
 * Split Crossover + 0.05 MR: (Default)
 * Random Crossover: Failed due to a bug. This has been fixed.
 * 0.1 MR: Produced a spin-and-shoot brain that barely moved. Its fitness was very low (under 400)
 * 0.025: Produced a brain similar to the baseline that had a very high fitness on the predetermined seed (just under 800), but didn't perform any better than baseline when tested with random starting configurations.

Doubling the mutation rate had a negative impact on performance, as the mean fitness was much lower than usual. Too much mutation causes the non-champions to essentially be randomly generated each round, which hurts the evolutionary process, so the mutation rate probably shouldn't be increased much higher than 0.05. Halving the mutation rate didn't seem to have much of an effect on the progress rate, so I think leaving the mutation rate alone is a good choice. The random crossover experiment will have to be re-run with the recent bug fix.

### Spin-and-shoot unfriendly seed

As a special experiment, I tried running the default settings with a handpicked seed that punishes spin and shoot brains with a low fitness score (an aimed asteroid spawns and destroys them nearly immediately):
 * Produced a brain similar to the baseline that also had a very high fitness score for the seed (over 750), but didn't perform better than it with other starting conditions.

### Future Experiments

The remaining experiments I want to run are:
 * Redoing the random crossover experiment.
 * Continuing the RELU activation function experiment that produced the aiming brain, and redoing the RELU and softplus experiments to see if we get the same behavior.
 * Disabling boosters, and setting a high `FITNESS_MISSED_SHOT_PENALTY` to force the brains to develop accurate shooting. Then gradually increasing the sensor granularity and seeing if accuracy improves.
 * Some of the post-stagnation ideas I got from discussing with others, such as combining the best results of several experiments, or changing the fitness function after progress has stagnated.
 * Having a single experiment run for a long time (overnight), to see if the 600/700 max fitness limit can be breached with enough generations.