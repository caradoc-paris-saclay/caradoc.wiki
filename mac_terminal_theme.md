# Change Terminal Look on Mac

On Mac, the default terminal is an ugly black on white. We propose here a quick modification of the layout to make it look like the following picture.

![Image of Solarized Terminal](./images/solarized_terminal_osx.png)

### Step 1: Text Look

OSX terminal load the content of `~/.bash_profile` when you open a new terminal. First we will add some setting to this file.

For this, you just need to copy the following code in your terminal and hit the enter key.

```bash
read -r -d '' VAR << EOM
# Terminal Colour Config
export CLICOLOR=1
export LSCOLORS=ExFxBxDxCxegedabagacad
export PS1='\[\033[36m\]\u\[\033[m\]@\[\033[32m\]\h:\[\033[33m\]\W\[\033[m\]\$ '
export LSCOLORS=dxFxCxDxBxegedabagacad
# Tell grep to highlight matches
export GREP_OPTIONS='--color=auto'
#export LSCOLORS=ExFxBxDxCxegedabagacad
set encoding=utf8
stty cs8 -istrip -parenb
bind 'set convert-meta off'
bind 'set meta-flag on'
bind 'set ouput-meta on'
\n
EOM
echo -e "$VAR$(cat ~/.bash_profile)" > ~/.bash_profile
```

### Step 2: Background Look

### Easy install

We we will download a config file in your `~/Downloads` directory.

```bash
cd ~/Downloads
curl -o Solarized_Dark.terminal -L https://gist.github.com/matijs/808eda8c133d41f9338f89a0077d6b95/raw/fa38d3789a19985440afd0d571b227f7f1818643/Solarized%2520Dark.terminal
```
Open Finder, go to your Downloads directory and right-click on the file called **Solarized_Dark.terminal**. Then chose  `open`.

### Manual install

### Step 3: Set Terminal Theme as Default

<div style="position:relative; vertical-align: middle">
	<img src="./images/terminal_preferences.png" alt="Terminal Preferences" style="height:100px; top:50%; position:relative; margin-top: -125px;  position: absolute;"/>
	<img src="./images/terminal_set_default_theme.png" alt="Set Default Terminal Theme" style="height:250px; position:relative; margin-left: 150px"/>
</div>
