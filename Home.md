Welcome to the terminal-title-change wiki!

## Homebrew notes

There are 3 ways to distribute.

1. pure python: 

https://github.com/grimmer0125/homebrew-core/blob/termtitle/Formula/termtitle.rb, the setting is referenced from `httpie`

2. make a script to invoke python: 

```
https://stackoverflow.com/questions/31660485/simple-homebrew-formula-for-python
libexec.install "test.sh", "main.py"
bin.install_symlink libexec/"test.sh" => "test"
```
3. compile python

https://github.com/Homebrew/homebrew-core/blob/master/Formula/youtube-dl.rb
https://github.com/rg3/youtube-dl/blob/master/setup.py

## how to distribute command line script on PyPI (pip)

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