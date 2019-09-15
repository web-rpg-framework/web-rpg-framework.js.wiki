In order to create a game using the framework, you will need to use an HTTP server. This is due to the fact that the game loading system uses a GET function to load the map layout. This means you CAN NOT open the game files directly on your browser. A really easy to use server is the node http-server. You will need to have [node](https://nodejs.org) installed of course.

1. Run in the command line: "npm -g install http-server"
2. Navigate to the project folder on the command line.
3. Run in the command line: "http-server"
4. Open your browser and open the url provided in the command line (Normally: localhost:8080).
5. Start modifying the project. You should see changes reflected in the browser when you refresh.

To have a better view of the code in the project, you can use any IDE or Text editor with HTML, Javascript, and CSS Highlighting. [Atom](https://atom.io/) is a great open source option, it is highly customizable and has a huge following so you shouldn't have any issues getting it to work. Other editors you could use: [VSCode](https://code.visualstudio.com/), [notepad++](https://notepad-plus-plus.org/), [Sublime](http://www.sublimetext.com/).

You will also need a spreadsheet tool. This will allow you to quickly view and change the layout of the maps of your game. Since the layout is stored in a csv (Comma separated values) format, any tool will do, however the process is slightly different in each environment. [LibreOffice](https://www.libreoffice) Calc is a open source spreadsheet tool you can download on any operating system. Other tools you can use: Microsoft Excel, Apples Numbers, [Google Sheets](https://www.google.com/sheets/about/), [OpenOffice](https://www.openoffice.org/).

Next you will need a painting tool in order to view and change the textures of the games. Since many of these tools can be complicated and full of features, it can be a steep learning curve. If you are on windows and are a beginner, Paint is actually a pretty useful tool (Its what I personally use to develop the examples); it's easy to use and available on most computers. [Gimp](https://www.gimp.org) is a open source image manipulation tool that you can use on any operating system. Other tools: [make8bitart](https://make8bitart.com/), [Sprite Character Generator](http://gaurav.munjal.us/Universal-LPC-Spritesheet-Character-Generator/)
