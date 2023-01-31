### State Tracking Variables
The following variables are the main ones involved indicating to the main loop what LEDs are to be treated how.
1. Item1
   1. SubItemA
   2. SubItemB
      - wat
        - hi
1. int opMode
   1. Operational mode that controls what the main loop updates
* int currentPlayerIndex
** Current player index that is used to find the player number at location currentPlayerIndex in playerOrder[].
* int numPlayers
** Number of players, which serves to tell when in playerOrder[] to restart at index 0.
* int playerOrder[] 
** Array of player numbers that is used to track player order
* int displayModes[]
** Player display modes that are used during the updating of the LEDs.
* mode
### Main Loop
1. Check for inputs
2. Update each player LED display mode