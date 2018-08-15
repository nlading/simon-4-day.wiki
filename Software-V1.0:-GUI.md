Due to its length, the breakdown of Version 1.0 has been broken into multiple, more easily digestible pages. Please use the side bar or the links at the bottom of each page to navigate through this portion of the project.
---

# Contents
* Part 1: [Design Goals and GUI Design](https://github.com/nlading/simon/wiki/Softer-V1.0-Part-I:-Design-Goals-and-GUI-Design)

# Design Goals

- [x]  Correct code issues 1 and 2 from V0.0
- [x]  Create a GUI using pygame
- [x]  Animate GUI with visual and audio queues
  - Visual: illumination effect on button
  - Audio: Unique tone for each button
  - Interactive: Make buttons clickable
- ~~Identify a design pattern to grow from and adapt existing code to that pattern~~
  - Adds unnecessary complexity for the early designs.

# Flowchart

The flowchart for this version is the same as V0.0. The changes from V0.0 to V1.0 are primarily in dealing with the GUI, updates for which are handled by pygame and the `refresh_gui` method.

# GUI Design

The graphical user interface (GUI) for this project was created using the pygame library and no additional libraries. Using as few external libraries as possible helps reduce the learning curve and avoids potential rabbit holes that are common when searching for the right library to suit a project's needs. Pygame was selected because it was designed with the intention of being used for games and its feature set provides many simple commands for creating game elements. Specifically, although it doesn't fall within the GUI classification, pygame provides methods to produce sound using midi commands. The acronym 'midi' stands for Musical Instrument Digital Interface and it is used as a standard for programming analog sounds to digital values and vice versa. In this project, midi commands produce the unique sound for each button on the interface. 

The drawing below is my design for the GUI for Simon. To the right of the drawing are notes for the sizing of each element. In the sketch, the term 'unit' is used as a measuring component. These notes are repeated in text beneath the image. When designing this interface, the largest obstacles are often planning for multiple screen sizes and resolutions. The code fix for this problem is discussed in more detail in the code breakdown but the arbitrary 'unit' measurement is the key to solving the scaling issues and is a common practice among web developers to allow browser windows to be resized without the web page losing any important information. 

![GUI Sketch](https://github.com/nlading/simon/blob/master/imgs/GUISketch.png)

By using an arbitrary unit measurement and formatting all of the interface elements using that unit, sizes and positions then become a fraction of the size of the container they are in. In this case, the container is the full interface window. The sizes of each element can be seen in the following table. By adding the widths of each element results in the width of the full window. The same practice can be done for the height. The sizes have been changed to achieve the final result. The values in the table are shown in this documentation to remain consistent with the initial sketch. 

- Note: Clearance in this case is used to define the space around a given interface element on all sides. Thus, an element with a width of 3 units and a clearance of 1 unit would then have a total width of 5 units. In this design, no element with a positive clearance value should enter the clearance area of another.

| Interface Element | Quantity | Width [Units] | Height [Units] | Clearance [Units] | Notes |
| --- | --- | --- | --- | --- | --- |
| Play Button | 4 | 3 | 3 | 1 | |
| New Game Button | 1 | 3 | 1 | 1 | |
| Score Title | 1 | 3 | 1 | x | Will require experimentation with font choice |
| Score Display | 1 | x | 1 | x | Dynamic property. Width will increase as score increases. |
| Title | 1 | x | x | x | The entire top row of the window is available for the title. It just needs to fit.  |

Using this table coupled with the sketch two basic conclusions can be found regarding the basic design of the GUI:

1. The window can be divided into 3 equally sized rows: a title row, a play area row, and a message row which includes the score and new game button as well as space for any additional messages. This will make arranging the elements easy to do and should make the GUI aesthetically pleasing.
2. Since the title is purely aesthetic, it's width can be defined to suit the design's needs rather than the other way around. This can then allow for the width of the window to be exclusively dependent on the width of the play area i.e. the four colored buttons. 

With these conclusions in mind, the width of the window then can be calculated as: 

    `# of buttons * (width of buttons + # of horizontal sides * clearance)` = 4 buttons * (3 units + 2 sides * 1 unit) = 20 units

The height of the window can be calculated as:

    # of rows * (height of buttons + # of vertical sides * clearance) = 3 rows * (3 units + 2 sides * 1 unit) = 15 units

For safety, 1 unit of clearance was added to all interior sides of the window to allow for a buffer between interface elements and sides of the window. This inclusion puts the final dimensions to 22 units wide x 17 units tall. Upon implementation, however, it was discovered that 17units tall was far more than necessary and thus the height was reduced to 13 units, reducing the height of the top and bottom rows to 3 units.

The resulting static interface with colors added can be seen below:

![Static GUI](https://github.com/nlading/simon/blob/master/imgs/GUI1.png)

The interface with a grid applied to display the defined arbitrary units can be seen below:

![Static GUI with grid](https://github.com/nlading/simon/blob/master/imgs/GUI1Grid.JPG)

In the above gridded image it can be seen that the final right column of squares is actually wider than the others. This is likely due to rounding done when defining the window width since it is based off the width of the computer monitor used when the window was created. This is rare and the grid does scale with window size. 

The code for creating this static interface using pygame can be found here: [GUI Code](https://github.com/nlading/simon/blob/master/staticGUI.py)

### A Quick Aside

The code for creating a scalable grid in pygame, and the tool used to arrange the interface in this project can be seen summarized below. Note that `draw_grid()` must be called within the window's main loop to ensure it remains visible when the window refreshes. 

    # window will be defined as 22 units wide and 13 units tall
    # Define scaled units to implement a grid system
    width_unit = int(win_width / 22)
    height_unit = int(win_height / 13)
    
    def draw_grid():
    	for i in range(int(win_width / width_unit)):
    		pygame.draw.line(screen, black, (i*width_unit,0), (i*width_unit,win_height))
    	for i in range(int(win_height / height_unit)):
    		pygame.draw.line(screen, black, (0,i*height_unit), (win_width,i*height_unit))
    
    # Coordinates of the rectangle: 
    # [x, y, width, height] = [width_unit*2, height_unit*4, width_unit*3, height_unit*3]

![Basic Grid](https://github.com/nlading/simon/blob/master/imgs/basicGrid.png)

# Breakdown

## Variable Definitions

When designing GUIs it is often easy to define global variables for common use values at the top of the program. Due to the length of the definitions section the discussion of standard, required pygame functions have been omitted as they are covered in the pygame documentation. Also omitted is any discussion on definitions that are self explanatory such as `light_red = (255, 26, 26)` which is the rgb definition of a light red chosen for this project. 

To allow for development on multiple monitors, a few concessions away from the “minimum viable product” mantra had to be made. The below definitions calculate the size of the game window and the value of a ‘unit’ based on the window size. The width of the window is defined as one-fourth of the screen width and the height is defined as 13/22 of the width. By scaling the height as such the program can achieve the 22x13 width-to-height ratio that was decided on in the GUI design section. In case the GUI window is created on oddly proportioned or vertical screens, a minimum height and a minimum width are defined. If either the calculated width or calculated height are below their respective minimums then the program uses the minimums for the window size. 

    # Determine size of the screen to define height and width
    min_width = 660
    min_height = 390
    info = pygame.display.Info()
    win_width = int(info.current_w * 0.4)
    win_height = int((13 / 22) * win_width)
    
    # Check to verify window is equal to or greater in size than the mins
    if win_height < min_height or win_width < min_height:
    	win_width = min_width
    	win_height = min_height

Once the window dimensions are calculated, the dimensions of a ‘unit’ are calculated based on the window dimensions. These width and height units will be used to arrange all interface elements.

    # Define scaled units to implement a grid system
    width_unit = int(win_width / 22)
    height_unit = int(win_height / 13)

Before the interface elements are arranged, the rate of refresh is defined. The rate of refresh applies to the GUI and the game mechanics and will be discussed further in the Main Loop section. The variable `clock_ticks` will be used in the main while loop to define how many times per second the while loop will iterate. Here, `clock_ticks` is 10, thus the program will iterate 10 times per second. The variable `on_limit` defines how long a button will remain ignited and how long the button’s tone will sound. In this instance, this time is one-third of a second. By calculating it based on `clock_ticks`, the limit will always be one-third of a second, regardless of how quickly the GUI

    # Timing variables
    clock_ticks = 10
    on_limit = int(clock_ticks/3)

Once the window's attributes are calculated and defined, the elements within the window can be defined. This section only defined the elements as objects in the program. The actual drawing of the elements onto the window is performed in the `refresh_gui()` method. Pygame defines any quadrangle as a rectangle that can then be scaled and adjusted using the library's flexible class definitions, more information about this flexibility can be found in the pygame documentation. For use in this project, rectangles are placed by defining their top-left point in the window and then defining their width and height. For example, `rect1` has its top-left point placed at `width_unit*2` units from the far left of the window and `height_unit*5` units from the top of the window. The `rect1` object is then defined as `width_unit*3` units wide and `height_unit*3` units tall. 

The variables `smallText` and `largeText` define two font styles used in the GUI. `largeText` will be used for the title, and `smallText` will be used for all other text. With these fonts defined, the program then creates the actual GUI text element objects are rendered using the defined fonts.

    # Define rectangles play
    rect1 = pygame.Rect([width_unit * 2, height_unit * 5, width_unit * 3, height_unit * 3])
    rect2 = pygame.Rect([width_unit * 7, height_unit * 5, width_unit * 3, height_unit * 3])
    rect3 = pygame.Rect([width_unit * 12, height_unit * 5, width_unit * 3, height_unit * 3])
    rect4 = pygame.Rect([width_unit * 17, height_unit * 5, width_unit * 3, height_unit * 3])
    # New Game Button Attributes
    rectng = pygame.Rect([width_unit * 5, height_unit * 9, width_unit * 5, height_unit * 2])
    smallText = pygame.font.Font("freesansbold.ttf", 20)
    largeText = pygame.font.Font("freesansbold.ttf", 100)
    
    # Text objects
    title = largeText.render('SIMON', True, black)
    score_label = smallText.render('SCORE:', True, black)
    score_display = smallText.render('0', True, black)

The final variable definitions are for the audible tones played when buttons are ignited or 'pressed'. As mentioned previously, pygame allows for midi objects to be created. The first three commands are standard `pygame.midi` commands. The final four note definitions define the midi address that corresponds to a specific frequency the `pygame.midi` module will generate. These values were chosen through experimentation and settled on by the programmer's personal choice as being "different enough to be distinct but similar enough to not be grating". 

    # Audio Objects
    pygame.midi.init()
    player = pygame.midi.Output(0)
    player.set_instrument(87)  # 87 = Lead 7 (fifths)
    
    red_note = 55    # 196.00 Hz
    yellow_note = 60 # 261.63 Hz (C4, Middle C)
    blue_note = 65   # 349.23 Hz
    green_note = 70  # 466.16 Hz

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