http://sirmerr.github.io/BattleShips

# Form Setup
1. The form for this application should consist of the `two grids` used by the user to track his/her and the computer’s shots (I.E. A Ship grid where the user’s boats will reside and a Targeting grid where the user will plan his/her shots). Each grid should have the columns labeled from 1 to 10 and the rows labeled from A to J
2. You should also have an area where the unplaced ships reside (`the shipyard`) so the user can see what ships he/she will have to place. This area can be hidden when all the ships have been placed on the grid.
3. The user must enter his/her `name`. The name will be used to track `wins/losses` for that user.
4. The user should be able somehow to `specify the coordinates`.
5. The `difficulty` level of the computer should be configurable. The `default is simple`.
6. You will need a `start game button` to get the game started when the user has placed his/or her ships, this button will also initiate the computer placement of its ships and may be hidden when the game starts.
7. Other than above mentioned elements, the rest of the interface should be decorated with images from the original or electronic version of the game in order to make the screen look colorful and fun and you should also include a `copyright` notice for Milton Bradley.

# Game Setup
1. User
  1. `Enter Name`. System should check if user exists already in the history file and if he/she does display their current `record of wins and losses`.
  2. `Select difficulty` whether the computer is intelligent or simple.
  3. Take ships from the `Shipyard` and place them on the Ship grid one at a time. Make sure that they do not overlap with other ships and that the ships fit inside the boundary of the grid. 
  4. If an illegal placement is attempted display `a graphic and/or a sound` to indicate that placement is illegal.
  5. Click `start game button`
2. Computer (starts when user clicks start game button)
  1. `Randomly place the ships` in the computers Ship grid array.
  2. Try to make sure that the ships are `not clustered` in one area and make sure that placement is legal (I.E. no overlaps and all within boundary of the grid)

# Play:  Turn Based system with the user starting first.
1. Player
  1. The user can `click on the targeting grid` where he/she would like to place his/her shot or can enter the row column co-ordinates in the supplied textbox (Example C4). 
  2. Verify if the shot is a hit or a miss and `display a hit or miss message` and place an appropriate `marker` on the corresponding grids.
  3. If the shot is illegal (I.E. already been made) make the user re-enter or select another target co-ordinate.
  4. If a hit `verify if the ship is sunk`, if true then display a message saying so.
2. Computer A.I.
  1. Hunter Mode
    1. If the computer is set to “Simple” by the user, you can generate `random co-ordinates` for each of its shots. However, you should make sure that it is firing at different areas of the grid and not sequentially selecting co-ordinates.
    2. One possible algorithm of the intelligent AI is given here. The computer will generate random shots from among three different `patterns`, completing each pattern before starting the next. The patterns should be setup in arrays according to the diagram below. In the diagram each pattern is highlighted with a different color and has a number inside the co-ordinates that are part of the pattern. This number is the order that the patterns should be used in. Pattern #1 (yellow) is designed to find the location of the aircraft carrier (size 5). Pattern #2 is designed to find the Cruiser and the submarine (size 3 and 4) but only after the first pattern has completed. Pattern #3 is designed to find the destroyer (size 2) but only after pattern #2 has completed.
  2. You may also decide to implement the following mode or a more intelligent one. Killer Mode (Simple and Intelligent)
    1. Whenever the computer finds a ship it will change into killer mode where it will try to determine all of the co-ordinates to kill the located ship. Once the ship is destroyed it will switch back to hunter mode and continue using the search pattern it was in previously using.
  3. A.I. Grid Patterns (Hunter Mode)

# Winning/Losing
1. Whenever a ship is sunk verify if it was the `last ship` for the user or computer, if true `display a winning or losing message`.
2. `Save` the results to a file, if the user has played before add 1 to his/her win or loss count. If the player has not played before add him /her to the file with a new win and loss counter. To determine if a player has played or not use the name they supplied in the user name box during setup.
3. `Reset` the grids and place the ships in the shipyards and allow the user `redo the setup` processes again.