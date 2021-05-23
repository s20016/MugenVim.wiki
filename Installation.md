### **Do I have to clone this repo?**

No, that is unnecessary. I made a shell script that'll do the work for you like sourcing and installing. You just have make sure you have curl installed then execute the command below in your terminal. 

```bash
bash <(curl -s https://raw.githubusercontent.com/s20016/nvim/master/nvim.sh)
```

I usually have to test my codes in a fresh virtual environment like Vagrant so whenever I need nvim with enhanced options, a one line command like above really saves time. Read the script [here](https://github.com/s20016/nvim/blob/main/nvim.sh).

#
### **So, how does the shell script work?**

First, it'll look for an existing `~/.config/nvim/` directory. If the directory exist, you probably have nvim installed so the script will ask you if it is okay to overwrite your current nvim configurations. No worries though, If you choose to overwrite your current configurations, it'll first make a new directory called `~/ORGINAL_CONF/` and then move your existing configurations there in case you want your configurations back.

The script will include Python3 and Java by default in the installation process. But if you need NodeJS, you will have to copy the script in your terminal and follow the instructions that is written in it. 

#
### **File Structure**

Initially, I was planning to have every options, mappings and plugins summarized in one file however that only contradict my 4th Project's motto: Minimal, Simple and a User-friendly Neovim.

```bash
.config
└── nvim
    ├── session/      # Directory where vim sessions are stored
    ├── .netrwhist    # History file for netrw_browser
    ├── init.vim      # Contains your plugin
    ├── mapping.vim   # Contains your customized you key-bindings
    ├── plugins.vim   # Contains the plugin's settings
    └── setting.vim   # Contains the options
```
#
> ##### Modified: May 23 15:38:00 JST 2021