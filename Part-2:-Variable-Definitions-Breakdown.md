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

Click the link to continue reading > [Part 3: Class Definitions Breakdown 1 - GameLogic](https://github.com/nlading/simon/wiki/Part-3:-Class-Definitions-Breakdown-1)