Welcome to the content overview of the PROCEDURAL CHARACTER COMPONENT! In this guide, we will explore the functions and their functionalities. This overview will provide you an in depth look at just how the component works. To gain a deeper understanding of the component and its underlying logic, please consider joining the [Discord](https://discord.gg/phantom-814427844222517268) community. You will need to leave an honest review, along with your discord handle [DO NOT JUST LEAVE YOUR DISCORD HANDLE] in order to gain access to the private channels. (leaving a review leaves a 'key' icon next your username letting me know you own the product.) 

Now let's dive into the key features of the PROCEDURAL CHARACTER COMPONENT:

***


## Base Character 
The base character is where you would need to set all the necessary input functions. These functions are for leaning, aiming, freelooking, switching sights, and pulling the trigger. 

![image](https://media.discordapp.net/attachments/841359226877116456/1206782219620716554/Screenshot_2024-02-11_230850.png?ex=65dd4286&is=65cacd86&hm=e31e1d7ba02c2eda7c7aa547c26c5bce6980426cb994b9c72d3539e389e4a789&=&format=webp&quality=lossless&width=581&height=468)

## Character BPI

![image](https://github.com/ImmortalEntertainmentStudios/PCC_Documentation/assets/139135703/09c9fe78-dc9c-4aa0-95d9-7c1d98ea57e4)

The Character BPI is implemented in the base character and facilitates communication between different blueprints. By utilizing the Character BPI, you can access the character component from a character parameter and calculate all of our procedural values in our animgraph easily. 

*_GET PROCEDURAL PAREMETERS:_*
This function is called within the character using our BPI. This function is then used in our procedural animgraph
![image](https://media.discordapp.net/attachments/841359226877116456/1206791141916413962/Screenshot_2024-02-12_213645.png?ex=65dd4ad5&is=65cad5d5&hm=44ca4df715572fa30651280c77d0b1103db7ef52404eb5310ce4cac119809dc8&=&format=webp&quality=lossless)


## Character Component

**_The character component is a crucial element that needs to be attached to the base character. It provides the necessary functions to make procedural adjustments work. Through the character component, you can fine-tune parameters and enable procedural character adjustments for a more dynamic and immersive experience._**



## Data Assets



![image](https://media.discordapp.net/attachments/841359226877116456/1206799271895113748/Screenshot_2024-02-12_220913.png?ex=65dd5267&is=65cadd67&hm=bd841c246b33dacc217f4e15cfc779a81fb8c9a80e438d28b994d501504cbbe5&=&format=webp&quality=lossless)
![image](https://media.discordapp.net/attachments/841359226877116456/1206799646974808084/Screenshot_2024-02-12_221041.png?ex=65dd52c1&is=65caddc1&hm=cb5db85c8d49cbe6025e17036cf73f1cc4159226181860f2b851708b2ddf6274&=&format=webp&quality=lossless)


The data asset holds multiple structs, the structs contain parameters that are used to dynamically change the location/rotation of the object in hand. In addition, the parameters that are used for the wobble effect are also included in the DA. The reason a DA is being used is in the case the character has different objects to be held. The DA can be set and called by a blueprint containing the specified DA. This gives each held object their own unique adjustments. 

![image](https://github.com/ImmortalEntertainmentStudios/PCC_Documentation/assets/139135703/e77ea1c0-65d6-42b1-a0d8-910a192b7864)
_In the picture above is the inside of the DA, all values here can be set using the Adjuster HUD.  However, if the values need some quick adjustments, they can also be altered within the DA._

- **_Hand IK:_**

 The hand IK function is used to allow the character to always maintain the left hand on the held object. The way this works is by setting a socket named “IK” on an object that the character will hold. When this function is active it calculates where the transform of the socket would be and adjusts the left hand to that location automatically.  The object mesh your character is holding should be connected to the “HELD ITEM” pin. 

![image](https://github.com/ImmortalEntertainmentStudios/PCC_Documentation/assets/139135703/2204221b-3d95-4704-bc91-f77ae307f316)

***

## Footstep Notify

![image](https://github.com/ImmortalEntertainmentStudios/PCC_Documentation/assets/139135703/ed5d70c9-7097-4e3b-93b0-bbb07309a4b4)

To easily incorporate footstep type and foot placement customization, one can utilize the animnotify feature by adding it to any animation. The animnotify serves as the trigger for the shake effect, this approach lets us effortlessly trigger the character arms shake. 

## Character Component 

*_To get access to the documentation needed for the component please leave a review and join the [Discord](https://discord.gg/phantom-814427844222517268). There you can ask me questions and get access to tutorial videos on how the character component functions as well as integration. Please let me (Crypto) know you have left a review and I will grant you access to the support channels regarding the asset._*

## ANIMATION


*_Linked Graph:_*

![image](https://media.discordapp.net/attachments/841359226877116456/1206782220141068298/Screenshot_2024-02-12_205212.png?ex=65dd4286&is=65cacd86&hm=ddf0e29812e1ed911d7b662c513acd5458f9052c9f521460d154168b11ff8a77&=&format=webp&quality=lossless)

This is the most important node that must be attached to your main animgraph make the procedural animations work. As you can see, all we need is pin the linked graph in and it should be good to go! 

*_Recoil System:_*

![image](https://cdn.discordapp.com/attachments/841359226877116456/1206782218945429514/Recoil.png?ex=65dd4285&is=65cacd85&hm=bd274450e4998cf6369dae26840cac93c9e7a2f96ef17dcde1f972c91e9b4152&)

The recoil system is a new feature that comes with version 2 of the asset. Using data assets we can set a minimum and maximum random value that get used as multipliers for our curves. The use of curves gives us the smooth recoil feeling that everyone loves! 
***


## Procedural Animation Graph

 Let’s look at the main function that drives the procedural animations.

*_GET ESSENTIAL VALUES:_*

![image](https://cdn.discordapp.com/attachments/841359226877116456/1206784083867344916/Screenshot_2024-02-12_210848.png?ex=65dd4442&is=65cacf42&hm=d6480a164605f3e6bccada43433df1f756a5dc73a3bfd4f463473c284db98b99&)

This function is in the Character BPI. All Values are set within the component and are called using this function.
In the picture below you will notice that we have placed our struct in the blueprint thread safe function. This will allow the animgraph nodes to use fast path. Makings calculations a bit faster. 

![image](https://media.discordapp.net/attachments/841359226877116456/1206784566321348668/Screenshot_2024-02-12_211047.png?ex=65dd44b5&is=65cacfb5&hm=c0a421293c5fde0ab6eda946e70b84831aead5175ffdc3244aa2c7e669cd487d&=&format=webp&quality=lossless)

## THE HUD

*_Open Close Adjuster Hud:_*

This function is called within the character and can be called with any key of your choosing. This allows you to simply open and close the HUD. 

![image](https://media.discordapp.net/attachments/841359226877116456/1206793806276730952/Screenshot_2024-02-12_214727.png?ex=65dd4d50&is=65cad850&hm=907d98c97540265beb45b63d14a38df2ee1f936f45c55e8e3984b3045100224c&=&format=webp&quality=lossless)


*_Adjuster Hud:_*

![image](https://cdn.discordapp.com/attachments/841359226877116456/1206782219860054036/Screenshot_2024-02-12_074542.png?ex=65dd4286&is=65cacd86&hm=26e2e3fd9c556e28947649f943b95e7abbc211efe7517092829b30b04a7a410e&)

The adjuster HUD plays the biggest role in this asset. In order to get your desired results for locomotion you can easily set the parameters to your liking until you are satisfied with how the animation looks! Here you can adjust the sway, shake, location and rotation of your current pose. 
[PLEASE NOTE THAT THE NEW SWAY SYSTEM IS EXPERIMENTAL] 



