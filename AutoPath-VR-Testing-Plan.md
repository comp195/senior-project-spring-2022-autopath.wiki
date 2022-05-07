#  Testing for Start Button 
	In order to test the start button, I first had to launch the startScene and made sure that everything was transitioning as smoothly as possible. Once the play button is pressed on unity, the user will put on the headset and attempt to press the start button. The first thing that indicates the button is working is when the user hovers the virtual laser over the button, it will turn red once hovered. This is one of the tests to see if the button is able to register the ray cast. Once the raycast is working, we can now test if the click is registered. In order to give feedback for the click, the button will turn green once it is clicked. In addition to this, the command prompt will print out a message stating that the start button has been clicked. After all these actions have been done, the scene should be able to switch to the algorithm menu smoothly.  

# Testing for Astar Button
        Similar to the start button, the AStar button will have the same test. As for the start button, the major difference is that we would have to account for the maze being generated after the button is clicked. Once the scene changes to the Astar scene, a maze should generate and the algorithm should visualize the entire maze. In order to check if this works, we have statements that print out whether there is a path among the maze. This would print out true for all the sides that a wall is not blocking its path.

We added a Test scene for the Astar Algorithm, this will show the maze being generated and then the algorithm will show the path onto the maze. 

