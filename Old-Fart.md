# Some extra stuff that I think is useful

You pick up some tricks and tricks over the years. Here are some of mine.

## .gitconfig

The `.gitconfig` file in your home directory allows you to specify various global settings and aliases for git. To define aliases, just add them underneath the `[alias]` block. Some examples:
```
[alias]
	ci = commit -v
	cim = commit -v -m
	si = status
	ce = checkout
	ceb = checkout -b
```

The default `git log` is crap. Here is a custom version that I like which I call `git lg`
```
lg = log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit --date=relative
```
