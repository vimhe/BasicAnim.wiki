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















