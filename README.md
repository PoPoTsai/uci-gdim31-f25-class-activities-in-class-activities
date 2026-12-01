# in-class-activities
## Devlogs
### W1
Moving the camera off the "cat" game object causes the cat to move without the camera following. This is because the camera component is no longer synced with the Cat game object, causing the
player code file to no longer apply to the camera, and thus creates this issue where the cat will run off without you following when using WASD.

Itch page: https://popotsai.itch.io/w1-in-class-activity-cat-movement

### W2
1) The variables r, g, and b are floats because these values need to contain decimals for their precise color variation, while also being a number. This prevents strings and bools from being used as neither text nor "true/false" operators match this, and int are also too limited into whole numbers, while the r, g, b color scale still need to be changed by decimal point.
2) The variable _bounce is set as an int, since we are counting the number of bounces, making booleans unnecessary. While strings are possible, it is easier to utilize arithmetic operations with either ints or floats instead. And as for why they don't use floats, it's simply because bounces are always going to be a whole number, making ints more efficient and easier.
3) The error I was told, was that you can't implicitly convert doubles into floats, which tells us that the operator "g -= 0.1;" was missing something that caused g to no longer be subtracted by another float. Therefore, since I know that g is a float, I can tell that 0.1 was not, and I needed to add an f to make "g -= 0.1f;" instead so that the operator worked between 2 floats, and would work properly.

### W3
Activity 1: Table 4

1) We believe the parameters would likely be the friendship level as most likely an int, double, or float; as well as the flag as a bool for true/false on knowing the character's secret.
    Then the return type would just be one of multiple string character response to the player.
2) We said the parameters would be the sanity level as an int from 0-100%.
    And since the question mentioned not needing an output, there would be no return.
3) We thought the parameters would likely be maybe an int on when the player was supposed to hit the beat, and another int for when the player did hit the beat.
    So then the return type can be either a bool on true/false if they hit the beat on time, or another type like int that can count how well the player timed it.

Activity 2: Table 4

We chose to compare a method to an ingredient on a taco, that can be prepared in any way you want through the member variables as spices or flavorings for your method topping. This one
topping can be many ingredients, like ground beef, lettuce, cheese, etc. but all have a purpose. Then once prepared and cooked by the member variables, it will then be put onto a tortilla
which would be the equivalent to setting up a class, able to hold many other ingredients/methods that define what the finished class would be. You then take the fully prepared taco/class
that can function for many things based on the ingredients/methods inside it, for instance a beef taco being a component, or whatever else you may want. The taco class can then be plated
for your game to be used in the scene and function however you want it to.

Activity 3:

The ball appears to get extremely bright to the point of becoming white the faster they move, because of how color works. Since we know the value for white is color(1, 1, 1), meaning as
long as the original set rgb values for color are greater than 0, then they will continuously multiply. And as they bounce, the multiplier continues to increase each r, g, and b value
until reaching the cap of 1, causing all the balls to appear extremely bright as they bounce multiple times at faster and faster speeds.

### W4
Activity 2: Table 9

1) For the collider activity, we decided that both the cat and soccer ball game object needed a rigibody, and only checked the Trigger on the goal. This is because, creating a trigger on either the cat or the soccer ball would cause them to phase through the ground, creating extra issues, as well as these objects not needing to necessarily trigger any events themselves and
rather need to physically involve themselves with other each other. And so, that lead us to give both the cat and soccer ball with rigibodies, and also since the goal was the only object that
needed to check whenever a ball enterred it, would therefore deserve a trigger. Not to mention, the goal itself was just an object meant to stay still and unmovable, therefore it did not need
a rigibody, and could keep the trigger on without phasing through the ground object.


### W6
1) This DeerW5 Class, will obviously need a member variable transform of the target that we are going for, as well as ensuring it has the "[SerializeField]" tag with it, to ensure that this
object is interchangeable in the inspector. We also may need a NavMeshAgent object for the deer, as per the instructions, to visually control the NavMesh of the deer that we will then need to move towards its target.
2) We will definetly need a Start() method to instantialize elements of the Deer such as its NavMesh, as well as at least an Update() method that will, for every frame the game runs, allows the deer to actually move towards object. From here, we may need an additional method to tell the deer what they should move towards, but I believe this is also possible to simply put into the Update function, if short enough.
3) The Start() method would need to utilize GetComponent on the NavMeshAgent component to gain access to the deer's NavMesh, and instantialize it under a given name.  Then with the Update() method, all we really need to do is use the SetDestination function for our NavMeshAgent object from the NavMeshAgent class, and move it towards the target's position, so that the function will do the rest from here, and will continue moving the NavMesh of the deer every frame until reaching said object.

### W7
https://docs.google.com/document/d/1R_bArpdyWDk7oLt_Y6eFAooJNsrQ6vkbxEgePz7vyaA/edit?tab=t.0
Notes: I am going to need a variable that labels the player's transform, as well as the float speed variable that is given a serializedfield. Then I am going to need at least 1 method
that will then move the bats towards the player in my Bat method. Then hopefully from here, I can have the batmanager take control of the situation and begin to navigate within certain
boundaries and fields on when the bats actually begin to chase the player.

### W8
The issue with the code in step 2 was due to how it utilize the World Space, with transform.position, in order to move the muskrat, and therefore invalidating changes to say rotation that
should be delt with on the muskrat's local space. And although there are multiple ways to do this, I opted for using the Translate method for transform, which therefor functions based on
the object's personal space, and can be adjusted based on direction and rotation for moving forward and backwards. Although there are other ways to do this, like adjusting Vector3.forward
since that also works on the world space, but this was just what had worked for me.

### W9
https://docs.google.com/drawings/d/1KdSMfisJHSOCmnhWZA1Yf9HYNbidoKUdF6Uc06t3BdI/edit

Done during class:
- Added a basic background and collidable ground, as well as basic kickable objects
- Worked mainly on the player class, to get movement, jumping, and general stability
- Implemented basic timer
- Added a basic animation setup for my player character, needs improvement

### W10
https://docs.google.com/document/d/1RMvFJ3vF1U_6E2B319fsPTbUVjm-BF2NW3zVoHywrJA/edit?tab=t.0 

Done during class:
- Created the vfx basic animation prefabd
- Ensured objects are destroyed when colliding with aother object
- Improved player collisions, by enhancing the dimensions to feel more realistic
- Implemented the "Activate" method for the GameOverUI within GameOverDialogue
- Implemented a FinalScore system that accumulates all score enums and multiplications, adding them all together, and then sending them to GameOverUI script
- The GameOverUI is fully implemented and working


## Open-Source Assets
### W1
- Animals: https://assetstore.unity.com/packages/3d/characters/animals/animals-free-animated-low-poly-3d-models-260727 
- Low-poly environment: https://assetstore.unity.com/packages/3d/environments/landscapes/low-poly-simple-nature-pack-162153 