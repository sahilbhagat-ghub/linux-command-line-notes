# ch-2: navigation

## commands learned
| command | what it does | example |
| --- | --- | --- |
| `pwd` | display the current working directory | `pwd` |
| `ls` | list files & directories in the current working directory | `ls` |
| `cd` | changes the current working directory to another directory | `cd /usr/bin` |
| `cd ..` | changes the current working directory to its parent directory | `cd ..` |
| `cd ./bin` | changes to the `bin` subdirectory from the current working directory (e.g. from `/usr` to `/usr/bin`) | `cd ./bin` |
| `cd -` | changes the current working directory to last working directory | `cd -` |
| `cd ~user_name` | changes the current working directory to the home directory of the user (user_name) | `cd ~sahil` |
| `ls -a` | list all files including the hidden ones beginning with a period character | `ls -a` |

## in my own words
- `pwd` stands for print working directory.
- **root directory** is the first directory in the filesystem. it is the top of the tree, written as `/` and has no parent directory.
- at any given time, we are inside a single directory known as **current working directory**.
- the directory above the current working directory in a filesystem is called **parent directory**.
- the directory below is called a **subdirectory**.
- `cd` command is usually followed by a **space** and **pathname** to change directory. `cd` command takes back to the home directory if pathname isn't specified.
- **pathname** is a route along the branches of a filesystem tree to get to the directory we want.
- **absolute pathname** starts from the root directory and leads to its destination, example: `cd /usr/bin` is an absolute pathname starting with root directory `/`.
- **relative pathname** is any pathname starting from a working directory rather than the root directory. notations like `.` and `..` are used to represent relative positions in a filesystem tree where `.` refers to the working directory and `..` refers to its parent directory. 
- if the **current working directory** is `/usr/bin` and the user wants to change directory to its parent directory, they could use an **absolute pathname** command that is `cd /usr` to move back to the parent directory or they could use a **relative pathname** command that is `cd ..`.
- if the **current working directory** is `/usr` and the user wants to move to its subdirectory `/usr/bin`, they could either use command `cd /usr/bin` or `cd ./bin` where `.` refers to the current working directory.

## mistakes I made 
- typed `cd /Documents` (error as this path starts from the root and the folder is not there) instead of `cd ~/Documents` (correct path).

## things to revisit
- `/a` and `/x/a` are different directories as multiple directories can have the same name `a`.
