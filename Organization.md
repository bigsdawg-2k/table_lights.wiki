### State Tracking Variables
The following variables are the main ones involved indicating to the main loop what LEDs are to be treated how.
1. int opMode
   - Operational mode that controls what the main loop updates
2. int currentPlayerIndex
   - Current player index that is used to find the player number at location currentPlayerIndex in playerOrder[].
3. int numPlayers
   - Number of players, which serves to tell when in playerOrder[] to restart at index 0.
4. int playerOrder[] 
   - Array of player numbers that is used to track player order
5. int displayModes[]
   - Player display modes that are used during the updating of the LEDs.
6. struct modeArgs_<mode>
   - Mode specific arguments in a structure that is mostly common, but may differ in some specific cases.  Those cases will cast the structure accordingly for at least the specific arguments.
### Main Loop
1. Check for inputs
2. Update each player LED display mode