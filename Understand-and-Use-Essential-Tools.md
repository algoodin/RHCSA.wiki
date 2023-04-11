# Input/Output Redirection

stdin = keyboard
stdout = screen
stderr = reserved for error output

## Output Redirection

Most common use of output redirection is to collect the output of a command into a file using `>` or `>>`. 

`>` will overwrite existing text and `>>` will append text

Examples would be `ls -la > listfile` and `echo "sample text" >> /var/log/messages`

## Input Redirection

`sort < listfile` will take what is in the listfile file and sort it alphabetically

`sort < listfile > sorted_list` will do what the previous command does but then save the new sorted contents into a new file called sorted_list

## Pipes

Pipes are used to feed output into the input of another command

'ls -l | less`

`du | sort -nr`

`ls -l | wc -l`

`tar -tzvf tarfile.tgz | less`

## Error Redirection

This is useful when you run something that you know will fill the terminal with error information for a long period of time and don't want to sit there and watch it scroll. Also, it is useful when you're trying to search for something within error messages.

`myscript.sh 2> errors` will not output stderr to screen and just save to file called errors

`myscript.sh > allout.txt 2>&1` will not only save stderr to a file but also output it to stdout



# Using grep and regex


# Accessing Remote Systems with SSH


# Logging in and Switching Users


# Compressing and Decompressing Files


# Creating and Manipulating Files


# Linking Files


# File Permissions


# File Permissions: umask


# Using System Documentation

