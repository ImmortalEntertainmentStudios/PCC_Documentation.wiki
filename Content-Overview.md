Welcome to the content overview of the PROCEDURAL CHARACTER COMPONENT! In this guide, we will explore the functions and functionalities of this powerful tool. Whether you're a game developer or simply curious about procedural character generation, this overview will provide you with valuable insights. To gain a deeper understanding of the component and its underlying logic, please consider joining the [Discord](https://discord.gg/phantom-814427844222517268) community. By joining the private channels, you can ask questions regarding the logic behind the component where the creator can assist you. 

Now let's dive into the key features and functions of the PROCEDURAL CHARACTER COMPONENT:

***


## Base Character 
The base character serves as the foundation for procedural character generation. It includes various functions to calculate input axes for keys and mouse, set aiming parameters, manage the adjuster HUD, and control character gait. By customizing these functions, you can create unique character behaviors and movements.

![image](https://github.com/ImmortalEntertainmentStudios/PCC_Documentation/assets/139135703/33081dc6-19f3-44b9-9562-07172099b6ad)

+ **_Character BPI_**

![image](https://github.com/ImmortalEntertainmentStudios/PCC_Documentation/assets/139135703/09c9fe78-dc9c-4aa0-95d9-7c1d98ea57e4)

The Character BPI is implemented in the base character and facilitates communication between different blueprints. By utilizing the Character BPI, you can access the character component from a character parameter and determine the current gait of the character. This interface adds flexibility and modularity to your character system. 

+ **_Character Component_**

The character component is a crucial element that needs to be attached to the base character. It provides the necessary functions to make procedural adjustments work. Through the character component, you can fine-tune parameters and enable procedural character adjustments for a more dynamic and immersive experience.


- **_Calculate Mouse Axis_ |  _Calculate Move Axis_**
  
These Two Function are used to calculate the input axis of keys [A|S|W|D] and Mouse input. We use these function in order to determine our characters arm sway. 
- **_Set Aiming_**
 
This function is just a simple Boolean and can be extended to your liking. The way it is used in the component is by alternating our spring and sway values to a smaller value. For example, if you are aiming, the character will decrease the sway and make the wobble effect stiffer. 
* **_Open Close Adjuster Hud_**

This function simply opens and closes the main HUD where the parameters can be altered.  You can use any key input to open and close the UI. 
- **_Set Gait_**

In order for our values to change dynamically we must set this function to each specific action. Each gait has its own Walk Speeds, it is made simple so the developer (you) can extend this by having a weight system for example.

- **_Lean Axis_**

This function determines what angle the character should lean. 1 = lean right | -1 = lean left | 0 = stop lean. 

***

## Third Person Character

This blueprint is the character that should get spawned when playing in the editor. this is a simplified blueprint that utilizes the functions from the base character to provide a starting point for character generation. You can build upon this blueprint and customize it to suit your specific project needs. The logic within this blueprint was kept simple by only Utilizing these two functions below

![image](https://github.com/ImmortalEntertainmentStudios/PCC_Documentation/assets/139135703/1f88965c-b5f9-4626-9e5e-5dc47e009ccb)


- **_Update Held Object:_**

This function gets all parameters that are set within a DA (Data Asset). The function is only activated if a held object is valid, if it is not valid the function must have an empty DA. An example of when this function should be active would be when a character is switching weapons. 

- **_Data Asset:_**

The data asset holds multiple structs, the structs contain parameters that are used to dynamically change the location/rotation of the object in hand. In addition, the parameters that are used for the wobble effect are also included in the DA. The reason a DA is being used is in the case the character has different objects to be held. The DA can be set and called by a blueprint containing the specified DA. This gives each held object their own unique adjustments. 

![image](https://github.com/ImmortalEntertainmentStudios/PCC_Documentation/assets/139135703/e77ea1c0-65d6-42b1-a0d8-910a192b7864)
_In the picture above is the inside of the DA, all values here can be set using the Adjuster HUD.  However, if the values need some quick adjustments, they can also be altered within the DA._

- **_Hand IK:_**

 The hand IK function is used to allow the character to always maintain the left hand on the held object. The way this works is by setting a socket named “IK” on an object that the character will hold. When this function is active it calculates where the transform of the socket would be and adjusts the left hand to that location automatically.  The object mesh your character is holding should be connected to the “HELD ITEM” pin. 

![image](https://github.com/ImmortalEntertainmentStudios/PCC_Documentation/assets/139135703/2204221b-3d95-4704-bc91-f77ae307f316)

***

## Footstep Notify

![image](https://github.com/ImmortalEntertainmentStudios/PCC_Documentation/assets/139135703/ed5d70c9-7097-4e3b-93b0-bbb07309a4b4)

To easily incorporate footstep type and foot placement customization, one can utilize the animnotify feature by adding it to any animation. The animnotify serves as the trigger for the wobble effect, enhancing the character's movement. By integrating this functionality, animators gain greater control over the footstep type and foot placement, allowing for more dynamic and realistic animations. This approach lets us effortlessly trigger the character wobble effortlessly

## Character Component 
`**_To get access to the documentation needed for the component please join the [Discord](https://discord.gg/phantom-814427844222517268). There you will receive extensive docs on how the character component functions. Please give your order ID to “Crypto” and you will gain access to the support channels regarding the asset. _**`

## Main Animation Graph
- **_Layer Left Arm:_**

![image](https://github.com/ImmortalEntertainmentStudios/PCC_Documentation/assets/139135703/2a981b0a-6680-483c-9859-a4b9eb39a6f2)

This function is used to determine if the character will use their left hand on sprint. Additionally, it also activates or deactivates the hand IK. This can be altered using the “Adjuster Hud”.

- **_Get Gait:_**

![image](https://github.com/ImmortalEntertainmentStudios/PCC_Documentation/assets/139135703/d376bf49-b111-440b-a656-08ff5ef52e29)


The get gait message is called via the character. This sets the character gait in the main animgraph and is utilized in the procedural graph. 

- **_Linked Graph:_**

![image](https://github.com/ImmortalEntertainmentStudios/PCC_Documentation/assets/139135703/19331356-db1d-469b-ab96-3d7da27d8a44)

This is the most important node that must be attached to make the procedural animations work. As you can see, we are using the properties located in the main animgraph in our linked graph. This is to change those values via the main animgraph values. 

- **_Hand Shake Unset:_**

![image](https://github.com/ImmortalEntertainmentStudios/PCC_Documentation/assets/139135703/7805d88b-704a-43ae-addd-2b4f323ea0f6)

This function maintains the shakes target value at 0 while still giving the shake affect time to finish. It can get placed when the character is idle or when you choose to disable the shake
***


## Procedural Animation Graph

 Let’s look at the main function that drives the procedural animations.

- **_Update Procedural Animation:_**

![image](https://github.com/ImmortalEntertainmentStudios/PCC_Documentation/assets/139135703/cc8aec15-7222-45a4-8963-58fea122050e)

This function is in the Character BPI. All Values are set within the component and are called using this function. Looking at the picture below we have broken the “Procedural Parameters” struct. You will notice that we have floats and transforms. All floats and transforms will be set and called using the “Procedural Parameters” struct within the procedural character animation graph.

- **_Spine rotation:_**

![image](https://github.com/ImmortalEntertainmentStudios/PCC_Documentation/assets/139135703/b330aee2-4fb4-4d16-885a-79f7c53520e6)

The spine rotation function is just what it sounds like! it calculates the values of our input to procedurally fix the pitch of the character. In addition, the same rotator uses the input value of our lean allowing our lean function to use the same rotator.

## THE HUD

- **_Adjuster Hud:_**

![image](https://github.com/ImmortalEntertainmentStudios/PCC_Documentation/assets/139135703/ac559532-22ed-4a18-a870-215ab469cd2c)


The adjuster hud is the main logic that carries this entire system. It is made easy to use and can be extended easily as well! (information used in interface located in discord support channel) 

- **_Wobble Effect:_**

This section works in a very similar fashion. The gait that the dev would like to modify can be selected by the tab. Once the tab is changed the values displayed should change automatically. Here the dev can change the transform of the arms allowing the dev to choose the pose they would like for the held object.

- **_Hand offset:_**

This section is able to change the amount of the wobble the arms have. You can select the spring to modify such as Roll, Pitch, Yaw, Xloc, YLoc, and Zloc from the tab. All action sections such as walk, run, sprint ect. Can be modified by adjusting the values. 

