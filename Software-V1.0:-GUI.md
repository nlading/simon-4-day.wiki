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