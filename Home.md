
# Short Name

Create voice commands for VR experiences with Watson services

# Short Description

In this developer journey we will create a Virtual Reality game based on Watson's Speech-to-Text and Watson's Conversation services.

# Offering Type

Cognitive

# Introduction

Two sentence introduction

# Author

By Author Scott D'Angelo
Acknowledgements to Kyle Craig and team

# Code

* https://github.com/IBM/vr-speech-sandbox-rift

# Demo

* N/A

# Video

* https://youtu.be/Zf1Ri6vX_z4

# Overview

In Virtual Reality, where you truly “inhabit” the space, speech can feel like a more natural interface than other methods. Providing speech controls allows developers to create more immersive experiences. The Oculus Rift is the 4th most popular head-mounted VR devices (not including Google Cardboard) and an ideal candidate for Speech interaction, selling roughly 355 thousand units in 2016.

When the reader has completed this journey, they will understand how to:

Add IBM Watson Speech-to-Text and Conversation to a Virtual Reality environment build in Unity.


# Flow

![](https://github.com/IBM/vr-speech-sandbox-rift/blob/master/doc/source/images/architecture.png)

1. User interacts in virtual reality and gives voice commands such as "Create a large black box".
2. The Oculus Rift Headset microphone picks up the voice command and the running application sends it to Watson Speech-to-Text.
3. Watson Speech-to-Text converts the audio to text and returns it to the running Application that powers the Oculus Rift.
4. The application sends the text to Watson Conversation. Watson conversation returns the recognized intent "Create" and the entities "large", "black", and "box". The virtual reality application then displays the large black box (which falls from the sky).

# Included components

* [IBM Watson Conversation](https://www.ibm.com/watson/developercloud/conversation.html): Create a chatbot with a program that conducts a conversation via auditory or textual methods.
* [IBM Watson Speech-to-Text](https://www.ibm.com/watson/developercloud/speech-to-text.html): Converts audio voice into written text.

# Featured technologies

* [Unity](https://unity3d.com/): A cross-platform game engine used to develop video games for PC, consoles, mobile devices and websites.

# Blog

blog

# Links

* [Demo of Cardboard version on Youtube](https://www.youtube.com/watch?v=rZFpUpy4y0g)
* [Dev Blog](https://www.ibm.com/innovation/milab/watson-speech-virtual-reality-unity/)
* [Case Study](https://www.ibm.com/innovation/milab/work/speech-sandbox/)
* [Watson Unity SDK](https://github.com/watson-developer-cloud/unity-sdk)
