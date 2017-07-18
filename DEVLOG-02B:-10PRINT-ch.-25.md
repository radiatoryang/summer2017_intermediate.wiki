read 10PRINT ch. 25 REM PORTS TO OTHER PLATFORMS (PDF: http://nickm.com/trope_tank/10_PRINT_121114.pdf)

- what qualities make for a "good" port in game development?
- describe one change the authors made to port 10PRINT to a different platform, and why they did that
- what is an esoteric programming language?
- look at this list of esolangs... which is the most interesting to you, and why? https://en.wikipedia.org/wiki/Esoteric_programming_language

***
add responses below
***

Liam: A good port in game development involves preserving the gameplay, the user interface, and the underlying algorithms and engines. For game development, the only thing that should be changed is the controls. A change the authors made to port 10PRINT to the TRS-80 Color Computer was that RND(1) became RND(0). This was because the Color Computer implements RND so that the number in parentheses is used to definer the other boundary from where a number should be chosen. With RND(0), it specifies the region to be between 0 and 1. An esoteric programming language is a language where clarity and efficiency are put to the backburner and it is developed with its own properties and conventions, mostly aesthetic. The most interesting esolang to me is LOLCODE because I started laughing when I was reading it. I love how it is “designed to resemble the speech of lolcats.”