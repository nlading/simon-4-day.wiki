# Full Code

This version was created using Python 3.7. The full code can be found here: [Full Code GitHub Page](https://github.com/nlading/simon/blob/master/SimonV0_0.py)

# Flowchart

![Simon V0 Flowchart](https://github.com/nlading/simon/blob/master/imgs/SimonV0Flowchart.jpg)

# Breakdown

## Initialization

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

The string read from score.txt is converted to a list of commands stored in a comma-separated text format. The length of the created list is then the existing high score. If no score.txt is found, a file is created and the high score is defined as an empty list and thus the current high score is zero.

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

The variable `solution` is a global variable to reduce the need to pass it from method to method and because the only times it is written to are 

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


**Phases 3, 4**, and the command to continue playing are all performed in the following code block:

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

The `for` loop tracks the position in the solution the player is currently guessing with the `index` variable. If the user's guess is correct, but the guess is not the final command in the solution, the `for` loop continues its execution. If the user's guess is the final command in the solution, the `for` loop exists, the user is presented with a *"Correct!"* message, and a the program goes back to phase 1 by calling `play_game()`. If the user's guess is incorrect, the program performs its end game procedure, and `return` is called to exit the `play_game` method. 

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

As mentioned previously, the high score is stored in score.txt as a series of comma separated strings. When read, the program separates these strings into a list and determines the high score by the length of the list. This high score saving format is an artifact of early development to ensure the program was scoring correctly and a change to this design is discussed in the design notes at the end of this section. 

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

## Review & Discussion

By starting with a text-based version I was able to work out the basic structure of interaction between player and computer. The fundamental questions of "what makes this a game" can be examined and since the interface is minimal, the majority of the code is for the game which makes it quite easy to experiment with the flow of execution. 

The most important component to how the game works is how the game communicates with the player. If the player can't understand what they are supposed to do or simply can't comprehend what the game is telling them to do, it'd be difficult to even classify the game as a game at all. During the design phase, little consideration was given to user experience. I assumed an opening introduction and a presentation of a single command at a time would be enough for a player to run with. However, this assumption ignores the significant disconnect between the rate at which computers process information and the rate at which humans process information. Just because when the game prints 50 blank lines to hide the previous command the text technically "scrolls" up one line at a time, it does not mean that the human playing the game can perceive it.

My choice to improve communication can be seen elaborated upon in Phase 2 of The Game. Without the growing line of hyphens, the player would have no way to realize whether a command sequence was "right, left, up" or "right, right, left, up" or "right, right, right, left, up, up" etc. A simple timer ensuring a command persists for a set amount of time cannot prevent this miscommunication, since the player does not know what the timing is when they play and asking them to learn would immediately cause them to lose interest in playing. A player needs a visual or physical queue to recognize a change in state. 

My assumption in designing the command presentation interaction is that the user will recognize the line is growing and make a mental connection to that of a loading status bar and that a full bar means "finished" and a short bar means "not finished". The transition then from "finished" to "not finished", equivalently the transition from one command to the next, should be enough of a clue to recognize a change of significance. 

## Discussion of Future Versions & Existing Issues

* Another user experience design that ought to be changed is how the player enters their guesses. In this implementation, it requires the player to enter a letter from the command which when I was testing the game meant the player's "controls" were the keyboard keys 'r', 'l', 'u', 'd'. That's a lot of key travel and it's almost a requirement for the player to check their keyboard at each press to ensure they don't accidentally hit an incorrect key. It's not natural. An alternative would be to use WASD key commands. This is a common input arrangement for PC video games, requires only one hand to play, and is a natural way to rest one's hands.

* A game aspect present in commercial implementations of Simon is a timer tracking the time a player has to input their selection. For example, the user only gets a certain amount of time to enter their sequence. Each round, this time gets shorter which requires the player to not just recall a sequence of actions but to recall an increasingly long sequence of actions in an increasingly short amount of time. This game mechanic was left out of this implementation because I did not feel that it was a crucial aspect to the game design.

* **Code Issue #1** 

The code below:

    if userin.lower() in solution[index]:

needs to be updated to accept the proper mapping. Right now it can accept any letter in the instruction word. For example, if the solution is 

> *right, down, left, left, left, right, up*

The response could be "t, d, t, t, t, t, u" eliminating the need for distinction between commands that share letters.

* **Code Issue #2**

The speed at which the program reads from and writes to score.txt is dependent on player performance. Sure, writing to a text document is very fast in general and likely will not exceed the 3 second sleep time that is also included in the program, but nonetheless, the speed of writing a list of comma-separated commands scales much more quickly than writing an integer representation of the score. 

In addition to saving time, using the integer representation opens the possibility of creating a history of previous games. The .txt file could be formatted as `playername: score` and then the comparison could be between values in a dictionary which would only require a single conversion from string-type to dict-type whereas saving the histories of each game would require conversion of string-type to list-type for each saved entry. 

In summary, while it might not produce huge time saving results in the reading and writing of a single score, the integer representation will simply and speed up comparisons between saved scores.