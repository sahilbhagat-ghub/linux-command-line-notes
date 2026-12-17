# ch03: exploring the system

## commands learned
| command | what it does | 
| --- | --- | 
| `ls` | list files in current working directory |
| `ls /directory_name` | list files in specified directory |
| `ls /directory1 /directory2` | list files in multiple mentioned directories |
| `ls -l` | display files of current working directory in long format |
| `ls -lt` | long format list of files sorted according to modification time |
| `ls -lt --reverse` | display `ls -lt` output sorted in reverse order of time |
| `ls -l -d` | list details about the directory rather than its contents |
| `man ls` | opens the manual page for `ls` command |
| `file file_name` | file command is used to determine the file's type |
| `less file_name` | less command opens the specified text file |
| `reset` | resets the terminal emulator window |

## examples

### ls
```text
sahil@ubuntu-lab:/usr$ ls
bin  games  include  lib  libexec  local  sbin  share  src
```

### ls /directory_name
```text
sahil@ubuntu-lab:~$ pwd
/home/sahil
sahil@ubuntu-lab:~$ ls /usr
bin  games  include  lib  libexec  local  sbin  share  src
```

### ls ~ ~/Documents /usr
```text
sahil@ubuntu-lab:~$ ls /usr ~/Documents ~
/home/sahil:
Desktop  Documents  Downloads  Music  Pictures  Public  Templates  Videos  snap

/home/sahil/Documents:
practice-1

/usr:
bin  games  include  lib  libexec  local  sbin  share  src
```

### ls -l
```text
sahil@ubuntu-lab:~$ ls 
Desktop  Documents  Downloads  Music  Pictures  Public  Templates  Videos  snap
sahil@ubuntu-lab:~$ ls -l
total 36
drwxr-xr-x 2 sahil sahil 4096 Dec  6 15:33 Desktop
drwxr-xr-x 3 sahil sahil 4096 Dec 16 20:25 Documents
drwxr-xr-x 2 sahil sahil 4096 Dec  6 15:33 Downloads
drwxr-xr-x 2 sahil sahil 4096 Dec  6 15:33 Music
drwxr-xr-x 2 sahil sahil 4096 Dec  6 15:33 Pictures
drwxr-xr-x 2 sahil sahil 4096 Dec  6 15:33 Public
drwxr-xr-x 2 sahil sahil 4096 Dec  6 15:33 Templates
drwxr-xr-x 2 sahil sahil 4096 Dec  6 15:33 Videos
drwx------ 4 sahil sahil 4096 Dec  6 15:33 snap
```

### ls -lt
```text
sahil@ubuntu-lab:~$ ls -lt
total 36
drwxr-xr-x 3 sahil sahil 4096 Dec 16 20:25 Documents
drwxr-xr-x 2 sahil sahil 4096 Dec  6 15:33 Videos
drwxr-xr-x 2 sahil sahil 4096 Dec  6 15:33 Music
drwxr-xr-x 2 sahil sahil 4096 Dec  6 15:33 Public
drwxr-xr-x 2 sahil sahil 4096 Dec  6 15:33 Desktop
drwxr-xr-x 2 sahil sahil 4096 Dec  6 15:33 Templates
drwxr-xr-x 2 sahil sahil 4096 Dec  6 15:33 Pictures
drwxr-xr-x 2 sahil sahil 4096 Dec  6 15:33 Downloads
drwx------ 4 sahil sahil 4096 Dec  6 15:33 snap
```

### ls -l --directory (or) ls -l -d
```text
sahil@ubuntu-lab:/usr$ ls -l -d
drwxr-xr-x 11 root root 4096 Aug 26 14:44 .
sahil@ubuntu-lab:/usr$ ls -l --directory
drwxr-xr-x 11 root root 4096 Aug 26 14:44 .
```

### ls -F (or) ls --classify
```text
sahil@ubuntu-lab:~$ ls -F
Desktop/  Documents/  Downloads/  Music/  Pictures/  Public/  Templates/  Videos/  snap/
```

### ls -l -h (or) ls -l --human-readable 
**shows file sizes in (kb/mb/gb) instead of bytes**

```text
sahil@ubuntu-lab:~$ ls -l -h
total 36K
drwxr-xr-x 2 sahil sahil 4.0K Dec  6 15:33 Desktop
drwxr-xr-x 3 sahil sahil 4.0K Dec 16 20:25 Documents
drwxr-xr-x 2 sahil sahil 4.0K Dec  6 15:33 Downloads
drwxr-xr-x 2 sahil sahil 4.0K Dec  6 15:33 Music
drwxr-xr-x 2 sahil sahil 4.0K Dec  6 15:33 Pictures
drwxr-xr-x 2 sahil sahil 4.0K Dec  6 15:33 Public
drwxr-xr-x 2 sahil sahil 4.0K Dec  6 15:33 Templates
drwxr-xr-x 2 sahil sahil 4.0K Dec  6 15:33 Videos
drwx------ 4 sahil sahil 4.0K Dec  6 15:33 snap
```

### ls -l -S 
**sorts expanded list according to directory size**

```text
sahil@ubuntu-lab:/usr$ ls -l -S
total 128
drwxr-xr-x   2 root root 57344 Dec  6 15:37 bin
drwxr-xr-x   2 root root 20480 Dec  6 15:37 sbin
drwxr-xr-x  39 root root 12288 Dec  6 15:18 include
drwxr-xr-x  29 root root 12288 Dec  6 15:37 libexec
drwxr-xr-x 240 root root 12288 Dec  6 15:37 share
drwxr-xr-x   2 root root  4096 Aug 26 14:56 games
drwxr-xr-x  93 root root  4096 Dec 16 11:53 lib
drwxr-xr-x  11 root root  4096 Aug 26 14:44 local
drwxr-xr-x   4 root root  4096 Dec 16 11:53 src
```

### file file_name 
```text
sahil@ubuntu-lab:~$ file /bin/open
/bin/open: symbolic link to /etc/alternatives/open

sahil@ubuntu-lab:~$ file /usr
/usr: directory
```

## things to remember
- in command line `ls -ld /usr`, `ls` is the command, `-ld` is the options, `/usr` is the argument.
- **command** is the program you run, which states what to do.
- **option** is a flag usually starting with a dash `-`, which states how the command behaves.
- **argument** is a file or directory the command acts on.
- command options and filenames in linux are case sensitive.
- single character options can be combined after one dash. example: `ls -l -d` and `ls -ld` both shows the same result. similarly, `ls -l -t` and `ls -lt` both shows the same result.
- linux file_names doesnot have extensions that reflects the file type, therefore a file named picture.jpg could be a text file rather than an image. 
- most commands use **options** that consist of a single character preceded by a dash `-`. many commands also support **long options** consisting of word preceded by two dashes.
- a special file that stores a path pointing to another file is called **symbolic link** (also called **symlink or soft link**). it can point to directories and across filesystems.
- a file can be referrenced by multiple names. additional names for the same file data are called **hard links**. 
