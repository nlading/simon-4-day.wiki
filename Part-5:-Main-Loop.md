## Main Loop

---

The final section of the code breakdown will discuss the few top-level methods necessary to bridge the gap between the two classes `GameLogic,` `RectButton`, and the main GUI window. The top-level methods can be sorted into 3 categories: The Main Loop, GUI Methods, and Game Methods. 

## Main Loop

As mentioned previously, when designing a program that uses a GUI, consideration must be made to allow the GUI to refresh. The method `main` is the method that contains commands and responses for all GUI interactions and game logic. The game runs entirely within the `while` loop here, which iterates indefinitely, until the window is closed. 

Before a game begins, the program performs some pre-initialization commands. 

1. The variable `winExit` is set to `False` and is used as a flag that informs the program when to exit. When the pygame window is closed by the player clicking the window's 'X' button, `winExit` is set to True and the `while` loop exits which allows the program to terminate execution. 
2. A clock object is created using `pygame.time.clock()` which will be used inside the `while` loop with the variable `clock_ticks` to determine the rate of refresh. 
3. The list of allowed GUI interactions is limited to `MOUSEBUTTONDOWN` and `QUIT`. Pygame is built to accept an entire suite of user interactions which allows for functionality with keyboards, joysticks, and more. For this Simon, no more than a mouse button click, and the action of closing the window is necessary. The command `set_allowed(None)` is called before setting the accepted interactions to disable all other undesired interactions. Also, the mouse button interaction is limited to the action of pushing the button down, which is half of the whole action of a typical button click (with `MOUSEBUTTONUP` being the second half). This limitation prevents the game from recognizing a single mouse click on the GUI as a two button presses. 

Once the system is initialized and prepared to handle the correct user inputs, the `while` loop begins, and thus the game. The `while` loop passes through 4 processes:

1. The refresh clock counts another tick, and the surface refreshes by calling `refresh_gui` and redrawing all GUI elements.
2. A call to `pygame.event.get()` is made, which looks for any new `MOUSEBUTTONDOWN` or `QUIT` events. When a `MOUSEBUTTONDOWN` event occurs, the game calls the `handle_click(event)` method and passes the click event to the method where the program will determine how to react to the click. 
3. All game logic is updated by calling `current_game.update()`. The check for a valid `current_game` variable is a troubleshooting measure, since the game logic object can make calls to interact with GUI objects, it is worth it to ensure that the object has not been inadvertently deleted. 
4. Finally, `pygame.display.update()` is called to ensure the proper GUI updates and drawing actions have been performed. 

The method `draw_grid` can be seen commented out in the snippet below. For typical operation, this method is not necessary. It is kept in the main code as a comment to easily reactivate its use if any adjustments to the GUI layout need to be made. 

    def main():
    	winExit = False
    	clock = pygame.time.Clock()
    
    	# Define allowed interactions - Allows only mouse down actions, and closing the window
    	pygame.event.set_allowed(None)
    	pygame.event.set_allowed([pygame.MOUSEBUTTONDOWN, pygame.QUIT])
    
    	while not winExit:
    		# Limits while loop to a max of 10 times per second
    		clock.tick(clock_ticks)
    		refresh_gui()
    
    		# Event handler
    		for event in pygame.event.get():
    			if event.type == pygame.QUIT:
    				winExit = True
    			if event.type == pygame.MOUSEBUTTONDOWN:
    				handle_click(event)
    
    		# Game logic
    		if current_game:
    			current_game.update()
    
    		## draw_grid()
    		pygame.display.update()

## Game Methods

The two game methods that exist outside of `GameLogic` are `reset` and `update_score`. `reset` is called when the New Game button is pressed and notifies the `GameLogic` object contained in `current_game` and each button object in `game_buttons` to set to their states defined when they were first instantiated. `update_score` is called in the `refresh_gui` method and it requests the current game score from `current_game` and returns a new text object rendered in `smallText` where it will be redrawn onto the GUI surface.

    def reset():
    	"""
    	Resets GUI elements to their base states, sets score text to 0, and instructs GameLogic to begin a new game
    	:return:
    	"""
    	current_game.new_game()
    	for button in game_buttons:
    		button.set_to_base()
    
    
    def update_score():
    	"""
    	Updates the score text displayed in the GUI
    	:return:
    	"""
    	score = current_game.get_score()
    	return smallText.render(str(score), True, black)

## GUI Methods

The three methods that manage the GUI interactions are `draw_grid`, `handle_click`, and `refresh_gui`. `draw_grid` has been discussed in the GUI design section and will not be discussed here. The method `handle_click` determines whether a GUI object has been clicked and what action to take depending on the type of object clicked. For Simon, there are two types of buttons: game buttons and a new game button. If one of the game buttons has been clicked, `handle_click` puts that button object in the `GameLogic` object's `user_input_q` by calling `user_input(button)`. If the New Game button is clicked, the game method `reset` is called. Finally, the command `pygame.display.flip` is called to ensure the contents of the GUI surface are properly updated.

The method `refresh_gui` performs the actions of drawing objects to the GUI surface. At every refresh, the program fills the screen with the color white, creating a blank, white screen. It then draws the buttons to the screen, and finally, the title, score, and any message the game has produced to display to the user. 

    def handle_click(event):
    	"""
    	Determines if any button has been clicked. If so, perform the proper operation.
    	:param event: The click event created by pygame containing the location of the player's mouse click
    	:return:
    	"""
    	for button in game_buttons:
    		if button.check_clicked(event) and button.get_text() == 'NEW GAME':
    			reset()
    		elif button.check_clicked(event):
    			current_game.user_input(button)
    	pygame.display.flip()
    
    
    def refresh_gui():
    	"""
    	Contains all base GUI attributes. "Blank Slate" or "Idle" attributes.
    	:return: None
    	"""
    	screen.fill(white)
    	score_text = update_score()
    	for button in game_buttons:
    		button.update()
    	screen.blit(title, (width_unit * 5, height_unit * 1))
    	screen.blit(score_label, (width_unit * 12, height_unit * 9.75))
    	screen.blit(score_text, (width_unit * 15, height_unit * 9.75))
    	msg_display = smallText.render(current_game.get_message(), True, black)
    	screen.blit(msg_display, (width_unit * 12, height_unit * 10.75))