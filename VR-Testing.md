## Unit Tests
* To test the scripts, we used the Unity Test Runner which allows us to test all the code in edit mode. When clicking on the Run all button, it mentions all the test cases as passed or failed
* First Test Case: Maze Generation worked
* Second Test Case: The nodes being visited
* Third Test Case: Shortest Path displayed
* Did this all in Test Scene to test the code

## Usability Testing for Start Button 
* To test the start button, I first had to launch the start scene and made sure that everything was transitioning as smoothly as possible. Once the play button is pressed on unity, the user will put on the headset and attempt to press the start button. 
* The first thing that indicates the button is working is when the user hovers the virtual laser over the button, it will turn red once hovered. This is one of the tests to see if the button can register the ray cast. 
* Once the raycast is working, we can now test if the click is registered. 
* To give feedback for the click, the button will turn green once it is clicked.
* In addition to this, the command prompt will print out a message stating that the start button has been clicked. 
* After all these actions have been done, the scene should be able to switch to the algorithm menu smoothly.  

## Usability Testing for Astar Button
* We added a Test scene for the Astar Algorithm, the AStar button will have the same test as the start button. 
* As for the start button, the major difference is that we would have to account for the maze being generated after the button is clicked. 
* Once the scene changes to the Astar scene, a maze should generate and the algorithm should visualize the entire maze. 
* To check if this works, we have statements that print out whether there is a path among the maze. 
* This would print out true for all the sides that a wall is not blocking its path.
