The Pushdown Collection provides support for Visibly Pushdown Automata. These automata  have their stack controlled entirely by what characters are in the input; some will increase the stack size, some will decrease the stack size, the rest will have no effect. One rule about these characters is that one character can not cause two different behaviours, each character can do exactly one thing.


1. Navigate to the right-hand-side of the screen and click the vertical bar to open the **options tab**. You should see the following on the right-hand-side;

![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/8a243e23-bcfe-4a1d-9d34-a5b6d9e9524c)

2. Click on the box containing the text "automaton" to open the **automaton section**. Your options tab should look like this;

![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/5cdbea75-9d23-4d2d-a430-f15f0675560e)

3. Click the checkbox to the right of "Force Visibly".

![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/63560f2b-4f4f-4209-9280-3a02bcd9b75a)

4. The alphabet panel will now be changed to have three separate alphabets: Call, Return and Internal. **Call** will push the character to the stack, **Return** will pop a character from the stack, and **Internal** will not change the stack. Characters can be added to any of the stacks by clicking **the + button** and replacing the hash with your desired symbol.

![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/c9382873-0968-4726-a7a7-726bb7af01a1)

5. When selecting an input in the transition, the new stack value will now update automatically depending on which alphabet the input symbol is a member of. The "nStack" values in the figures below have not been manually edited, and the inputs are consistent with how the alphabets are laid out in step 4

![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/c79a6a54-491c-4056-9996-596a2cb0cef2)
![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/f1359d42-7fb9-4ae1-aa4f-5bf2caf9d8ee)
![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/69a7ad3e-089b-4942-b769-7e32b438489b)
![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/df5987a8-e042-4883-bb53-3a1d4770bbd9)



Now whenever a simulation is ran, the system will check to make sure the character's behaviour is consistent. If its not, the simulation will not be ran, and an error given in the console. To see this console, you need to inspect element.
