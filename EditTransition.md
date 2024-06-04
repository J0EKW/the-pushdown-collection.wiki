Transitions can be changed in order to change the behaviour of the automaton overall. By default, there are six options; three to check the current state, three to change to a new state:


- **Initial state**, the state that the transition will check the automaton is in
- **Input Character**, the character that the transition will check the input head is pointing to
- **Stack Character**, the character the transition will check is at the top of the stack

If the three values above check out, the following actions will be taken;

- **New state**, the state the transition will change the automaton to
- **New stack**, the value the transition will "add" to the stack
- **Input head**, the direction the input head will move in

# Some notes about altering the stack

If the transition checks out, the value at the top of the stack is removed. If your transition is meant to have no affect on the stack, your **New stack** textbox must have the same character in it as the **Stack Character** textbox.

If you want to swap the value at the top of the stack with a different one, put a single character in the **New stack** textbox.

The **new stack** value can also be used to increase or decrease the size of the stack. In order to _decrease_ the size of the stack, you must leave this box empty. In order to _increase_ the size of the stack, you must add _two_ characters to this box, with the second character being added first, and the first being added last. It is good practice when increasing the stack to keep the penultimate value the same as it was before.

# Using the text sidebar

1. In the list of bars in the **transition section** of the text sidebar, find the one that represents the transition you want to change. For this tutorial, we will have a list consisting of one transition, with states "q0" and "q1" existing

![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/8ff432b1-fed8-4c40-ae0b-7373cbe1a9d5)

2a. To change the **Initial state**, click the text between the x symbol and the single character to enable editing. Change the text to be equal to the new initial state you want. **Make sure to click enter** to confirm the edit. You can see below what it looks like if the transition's initial state is changed from "q0" to "q1"

![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/87a998be-4b69-4054-aa87-4a51136dd068)

2b. To change the **Input character**, click the single character that is to the immediate right of the **Initial state** text to enable editing. Change the text to be equal to the new input character you want. **Make sure to click enter** to confirm the edit. You can see below what it looks like if the transition's input character is changed from "0" to "1"

![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/a5c3153f-c604-459c-91b1-e24ebf9179be)

2c. To change the **Stack character**, click the single character that is to the immediate right of the **Input character** text to enable editing. Change the text to be equal to the new stack character you want. **Make sure to click enter** to confirm the edit. You can see below what it looks like if the transition's stack character is changed from "Z" to "A"

![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/fae43de6-9bed-4c42-95e0-4f8439a53321)

2d. To change the **New state**, click the text that is to the immediate right of the **Stack character** text to enable editing. Change the text to be equal to the new new state you want. **Make sure to click enter** to confirm the edit. You can see below what it looks like if the transition's new state text is changed from "q0" to "q1"

![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/12b05832-96d4-4906-8c06-5ece57a1b4de)

2e. To change the **New stack**, click the text that is to the immediate right of the **New state** text to enable editing. Change the text to be equal to the new new stack value you want (please see the previous section for more details). **Make sure to click enter** to confirm the edit. You can see below what it looks like if the transition's new stack text is changed from "Z" to "AZ". This _pushes_ "A" on top of the stack when simulated.

![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/1c65c7ac-d783-4b8c-a4cb-638f1ae5e15a)

2f. To change the **Input head**, click the dropdown that is to the immediate right of the **New stack** to see the options. Choose the value that matches the direction you want the input head to move in, this determines which character in the input is looked at next. -1 moves the input head to point at the character to the left of the current character of the input, 0 does not move the input head from its current character, and +1 moves it to the right. You can see below what it looks like if the transition's Input head choice is changed from "+1" to "0".

![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/ae109370-6169-435f-86e2-d46ac305c434)

# Using the context menu

1. In the main part of the screen, find the transition you want to edit. When you find it, click the text part of it with the _right mouse button_ to open a specific context menu. The following is the context menu for an unchanged first state

![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/485ba60e-b581-403c-94f7-077f5e01bc41)


2a. To change the **Initial state**, click the textbox to the right of the text "cState" to enable editing. Change the text to be equal to the new initial state you want. **Make sure to click enter** to confirm the edit. You can see below what it looks like if the transition's initial state is changed from "q0" to "q1". Note how the transition's path is changed: Its now going in a cycle from "q1" to "q1", with no transitions related to "q0".

![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/38f74de7-948f-46f9-874f-e0f121b75ca9)

2b. To change the **Input character**, click the textbox to the right of the text "cInput" to enable editing. Change the text to be equal to the new input character you want. **Make sure to click enter** to confirm the edit. You can see below what it looks like if the transition's input character is changed from "0" to "1". Note that the text on the transition line is changed as well.

![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/cc71a156-de8b-48b0-a524-3b0563c501a1)


2c. To change the **Stack character**, click the textbox to the right of the text "cStack1" to enable editing. Change the text to be equal to the new stack character you want. **Make sure to click enter** to confirm the edit. You can see below what it looks like if the transition's stack character is changed from "Z" to "A". Note that the text on the transition line is changed as well.

![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/02815875-3afd-4a9c-8401-a7d3a074d6c1)

2d. To change the **New state**, click the textbox to the right of the text "nState" to enable editing. Change the text to be equal to the new initial state you want. **Make sure to click enter** to confirm the edit. You can see below what it looks like if the transition's initial state is changed from "q1" to "q0". Note how the transition's path is changed: Its now going in a cycle from "q0" to "q0", with no transitions related to "q1".

![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/7a4bf098-8946-4b52-95d8-bd8b853849cd)

2e. To change the **New stack**, click the textbox to the right of the text "nStack1" to enable editing. Change the text to be equal to the new stack character you want. **Make sure to click enter** to confirm the edit. You can see below what it looks like if the transition's stack character is changed from "Z" to "AZ". This _pushes_ "A" on top of the stack when simulated. Note that the text on the transition line is changed as well.

![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/30f9703f-795c-49f9-92b8-bed5c57f6e26)

2f. To change the **Input head**, click the dropdown that is to the right of the text "nInputHead" to see the options. Choose the value that matches the direction you want the input head to move in, this determines which character in the input is looked at next. -1 moves the input head to point at the character to the left of the current character of the input, 0 does not move the input head from its current character, and +1 moves it to the right. You can see below what it looks like if the transition's Input head choice is changed from "+1" to "0".

![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/222568e8-a8e8-4649-a85a-142912f7d459)
