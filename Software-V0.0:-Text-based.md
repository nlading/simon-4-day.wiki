# Full Code

[Full Code GitHub Page](https://github.com/nlading/simon/blob/master/SimonV0_0.py)

# Flowchart

![Simon V0 Flowchart](https://github.com/nlading/simon/blob/master/imgs/SimonV0Flowchart.png)

# Breakdown

## Pre-Game

Version 0.0 begins by defining a file location to store the high score solution and defining the current high score. 

    HighScoreFileName = "score.txt"
    try:
    	openfile = open(HighScoreFileName, 'r')
    	high_score = openfile.read().split(',')
    	openfile.close()
    except FileNotFoundError:
    	high_score = []
    	f = open(HighScoreFileName, 'w')
    	f.close()

The string read from score.txt is converted to a list of commands from the comma separated text format. The length of the created list is then the existing high score. If no score.txt is found, a file is created and the high score is defined as an empty list and thus the current high score is zero.

After the high score is defined, status and operational variables are defined.

    options = ['right', 'left', 'up', 'down']
    
    solution = []

- The list `options` defines the possible commands the game can present to the user.
- `solution` is instantiated as an empty list. It will contain the puzzle solution during the game.

## Introductions

The game begins by calling `prompt_start()` and presenting the user with the prompt:

    # Code:
    def prompt_start():
    	"""
    	Prompts the user to start a new game. 
    	If 'Y', a new game starts. Game ends with any other input.
    	:return: None
    	"""
    	current_high_score()
    	start = input("Play Simon Says? [Y/N]>> ")
    	if start.lower() in 'yes':
    		play_game()
    	else:
    		close()
    
    def current_high_score():
    	print("\nCurrent High Score: {0}\n".format(len(high_score)))
    
    # Output:
    Current High Score: 0
    
    Play Simon Says? [Y/N]>>

If the user enters any variation of `Yes`, including simply the letters 'y', 'e', or 's', the game will begin and the method `play_game()` will be called. If the user enters anything other than the previously defined affirmative, the program will call `close()` (which simply prints *"Goodbye!"*) and terminate execution.

## The Game

Each round of a single game of Simon consists of 4 phases:

1. Add a new action or command to the solution list: `add_action()`
2. Present the current solution to the player: `play_solution()`
3. Wait for the player to present their solution, one at a time
4. At each player entry, compare the entered command to the solution

This process repeats in perpetuity until the user enters an incorrect command. 

**Phase one** is contained within the `add_action` method:

    def add_action():
    	"""
    	Appends the solution by one action.
    	:return: None
    	"""
    	global solution
    	index = randint(0, len(options)-1)
    	solution.append(options[index])

I chose to use the variable `solution` as a global variable to reduce the need to pass it from method to method and because the only times it is written to are 

1. Before the game begins, after initial start up
2. When an action is appended to the list
3. When the game ends and the list is cleared

This method simply chooses a command found in the `options` list (defined at startup) at random and appends it to `solution`.

**Phase 2** is contained in the `play_solution` method:

    def play_solution():
    	"""
    	Displays the sequence of button presses the user must repeat. 
    	One instruction is shown at a time, and remains presented for 1 second. 
    	The command then hides itself by printing multiple new lines.
    	:return: None
    	"""
    	for action in solution:
    		start = time()
    		end = start + 1
    		curr = start
    		print('\n')
    		print(action, end=' ')
    		while time() <= end:
    			if time() - curr >= 0.1:
    				curr = time()
    				print('-', end='')			
    		print('\n'*50)

This method handles the presentation of the solution to the user. This version requires each command to be presented to the user for 1 second. A series of hyphens that grows in length every tenth of a second helps the user recognize the difference between identical commands. When the second passes, the game prints 50 new lines to push the previous command out of view. This game relies on the honor system to prevent cheating.

The presentation of a single command and the first tenth of a second in which the following command is presented can be seen below:

    right
    right -
    right --
    right ---
    right ----
    right -----
    right ------
    right -------
    right --------
    right ---------
    up


**Phases 3, 4**, and the command to continue playing are performed in the following code block:

    for index, item in enumerate(solution):
    		userin = input(">>")    # Wait for user input
    		if userin.lower() in solution[index]:
    			pass
    		else:
    			print("Loser!")
    			print("Score: %i" % len(solution))
    			check_high_score()
    			sleep(3)
    			restart()
    			return
    	print("Correct!")
    	print("Score: %i" % len(solution))
    	sleep(1)
    	play_game()

The `for` loop tracks the position in the solution the player is currently guessing with the `index` variable. If the user's guess is correct, but the guess is not the final command in the solution, the `for` loop continues its execution. If the user's guess is the final command in the solution, the `for` loop exists, the user is presented with a "*Correct!"* message, and a the program goes back to phase 1 by calling `play_game()`. If the user's guess is incorrect, the program performs its end game procedure, and `return` is called to exit the `play_game` method. 

## End Game

When a user enters an incorrect command at any point within the solution sequence, the game ends immediately. During this end game phase, the user is notified of the end of the game by a *"Loser!"* message and the player's score. The game then calls the `check_high_score` method:

    def check_high_score():
    	"""
    	Checks to see if current score is the new high score. 
    	If so, overwrites existing score document.
    	:return:
    	"""
    	global high_score
    	if len(solution) > len(high_score):
    		print("New High Score!!")
    		high_score = solution
    		openfile = open(HighScoreFileName, 'w')
    		data = ','.join(solution)
    		openfile.write(data)
    		openfile.close()

As mentioned previously, the high score is stored in score.txt as a series of comma separated strings. When read, the program separates these strings into a list and determines the high score by the length of the list. This high score saving format is an artifact of early development to ensure the program was scoring correctly and a change to this design is discussed in the design notes. 

`check_high_score` returns to the `play_game` method, where the final phase of end game is performed. The program waits for 3 seconds to allow the user to see the game's results, and then the method `restart()` is called:

    def restart():
    	"""
    	Clears the solution list, issues user prompt.
    	:return:
    	"""
    	global solution
    	solution[:] = []
    	prompt_start()

`restart` is in charge of re-initiating the program to its startup state. In this case, the only process that entails is clearing `solution` to an empty list, and calling `prompt_start` to ask the player if they would like to play again.