XPCL Basics

XPCL Interpreter looks in the same directory (or folder) for the files it need, because these 2 files are the basics for xpcl to work. These files are:

resx.txt-This is the resource file. Here you can declare variables to register into the resource manager for use in your program.

main.xpcl-This is the file that contains all the commands you want to execute. This file is also critical for your program.

To use the executor, add the command prefix exec/, and seperate with a -. Here are all the executor commands:

printstr or print-Prints a string
printvar-Prints a variable
multiply-Multiplies two variables, and writes the answer to the third.
divide-Divides a variable, writes it to the third.
subtract-Same thing, except it subtracts.
add-I think you get it at this point.
readkey-Tells XPCL to wait for key press.
settitle-Sets the window title
cls or clr-Clears the console
writevar-Writes a value to a variable
wait-Tells XPCL to wait (in milliseconds).
random-Generates a random number and writes that value to a variable
start-Starts new processes in the same directory
stop-stops this program
read-gets a value from a variable

Here are the basic commands. Separate arguments with /
exec/Calls an executor function
point/Points to another line and executes from there
equalsinput/Checks if a variable equals an input, and if true points to another line
equalsvar/Checks if a variable equals another variable, and if true points to another line
frominp/gets user input and writes it to a variable


