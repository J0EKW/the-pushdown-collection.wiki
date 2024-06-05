The Pushdown Collection will check if your automaton is deterministic automatically, preventing you from making edits that break this. This isn't all powerful however: it cannot make changes by itself, so nondeterministic transitions that previously existed will still be there, and adding new transitions will still use the default "0, Z/Z". You will need to make these changes manually to make the automaton deterministic.

1. To enable determinism checks, navigate to the right-hand-side of the screen and click the vertical bar to open the **options tab**. You should see the following on the right-hand-side;

![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/8a243e23-bcfe-4a1d-9d34-a5b6d9e9524c)

2. Click on the box containing the text "automaton" to open the **automaton section**. Your options tab should look like this;

![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/c1d56d2d-5edb-417e-95bb-8c8ec7acb3d2)

3. Click the checkbox next to "force determinism". From this point onwards, you will be unable to run or step through the simulation if non-deterministic transitions exist, as well as being unable to edit transitions to make them non-deterministic.

![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/bbec42e4-5da7-463e-a3d0-e1eb91c37290)

If you attempt to run or step through a non-deterministic puhsdown automaton, a message will appear in the console confirming that it is non-determinisitc. To access this console, you must inspect element the page.