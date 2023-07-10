Welcome to the content overview of the PROCEDURAL CHARACTER COMPONENT! In this guide, we will explore the functions and functionalities of this powerful tool. Whether you're a game developer or simply curious about procedural character generation, this overview will provide you with valuable insights. To gain a deeper understanding of the component and its underlying logic, please consider joining the [Discord](https://discord.gg/phantom-814427844222517268) community. By joining the private channels, you can ask questions regarding the logic behind the component where the creator can assist you. 

Now let's delve into the key features and functions of the PROCEDURAL CHARACTER COMPONENT:

## Base Character 

***
![image](https://github.com/ImmortalEntertainmentStudios/PCC_Documentation/assets/139135703/4eac1ffb-2a13-4785-8d4f-39ac8c5e0a2c)


- _Calculate Mouse Axis_ |  _Calculate Move Axis_
  
These Two Function are used to calculate the input axis of keys [A|S|W|D] and Mouse input. We use these function in order to determine our characters arm sway. 
- _Set Aiming_
 
This function is just a simple Boolean and can be extended to your liking. The way it is used in the component is by alternating our spring and sway values to a smaller value. For example, if you are aiming, the character will decrease the sway and make the wobble effect stiffer. 
* _Open Close Adjuster Hud_

This function simply opens and closes the main HUD where the parameters can be altered.  You can use any key input to open and close the UI. 
- _Set Gait_

In order for our values to change dynamically we must set this function to each specific action. Each gait has its own Walk Speeds, it is made simple so the developer (you) can extend this by having a weight system for example.
+ _Character Component_ 

The Character component is attached to the base character. Here is where we are using the Character_BPI in order to retrieve the component from the character. Adding the component should be one of the first things that needs to be added to the character. This component has all the functions that we need to make our procedural adjustments work. 

+ _Character BPI_

![image](https://github.com/ImmortalEntertainmentStudios/PCC_Documentation/assets/139135703/09c9fe78-dc9c-4aa0-95d9-7c1d98ea57e4)

The Character BPI needs to be under the implemented interfaces in the Base Character. The reason we are utilizing it in our character is to retrieve the character component from a character parameter. Additionally, we are using it to determine the current gait the character is in. 

***


## Third Person Character

This blueprint is the character that should get spawned when playing in the editor. The logic within this blueprint was kept simple by only Utilizing these two functions below

![image](https://github.com/ImmortalEntertainmentStudios/PCC_Documentation/assets/139135703/1f88965c-b5f9-4626-9e5e-5dc47e009ccb)


### Non-Goals

If there are related problems that you have decided not to address with this design, but which someone might conceivably expect you to solve, then list them here.

## Proposed Design

Start with a brief, high-level description of the solution. The following sections will go into more detail.

### System Architecture

If the design consists of a collaboration between multiple large-scale components, list those components here — or better, include a diagram.

### Data Model

Describe how the data is stored. This could include a description of the database schema.

### Interface/API Definitions

Describe how the various components talk to each other. For example, if there are REST endpoints, describe the endpoint URL and the format of the data and parameters used.

### Business Logic

If the design requires any non-trivial algorithms or logic, describe them.

### Migration Strategy

If the design incurs non-backwards-compatible changes to an existing system, describe the process whereby entities that depend on the system are going to migrate to the new design.

## Impact

Describe the potential impacts of the design on overall performance, security, and other aspects of the system.

## Risks

If there are any risks or unknowns, list them here. Also if there is additional research to be done, mention that as well.

## Alternatives

If there are other potential solutions which were considered and rejected, list them here, as well as the reason why they were not chosen.