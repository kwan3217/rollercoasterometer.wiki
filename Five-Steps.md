# Make the requirements less dumb
> The requirements are definitely dumb; it does not matter who gave them to you. It’s particularly dangerous when they come from an intelligent person, as you may not question them enough. Everyone’s wrong. No matter who you are, everyone is wrong some of the time. All designs are wrong, it’s just a matter of how wrong.

The maybe more politically correct way of saying this is "do a good job on your requirements first", but that doesn't capture the full flavor of questioning all the requirements and being willing to modify them in a cycle, perhaps driven by what you learn later.

I haven't even written down my requirements, so here goes. One step at making the requirements less dumb is just having them. NASA (in this case from Steve Squires) talks about levels of requirements, with Level 1 defining the mission. If you don't meet the level 1 requirements, the mission is a failure. For instance, the real level 1 requirement for EMM is to take a picture of Mars from Mars orbit. This is the starting point of everything. You can infer the existence of a spacecraft from this requirement. Since we have accomplished that, minimum mission success has been achieved. Literally everything else on the mission is "Well now that we can do that, what else can we do with our system once it's in place?" For instance, you can spend $100M to put a camera in orbit around Mars, or $110M to upgrade the camera to a science-quality instrument and carry along two other instruments. In this sense, you spend $100M for the first picture, and $10M for all the other data and results.

I think that "Now that we can do that..." is a danger point in the design process. It seems easy to just add things at this point -- this is how things get accreted to the design and have to be deleted in the first place.

NASA doesn't like to have requirements that something be done "as well as possible" because how do you know if you've satisfied the requirement? The only real way to do it is to exhaustively prove that this way of doing it is better than any other way, and this is most often not practical, or even possible. I think that there should be some way of capturing "as good as possible", if not by requirement, then by some other way.

For the rollercoasterometer, the real Level 1 requirement is to generate a plausible trajectory for Space Mountain. From there, we could break down requirements into Level 2, 3, etc. This is more like a plan on how we accomplish the level 1 requirements. I don't think NASA does it this way, but I think we should differentiate requirements and design decisions. What it seems like for them is to make a design for how to accomplish a level X requirement, then implicitly specify that plan in terms of level X+1 requirements. I think we should instead explicitly set out the design decisions as decisions, then identify requirements.

For us, a design decision is to use inertial, magnetic, pressure, and GPS sensors, and run them through the appropriate math to back the trajectory out of the sensor measurements. This design decision isn't forced on us by the level 1 requirement -- another way to do it is to use a tape measure and actually measure the track. That would impose its own requirements, such as physical access to the track, a cherry picker, etc.

## Level 1 requirements
* Generate a plausible trajectory for an indoor roller coaster. This means good enough that it looks good as a track map or animation.
### Now that we have that...
* Generate a plausible trajectory for an outdoor roller coaster -- in other words, don't do anything which will preclude this being used outdoors.
* Don't do anything to preclude this being used in other places. For instance, don't do something that will work on Space Mountain but not on the Rockin' Rollercoaster. Consider making this usable to track anywhere a willingly cooperative person can go.

## Design decision
* Build a package of inertial, magnetic, pressure, and GPS sensors and a recording system for the measurements. Time is the independent variable of all these measurements, so do a good job measuring time as well.
** If we have a GPS, the obvious way to do time is with it, including its PPS.
** We want to anchor the sensor package to the roller coaster car as much as possible. One way to do this is to put it in a shoe, then shove the foot wearing that shoe into a corner of the floor of the roller coaster car. This requires being able to put sensors into a shoe.
* Collect the measurements
** In order to collect the measurement, we have to be able to attach it to the roller coaster. The design decision it to make the package small enough to be carried on a person and not draw excessive attention.
* Use the measurements to produce a trajectory
** The words "Kalman Filter" will almost certainly be involved in describing the analysis tool for the sensor data.
### Now that we have that...
* Might as well record everything that we can, such as GPS post-processing data, 

# Try and delete part of the process
> Step two: try very hard to delete the part or process. If parts are not being added back into the design at least 10% of the time, [it means that] not enough parts are being deleted. The bias tends to be very strongly toward 'let’s add this part or process step in case we need it'. Additionally, each required part and process must come from a name, not a department, as a department cannot be asked why a requirement exists, but a person can.

Kellie just talked me into descoping the system from a three-board package (pocket, shoe, and shoulder) to a single-board package which can be implemented on a breadboard. We may do the custom PCB later, but we will stick to breadboard for now.

# Simplify or Optimize
> Step three: simplify and optimize the design. This is the most common error of a smart engineer — to optimize something that should simply not exist.

The original design involved three boards. By going down to one pocket board, we are giving up on anchoring the package to the roller coaster frame with the shoe.

# Accelerate cycle time
> Step four: accelerate cycle time. You’re moving too slowly, go faster! But don’t go faster until you’ve worked on the other three things first. If you’re digging your grave, don’t dig it faster.

For me, this is just "stop daydreaming and do something." This is also where the old notion of "wicked problems" comes in -- most interesting engineering problems are poorly specified to begin with, because the only way to define the problem well enough is to try to solve it. There are old sayings like "Plan on throwing one away -- you will, anyhow." and "If you plan on throwing one away, you will throw two away".

# Automate
> The final step is: automate. An important part of this is to remove in-process testing after the problems have been diagnosed; if a product is reaching the end of a production line with a high acceptance rate, there is no need for in-process testing. I have personally made the mistake of going backwards on all five steps multiple times. In making Tesla’s Model 3, I literally automated, accelerated, simplified and then deleted.

One of the nice-to-have features is a "self-documenting robot" where all of the parts of the datastream are described in the datastream (subject to a small finite amount of bootstrapping). This might even include all of the design files for the robot. But notice that this is at the end of the process, after we know what we actually are self-documenting.

Note that Elon says that it is a mistake to do the steps out of order. I don't think it's possible to do the steps in order, because we don't know enough about the problem to begin with in order to make non-dumb requirements. 