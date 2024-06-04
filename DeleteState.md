You may want to remove states due to not needing them anymore or simply adding them by mistake. There's a few approaches that can be taken

# Using the GUI buttons

1. At the top of the screen, you will see 4 buttons, resembling the image below. These control what functionality your mouse has. There's always one with a dark background, indicating that it is the selected one. Initially, **click & drag** is selected, as the first button is dark. This can be confirmed by hovering the mouse over it, to reveal that it says "click & drag"

![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/fb8caab2-368e-4c99-9c01-3803896cc15a)

2. The fourth button is **remove**. This can be confirmed by hovering over it. Click this button to change the mouses functionality to remove entities (including states) on mouse click. Your 4 buttons should look like this once you have done this;

![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/6b6cb170-669b-4ca0-824b-390803cb15c7)

3. Click the state(s) you wish to remove with the _left mouse button_. This will remove the state and all connected transitions. As of 0.1.0, there is no way to undo this action, so be cautious. You can remove states multiple times, as the remove functionality will not stop unless you do step 4.

4. To stop removing entities by clicking the mouse, go back to the 4 buttons at the top and click the one on the left, the **click & drag** one. Once done, you will no longer be able to remove entities by clicking the left mouse button (Follow these steps again to be able to remove entities again in this manner).

# Using the text sidebar

On the left side of screen, a sidebar should be opened by default. This contains two sections: **transitions** and **states**. In the **states** section, find the bar representing the state you want to delete and click **the x symbol** (located to the left of the state name) inside the bar. This will remove the state and all connected transitions.

# Using the context menu

1. In the GUI, find the state you want to delete, however your mouse pointer over it, and click the _right mouse button_. This will open the context menu. Below is an example of this context menu.

![image](https://github.com/J0EKW/the-pushdown-collection/assets/73997025/a05d43e7-2beb-4b15-a76f-116a44734546)

2. Click the text that says "remove". This will remove the state and all connected transitions

3. Click the _left mouse button_ elsewhere to remove the context menu. Editing the context menu after the state has been deleted will not have any effects