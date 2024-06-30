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

![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/b4abb384-8c5d-49a4-b922-032ee6e95409)

2a. To change the **Initial state**, click the text between the x symbol and the single character to enable editing. Change the text to be equal to the new initial state you want. **Make sure to click enter** to confirm the edit. You can see below what it looks like if the transition's initial state is changed from "q0" to "q1"

![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/98ae20eb-470d-4bc9-ab7e-083c7929f444)

2b. To change the **Input character**, click the dropdown that is to the immediate right of the **Initial state** text to enable editing. Select the alphabet member you want to be used as the input. You can see below what it looks like if the transition's input character is changed to "1"

![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/1bfff7f2-23b8-489a-b663-2bbb4925b7af)

2c. To change the **Stack character**, click the single character that is to the immediate right of the **Input character** text to enable editing. Change the text to be equal to the new stack character you want. **Make sure to click enter** to confirm the edit. You can see below what it looks like if the transition's stack character is changed from "Z" to "A"

![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/aa97dee8-8693-49a8-9c4e-44ee7fe2f4bb)

2d. To change the **New state**, click the text that is to the immediate right of the **Stack character** text to enable editing. Change the text to be equal to the new new state you want. **Make sure to click enter** to confirm the edit. You can see below what it looks like if the transition's new state text is changed from "q0" to "q1"

![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/ee8126af-a136-409f-a45b-c62e89017451)

2e. To change the **New stack**, click the text that is to the immediate right of the **New state** text to enable editing. Change the text to be equal to the new new stack value you want (please see the previous section for more details). **Make sure to click enter** to confirm the edit. You can see below what it looks like if the transition's new stack text is changed from "Z" to "AZ". This _pushes_ "A" on top of the stack when simulated.

![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/68122619-1205-48c4-85c0-ec188124b13f)

2f. To change the **Input head**, click the dropdown that is to the immediate right of the **New stack** to see the options. Choose the value that matches the direction you want the input head to move in, this determines which character in the input is looked at next. -1 moves the input head to point at the character to the left of the current character of the input, 0 does not move the input head from its current character, and +1 moves it to the right. You can see below what it looks like if the transition's Input head choice is changed from "+1" to "0".

![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/e9d45464-e354-470d-a9e6-e5f23851b47d)

# Using the context menu

1. In the main part of the screen, find the transition you want to edit. When you find it, click the text part of it with the _right mouse button_ to open a specific context menu. The following is the context menu for an unchanged first state

![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/2a1ec599-5f9a-4343-aaf0-289eefbe0f6d)

2a. To change the **Initial state**, click the textbox to the right of the text "cState" to enable editing. Change the text to be equal to the new initial state you want. **Make sure to click enter** to confirm the edit. You can see below what it looks like if the transition's initial state is changed from "q0" to "q1". Note how the transition's path is changed: Its now going in a cycle from "q1" to "q0", rather than just circling "q0".

![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/a9d65a2e-1d17-4b1d-916d-869a300b48bd)

2b. To change the **Input character**, click the dropdown to the right of the text "cInput" to select a character from the alphabet. You can see below what it looks like if the transition's input character is changed to "0". Note that the text on the transition line is changed as well.

![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/153a0ea7-ce00-454c-aeb5-350858f29995)


2c. To change the **Stack character**, click the textbox to the right of the text "cStack1" to enable editing. Change the text to be equal to the new stack character you want. **Make sure to click enter** to confirm the edit. You can see below what it looks like if the transition's stack character is changed from "Z" to "A". Note that the text on the transition line is changed as well.

![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/de983ebc-88b8-4f44-b594-a1878b27eac2)

2d. To change the **New state**, click the textbox to the right of the text "nState" to enable editing. Change the text to be equal to the new initial state you want. **Make sure to click enter** to confirm the edit. You can see below what it looks like if the transition's initial state is changed from "q1" to "q0". Note how the transition's path is changed: Its now going in a cycle from "q0" to "q1", rather than just circling "q0".

![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/89ef0141-5710-4a2b-b3cf-c0cc89e0f29a)

2e. To change the **New stack**, click the textbox to the right of the text "nStack1" to enable editing. Change the text to be equal to the new stack character you want. **Make sure to click enter** to confirm the edit. You can see below what it looks like if the transition's stack character is changed from "Z" to "AZ". This _pushes_ "A" on top of the stack when simulated. Note that the text on the transition line is changed as well.

![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/d12bf971-0910-46be-a8ef-1594c7d1bd80)

2f. To change the **Input head**, click the dropdown that is to the right of the text "nInputHead" to see the options. Choose the value that matches the direction you want the input head to move in, this determines which character in the input is looked at next. -1 moves the input head to point at the character to the left of the current character of the input, 0 does not move the input head from its current character, and +1 moves it to the right. You can see below what it looks like if the transition's Input head choice is changed from "+1" to "0".

![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/1e02a008-ebf5-4a53-bd7c-27394caca767)

