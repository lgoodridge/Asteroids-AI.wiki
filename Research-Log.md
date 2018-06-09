## Table of Contents  
 * [06/03 (Sunday)](#0603-sunday)
 * [06/05 (Tuesday)](#0605-tuesday)
 * [06/08 (Friday)](#0608-friday)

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
 * Setting the FITNESS_MISSED_SHOT_PENALTY very high, to discourage the blind shooting exhibited by most of the current networks.
 * Perhaps the sensors are the problem, and the ships just aren't getting warned quickly enough that they are in danger? I should try setting the max range of the sensor to something higher, or perhaps use a different output shape.

## 06/05 (Tuesday):

I ran an experiment with the FITNESS_MISSED_SHOT_PENALTY set extremely high, to discourage the brains from shooting at all: it succeeded at creating a brain that was decent at avoiding asteroids, producing a player that survives for about 90 seconds in 40 generations. Progress stagnated after that though, failing to progress for the remaining 30 generations before the experiment was stopped. Examining the logs showed that it had succumbed to the same issue the previous experiments experienced: by generation 50, most of the brains had the same fitness value, suggesting that the breeding pool was being monopolized by clones. The evolution scheme will have to be adjusted to increase member diversity before progress in any direction will be seen, it seems.

Discussing with others yielded some more interesting ideas:
 * Evolving two or more populations of brains independently (such as a shooting focused population, and a non-shooting evasion focused population) until they stagnate, then putting the best members together, and continuing evolution.
   * (This is a particularly exciting idea, because in the best case scenario, it means that progress can continue well beyond its normal limits, adopting the best behaviors from each, and giving the population a chance to advance itself through better combinations of the individual skills).
 * Starting with one fitness function, then switching to another fitness function after progress stagnates.
   * (This is kind of a variant on the above idea, except it challenges the existing population to adapt to a new measure of success instead of being given a set of pre-trained specialists and figuring out how to integrate with them. I suspect the above idea would perform better, but its possible two populations who have evolved so differently could be incompatible with each other, and produce children that are bad at everything: in this case, the gradual evolution promoted by the fitness function shift would output better results.)
   * (The question of how well / quickly a population that has been optimized for a certain task can adapt to a new success metric is also an interesting problem in itself).
 * Giving subsets of the population different fitness functions (so they focus on improving different skills) at the beginning, or dynamically changing / assigning fitness functions somehow.

## 06/08 (Friday):

I ran a quick experiment with FITNESS_MISSED_SHOT_PENALTY set at 2.0, and this also produced brains that did not shoot, similar to the previous experiment. Setting FITNESS_MISSED_SHOT_PENALTY to 1.0 yielded a spin and shoot champion similar to the default value of 0.5. Setting it to 1.5 produced a champion that spun and fired continuously and seemed to move toward clusters of asteroids to improve its accuracy, so perhaps a value around there is the sweet spot.

I also noticed during the 1.0 test that the brain would sometimes stop spinning to try to shoot an asteroid that was close and in front of the ship. Many times, the ship wouldn't actually stop on target though, instead stopping close to needed angle, but repeatedly missing. I suspect this is due to how the sensors are implemented: the ship only receives the distance to the nearest asteroid in 8 angle ranges around the ship. This means the brain has enough data to determine approximately when to shoot, but not enough to make the fine-tuned angle adjustments necessary to be completely accurate. Given the above observations, I should prioritize revisiting the sensors while improving the evolution mechanism.

Another approach to the current lack of diversity issue would be to intentionally make spin and shoot brains less favorable. One route is to set the reload time higher than it currently is, which would make continuous blind-fire brains less viable. Another is to find a predetermined seed that kills spin-and-shoot brains quickly, forcing generations to develop other starting behaviors.