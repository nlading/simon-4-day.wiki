Due to its length, the breakdown of Version 1.0 has been broken into multiple, more easily digestible pages. Please use the side bar or the links at the bottom of each page to navigate through this portion of the project.

---

# Contents
* Part 1: [Design Goals and GUI Design](https://github.com/nlading/simon/wiki/Softer-V1.0-Part-I:-Design-Goals-and-GUI-Design)
* Part 2: [Variable Definitions Breakdown](https://github.com/nlading/simon/wiki/Part-2:-Variable-Definitions-Breakdown)
* Part 3: [Class Definitions Breakdown 1: GameLogic](https://github.com/nlading/simon/wiki/Part-3:-Class-Definitions-Breakdown-1)

## Class Definitions

Early on in development it was discovered that a lot of commands were being repeated and a lot of variables were needed just to track the state of different elements. Maintaining changes on these many similar commands was time intensive and tedious. The solution to this issue was to define two classes to manage the majority of the logic in the game. The class `GameLogic` manages the behind the scenes game mechanics, with minimal interaction with the GUI side of the game aside from providing it with the occasional message and score update. The class `RectButton` manages the state and appearance of each of the buttons used. 

The instantiation of these classes can be seen in the code below.

    game_buttons = [RedButton, YellowButton, BlueButton, GreenButton, NewGameButton]
    current_game = GameLogic(game_buttons[:-1], on_limit+5)
    
    RedButton = RectButton(screen, rect1, light_red, dark_red, red_note, on_limit=on_limit, player_obj=player)
    YellowButton = RectButton(screen, rect2, light_yellow, dark_yellow, yellow_note, on_limit=on_limit, player_obj=player)
    BlueButton = RectButton(screen, rect3, light_blue, dark_blue, blue_note, on_limit=on_limit, player_obj=player)
    GreenButton = RectButton(screen, rect4, light_green, dark_green, green_note, on_limit=on_limit, player_obj=player)
    NewGameButton = RectButton(screen, rectng, light_grey, dark_grey, on_limit=on_limit, text='NEW GAME')

## Game Logic

This class is where the flowchart created in version 0.0 is seen. The class `GameLogic` processes all game-type actions. It does not interact with the GUI directly, however it does update text variables `self.score` and `self.message` that the GUI or other aspects of the program can request and use. The only thing this class requires to function properly is that any object passed in through the `user_input_q` has a method called `ignite` , allowing the game logic to make that object active. The entire game logic is handled by 10 variables:

- `options` - A list of objects the game may interact with by calling the object's `ignite` method. Is required when instantiating the GameLogic Object.
- `solution` - A list of objects selected randomly from `objects` and is the ever growing sequence of actions the player must recreate to succeed.
- `display_history` - A list that tracks the objects in `solution` that have already been displayed and the sequence of actions the player has guessed. Was chosen to be a list instead of an integer for debugging purposes. Tracking the history also allows for an additional game mechanic where the game may be able to store a player's final guess sequence along with the correct solution as an alternative way to display high scores or past games.
- `user_input_q` - A queue object that allows outside methods and objects to notify the game of GUI interactions.
- `current_display` - Contains an object that is currently active. This variable is used to ensure no two GUI elements are active at once.
- `display_timer` - Tracks the amount of time an object is 'ignited'.
- `display_timer_length` - The length of time a GUI object is expected to remain active. Is required when instantiating the GameLogic Object.
- `current_state` - A container variable that tracks which method should be called when the GUI refreshes.
- `score` - An integer representing the player's current score. Outside objects and methods can request the value of this variable by calling the `get_score()` method.
- `message` - A string that can be used to communicate information to the player using the `get_message()` method.

---

Since the GUI needs to update regularly, the entire game must operate on the same schedule as the GUI or else a process may cause a GUI refresh to stall and produce unexpected [r](http://results.As)esults. To adhere to this schedule, the `GameLogic` object processes all of its necessary information only when `update()` is called. All `update()` does is run the current `GameLogic` state. The choice to use a method to simply call the method contained in `current_state` is for ease of use. The two terms, 'update' and 'current_state', are self-explanatory in the environments in which they are used. 

    def update(self):
    	"""
    	Processes the current state method set in self.current_state.
    	:return:
    	"""
    	self.current_state()

When a new game begins, the method `new_game()` must be called to the `GameLogic` object. This method resets all status and tracking variables and prepares the `GameLogic` object to run from its base state. At the end of initialization, the method `add_solution()` is called, signifying the start of a new sequence of actions for the player replicate and the start of a new game. This is one of the three instances where a method within `GameLogic` is called directly instead of being placed in `current_state` and waiting for the next update. The intent is two-fold: to increase the usability of the `GameLogic` class by using method names that are self-explanatory while keeping development of the class simple, and to make the action of starting a new game to begin the very next time the GUI refreshes after the player presses the New Game button.

    def new_game(self):
    	"""
    	Restarts the game. Clears all current status variables.
    	:return:
    	"""
    	self.solution = []
    	self.display_history = []
    	self.score = 0
    	self.message = ''
    	self.add_solution()

When adding a new object to `solution` , the game chooses an object at random from the list `objects` passed in when the `GameLogic` object was created. Once this process is complete, the game sets `current_state` to `self.display_solution`. The assignment of `display_solution` to `current_state` is absolutely necessary here and will be discussed in the next code segment breakdown. 

    def add_solution(self):
    	"""
    	Adds a single action to self.solution chosen at random from self.options
    	:return:
    	"""
    	index = randint(0, len(self.options)-1)
    	self.solution.append(self.options[index])
    	self.current_state = self.display_solution

The method `display_solution` manages the process of presenting the game's solution to the player. For each GUI element object in `solution` the method calls the object's `ignite` method, which sets it to its active state, and logs which object was called by appending it to `display_history` and by setting `current_display` to that object. The method then passes any additional operation until the button has become deactivated and `display_timer` exceeds `display_timer_length`, after which the next item in `solution` is ignited and continues doing so until all objects in `solution` have been presented to the player. 

It will be discussed later that the button objects have their own timers to determine how long each remains active after `ignite` is called. However, each button does not have any control over when the next button is ignited. The timer `display_timer` is used to control the rate at which multiple GUI items are ignited in successive order. To ensure only one GUI element is active at a time and to conform with the rate of GUI refresh, `display_timer` is used to track the number of times `display_solution` has been called.

**Note** that despite iterating through the list `solution`, the method `display_solution` does not contain any loops. This is a concession to the GUI refresh clock and helps the game run smoothly in two ways:

1. By not using a `for` or `while` loop, the method must only process two `if-else` statements and perform a short list of commands that only perform length calculations and list indexing operations. Two operations that scale well and operate efficiently in Python. 
2. The method can easily track the time GUI elements remain active by adhering to a universal timing standard. Since the timing of GUI interactions is based on `clock_ticks` , the `display_timer` can update each time `display_solution` is called, as opposed to tracking milliseconds or real time-passed.

```
    def display_solution(self):
	"""
	Presents the solution to the player. Self.display_timer ensures only one presented object is active at a time.
	:return:
	"""
	if not self.current_display:
		current = len(self.display_history)
		self.solution[current].ignite()
		self.display_history.append(self.solution[current])
		self.current_display = self.solution[current]
	elif self.display_timer > self.display_timer_length:
		if not self.current_display.get_state():
			self.display_timer = 0
			self.current_display = None
	else:
		self.display_timer += 1
	if self.solution and len(self.solution) == len(self.display_history):
		self.display_timer = 0
		self.current_state = self.player_turn
		self.display_history = []
```

When the player takes their turn, they must repeat the sequence of actions they saw in the proper order to continue playing. This is when the players get to press the buttons and play the game. When the GUI determines that a button has been pressed, the button object that was pressed is placed into the `user_input_q` for further processing here in `player_turn`. `Player_turn` then pops the object out of the queue and compares it to `solution` and `display_history` to check if the player's choice is correct. If so, the button object is appended to `display_history`. If the player is not correct, the game calls `game_over()` directly, where `current_state` is changed to `idle`, preventing any possibility of repeating `player_turn` after a player has lost. Finally, if the player has guessed all actions in `solution`, the game resets the display status variables, sets `current_state` to `round_over` and increments the score. 

    def player_turn(self):
    	"""
    	Processes the player's input. 3 states.
    	:return:
    	"""
    	if not self.user_input_q.empty():
    		check = self.user_input_q.get()
    		if check == self.solution[len(self.display_history)]:
    			# State 1: User has guessed correctly but has not guessed the entire sequence
    			self.display_history.append(check)
    		else:
    			# State 2: Player has guessed incorrectly. Game over.
    			self.game_over()
    		if len(self.display_history) == len(self.solution):
    			# State 3: Player has guessed the entire sequence correctly. Round over. Computer's turn.
    			self.display_timer = 0
    			self.display_history = []
    			self.current_state = self.round_over
    			self.score += 1

Finally, `check_high_score` is almost identical to the method in version 0.0. The only caveat is that it has been adapted to store the high score as an integer instead of a list of comma-separated strings.

    def check_high_score(self):
    	"""
    	Checks to see if current score is the new high score. If so, overwrites existing score document.
    	:return:
    	"""
    	HighScoreFileName = "score.txt"
    	try:
    		openfile = open(HighScoreFileName, 'r')
    		high_score = openfile.read()
    		openfile.close()
    	except FileNotFoundError:
    		high_score = []
    		f = open(HighScoreFileName, 'w')
    		f.write('0')
    		f.close()
    	if str(self.score) > str(high_score):
    		self.message = "New High Score!!"
    		openfile = open(HighScoreFileName, 'w')
    		openfile.write(str(self.score))
    		openfile.close()

The remaining methods `idle`, `round_over`, and `game_over` were not discussed in this text due to their simplicity. They have been commented in the raw code to sufficiently describe their behavior.