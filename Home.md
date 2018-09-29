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