# Introduction:
YAFFA is a FORTH environment that runs on the Arduino Uno. It currently has a "working" interpreter and Compiler. "Working" because I've not been able to fully test all of the implemented words, and there may be other underlying peculiarities in the implementation. The eventual goal for the 1.0 release is to have a fully tested system, that is as compliant to the draft ANSI Forth Specification as described in DPANS94.

## Reason for writing yet another Forth for Arduino:
I am writing YAFFA in an attempt to learn more about FORTH. After reviewing a number for FORTH like programs for the Arduino and Atmel's ATMega micro-controllers I decided to write my own for a few reasons. First I wanted it written in C so that it would be portable, and more accessible to others. Second, the ones written in C, for Arduino, were very limited in the number of words supported.

##Releases:
###0.5 Initial Release:
The initial release supports all core words in the draft standard except ">NUMBER". Though I don't guarantee I've implemented them all correctly ;-) Arduino specific words included are "pinMode", "pinRead", "pinWrite", "analogRead", "analogWrite", "eeRead", and "eeWrite"

##Frequently Asked Questions
###Is this a full interactive Forth, or some sort of cross compiler?
This is an interactive Forth environment.

###Isn't implementing Forth in a HLL, like C++, counter-intuitive, or slow?
While implementing Forth in a HLL is slower than assembly, it greatly improves portability, which was one of my goals, and I wanted something the was native to the Arduino IDE. As I learn more about how Forth is suppose to work, I intend to try and improve performance were ever I can. 

###Is there real error-trapping capabilities?
There is limited error trapping, and what is implemented is bases on what I've gleaned from the draft specification. As I learn more, I will try and improve it. Detected errors cause an end to execution, compilation, or interpretation and the stacks are purged.

###Is there non-volatile storage of any kind for new words?  
Currently there is no non-volatile storage. The Arduino boot loader does not allow user applications to use the built in flash routines, so until that changes there won't be any flash storage. Eventually I want to be able to save and recall words into the internal EEPROM.

###Will some sort of filesystem be supported?
Maybe someday if I get an SDCARD shield, and the library's are not too big.

###Where are words are stored and if it is in RAM, how much space is available?
New words are stored in RAM. Since the ATmega328 only has 2K bytes of RAM, space is very limited, currently only 1K bytes are allocated to "Forth Space". I will try to improve this but it can't get much bigger since you need buffers for the serial input, stacks, global variables and the C stack.

###What Arduino specific words have been implemented?
I've implemented wrappers for pinRead, pinWrite, pinMode, eeRead, eeWrite, analogRead, ananlogWrite. As I start to write more program in Forth, I'm sure this will be expanded.

###Are you going to write any documentation?
Yes, as time permits. I will try and cover any specific questions people have as they come up.
