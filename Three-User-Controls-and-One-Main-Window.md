***

** Note that being relatively new to C# and WPF, the information below might not be well defined and should **not** be taken in as fact for every scenario. This is an attempt to go over my understanding process and reasoning behind the code. **

***

# Three UserControls and One Main Window
I have decided to utilize UserControl (idea from seeing another project) as it is easy to visually design. For more information on UserControl, etc. take a look at: <http://stackoverflow.com/questions/11247708/custom-vs-user-control>. The main window will sequentially go through each page to complete the game and reset it.

That being said, there are four important components to this project: 

## MainWindow.xaml(.cs)
This is the main window where the user controls are connected to. The code initiates the different controls, displays them, sends and receives the proper information, and deals with event handlers. 

##Setup.xaml(.cs)
Phase 1 of the game, where the user enters his name and chooses a computer difficulty. If the name is entered, the control sends out an `EventHandler` event which the MainWindow takes as a cue to starts the ship placement phase.

##ShipPlacement.xaml(.cs)
Phase 2 of the game, where the user places the ships in a 10x10 grid (A1,A2...J10). At the time this was written, I was attempting to use shapes (made with `Canvas`, `Path`, `GeometryGroup`, `EllipseGeometry` and `LineGeometry`), which are different size ellipses with lines to represent the number of squares a ship should take, that could be dragged and dropped onto the grid. The issue is snapping the shape to the grid, as at present nothing defines the limitations on where and how it can be moved. If I cannot find proper information on how to achieve this, I will resort to a different method. There is also a need to change the orientation of the ship, which will be done using an `enum` and a variable to determine which ship the user has clicked on last.

*Edit 1: The ship placement will be done with clicks instead of drag and drop until further notice

##PlayVSComp.xaml(.cs)
Not yet started. There should be two grids. One being the user's ships which will interact with the computer's attacks and computer's grid with hidden ships, which will interact with the user's attacks.