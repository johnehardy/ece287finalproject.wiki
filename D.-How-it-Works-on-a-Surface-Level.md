Here we will briefly discuss how the program works in as basic of terms as possible!

In our code, we have 8 modules in total. Here are their names of them and briefly what they do:

1. check_letters.v
  * This module checks the words to see if the letter you input is in it. 
2. letters.v 
  * This module defines the letters of the alphabet so that when you input a letter on the DE2-115 the program knows which one you are inputting.
3. words2.v
  * This module defines the words in full binary so that they can be checked easily. 

These four modules are the "bread and butter" for our code and are the core of what makes it work. All four of these modules communicate with one another and send their information to the next module:

4. word_guesser.v 
  * This is our top-level module for this project. This module gets all the information from the previous three modules and decides what the code should do next. If you get a right or wrong guess it decides if it should display or not, adds up all your guesses, it determines what level you are on, and more. It does this by using a Finite state machine to help it decide what it should do. 

After our top-level module does what it needs to do it then sends the information it has gained to these next few modules:

5. seven_segment.v
  * This module makes it so that the seven-segment display works and knows what to display. 
6. displayclaire.v 
  * This module is used to make the VGA work and allow the screen to display what is happening in the game.
7. show_letters.v
  * This module is used to display the actual letters on the screen instead of the DE2-115. 
8. tb_final.v
  * This module is our testbench in order for us to simulate the outcomes of our code without actually inputting anything. 

With these eight modules communicating with one another, the game and displays work properly!
