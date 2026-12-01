# in-class-activities
## Devlogs
### W1
When moving the camera off the cat, the camera stopped following the cat. When you put it on the cat it follows the direction its looking at.
http://localhost:59558/
[game](https://pearl-carp.itch.io/activity-1)


### W2
The r,g, and b variables float instead of ints, bools, or strings since the color wheels need fractional values to calculate. Floats are useful for decimal values. The bounce variable is an int because it represents a whole number. It is set this way in order to show how many times the ball will bounce. After step 4, in part 2, it showed the line of code was broken because the parenthesis wasn't added in the end. 

### W3
Activity 1 Table 1
1.Parameter:Integer:Identifies Dialogue Choice
Output:String for text
2.Parameter:Float to show players sanity percentage
Output:Void to highlight components
3.Parameters:Float for time player presses the key
Output:Bool for Telling when a beat is hit whether true or false

Activity 2: A metaphor can be a human body and body parts.  The human body or body parts is the component and the class is what the body part does  are variables. In order for the body to be work each body part needs to be connected to the body for it to function properly. 

In Class Activity: I think the balls get extremely bright when bouncing too many times because it is being multiplied to change colors in the code. Each bounce multiplies along with the speed changes the balls brightness. Since it keeps bouncing it keeps multiplying over and over to get it brighter than before. 

### W4

Table 1

1.For the collider activiy I added rigidbodies to the soccerball and cat. I added Is Trigger on the goal since the ball needs to go through the goal. The ball and cat are the objects with physics so they need rigidbodies to be interacteable. The ball needs to be able to bounce and the cat needs to be able to push the ball.

2.At first I kept adding the 2d versions of the colliders which didn't work since the game wasn't 2d. I also added Is Trigger on the cat and ball causing it to fall through the ground. Then the ball wouldn't go through the goal which I needed to add Is Trigger to make it go through.

### W6

1.The member variables this class needs is a private variable to store a transform and you need to include a [SerializeField]. It also needs a monobehavior. For the deer private float set the speed the deer moves at and when to stop. 

2.This class needs a method Start() to begin the process of the deer moving. It also needs a private variable named agent to store the Navigation mesh agent for the deer. 

3.The methods it needs are Start() to let the deer be able to walk towards the mushroom. It also needs an update to let the deer know when to step. It also needs an agent to let the deer know where to go to. 

### W7
https://docs.google.com/document/d/1_tBpKPam_XOvv1F1GfLHlH7EezarfYFHKBYlpzPdyPM/edit?usp=sharing 

The BatW6 class needs a float for speed, a chase, and Transforms. The bat needs to chase the player and stop. They also need a Start() to let the bats chase the player but set to update after so the bats don't immediately swarm the player.  BatW6 needs an enable and disable choice. One needs to be enabled while the other needs to be disabled. The bats only follow the cat when its close enough. 

### W8
The problem with the code in step 2 was that Vector3.forward only made the muskrat ignore where it was looking at. To fix this it needed to have a transform.forward to let the muskrat move where its facing. Using vector3.forward meant it would rotate with the character. Using a transform let it walk straight ahead. 

### W9

2D Game Group

Google Drawing
https://docs.google.com/drawings/d/1n_HUxweaknAF5YEwXf-8vnfUesHdTB-Y750CszYdGYg/edit?usp=sharing

Game Plan: Build game setting and start coding player movement first

Accomplishments for November 23:

-Made the grid for the game(tilemap wall,ground,platform)

-Player is able to stand on ground without falling through.

-Started coding the player movement

-Added colliders and rigidbody's to object's in the hierarchy. 


### W10
Google Drawing for Item Rarity:
https://docs.google.com/drawings/d/1n_HUxweaknAF5YEwXf-8vnfUesHdTB-Y750CszYdGYg/edit?usp=sharing

Accomplishments for November 30:

-Added background music that plays the entire game

-Fixed minor animation issues

-Fixed error where explosions wouldn't show

-Added explosions when destroying objects

## Open-Source Assets
### W1
- Animals: https://assetstore.unity.com/packages/3d/characters/animals/animals-free-animated-low-poly-3d-models-260727 
- Low-poly environment: https://assetstore.unity.com/packages/3d/environments/landscapes/low-poly-simple-nature-pack-162153 