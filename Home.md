Welcome to the terminal-title-change wiki!

## how to distribute command line script

two ways in setup.py, e.g.

1. 
```
scripts=['sayhello.py']
```

2. 
```
entry_points
	console_scripts: [
		"termtitle = termtitle.termtitle:change_title"
```

## windows issue 

In terminal, execute `python` to enter python interpreter, 

Ether
```
>>> import os
>>> os.system("title test") 
```
or 
```
import ctypes
ctypes.windll.kernel32.SetConsoleTitleW("My New Title")
```
will work. 

But saving the script to a file (e.g. `title.py`), `python title.py` does not change the current title. it is similar to Ubuntu `$PS1` issue. It seems that the python interpreter process cannot modify system (process) setting. 