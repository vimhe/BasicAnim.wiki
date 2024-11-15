# Welcome to the Basic Motion Anim wiki!

# How to run example project .
1.download github project
https://github.com/vimhe/BasicAnim
2. Buy plugins " Basic Motion Anim ", and download it  
Place the plugin in the project pulgins directory
3. Open example map, and run

![image](https://github.com/user-attachments/assets/0736f186-d1d5-4d5e-95a0-d7d6df4e56b6)

# Blueprint Description:

![image](https://github.com/user-attachments/assets/03e1b231-bdb8-4bfd-9895-fa3a46ea45a2)

ABP_CharacterBase/ABP_ItemLayersBase/ABP_PistolLayers is animation blueprint.
By assigning the Animation Blueprint to your own character model skeleton, you can use the animation mode of this plugin.

Other files are some structures, interfaces, enumerations, and animation offset files used in animation blueprints.

videos: [youtube](https://youtu.be/6xLQM5TQgbU)

# Implementation steps analysis

# 1、Basic Anim

## 1.1 Create AnimBlueprint:ABP_CharacterBase

![Image](https://github.com/user-attachments/assets/4c78f9b1-8f70-4360-9f10-527b9d6abcde)

## 1.2 Use thread-safe functions to get properties

![Image](https://github.com/user-attachments/assets/a27c1536-25eb-49e8-a621-d1d932f22b34)

All functions in thread-safe functions must be checked thread-safe:

![Image](https://github.com/user-attachments/assets/a1f114d7-e9fd-4a1d-801d-d04e0655a2a6)

WorldVelocity:Get the world coordinate velocity,
WorldVelocity2D: XY plane world coordinate velocity,
LocalVelocity2D:Local coordinate velocity 2d,
HasVelocity: Is there a current speed

![Image](https://github.com/user-attachments/assets/cd6196d8-8d80-45cd-8273-641ad51ff75d)
![Image](https://github.com/user-attachments/assets/383b4140-da9a-4b90-ad59-ce8aed82b30b)
![Image](https://github.com/user-attachments/assets/5316a31d-aa21-4bd2-be58-721d79662788)
![Image](https://github.com/user-attachments/assets/ee8690cf-47ae-4370-a022-b20b6772f4eb)
![Image](https://github.com/user-attachments/assets/23898621-c3e7-4676-87de-3cb641678bff)

## Editing the animation state machine

![Image](https://github.com/user-attachments/assets/9e940adc-70bc-46cb-bb49-5249c6740177)

Idle->Start condition, whether there is acceleration,

![Image](https://github.com/user-attachments/assets/bc6c1c06-6d0f-4bea-8269-2377f9080a55)

And you can set sharing rules, and other conditions can be used directly

![Image](https://github.com/user-attachments/assets/d5d6ec34-7daf-4031-b8e8-659f15b0d533)

Start->Cycle can set natural transition

![Image](https://github.com/user-attachments/assets/a0c52f69-2955-4438-9aaa-75516642733f)

Cycle->Stop:

![Image](https://github.com/user-attachments/assets/4a5e11dc-d42f-433f-983f-3336a2e0c94e)

## Setting up animation

### Create a new animation layer interface and add four animations

![Image](https://github.com/user-attachments/assets/7c3cc607-0116-4c22-925a-e979e34c0a91)
![Image](https://github.com/user-attachments/assets/d181accb-df6c-444f-8224-850c5bfc0f33)

### Animation Blueprint Binding Interface

![Image](https://github.com/user-attachments/assets/d1ebf801-a35b-4b2c-af3f-fe0a268668cb)
![Image](https://github.com/user-attachments/assets/8c13566b-4f50-454b-864c-eea8abc5265b)

### State machine sets the corresponding animation state

![Image](https://github.com/user-attachments/assets/b723d65c-dd84-4108-bdeb-ff6112b99e13)

## Create a new animation blueprint ABP_ItemLayersBase, bind the animation sequence, and also bind the All_AnimLayerInterface interface

![Image](https://github.com/user-attachments/assets/f53f90e5-2687-4101-aea5-5a80aab8a6ff)

Set specific animation functions in this animation blueprint

For example, Cycle: set a looping animation

![Image](https://github.com/user-attachments/assets/ecc849b5-e152-4dbb-a6f3-005a1039ca8c)

## Create a sub-blueprint ABP_PistolLayers based on ABP_ItemLayersBase and assign specific animations

![Image](https://github.com/user-attachments/assets/20c84433-d257-405a-8c5b-c1e63cd8cd44)

Turn on root motion and force bone locking for animation

![Image](https://github.com/user-attachments/assets/209c14b9-00c0-44b0-872b-8f3db85fb3e2)

## Character associated with new animation blueprint

![Image](https://github.com/user-attachments/assets/afb158e6-bbfd-4403-89d4-846454e54229)

The basic animation is now work!

# 2、 Distance matching, stride matching, synchronization group

## 2.1 Distance matching

In Unreal Engine, distance matching is an animation technique used to ensure that the character animation is consistent with the actual moving distance in the game. This can improve the realism and immersion of the game and avoid the character sliding or stagnating during movement.
Use the Navigation System to calculate the actual moving distance of the character in the game. The navigation system can calculate the best movement path for the character based on the game environment and obstacles. Combining the navigation system with root motion can ensure that the actual moving distance of the character in the game is consistent with the performance in the animation

Required plugins:

![Image](https://github.com/user-attachments/assets/660af9fa-8a57-4e93-84bc-f90ac13450a2)

Create method Get animation instance

![Image](https://github.com/user-attachments/assets/75630394-d19f-4111-b55d-25460f44cc29)

ABP_CharacterBase creates a thread-safe function to update the distance and rate for each frame
Because there is a problem with the first frame data, the distance and rate are set to 0

Is First Update is updated in the Blueprint Thread Safe Update Animation setting, the default value is true

![Image](https://github.com/user-attachments/assets/115bae19-c1f8-403e-b054-3301d64c3a87)
![Image](https://github.com/user-attachments/assets/69c482d1-8a1d-4d66-8d03-f184b96e73ed)
![Image](https://github.com/user-attachments/assets/41e71ddc-b130-4ba6-9fb2-76e97141e0d7)

## 2.2 Start Anim
 
Set the sequence player to a sequence evaluator to dynamically control the animation playback time

![Image](https://github.com/user-attachments/assets/9d7350df-04f7-46c0-aee9-b9377964a2d8)
![Image](https://github.com/user-attachments/assets/97575c26-8bd1-4eeb-9d64-6ebe76d8d5c0)

 ### Binding two functions

![Image](https://github.com/user-attachments/assets/4ae95c33-2237-441d-94d6-fd40a3ed256c)

Initial changes set the animation time to 0

![Image](https://github.com/user-attachments/assets/b1e9504b-5501-4a65-96b9-ac6b0f34c990)

Update animation function

![Image](https://github.com/user-attachments/assets/7daed165-5173-44a2-9e3d-9d6cf6a2f4ff)

"Advance Time By Distance Matching": The basic principle is to calculate the animation playback time based on the actual moving distance of the character in the game world. For example, if the character moves 1 meter in one frame, the animation will play the corresponding time of 1 meter. In this way, the playback speed of the animation will be adjusted according to the actual movement speed of the character, so that the animation is more coordinated with the actual movement.

LocamotionDistance Curve Name: refers to the animation curve name of the animation, generated by the Locomotion plug-in
Distance can be deleted and re-referenced by the animation data modifier to create it

![Image](https://github.com/user-attachments/assets/b5175c68-e5f6-44eb-94b7-6370c76c9abe)

### Cycle Anim 

Because it is a looping animation, modify the playback rate

![Image](https://github.com/user-attachments/assets/2d970e41-48e6-423f-8cf0-2c8ac5afe3c9)
![Image](https://github.com/user-attachments/assets/4b3d1e9e-b809-404d-b3bb-8215afff8b4e)

### Stop Anim 

![Image](https://github.com/user-attachments/assets/e6fda92d-d560-411e-9ed2-1e9951979619)
![Image](https://github.com/user-attachments/assets/11dcad42-3bbd-4847-9e13-31919a64cde7)
![Image](https://github.com/user-attachments/assets/5badc2bb-e466-4a19-87af-ac2d282ae467)
![Image](https://github.com/user-attachments/assets/e658a2aa-2df9-4003-a89d-3720aeddb1d9)
![Image](https://github.com/user-attachments/assets/8ef3168c-9b4a-4d80-9f8e-144a6fcf4ac7)

## 2.3 Stride matching

The animation should have different spans at different speeds.

Add stride twist to Start and Cycle animations, no need to set Stop
Set movement rate as stride parameter

![Image](https://github.com/user-attachments/assets/d6fbb640-caff-43e6-9bb0-96df2d7f7f05)

Bind the stride twist parameters and bind the bones

![Image](https://github.com/user-attachments/assets/16dd9903-a7bd-44e5-a735-ee246df36afc)

## 2.4、Sync Group

Sync Groups can be used to improve blending behavior in Animation Blueprints by automatically syncing the length and playback of related animations during blending. This is useful when blending walk and run animations that have periods of different lengths. Without Sync Groups, blending directly from one period to another can result in unnatural effects as the feet may not land in sync.

![Image](https://github.com/user-attachments/assets/c5ebdee7-7368-4355-8983-ba9c00d11431)

Set the animation, it will automatically set the steps to facilitate the transition

![Image](https://github.com/user-attachments/assets/427e72fd-c38f-4b73-b20a-92b517b3dd61)

After setting up the synchronization group, the transition time can be set longer, and the transition can be more natural.

![Image](https://github.com/user-attachments/assets/a9b14782-ab97-4c0a-9893-eb672ca25b02)

# 3 Eight directions

## 3.1 Get the current direction

![Image](https://github.com/user-attachments/assets/34268bcc-13b8-44b0-9185-d92d65cfa442)

Whether it is moving, as the Use Current Direction parameter

![Image](https://github.com/user-attachments/assets/2cb2e617-5428-4f3f-a9a8-36d4d761ca04)
![Image](https://github.com/user-attachments/assets/949a0ab8-92d5-4f7a-96d0-7d2d92e311e7)
![Image](https://github.com/user-attachments/assets/68e15bf4-9fab-433d-8f78-50ef826d71fb)
![Image](https://github.com/user-attachments/assets/ba734212-13cc-4337-81c7-5fb5bfd1c3f0)

DeadZone : 

![Image](https://github.com/user-attachments/assets/0df26be1-fa7c-49e5-9404-b53bbd0cf717)

## 3.2 Modifying animation sequences

![Image](https://github.com/user-attachments/assets/cd25ac0b-e824-464c-acbe-64c427da5926)

Update animation uses inertia sequence

![Image](https://github.com/user-attachments/assets/6618aeb4-f347-44ac-9c88-ab88ef304a71)

Note that the animation sequence is cleared and changed to dynamic

![Image](https://github.com/user-attachments/assets/2ae613c6-ced8-4665-a024-9143c67102ee)

## 3.3、Eight directions can add orientation distortion

![Image](https://github.com/user-attachments/assets/d5a181e5-f392-4c81-9cb9-d043cac0e627)
![Image](https://github.com/user-attachments/assets/671629ac-b757-4f31-af9e-49ad8b91b281)

## 3.4 Modify the character's movement

![Image](https://github.com/user-attachments/assets/74ae982d-4078-4614-9c1d-55a0279ab045)

![Image](https://github.com/user-attachments/assets/800e725b-37f5-45d5-bce3-ea5bcf7388dd)

4. rotational motion

## 4.1 Get the rotation speed direction:

![Image](https://github.com/user-attachments/assets/34f8487e-4f33-46e8-a8d1-01400d5aec90)

Get the initial value of the animation

![Image](https://github.com/user-attachments/assets/69f02d50-8c1d-451d-87d1-c7ba1ef78ccc)
![Image](https://github.com/user-attachments/assets/d51a7e82-e3e7-4fba-b1eb-52bf85747f3b)

When playing the rotation animation, determine whether the vertical direction key is pressed immediately to facilitate immediate switching of the animation

![Image](https://github.com/user-attachments/assets/f3cefb30-a516-4841-a7cd-03ff247e3fe8)

Rotational motion: An animation transition behavior when a character moves in the opposite direction of its current motion, where it continues to move in the current direction, stops, and then moves in the opposite direction.

![image](https://github.com/user-attachments/assets/31b348cc-bf95-41bb-9220-0fca79d2eaee)

Add a state machine. Pivot Sources are aliases for the Start and Cycle states.

![Image](https://github.com/user-attachments/assets/70fd5519-077e-4480-a4f5-9512492c339e)

## 4.2 Status Conditions

![Image](https://github.com/user-attachments/assets/6f5dd15c-4af4-46c1-8f76-b242b85a50f2)
![Image](https://github.com/user-attachments/assets/b8d424f2-db79-40a6-9419-fa5740d45da8)

![Image](https://github.com/user-attachments/assets/e0eb8171-3e11-4b0c-a845-55ace68ba557)

Pivot -> Cycle has two transition conditions

.When playing the rotational motion, immediately give vertical acceleration

![Image](https://github.com/user-attachments/assets/b74793a4-06dc-449e-aa76-296f0abb1aca)
![Image](https://github.com/user-attachments/assets/8f7c9356-3fed-4a90-b788-0d0fbff374be)

.The rotational motion has two stages. When the second stage starts to accelerate, add an animation notification event to start the transition to Cycle. The duration can be set to 1.0 seconds.

![Image](https://github.com/user-attachments/assets/1552839c-e9d6-41d8-afa6-a67920122e67)
![Image](https://github.com/user-attachments/assets/54da8e83-7283-4864-8f6f-a68846fc3d5c)
![Image](https://github.com/user-attachments/assets/a7ef84f0-32a2-45fb-a85c-92adc89d5cab)
![Image](https://github.com/user-attachments/assets/b78e9b33-d7df-4cfc-9bc2-d005435f0fad)

Add animation layer interface

![Image](https://github.com/user-attachments/assets/5f7fec75-00cf-412a-9d45-c6e410c702b7)

## 4.3 Handling specific Pivot states

The Pivot state is also a state machine. When repeatedly moving in the rotation motion, it is necessary to switch the rotation animation in time, so add two identical animation transitions

![Image](https://github.com/user-attachments/assets/1685b44b-8f36-44e8-8351-a53380a3fbed)

![Image](https://github.com/user-attachments/assets/d0aeff60-2205-4a1a-9e1a-6f82f36f446f)

Set up the animation:

![Image](https://github.com/user-attachments/assets/fe9b4a5a-1fb4-46eb-b48e-f98cec5cfb49)

Change function: Set animation according to DirectionFromAcceleration and set initial acceleration direction

![Image](https://github.com/user-attachments/assets/5a311cee-7a8f-452c-9a58-7d08714a4959)

Update function:
The rotation animation has two stages, one is deceleration and stop, the other is acceleration, so different methods are used

![Image](https://github.com/user-attachments/assets/1cba1cac-9cda-47c2-9ab1-7c7320d53a49)
![Image](https://github.com/user-attachments/assets/c7230e8b-0896-4b68-a01c-d0b7019893e4)

Conversion conditions:
Speed ​​is opposite to acceleration & initial acceleration is opposite to current acceleration & not in vertical direction

![Image](https://github.com/user-attachments/assets/fd9e04f1-ad4a-4ca5-8547-c692f3652629)

## 4.4 Set up specific functions

![Image](https://github.com/user-attachments/assets/2c345ba2-9643-4efc-9635-4ad3b5e93edb)

## 4.5 Set up sync groups

![Image](https://github.com/user-attachments/assets/738a75c3-eb8d-4d13-bfa1-117d1b5cea19)
![Image](https://github.com/user-attachments/assets/49d6bf88-22eb-4d36-8fdb-cee3809d592a)

# 5. Turn around

In the Idle state, within a certain angle, the character model will not turn around, but the mesh will turn around in real time. If the angle exceeds this, a turning animation will be played and the model will also turn around.

Add a Rotate Root Bone method to the animation graph and create an angle variable binding

![Image](https://github.com/user-attachments/assets/78265e63-6dcc-4816-b366-099b2c0e28ed)

## 5.1 Set the Root Yaw Offset value

Get the Delta Rotation value (Yaw rotation value for each frame) in the Update Rotation method

![Image](https://github.com/user-attachments/assets/2b21f7c1-8b7c-4932-9c0d-58bb0a0bd25a)

Create a new method Update Root Yaw Offset

![Image](https://github.com/user-attachments/assets/2c42bafa-8e21-4e6b-af7f-b4424382f76c)

In the Update Root Yaw Offset method: Set the Root Yaw Offset to be controlled by a function, and set the range to -120 ~ 120 degrees.

![Image](https://github.com/user-attachments/assets/1f36f7fe-e96a-4b71-92af-7db3dab269e6)

In Update Root Yaw Offset, a variable Root Raw Offset Mode is added, which is an enumeration class. The meaning is as follows

![Image](https://github.com/user-attachments/assets/8a11feda-d5de-49a8-a93a-38373dce98b4)

Accumulate: Idle state, timely modification
HoldOn: Start Root Yaw Offset unchanged,
BlendOut: Blend out, most state transitions are this

Accumulate: Real-time modification

![Image](https://github.com/user-attachments/assets/83b5e46f-8fd5-40ca-bfc1-f48e07335492)

BlendOut uses this spring method to slowly set the value RootYawOffset to Target 0

![Image](https://github.com/user-attachments/assets/f329080b-643d-44c2-a35c-f2764a82183f)

## 5.2 Set the Root Raw Offset Mode value in the state machine

Idle: On Update adds Update Idle State method, which sets the state to Accumulate mode when the state is completely Idle and not Blending Out. The Stop state is the same as the Idle state.

![Image](https://github.com/user-attachments/assets/733dedf4-edc6-41b3-83ac-64c1b3b397f6)
![Image](https://github.com/user-attachments/assets/ea893be7-c537-40de-bdc1-ee407b78401c)

Start state: Set to Hold On to remain unchanged

![Image](https://github.com/user-attachments/assets/aa01529f-22d3-4450-96ab-25224a4e197c)

Because each frame will be set to BlendOut state, no other settings are needed.

![Image](https://github.com/user-attachments/assets/d220c16d-17c7-46ab-8ffd-6a5dd656ac15)

Start -> Cycle adds a transition condition

![Image](https://github.com/user-attachments/assets/0f918ad5-e1b7-4c24-bedb-4ed5da24d548)

## 5.3 Added turning animation

Set the Idle animation as a state machine

![Image](https://github.com/user-attachments/assets/461be943-5ad7-4446-a930-d63e85134efa)
![Image](https://github.com/user-attachments/assets/53324322-ce59-4350-8106-1d1092019427)

The turning animation has two parts, one is the turning state and the other is the idle state.

In order to switch the turning direction at any time, set two animation states

Mixed logic changed to inertial

![Image](https://github.com/user-attachments/assets/55204713-8b09-48de-981d-b362a92ee225)

Idle -> Turn in Place Rotation
 Turn in Place Recovery -> Turn in Place Rotation : same

![Image](https://github.com/user-attachments/assets/c45b9c21-5625-4d46-816b-5d20bc0e45da)

Turn in Place Recovery -> Idle automatic rule

![Image](https://github.com/user-attachments/assets/c556ab06-d7d4-4beb-ac4c-8535d8f6eaa8)

Turn in Place Rotation -> Turn in Place Recovery

The animation curve is almost equal to 0, the second half of the animation

![Image](https://github.com/user-attachments/assets/08779efa-8a52-4ce9-9c13-a9735b082818)

![Image](https://github.com/user-attachments/assets/ce26e852-cce3-4ea8-a49e-010eeda65baf)


## 5.4 Set the animation state

Idle:

![Image](https://github.com/user-attachments/assets/1ea60059-64c6-4c24-992a-4148f49ccdaa)

Turn in Place Rotation：

![Image](https://github.com/user-attachments/assets/0a462125-de6c-43ad-a72e-4ad55b19accf)

Output animation pose Add a function to get the conversion direction. The Root Yaw Offset is opposite to the direction to be converted, so multiply it by -1

![Image](https://github.com/user-attachments/assets/b57da4bd-2d00-451b-b3f1-996f574cb202)

Setup Turn in Place Rotation:

![Image](https://github.com/user-attachments/assets/bed05243-84d3-47eb-9709-5baf21697213)
![Image](https://github.com/user-attachments/assets/51bd03aa-14a8-4ae3-840a-40594a545782)

Set Turn in Place Rotation Time

Turn in Place Recovery state:
The starting position starts from Turn in Place Rotation Time, which is the second half of the animation

![Image](https://github.com/user-attachments/assets/2219d298-ed83-431c-8a80-45e382ec2131)
![Image](https://github.com/user-attachments/assets/c6c734f2-b021-4cdf-a4d8-a09e907ed60d)

Configuring Animation

![Image](https://github.com/user-attachments/assets/445a7379-378b-4bf9-89ae-18b3f837fda7)

## 5.5. After setting the above steps, there is still a problem. The character will bounce back. The reason is that the Root Yaw Offset is not reset, causing the animation state to switch back to the Turn in Place Rotation state.

![image](https://github.com/user-attachments/assets/62299527-e830-40d0-9e54-ecd1ab0ff98b)

Create a new function ProcessTurnCurveValue

The main function is to calculate the Root Yaw Offset of the turn animation according to the value of the animation curve, and then modify the Root Yaw Offset value

![Image](https://github.com/user-attachments/assets/006c7a67-aef4-42d4-bd57-78f3fd1772f0)
![Image](https://github.com/user-attachments/assets/775b4f10-4f83-4c19-9de9-eb01e7e1554f)

Update in Update Idle State

![Image](https://github.com/user-attachments/assets/ee857836-7f22-41b2-b868-343405fc5da2)

# 6. Aim Offset

6.1 New Aim Offset Asset

![Image](https://github.com/user-attachments/assets/fd9047b8-302e-4e60-b44d-cd35dd9dc992)

Set the Yaw and Pitch range. The Pitch field of view can only be up and down. Set it to multiply by -90~90

![Image](https://github.com/user-attachments/assets/74e6972d-2de2-485e-9ebd-cc820f1391a8)

![Image](https://github.com/user-attachments/assets/48b9c5f9-d3ac-4a72-9a87-b0deba472052)

Drag the resource to the corresponding location

![Image](https://github.com/user-attachments/assets/de5afa1c-5f62-48fb-91a0-736df8777784)

![Image](https://github.com/user-attachments/assets/49f35127-996f-4047-b452-8d6ec093a059)

## 6.2 Create a new aim offset animation layer and add two new variables

![Image](https://github.com/user-attachments/assets/18708e1b-e401-4c80-8164-c189a8f501d8)

Add an animation layer to the animation graph and create two variables to bind the animation layer.

![Image](https://github.com/user-attachments/assets/fea5184d-caea-4fa8-8daa-84dcf7c684bb)

## 6.3 Create a new function and update the variables

![Image](https://github.com/user-attachments/assets/e06aa403-e4e0-4f8b-a3f8-039a3d1b08b5)

![Image](https://github.com/user-attachments/assets/5a2c8c98-139c-460b-8dac-de37c27fb9bb)

## 6.4 Set the animation state

Set Blend Space as a variable to facilitate setting values ​​in sub-blueprints

![Image](https://github.com/user-attachments/assets/1c3e4878-0416-44a6-a186-0654ecdf0518)

# 7. Jump landing

## 7.1 Add jump state machine

The red box is the state alias, you can select multiple existing states
The blue box is the state conduit: Conduit is a special state in the animation state machine. It has no associated animation, but is used as an intermediate point for state transition. The main function of the conduit is to simplify the complexity of the state machine and make the state transition clearer and easier to manage.

![Image](https://github.com/user-attachments/assets/b62d0822-ca06-4f6b-b977-b567707d12cb)


























