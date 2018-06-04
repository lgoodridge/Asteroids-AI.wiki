## 06/03/18 (Sunday):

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
