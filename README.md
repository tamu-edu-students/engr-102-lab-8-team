# ENGR 102 Lab Topic 8 (team)
There are several deliverables for this team assignment. Please submit the following files to Canvas and Gradescope. Please include the team header information at the top of each file with the names of all contributing team members. This is a team assignment, but **everyone** must submit the files for credit. You may discuss the problems with other teams, but your submitted work must be unique. Check out the [Frequently Asked Questions](#frequently-asked-questions) below.

## Activities

1. [ASCII Clock](#ascii-clock)

## ASCII Clock
Following the process described in the lecture, as a team perform a top-down design for the program described below. **AFTER** you plan your program, write the code.

Write a program to take as input from the user a time in 24-hour format and display that time using [ASCII art](https://en.wikipedia.org/wiki/ASCII_art). Print each digit three (3) characters wide and five (5) characters tall, and the colon one (1) character wide. Also take as input from the user the clock type (12 or 24 hours) as well as a preferred character. Print one space between the digits, colon, and letters. You do **NOT** need a leading zero or blank space for times earlier than noon. You **MUST** use a dictionary.

Notes on the output:
- Format your output using the examples shown below
- If the clock type is 12 hours, convert the time as needed and add either AM or PM to the end
- Use the preferred character to print the digits in the time
- Only permit the following characters: `abcdeghkmnopqrsuvwxyz@$&*=`
- If the user does not enter a character, use each digit as the character for that digit

Example output (using inputs `2:56`, `12`, `*`):
```
Enter the time: 2:56
Choose the clock type (12 or 24): 12
Enter your preferred character: *

***   *** ***  A  M   M
  * : *   *   A A MM MM
***   *** *** AAA M M M
*   :   * * * A A M   M
***   *** *** A A M   M
```

Example output (using inputs `13:49`, `24`):
```
Enter the time: 13:49
Choose the clock type (12 or 24): 24
Enter your preferred character:

 1  333   4 4 999
11    3 : 4 4 9 9
 1  333   444 999
 1    3 :   4   9
111 333     4 999
```

Example output (using inputs `19:08`, `12`, `i`, `$`):
```
Enter the time: 19:08
Choose the clock type (12 or 24): 12
Enter your preferred character: i
Character not permitted! Try again: $

$$$   $$$ $$$ PPP M   M
  $ : $ $ $ $ P P MM MM
  $   $ $ $$$ PPP M M M
  $ : $ $ $ $ P   M   M
  $   $$$ $$$ P   M   M
```

**BEFORE WRITING CODE**, create a document named `ascii_clock_planning.pdf` that includes parts a, b, c, and g below.
<ol type="a">
  <li> First, as a team, develop a top-down design for your program. Develop a hierarchy for the individual pieces, breaking each one down into as small of a piece so that the code for that portion of the program is "obvious" (no more than about 5 lines of code). Put this hierarchy into your document. You may hand draw your hierarchy or use software to create it.</li>
  <li>Next, as a team, determine what variables you will use for the main sections of your code. You should decide on what information you will use in more than one "node" of the design. Write a list of these, along with a very brief (one sentence) description of what that variable will store. Note that you do not need to decide on variables that will be used only within one "node" of a program (e.g. you don't need to describe a loop iterator if it is not going to be used outside the loop). Put this into your document.</li>
  <li>Discuss the test cases you will need to test your code. Write down at least 5 test cases that you plan to use. Your test cases should be different than the examples shown in this document and should include the input as well as the expected output.</li>
  <li>Create one file with the comments/outline of the code. Share this file among all team members.</li>
  <li>Next, divide the coding tasks among all team members, so that each person has a different section of the program.
    <ul>
    <li>Divide the "leaf" nodes among the team members so that each person has approximately the same number of items to implement.</li>
    <li>If you have done a good job with your top-down design, and in specifying the variables that will carry over from one section to the next, then everyone should be able to write code for just their own section without seeing the other sections of the code!</li>
    </ul>
  <li>Once each person has written their own separate code, bring the files together as a team, and have one person combine all of the code into one program. You will likely need to thoroughly test and debug your code together as a team at this point. Use the test cases you developed in part c.</li>
  <li>As a team, write a short summary (a few sentences – at least 75 words for each bullet point)
    <ul>
    <li>Describe the difficulty your team had when combining the code at the end. How could your team have specified the design more clearly at the beginning?</li>
    <li>Describe any benefits and drawbacks you saw by dividing the coding like this. Can you see reasons why this might be a good idea? How about a bad idea?</li>
    </ul>
</ol>

Things to submit:
1. Your document for parts a, b, c, and g as a single PDF file named `ascii_clock_planning.pdf` (to Canvas)
2. Everyone's individual files produced in part e named `ascii_clock_XX.py` where XX represents the initials for the team member that wrote the code (to Canvas)
3. The single debugged file from part f named `ascii_clock.py` (to Gradescope)

## Frequently Asked Questions
1. **What do I submit where?** Submit to Canvas: `ascii_clock_planning.pdf` and everyone's inidividual python files (`ascii_clock_XX.py` for each team member where XX represents the initials of that team member). Submit to Gradescope: `ascii_clock.py`.

2. **What goes in my planning document?** Your planning document should include your top-down design (hierarchy), a list of your variables, your test cases, and the answers to the questions in part g. You also need to submit *everyone's* individual ~.py files so we can see how you split up the work.

3. **Can you give a hint?** You may find the string methods `replace()` and `join()` helpful.

Have a question you don't see here? Email your instructor!

Revised Fall 2026 SNR
