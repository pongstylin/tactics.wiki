# Setup Instructions #

## Quick Version ##
This is section is for someone that is already familiar with the tools and frameworks used and just wants a "quick" overview of "good-to-knows" 

First I'm assuming that you have gone through the README already (if not, please do so now. I'll wait): 
https://github.com/pongstylin/tactics/blob/master/README.md

OK, so now to the details: 
1. The game uses Node.js on the server-side and mostly "plain" JavaScript/HTML5 on the client side (we are trying to remove jQuery as a dependency). 
2. If you are working on Linux, it will "just work" as listed in the README doc. If you are working on Windows 10, use Git Bash and the setup line on the README: 
``npm config set script-shell "C:\\Program Files\\Git\\bin\\bash.exe"``

If you don't want to use Git Bash and you don't have Unix shell, you'll need to add support for NODE_ENV and then workaround the startup commands (and since you are reading this section, you already know this, right?). 

## Full Setup Instructions ##
If you haven't worked on this environment before, but would like to help out / learn more about programming even. This section is for you. If I'm telling stuff that you already know, just skip the sections that you don't need

### Overview of the Stack ###
The project is a web-based app. The two main components are HTML5 (for animations / client code) and JavaScript (for client code and server code so far). The server-side code uses ****Node.js****, which is a light, JavaScript-only server hosting solution. 

One point I should stress. All the frameworks we are using are ****free and open source****. You won't need to pay anything to get started and although you are recommended to have a machine that has some juice, as long as your computer can access the internet, you will be able to set it up to work on the code. 

### Setting Up Git ###
I was going to write a detailed article for this, but someone in the web already did this: 
https://product.hubspot.com/blog/git-and-github-tutorial-for-beginners

### Installing Node.js ###
As mentioned in the README (which you should have read by now), you need Node.js. You can install Node.js from the following site:
https://nodejs.org/

As with Git, I could write some instructions about getting started with Node.js. But I don't have to:
https://codeburst.io/getting-started-with-node-js-a-beginners-guide-b03e25bca71b

### Running the Game ###
First, I'm assuming that you have gone through the Git guide and downloaded the source somewhere in your computer at some point. Open Git Bash (easier way on Windows is to go to the folder where your source is, right-click and click on "Git Bash Here". If that doesn't work, make sure Git installed correctly. If you don't know what I'm talking about, check again the "Setting Up Git section"): 

As noted on the README, the first thing you want to do is to run: 
``npm config set script-shell "C:\\Program Files\\Git\\bin\\bash.exe"``
If you get an error, like I did. Make sure it is pointing to your ACTUAL path for Git Bash.

The follow the rest of the README and you should be able to get going. If you are able to see the game in your computer, congrats!

### Working on the Code ###
You don't need any special software to actually work on the code. If you wanted to, you could just use notepad or any basic text editor to work on the files. A good option that the writer of this doc personally uses is Visual Studio Code:
https://code.visualstudio.com/

Not to be confused with "Visual Studio", "Visual Studio Code" is a free offering by Microsoft. It is light-weight and supports both JavaScript, HTML editing, and GitHub integration out-of-the-box. Just either open files using Visual Studio Code and start making changes, or set the "Explorer" to point to the root folder of the source and start exploring. 



