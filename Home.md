Welcome to the BasicAnim wiki!

How to run example project .


Implementation steps analysis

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

2.1 Distance matching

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

2.2 Start Anim
 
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

























