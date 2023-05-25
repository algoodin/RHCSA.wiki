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

grep is a program designed for finding matching patterns. 

A common use case would be `grep -i Error /var/log/messages`

It can be part of a pipe like in `find . -name *.txt | grep <your pattern>`

## Common grep Flags

`-i` (makes search case insensitive)

`-r` (search recursively)

`-v` (excludes given pattern)

`-w` (matches on word instead of pattern)


## Common Regular Expressions

`^` (Match expression at the start of a line)

`$` (Match expression at the end of a line)

`\` (Turn off special meaning of the next character, such as `\^`)

`[ ]` (Match any one of the enclosed characters, as in `[a,e,i,o,u]` and use hyphen for range)

`[^ ]` (Match any one character except those enclosed in `[ ]`)

`.` (Match a single character of any value, except end of line)

`*` (Match zero or more of the preceding character or expression

`\{x,y\}` (Match x to y occurrences of the preceding)



# Accessing Remote Systems with SSH

## Common SSH Flags

`-i filename` (if you don't want to use the default private key, you can specify which key you want)

`-F filename` (Used for specifying what configuration file to use. The default is `~/.ssh/config`


# Logging in and Switching Users

When you use `su` (substitute command) you can either enter into an interactive shell or login shell

su without any arguments gives you an interactive shell. The configuration for this is found in `.bashrc`

`.bashrc` is processed every time you open a new shell

`.bash_profile` only gets processed for login shells

To assume the environment of the user we are switching to, use `su - <username>`

When you use `su - <username>` then `.bashrc` and `.bash_profile` are processed giving you both an interactive & login shell

`.bash_logout` runs a set of commands when you logout

`.bash_history` allows you to run the history command and see your command history

Use `su -c` to run a single command as a substitute user. Example: `su -c "fdisk -l"`

# Compressing and Decompressing Files

Compression = Encoding information in fewer bits than the original information

Archive = A file that is a collection of a number of files/directories that can be sorted easier than its components

Use archives when transferring sets of files or backing things up

To archive something, use `tar cvf <name of archive>.tar <the thing you want to archive>`

To extract something, use `tar xcf <name of archive>.tar`

Two main compression commands, `gzip` (.gz) and `bzip2` (.bz2) (do same thing but diff algorithms)

`-d` will decompress a file

To decide which one to use, consider how small you want the file to be compressed versus how long it is going to take to compress it

bzip2 provides higher compression ratio but takes more time to compress than gzip

Both compression tools will first analyze the file to see what it can compress before compressing it -- so they could vary in time

To see the size of your files, use `ls -lh`

### Compress an archive

`tar cfvz <name of archive>.tar.gz <target>`
or
`tar cfvj <name of archive>.tar.bz2 <target>`

### Extract an archive

`tar xfvz <name of archive>.tar.gz <target>`
or
`tar xfvj <name of archive>.tar.gz <target>`

### Other archival/compression format

Zip is used for files that need to be managed on both Windows & Linux

`zip -r <archivename> <target>`

`unzip <archivename>

# Creating and Manipulating Files

This section needs to be reviewed several times and mastered

# Linking Files


# File Permissions


# File Permissions: umask


# Using System Documentation

