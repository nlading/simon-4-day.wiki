# Summary

The third phase of development moves away from pure software and into a world that bridges hardware and software with the use of an Arduino Trinket produced by Adafruit. The primary of this third phase is to recreate the GUI from Software Version 1.0 using LEDs, and push buttons, while recreating the game logic in Arduino's version of C++ in conjunction with the Trinket. Within the initial parameters of the four-day challenge, this version of Simon was not completed due to a faulty Trinket that was not properly reporting analog voltages, and the fact that the last day of the challenge was Sunday so all the nearby electronics supply stores were closed and it took me until this writing to realize that there is a Micro-Center in my area. The attempts to troubleshoot the device are included in this writing. 

Since this portion of the project is incomplete and non-functioning, there will be no review section or discussion of issues at the end of this write-up. Once the version is complete, these sections will be created. Instead of these discussions, notes will be written (when applicable) to each sub-section display issues, thoughts, observations, or last-minute design changes. 

# Hardware Overview

The primary component of this digital hardware version is Adafruit's Arduino Trinket 3.3V. This device was chosen because it was left over from a previous project and had 5 general purpose input/output (GPIO) ports, which is sufficient to create a functional prototype of Simon. The Trinket has an Atmel ATtiny85 microcontroller with 5310 bytes of storage space available for software, meaning it is suited more for smaller projects in the scope of internet of things (IOT) prototyping and sensor reading, and not so much for full fledged games like Simon. This restriction is a blessing in disguise however, because it limits development to the core features of the game. 

The initial budget for this project was $0. If available materials weren't sufficient to create any type of working prototype, a design detailing what must be done to complete the project would be sufficient. With the non-existent budget in mind, a bill of materials (BOM) was created to get a basic idea of what hardware may be necessary:

## Pre-Planning BOM

- [Arduino Trinket](https://learn.adafruit.com/introducing-trinket/introduction) 3V - At least 4 inputs, 5 if no reset button
- 4-5 buttons
- 4 LEDs, different color
- Wire
- Transistors to switch LEDs
- Resistors to limit current to LEDs
- USB A to Micro USB for programming the trinket
- Battery: 4.3-16V
- Speakers or headphones for audio output
- Breadboard

The table below displays the parts that were available at the beginning of the project. The only component missing from the pre-planning BOM is push-buttons. However, the buttons are necessary only as a human-machine interface, an since the Trinket has two analog input ports, the buttons were eschewed from the original design in favor of using a wire probe and a network of four voltage divider circuits that produce four unique voltages. These four voltages could then be mapped to each available LED using software. 

The initial concept for the human-machine interface without buttons is a notecard, with four squares of different color, representing the different buttons, drawn on it. Holes would be made in the note card for the LEDs to sit above the card. The resistor network and the Trinket would sit, obscured, beneath the notecard. During further investigation of available resources it was found that Office Impressions brand paper clips make poor resistors. The paper clips could then be bended and twisted to create a button-like surface above the notecard, and inserted in the middle of each voltage divider to produce an easier target than the pin of a resistor or a hole of a breadboard for the player to reach with their wire probe. There are no further design documents for this interface due to the time consuming proof-of-concept development and troubleshooting that occurred when working with the Trinket's analog input pins. 

| Description                   | Quantity | MFG Part Number    | Datasheet | Merchant Page/Octopart Link |
|-------------------------------|----------|--------------------|-----------|-----------------------------|
| Arduino Trinket 3V            | 1        | Adafruit 1500      |[ATtiny85](https://github.com/nlading/simon/blob/master/Datasheets/Atmel-2586-AVR-8-bit-Microcontroller-ATtiny25-ATtiny45-ATtiny85_Datasheet.pdf)|[Adafruit Store](https://www.adafruit.com/product/1500)|
| Green LED                     | 5        | WP7083ZGD/G        |[Green LED Datasheet](https://github.com/nlading/simon/blob/master/Datasheets/WP7083ZGD-G-Kingbright.pdf)|[Octopart](https://octopart.com/wp7083zgd%2Fg-kingbright-12633736?r=sp&s=WoeTCKG_SDmy_SIjp9bFtw)|
| Yellow LED                    | 5        | OVLBY4C7           |[Yellow LED Datasheet](https://github.com/nlading/simon/blob/master/Datasheets/OVLBB4C7.pdf)|[Digikey](https://www.digikey.com/product-detail/en/tt-electronics-optek-technology/OVLBY4C7/365-1176-ND/827112)|
| Red LED                       | 5        | C566C-RFF-CV0W0BB2 |[Red LED Datasheet](https://github.com/nlading/simon/blob/master/Datasheets/C566C-RFF-RFE-GFF-GFE-BFF-BFE-AFF1241.pdf)|[Digikey](https://www.digikey.com/product-detail/en/cree-inc/C566C-RFF-CV0W0BB2/C566C-RFF-CV0W0BB2CT-ND/6138565)|
| Blue LED                      | 5        | 151053BS04500      |[Blue LED Datasheet](https://github.com/nlading/simon/blob/master/Datasheets/151053BS04500.pdf)|[Digikey](https://www.digikey.com/product-detail/en/wurth-electronics-inc/151053BS04500/732-5019-ND/4490021)|
| NPN Transistor                | 10       | PN2222ABU          |[NPN Datasheet](https://github.com/nlading/simon/blob/master/Datasheets/PN2222A.pdf)|[Digikey](https://www.digikey.com/product-detail/en/on-semiconductor/PN2222ABU/PN2222AFS-ND/6534)|
| Headphones                    | 1        |                    |           |                             |
| Breakdboard                   | 3        |                    |           |                             |
| USB Cable (A to Micro)        | 1        |                    |           |                             |
| Assorted wire                 |          |                    |           |                             |
| Batteries                     |          |                    |           |                             |
| Resistors (Various, unsorted) |          |                    |           |                             |

With the available parts and an initial concept worked out, a basic, top-level schematic was created to display the connections of all components. In a typical design that includes LEDs, current-limiting resistors is necessary, even just for precaution. However, the Trinket's GPIO pins can source a maximum of 3.3V and 20mA which is within safe operating range of the LEDs. Also, as it is noted in the Parts Available table, the resistors available are unsorted, as they were pulled from previous projects. To sort through the resistors and test their resistances to find one for each LED would have unnecessarily required time that would have better been spent proving the hypothesis that the voltage probe human-machine interface was a successful idea. 

![Top-level schematic of the Trinket with its LEDs and "buttons"](https://github.com/nlading/simon/blob/master/imgs/HWSchematic_TopLevel.JPG)

The design calls for the Trinket's analog input pin to read one of four voltages in place of buttons. To do this, the Trinket has a 10-bit analog to digital converter (ADC) for use on its analog input pins. This means that it an represent its entire spectrum of measurable voltage as a number between 0 and 1024. The design calls for four buttons, requiring 4 separate voltages for the analog pin to measure. According to the datasheet of the ATtiny85, the maximum voltage the analog input pin can measure is Vcc. The board is being powered by a USB port, thus Vcc is 5V. However, the Trinket's regulated voltage output pin outputs a maximum of 3.3V, with a 10-bit digital value of 675.84, or 675. Equally sized voltage ranges the analog input could accept then would be 168 points wide, or 820mV for each button. Finally, the 10-bit resolution means each unit of measurement is roughly 4.88mV, meaning any two voltages must be at least 4.88mV apart to be represented as different. All this results in the following expected voltage ranges each button may be allowed to have:

- 150V-820mV
- 825mV-1.64V
- 1.645V-2.46V
- 2.465V-3.3V

The choice to place the lower end of the first range at 150mV instead of 0V is because the floating pin produced a voltage measurement of ~0.115V.

# Software

## Full Code

This version was created using Arduino's version of C++. The full code can be found here: 

## Design

Arduinos are created to be accessible as a first step into C++. Built into the Arduino programming IDE are many common commands and functions such as `pinMode()` and `displayWrite()`. These commands are called in the existing sketch but will not be elaborated upon because it is out of scope of this writing. 

The design for the Trinket software begins with a list of design goals similar to the milestones in software version 0.0:

- [x]  Notify the player that the game has powered on
- [x]  Create an ever increasing series of actions for a player to repeat and retain that series from round to round
- [x]  Display a series of buttons to press by lighting up LEDs with the same color as the button
- [ ]  Allow player to 'press a button' and register which button was pressed
- [x]  Inform the user when it is their turn
- [x]  Inform the user when they have lost
- [ ]  Present the score to the user
  - While the Trinket does contain 512 bytes of EEPROM allowing for high scores to be retained from game to game, the retaining of these scores is not included in the initial design as it adds additional complexity to the program.

The flow of this software follows closely to that of Software Version 0.0, excluding the player prompt and the high score managing. Because of these similarities, it will not be repeated here. 

## Breakdown

Similar to the initialization of Software Version 1.0, this version begins with several definitions of global variables. This code snippet is split into three sub-sections: Pin mapping, Analog Range Mapping, and Global Variable Definitions. 

The top-most section defines which pins will be used and what they will be used for. The pin numbers are printed on the Trinket's silkscreen and the definitions for the LEDs align with those labels. The pin number for `BUTTON` is set to 1 because it is used as an analog input. Despite being attached to GPIO pin #2, the pin will be used as Analog Pin #1 and the definitions built into the Arduino compiler require the proper naming convention depending on the use of the pin. 

The second section defines several variables referring to analog read ranges. The values represented here are not verified as functioning due to the inconsistent readings from the analog pin. Each range is defined in integer pairs of minimum and maximum voltage. When the player takes their turn and selects a button by pressing their voltage probe to one of the "buttons", the program can compare its reading to these ranges and determine which color was selected, more on that later.

The third and final section contains initialization of status and tracking variables:

- `DISPTIME` is the length of time in milliseconds each light should be illuminated.
- `state_enum` defines the states used in a switch statement that controls the game logic.
- `state` is the current state the program is operating in.
- `randNum` allocates space for a random number container that can be used throughout the program.
- `score` is represents the player's current score.
- `sol_length` tracks the number of game values in the array `solution`.
- `solution` is an array, allocated to a size of 100 integers, that will contain the solution actions.
- `check_index` is used to point to the location within the `solution` array the player is guessing or the game is displaying.
- `user_selection` is the user's current button choice to be compared to an action within `solution` at point `check_index`.

```
    // Map LEDs to integers the game can choose randomly
    int LED1 = 0;
    int LED2 = 1;
    int LED3 = 3;
    int LED4 = 4;
    int BUTTON = 1;
    
    // Analog Range Mapping
    int REDMIN = 50;
    int REDMAX = 150;
    int YELLOWMIN = 162;
    int YELLOWMAX = 462;
    int BLUEMIN = 475;
    int BLUEMAX = 775;
    int GREENMIN = 787;
    int GREENMAX = 1024;
    
    // Global Variables
    int DISPTIME = 350;
    enum State_enum {INIT, SHOWSOL, M_IDLE, CHECKINPUT, GAMEOVER, WAITFORINPUT};
    uint8_t state = INIT;
    int randNum;
    
    int score = 0;
    int sol_length = 0;
    int solution[100];
    int check_index = 0;  
    int user_selection;
```

As is the case with every Arduino sketch, the program opens with the `setup` and `loop` functions. In `setup` the four LED pins are designated as outputs and the `BUTTON` (or current probe) is defined as an input. Once initialized, the function `power_on` is called to blink the LEDs and notify the user that the program has started running. The function `loop` in Arduino code is essentially a while loop that loops indefinitely. In this specific sketch, the `loop` function only calls `run_game`. The choice to move the processes in `run_game` to was made to allow for the possibility of adding additional functions that would run separate from `run_game` in the future. 

    void setup() {
      pinMode(LED1, OUTPUT);
      pinMode(LED2, OUTPUT);
      pinMode(LED3, OUTPUT);
      pinMode(LED4, OUTPUT);
      pinMode(BUTTON, INPUT);
      power_on();
    }
    
    void loop() 
    {
      run_game();
    }

The function `run_dame` contains the main logic of the game. The primary structure of the function is a switch statement that mimics the functionality of a state machine and chooses which function to perform by following the enum value contained in `state`. The states of the machine were defined earlier in `State_enum`. Before the state machine begins, the variable `read_val` is initiated to zero. `read_val` will contain the converted voltage value measured by the analog input. Due to the length of `run_game`, its breakdown will be broken into code snippets for each case represented in the switch statement. Recall that the program begins with `state` equal to `INIT`.

    void run_game()
    {
      int read_val = 0;
      switch(state)
      {
    		...
    	}
    }

The `INIT` case prepares the game to run. It ensures all state and tracking variables are set to their base values. The line `memset(::solution, -1, sizeof(::solution));` resets the array in `solution` to an array of size 100, and sets the value of each place in the array with the value -1. A negative number was used because the values that are added to `solution` are pin values, as defined at the very beginning of the sketch and a negative number cannot be mistaken for a pin. Once the re-initialization is complete, `state` is changed to `SHOWSOL`.

    case INIT:
        ::score = 0;
        ::sol_length = 0;
        memset(::solution, -1, sizeof(::solution));
        ::check_index = 0;
        state = SHOWSOL;
        break;

The state `SHOWSOL` processes the addition of new actions to `solution` as well as the presentation of the actions in `solution` to the player.  Each time the solution is displayed to the user, a new action must be appended to `solution`. Since both of these actions must occur every round and in the same sequence, the two processes were grouped into one state. To add a new action to `solution`, the game chooses a random number from 0-4 which represents a pin that an LED is connected to.  If the random number is 2, a new random number is generated over and over until a number other than 2 is generated. This is necessary since there is no LED connected to pin 2 and if the game were allowed to use 2 as a possible action, there would be no LED to notify the user of the choice. Once an acceptable number is chosen, the line `::solution[::sol_length] = randNum;` adds the pin number to the `solution` array in a manner similar to appending to a list in Python, and `sol_length` is incremented. After the addition of a new action, the sequence of actions in `solution` is presented to the user, just as it was in Software Version 1.0. When the presentation ends, `check_index` is set to 0 in preparation for tacking the player's input and `state` is changed to `WAITFORINPUT`.

    case SHOWSOL:
    		// Choose a new action and add it to solution
        randNum = random(0, 5);
        if(randNum == 2) 
        {
          while(randNum == 2)
          {
            randNum = random(0, 5);
          }
        }
        ::solution[::sol_length] = randNum;
        ::sol_length++;
    		// Present the solution to the player
        while(::check_index != ::sol_length)
        {
          digitalWrite(::solution[::check_index], HIGH);
          delay(DISPTIME);
          digitalWrite(::solution[::check_index], LOW);
          delay(150);
          ::check_index++;
        }
    		// Reset trackers to prepare for the player's turn
        ::check_index = 0;
        state = WAITFORINPUT;
        break;

The case `WAITFORINPUT` processes a valid voltage measurement, received from `steady_state_detect`, by comparing it to the digital voltage ranges defined at the beginning of the sketch. Once the range the input exists within is determined, that LED is ignited, verifying to the player of their selection. `state` is then changed to `CHECKINPUT` to verify a correct selection. The analog input value ranges were defined in such a way that any value measured between `REDMIN` and `GREENMIN` should produce a valid input. Thus, an `error` function was created to notify that the read value did not exist within the defined parameters. 

**Note:** In the same way `SHOWSOL` requires two processes that must occur in the same order, at the same point of execution, `WAITFORINPUT` relies on `CHECKINPUT`. The two states were split during troubleshooting in an attempt to isolate the analog read issue and were not recombined before the challenge time limit had expired. 

**Note 2:** The call here to `steady_state_detect` sets a measurement threshold of 3V. This is an artifact of troubleshooting the analog input and an attempt to ignite the green LED by intentionally probing the board's Vcc voltage, which was 5V supplied by USB. While the logic suggests that anything measured above `GREENMIN`, should power on the green LED, the blue LED was being ignited. This troubleshooting and the breakdown of `steady_state_detect` will be discussed further later on.
    
- Author's note: Just as I write this I realized that steady_state_detect does not perform conversion back from digital read values to voltage and so an integer of '3' does not actually represent 3V, but 3 out of 1024 digital levels which is something more like 14.6mV... The correct value should be 614.

```
    case WAITFORINPUT:
          read_val = steady_state_detect(1, 3);
          if(REDMIN <= read_val <= REDMAX)
          {
            ::user_selection = LED1;
          } else if(YELLOWMIN <= read_val <= YELLOWMAX)
          {
            ::user_selection = LED2;
          } else if(BLUEMIN <= read_val <= BLUEMAX)
          {
            ::user_selection = LED3;
          } else if(GREENMIN <= read_val)
          {
            ::user_selection = LED4;
          } else if(read_val < REDMIN)
          {
            error(); 
          }
          digitalWrite(::user_selection, HIGH);
          delay(DISPTIME);
          digitalWrite(::user_selection, LOW);
          state = CHECKINPUT;
          break;
```

The state `CHECKINPUT` is used to verify the player's selection matches the action and sequence contained in `solution`.  The first if statement checks to see if the player ahs correctly guessed the entire sequence in `solution`. If so, the game flashes all LEDs twice to notify them the round is over, and they are correct. If the player has not guessed the entire `solution` but their most recent guess is a valid action and in the proper order, the second if-statement is processed. Here the user is not notified of anything and the game waits for their next input. In both these two first cases, the variable `user_selection` is set to -1 as a troubleshooting technique, since a negative number is an pin designation. Finally, if the player incorrectly guesses the next action in the sequence, `state` is changed to `GAMEOVER` and the game ends. 

    case CHECKINPUT:
          if (user_selection == solution[check_index] && check_index == sol_length)
          {
    				// Player has correctly guessed the entire sequence, exit player's turn
            flash(2, 100);
            ::user_selection = -1;
            state = SHOWSOL;
          } else if (user_selection == solution[check_index] && check_index != sol_length)
          {
    				// Player has correctly guessed the next action in solution, but has not yet guessed the full sequence
            ::user_selection = -1;
            state = WAITFORINPUT;
            check_index++;
          } else if (user_selection != solution[check_index])
          {
    				// Player incorrectly guessed an action. Game over.
            state = GAMEOVER;
          }
          break;

The final two cases are `M_IDLE` and `GAMEOVER`. `IDLE` is simply a hold state that the program will not leave until the game is reset. This is to mimic the functionality of a 'NEW GAME' button found on the original Simon game and in Software Version 1.0. The name `M_IDLE` was chosen over `IDLE` because "idle" is already used as an internal name, variable, or command built into the language. The program can only reach `M_IDLE` through `GAMEOVER`. The `GAMEOVER` state doesn't handle a significant amount of processing or re-initializing because the design does not call for it to begin a new game. Instead, when this state is reached, the function `flash` is called to flash the LEDs 30 times to notify the player of the end of the game. Currently, the code also jumps straight to `error`. This line is an artifact of troubleshooting as a secondary message that the game has ended. Since the Trinket does not have console output functionality, creative solutions to get the board to communicate different events needed to be devised. 

    case M_IDLE:
        break;
    
    case GAMEOVER:
        flash(30, 40);
        state = M_IDLE;
        error();
        break;

## Helper Functions

According tot he datasheet for the ATtiny85 chip, the analog to digital converter can handle up to 15 kilo-samples per second at maximum resolution. In other words, the chip can convert a measured voltage in as fast as 65 microseconds. Since human hands don't have as much precision, the function `steady_state_detect` was created to track incoming samples and define a "good read" on a more human-sensitive time scale. A "good read" has been defined as one that exists above the threshold value passed in `level_thresh` and within tolerance (`tol` / 100) of each other. A steady state is detected when  `good_read_thresh` number of good reads have been measured successively. According to the code snippet below, `good_read_thresh` is equal to 1000. At maximum resolution, the ATtiny85 would require roughly 65 milliseconds to detect a steady state. Once a steady state is detected, the most recent good read value is returned. 

The variables used for this function are defined as follows:

- `pin` is a passed in integer, defining the pin of the analog input.
- `level_thresh` is an integer representing the digital voltage level the measured value should exceed to be considered a good read.
- `steady` is a boolean flag that is set to `true` when a good read is registered.
- `within_tol` is a boolean flag that retains the value of `check_tolerance`.
- `tol` is an integer that represents the percent tolerance the set of samples must be within of each other.
- `good_read_thresh` is the number of successive good read samples that must be read to end the sampling function.
- `good_read_counter` is the number of successive good read samples that have been measured.
- `last_read` retains the last sample read from the analog input.
- `read_val` contains the current sample read from the analog input.

**Note:** This code snippet shows the use of the function `steady_state_debug`. This function is intended for troubleshooting purposes only and should be removed or commented out when producing the final result.

    int steady_state_detect(int pin, int level_thresh)
    {
      bool steady = false;
      bool within_tol = false;
      int tol = 1;  // 1% tolerance between samples
      int good_read_thresh = 1000;    // 1000 good reads == steady
      int good_read_counter = 0;
      int last_read = 0;
      int read_val = 0;
    
      while (good_read_counter < good_read_thresh)
      {
        last_read = read_val;
        read_val = analogRead(pin);
        within_tol = check_tolerance(read_val, last_read, tol);
        if (last_read == 0 && read_val >= level_thresh) 
        {
          // Unique case where sampling has found its first value above threshold
          last_read = read_val;
          good_read_counter++;
        } else if (last_read > 0 && read_val >= level_thresh && within_tol)
        {
          // Good read. Conforms with steady state behavior
          last_read = read_val;
          good_read_counter++; 
        } else if (!within_tol || read_val >= level_thresh)
        {
          // Counts as a "bad read" because it does not display steady state behavior
          last_read = read_val;
          good_read_counter = 0;
        } else if (!within_tol && read_val < level_thresh)
        {
          // Bad read. No conformity to steady state. Did not exceed threshold.
          last_read = 0;
          good_read_counter = 0;
        }
        steady_state_debug(good_read_counter);
      }
      return last_read;
    }

The helper function `check_tolerance` is used to compare one value to another, and to check if they exist within a specified tolerance of each other. It does this by calculating the 'ceiling' and 'floor' of one value and checking if the other value lies within those calculated parameters. 

    bool check_tolerance(int check, int compare, int percent)
    {
      float tol_ceiling = compare + compare * (percent/100);
      float tol_floor = compare - compare * (percent/100);
      if (tol_floor <= check <= tol_ceiling)
      {
        return true; 
      }
      return false;
    }

The final functions intended for the final product are `error`, `flash`, and `power_on`. These functions fulfill the requirements related to conveying information to the player. `error` pulses an LED and can be used to notify the user or developer that something has gone wrong and that the reset button must be pressed to restart the program. `flash` blinks all LEDs on and off a number of times specified by `num` with on and off times specified by `rate`. Finally `power_on` is intended to be called every time the Trinket cycles power or the reset button is pressed. It begins by turning all LEDs on for one second, then turns each one on and then off in order from LED1 to LED4, then repeats backwards from LED4 to LED1. The program than pauses for one second before continuing. 

    void error()
    {
      float in, out;
      
      for (in = 0; in < 6.283; in = in + 0.001)
      {
        out = sin(in) * 127.5 + 127.5;
        analogWrite(LED2,out);
      }
    }
    
    void flash(int num, int rate)
    {
      for (int i = 0; i < num; i++) {
        digitalWrite(LED1, HIGH);
        digitalWrite(LED2, HIGH);
        digitalWrite(LED3, HIGH);
        digitalWrite(LED4, HIGH);
        delay(rate);
        digitalWrite(LED1, LOW);
        digitalWrite(LED2, LOW);
        digitalWrite(LED3, LOW);
        digitalWrite(LED4, LOW);
        delay(rate);
      }
    }
    
    void power_on()
    {
      digitalWrite(LED1, HIGH);
      digitalWrite(LED2, HIGH);
      digitalWrite(LED3, HIGH);
      digitalWrite(LED4, HIGH);
      delay(1000);
      digitalWrite(LED1, LOW);
      digitalWrite(LED2, LOW);
      digitalWrite(LED3, LOW);
      digitalWrite(LED4, LOW);
      delay(200);
      for (int i = 0; i <= 4; i++)
      {
        if (i == 2) i++;
        digitalWrite(i, HIGH);
        delay(40);
        digitalWrite(i, LOW);
        delay(40);
      }
      for (int i = 4; i >= 0; i--)
      {
        if (i == 2) i--;
        digitalWrite(i, HIGH);
        delay(40);
        digitalWrite(i, LOW);
        delay(40);
      }
      delay(1000);
    }

## Troubleshooting

Development on this part of the project became difficult when the Trinket appeared to measure voltage values incorrectly. I tried to set up a method that used the LEDs in a manner similar to a VU meter, where a low measured voltage would ignite LED1, and a high measured voltage would ignite LED4 with the spectrum in between. I then modified the measurement thresholds to try to manipulate an expected result. In almost all cases, I found that a voltage reading of zero would reliably ignite LED1 where a non-zero voltage would almost always ignite LED2. However, in almost all cases, LED2 would ignite for any non-zero measurement, even if I made the range of voltages it could be only one unit (~4.88mV) wide. I could not reliably ignite LED3 or LED4 even when I adjusted the measurement scale to produce such a result. For example, I ran a test where LED2 ignited when set between 168 and 336. Knowing that that scale would cause LED2 to turn on, I then shrunk the scale for all LEDs in a way that the ranges were then:

- LED1: 0-166
- LED2: 167 (Note: the voltage must be within ~4.88mV since I only allotted this one digital value to it. Also, this unit is now in the range of voltages that was previously assigned to LED1 so if LED2 turns on with this set of ranges, LED1 should have been on previously)
- LED3: 168-336
- LED4: >337

Even with this test, the result of LED1 turns on when the probe is tied to ground, and LED2 turns on when measuring 3.3V and 5V! I was unable to continue development until I knew I had proper ranges established for the analog input and due to this inconsistency, I wasn't able to get a range specified before the 4-day challenge ended. 

**Note:** As of this writing I realized it may have been possible to design the system with all digital inputs as bidirectional, changing their assignment from input to output depending on the state of the round, and by having the player use a probe connected to the 3.3V regulated output to create a connection with the anodes of the LEDs I could make the system work where digital pins would register an input and the LED would turn on at the same time (theoretically).

    // Contained within the HWV1.0 sketch to be used 
    void steady_state_debug(int count)
    {
     int ceiling = 1000;
     if (count / ceiling < 0.1 * ceiling)
     {
      digitalWrite(0, LOW);
      digitalWrite(1, LOW);
      digitalWrite(3, LOW);
      digitalWrite(4, LOW);
     } else if (count / ceiling >= 0.25 * ceiling)
     {
      digitalWrite(0, HIGH); 
     } else if (count / ceiling >= 0.5 * ceiling)
     {
      digitalWrite(1, HIGH); 
     } else if (count / ceiling >= 0.75 * ceiling)
     {
      digitalWrite(3, HIGH);
     } else if (count / ceiling >= 0.95 * ceiling)
     {
      digitalWrite(4, HIGH);
     }
    }
    
    // A new sketch, independent from the HWV1.0
    // Map LEDs to integers the game can choose randomly
    int LED1 = 0;
    int LED2 = 1;
    int LED3 = 3;
    int LED4 = 4;
    int BUTTON = 1;
    int SCALE = 4;
    
    int read_val;
    
    void setup() {
      pinMode(LED1, OUTPUT);
      pinMode(LED2, OUTPUT);
      pinMode(LED3, OUTPUT);
      pinMode(LED4, OUTPUT);
    }
    
    void loop() {
      read_val = analogRead(BUTTON);
      if (read_val < 165)
      {
        flash(1, 250);
      } else if (165 <= read_val < 330)
      {
        flash(2, 250);
      } else if (330 <= read_val < 495)
      {
        flash(3, 250);
      } else if (495 <= read_val)
      {
        flash(4, 250);
      }
      delay(2000);
    }
    
    void flash(int num, int rate)
    {
      for (int i = 0; i < num; i++) {
        digitalWrite(LED1, HIGH);
        digitalWrite(LED2, HIGH);
        digitalWrite(LED3, HIGH);
        digitalWrite(LED4, HIGH);
        delay(rate);
        digitalWrite(LED1, LOW);
        digitalWrite(LED2, LOW);
        digitalWrite(LED3, LOW);
        digitalWrite(LED4, LOW);
        delay(rate);
      }
    }