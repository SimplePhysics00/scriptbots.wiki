The core of this sim is the behavior of the bots and how these behaviors interact and potentially evolve. The mastermind behind each bots actions is the Brain, a set of inputs, a set of outputs, and a set of Boxes, which all work together in the MLPBrain system. The details of these parts follow.

<iframe width="425" height="355" src="https://www.youtube.com/embed/RjweUYtpNq4" frameborder="0" allowfullscreen></iframe>

Every bot has 23 inputs, 12 outputs, and 200 boxes, each with 5 connections to other boxes

**INPUT DETAILS**

Every agent has 23 input sensors that range from [0,1] and are fed directly to the first 23 brain boxes:

* 4 Eyes, each with a Red, Green, and Blue sensor and pointing in custom directions with custom field of views. These eyes directly detect the RGB color of other bots based on proximity, direction, and containment in the field of view.
* Health sensor, which reports the percent health the bot has.
* Clock sensors, 1 & 2. Absolute value of sine of current modcounter functions, basically produce a bump function over time
* 2 Ears, each with a sound sensor, which reports the amount of movement done by other bots around this bot, and a hearing sensor, which is used to listen to other bots' shouting.
* Smell sensor, which reports the number of other agents around this agent.
* Blood sensor, which reports the inverse of the health of the bots in front of this one.
* Temperature sensor, reports exactly what the value of temperature is at bot's location (may change to discomfort in the future)

**OUTPUT DETAILS**

Every agent has 12 Actuators ranging from [0,1] that are taken directly from the last 12 brain boxes:
* wheel 1 & 2 speeds
* Red, Green, and Blue colors to display on itself (these are damped in the final result)
* Spike length, which can be used to severely damage other bots
* Boost, which for a price of health allows the bot to double its speed.
* Vocalization volume, simply produces a source for hearing sensors to detect
* Give, which determines if bot is willing to share its health with others who are in need. Triggers above 0.5. Also is the trigger for sexual reproduction (may be separated later)
* Choice. This acts as a live-variable weight for the last connection of every brain box on the bot. Very touchy.
* Stimulant. Controls the rate at which learning occurs in the weights of the brain boxes. See the section on the attempts to replicate learning for details.
* Jump. Bots can use this ability to "disconnect" from the world temporarily, to either avoid getting spiked by an enemy, avoid getting poisoned, or to relocate itself. The ability locks the average speed of the wheels in a straight direction and disables cell interaction. Triggers above 0.5 and the duration of the jump is based on the value of this output - 0.5.

**BRAIN DETAILS**

Every agent also has 200 (settings.h adjustable) internal variables ranging from [0,1] that can be thought of as neurons, called boxes. Each box has 5 (again adjustable) connections to other boxes. Each box has the following attributes:

* Bias: The initial value of the sum input counter (SIC). Ranges from [-1,1].
* Global Weight (gw): A multiplier times the final SIC value before it gets converted through a sigmoid for the final value.
* Dampening (kp): Multiplier times the difference of a box's actual value and it's target, the result of which gets added to the box's actual value. Effectively delays signals.
* Connection Weight (w): Strength of a connection's contribution to the SIC.
* Connection ID (id): Box reference ID of the source of the given connection.
* Connection Type (type): one of three types: 0, regular OR input; 1, change-sensitive connection (instead retrieves difference between reference box's old output and actual output); 2, sticky, memory synapse (if source box is > 0.5, the rest of this whole box is skipped, effectively freezing the value).

This entire process is run through once every world tick, and is by far the most intensive element of the Scriptbots program. It's necessary, however, as we are attempting to reproduce complex behaviors using these simple yet powerful Brains.

***

![](http://accad.osu.edu/~aprice/courses/694/images/abs.jpg) 

Sample graph of Clock sensors over time