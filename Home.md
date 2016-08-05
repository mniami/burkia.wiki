# Welcome to the burkia wiki!

As it is really small project I want to write only a few sentences explanation.

At first this project is using 
* Android Annotations
* recyclerview-v7
* appcompat-v7
* DBFlow
* sdp-android
* mockito
* robolectric

## Few words about **ComponentsLib** used in that project

We wrote our custom **ComponentsLib** module which handles fragments and persist for whole application life cycle.
We are aiming to not store much more data than is needed to support that kind of structure.

Components are treated like simple list of components that could handles fragments, views and any other things.
Basically Component is that kind of stuff that you want to use without thinking is fragment visible or activity is in background or any other state.



