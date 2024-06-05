The Pushdown Collection supports Alternating Automata. These automata consist of "existential" and "universal" states. "existential" states only require only one transition from it to lead to an accepting configuration, whereas a "universal" state requires all immediate outgoing transitions to eventually reach an accepting configuration. These aren't to dissimilar to states we've seen before: States with non-deterministic transitions are essentially "existential", and states with outgoing deterministic transitions are essentially "universal", albeit with no duplicate transitions.

1. Navigate to the right-hand-side of the screen and click the vertical bar to open the **options tab**. You should see the following on the right-hand-side;

![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/8a243e23-bcfe-4a1d-9d34-a5b6d9e9524c)

2. Click on the box containing the text "automaton" to open the **automaton section**. Your options tab should look like this;

![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/5cdbea75-9d23-4d2d-a430-f15f0675560e)

3. Click the checkbox to the right of "Enable Alternation". From this point onwards, a new option is available for editing states. An extra checkbox is provided, with an empty checkbox meaning the state is **existential**, and a ticked checkbox is **universal**. You can see these below;

![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/3b78af5a-71ee-4fc4-9f6b-e2d54613feea)
![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/2b678fe0-4012-46b4-b0f9-7c77049e345b)
![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/9c607559-d46d-4618-8569-dee4ca70e2c0)

When you check this box, making a state universal, the state's shape in the GUI will change from a circle to a square

![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/64262ef0-a4fc-4ca8-90db-4319b7acd230)

Furthermore, when running the simulation, if your automaton results in a situation where a universal state is not fulfilled, the automaton will be rejected in the console. This can be seen by inspecting element. Note that in the example below, the assessment deems the automaton invalid despite one of the simulations ending with a success. This is because sim states do a naive check, simply looking at the immediate halt conditions, and don't look back at the history to check for universal states. Meanwhile the assessment seen in the console examines the entire tree.

![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/f6efcafd-95df-4990-90bf-3c695b2055f6)


