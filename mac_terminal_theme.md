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

Now the terminal should look like this:

![Terminal After Having changed the Font](./images/terminal_font_changed.png)

### Step 2: Background Look

### Easy install

We we will download a config file in your `~/Downloads` directory.

```bash
cd ~/Downloads
curl -o Solarized_Dark.terminal -L https://gist.github.com/matijs/808eda8c133d41f9338f89a0077d6b95/raw/fa38d3789a19985440afd0d571b227f7f1818643/Solarized%2520Dark.terminal
```
Open Finder, go to your Downloads directory and right-click on the file called **Solarized_Dark.terminal**. Then chose  `open`.

### Manual install

In case the config file didn't work, you can create the theme by hand. Then use the following color setting:

* background: #022B36
* text: #839496
* bold: #93A1A1
* selection: #EEE8D5
* cursor: #657B83


### Step 3: Set Terminal Theme as Default

As shown on the pictures, the steps are:

1. Go to Terminal > Preferencs
2. Select the theme and click on `Default`
3. Close the window

<table>
<tr>
<td vlign="top">
<img src="./images/terminal_preferences.png" alt="Terminal Preferences" style="height:100px;"/>
</td>
<td vlign="middle">
<img src="./images/terminal_set_default_theme.png" alt="Set Default Terminal Theme" style="height:250px; position:relative; margin-left: 150px"/>
</td>
</tr>
</table>
