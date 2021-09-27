# Local setup from .msi

Download and install the msi into a folder
Add proximity.jar to the folder
Add the template folder unzipped to the same folder
Add your deck list as a text file
When done it should look like this
![](https://i.imgur.com/NpW3OD6.png)

- Run gui-helper
- Click on proximity location and select the folder you made above.
- Selected options turn things on they default to false (off)

# Local setup from source

So first things first this is not built for people to run locally if you don't have some tech knowledge. I will do my best to walk you through all of this as if you had none. Some things you need need installed are the following. Node 14, Visual Studios C++ build tools 2019! uninstall 2017 if you have issues, RustC and Cargo package manager (rustup) makes this easy. Lastly you need to install webview2 and your ready to go to the next steps.
Go ahead and clone or download this repo wherever you would like and then open it up in your editor of choice, I like vscode.
Once you have it open, open a terminal in the root folder ctrl/cmd + ` on windows/mac will do this then run the commands in order
* npm i (this will take a long time the first time)
* npm run start
* OPEN ANOTHER SEPARATE TERMINAL!! VERY IMPORTANT! Then run
* npm run tauri dev (will take a long time first time around!)

# Deploy setup

If you don't know what this is or how to do it, simply download the released ver of the program or try to figure this out on your own. This step should not be needed by none devs.

* npm run build
* npm run tauri build

# What it does

Creates the command line based on options and file locations everything is set to off(false) by default clicking the switch turns it on(true). 