Whether your running or stepping through a simulation, in the footer of the window you will see a number of rounded boxes show up. These represent the **simulation state**. These contain information about what the simulation _just_ did, and where its at now. There can be several of these in the case of non-deterministic automata.

# Deterministic example

The following is a Pushdown Automaton that accepts the inputs "00" and "01". The automaton will take then input and put it into the stack. The initial state is "q0", and the automaton is accepted if the end of the input is reached when the state is in "q2" or "q3". In each of the three transitions, we see that a character matching the input character is added to the stack. Each transition is also unique.

![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/047a1ea1-3937-44e2-8659-5a1921900965)

In the simulation section at the bottom of the page, put the string "00" in the input box and click enter. This simulation box should look like this;

![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/2aed8589-3eeb-4687-913a-407a7c2a15ae)

Click the step function _once_ to see this appear in the footer section to the right;

![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/364e6115-bf2b-4492-81b0-bec068c148e4)


Lets take a closer look at the simulation state. The numbered lines below correspond to different lines in this box

![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/ed9bb360-85dc-417c-a0bb-23dd19f4bbc0)

1. This black circle is... a black circle. This line will have a shape on it that corresponds to a shape seen on the GUI. When a transition occurs between two states, a shape will move along the connection. This is that shape. As this is the first simulation state, no shape can be seen on the GUI, since we have not transitioned to or from anything.

2. This is the state history, with the bold underlined state being the state we are in after the transition. As this is the first simulation state, this is the start of the history.

3. This is the input, 00. In later simulation states, one of these characters will be bold and underlined, indicating it is the character we were looking at in order to get to our resultant state. As this is the first simulation state, we have not looked at a character yet.

4. This is the stack, which is currently the letter Z, as this is the initial stack value. Its bold and underlined, indicating that it is also the top of the stack

5. This is our simulation status. Here it says "ongoing", which means the simulation has not halted yet.

Lets look at our GUI before stepping again.

![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/ac4e3ad4-bc9d-4232-bd0a-7199462b5e16)

As can be seen, q0 is now a different colour, indicating that this is the automaton state we have reached after resolving the transitions (that being no transitions). We'll now step again, to see how the state changes. Once again, the numbered list below will correspond to each line in the state

![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/9ca96119-e5ce-4c96-abe4-69780961ba97)

1. Once again the symbol is still a circle. Unlike before, this _will_ be visible in the GUI, as a transition has been used. This is evident from the GUI and further information in this state

2. The state history has been updated, with the current state now being "q1". We also see that our initial state "q0" is remembered, with a connecting arrow showing the progression.

3. The input now has the first character highlighted. This shows that this simulation state was looking at the first character of the input when filtering which transitions it could use.

4. The stack has now been updated: the number 0 has been added to the stack, being bold and underlined to show it is the new top of the stack

5. The simulation state is still ongoing, since the automaton has not halted yet

On the GUI, things look different compared to before;

![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/ad0bcc23-76c3-4793-82f8-ef1e56b75cfc)

Note that "q0" is no longer highlighted but "q1" is, indicating that it is the new current state. Furthermore, the transition "0, Z/0Z" is also highlighted. This is useful if there are multiple transitions between two states, in order to show which one was used. Finally, there is a grey ball. This shows visually that the automaton's state has transitioned from "q0" to "q1", and it being a circle ties it to the simulation state we see at the bottom (the shape of the symbols match).

From here, if you click step again, you should be able to predict how the automaton state is going to change: The second character is 0, so it will move to "q2". However, at this point, there are no more transitions the automaton can take. Click step again in order to see how the simulation behaves when an automaton halts. We see how the simulation state has changed below:

![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/937724a5-c993-48b0-bbd7-4ef5d6504101)

Before anything else, the background colour has changed to a lime green colour. This indicates that the automaton has _halted_, caused by having no transition options, and the conditions of it halting are acceptable (it is in an accepting state, and the end of the input has been reached). The colour of success changes from colour scheme to colour scheme, with success being confirmed in text as well.

1. There is no longer a symbol here, as the automaton has halted

2. The full history shows that the state is in "q2". It was also in this state last step, however since no transition has occurred it is not shown in the history twice

3. The input head is still looking at the second character, since it is the end of the input

4. The stack has not been changed since last step, since no further transition has occurred

5. The simulation state has changed from "ongoing" to "success", since the automaton has now halted and is in an acceptable configuration.

# Running a simulation that fails

Lets reset the example above, using the curly arrow in the simulation box. Next, change the input string to "02", and click enter. We know this input will not work, as there are no accepting states that are reachable with the string "02". However, how will the simulation state show this?

![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/94859f0f-f7f2-4220-b93b-954ea470cb78)

Here is our simulation state after a couple steps. So far, we've reached automaton state "q1", since the input has been valid so far (note that the simulation state points to the 0. The next step will try and find a transition where the input character is "2"

![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/16df8cb3-1a93-48ee-b2a0-f2794e7d6561)

This time, the simulation state has become blue, indicating failure. The other parts of the simulation state are frozen in the state before reaching this resolution, and the simulation status has been updated to failure. If you click step again, this simulation state will disappear.

# Running a non-deterministic automaton

A non-deterministic automaton is one where two identical transitions transition from the same state to two different states. These are particularly important in Pushdown Automata, as non-deterministic Pushdown Automata can represent a greater number of machines compared to deterministic Pushdown Automata. Below is an example of a non-deterministic Pushdown Automata, accepting a string in the pattern "01", where "01" must occur one or more times. "q1" has two identical transitions coming out of it, however one leads to the accepting "q2" state, and the other leads to the initial "q0" state. Each time the automaton reaches "q1", it will take two paths and see where both lead.

![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/47d42884-a8bd-4cc6-bd4d-ced0fa104c11)

Load the value "01" into the input and click enter. If you click the step button twice, you will see the simulation behave the same way as it would for a deterministic automaton. Note that when transitioning from "q0" to "q1", only "0, Z/0Z" is highlighted, indicating that this is the transition that was used.

If you click step again, something new will happen in the simulation state list; there will now be two simulation states.

![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/afad8466-0cea-4d2e-b70f-9b30ea7723e8)

For both simulation states, the input, stack and simulation status are identical. However, the symbol and automaton state history are different. The circle simulation state represents the choice to traverse to state "q0", and the square simulation state represents the choice to traverse to state "q2", with both of these being reflected in the automaton state history.

We can see this corroborated in in the GUI, where a circle can be seen moving to "q0", and a square can be seen moving to "q2".

![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/c5447605-0236-4627-a5f1-108bf27b2cf6)
 
These two simulation states will remain here until after one of them halts, so if you click step again, you should still see the same to simulation states, just progressed.

![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/36a2c948-ff2d-45f8-a15a-d00bbb32ba68)

As we can see, the simulation that went to "q2" was accepted, as it reached the end of the input in an accepting state. Meanwhile, the simulation that went to "q0" was rejected, as it reached the end of the input in a non-accepting state. As one of these simulations reached an accepting state, the input is therefore an acceptable input for the automaton, with the rejected simulation(s) being ignored.