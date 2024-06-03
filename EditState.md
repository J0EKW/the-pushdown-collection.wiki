States can be edited to give them more suitable names or change their behavior. By default, there are three options:

- **State Name**, a text value indicating the user-facing name of the state (NOTE: states have an unseen ID that is unchangeable and used for the simulation. The name is purely for user readability)
- **is initial**, a boolean value indicating if the state is initial or not. There can only be one initial state in each simulation, as this is where simulation runs will always start from
- **is accepting**, a boolean value indicating if the state is accepting or not. There can be multiple accepting states in a simulation, as there could be multiple acceptable outputs for the simulation

There are two ways to change these values. Like adding states, changes are kept consistent between the GUI and the text representation

# Using the text sidebar

1. In the list of bars in the **state section** of the text sidebar, find the one that represents the state you want to change. For this tutorial, we will have a list consisting of one state

![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/075f80c4-5532-4c34-b702-98eb7c98cc3b)

2a. To change the State name, click the **text** in the state (between the "x" and the checkbox) to start editing. From there, edit the text as you would anywhere else. **Make sure to click enter** to confirm the edit. Below, you can see how the state name has been changed from "q0" to "GO". Whilst there is no limit in name size, it is recommended to keep it as small as possible.

![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/5623e507-3445-4afb-9740-9f6f047f1657)

2b. To change the State's initial setting, click the _first_ checkbox to toggle it. If it _was_ the initial state (indicated by a tick), it no longer will be. If it _wasn't_ the initial state (indicated by an empty box), it now will be. Below, we have changed q0's initial setting from true to false

![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/01893d29-2e3d-4f05-a2c8-42fc6c25e33d)

NOTE ONE: If you have more than one state, with one of the states being set as the initial one, and you try and set a _different_ state to be the initial one, then the old initial state will automatically be toggled to false. This is to ensure that a maximum of one initial state is maintained at all times. The following images show the effect of having two states, with "q0" set to the initial one, and the user clicking the initial checkbox between images for the state "q1"

![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/b84555c7-c1b1-4a6d-89e8-534cf4b1fdbf)
![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/317e92e6-e04c-4e99-930e-d72a78f3ec0c)

NOTE TWO: It is possible to have _no_ initial state, by toggling the initial state to not being the initial state. Until an initial state is set, the simulation cannot be run.

2c. To change the State's accepting setting, click the _second_ checkbox to toggle it. If it _was_ an accepting state (indicated by a tick), it no longer will be. If it _wasn't_ an accepting state (indicated by an empty box), it now will be. The following shows how State "q0" has been changed to an accepting state, indicated by the tick being in the second box where it wasn't before

![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/acaa1568-81e4-49db-b190-23b6b7fad1f1)

# Using the context menu

1. In the main part of the screen, find the state you want to edit. When you find it, click it with the _right mouse button_ to open a specific context menu. The following is the context menu for an unchanged first state

![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/7095084b-e749-4c76-bf95-857e84423b07)

2a. To change the name, click the text matching the name on the state to enable editing. From there, edit the text as you would anywhere else. **Make sure to click enter** to confirm the edit. Below, you can see how the state name has been changed from "q0" to "FIRST" (you can just see it affect the state behind it in the same way). Notably, slightly longer names fit better on the GUI. Whilst there is no limit in name size, it is recommended to keep it as small as possible.

![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/16ab6290-3864-4097-8ae0-ff57ac5f8121)

2b. To change the State's initial setting, click the checkbox to the right of the text "initial" to toggle it. If it _was_ the initial state (indicated by a tick), it no longer will be. If it _wasn't_ the initial state (indicated by an empty box), it now will be. Below, we have changed q0's initial setting from true to false. The effect of this can be seen by if a large arrow to the states left either appears (if setting to initial state) or disappears (if setting to not initial state)

![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/ba2e7bf7-7dd3-414a-bacc-f6b98df564f3)

NOTE ONE: If you have more than one state, with one of the states being set as the initial one, and you try and set a _different_ state to be the initial one, then the old initial state will automatically be toggled to false. This is to ensure that a maximum of one initial state is maintained at all times. The following images show the effect of having two states, with "q0" set to the initial one, and the user clicking the initial checkbox between images for the state "q1". Note that the large arrow switches between them.

![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/0e25e474-faa6-44b6-9433-08d241a10e23)
![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/e712024a-78d9-4b54-a195-fce381131b6c)

NOTE TWO: It is possible to have _no_ initial state, by toggling the initial state to not being the initial state. Until an initial state is set, the simulation cannot be run.

2c. To change the State's accepting setting, click the checkbox to the right of "accepting?" toggle it. If it _was_ an accepting state (indicated by a tick), it no longer will be. If it _wasn't_ an accepting state (indicated by an empty box), it now will be. The following shows how State "q0" has been changed to an accepting state, indicated by the large ring surrounding the state.

![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/d539c4a9-fdcc-40b0-8529-f20b22eb267f)
