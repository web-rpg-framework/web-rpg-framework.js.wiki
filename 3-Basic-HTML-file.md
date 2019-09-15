Like any web page, the web-rpg-framework needs a html file to display its contents. In order for the games elements to be displayed correctly, the file must have certain characteristics.
```
<!DOCTYPE html>
<html>
    <head>
        <meta name="viewport" content="width=device-width, initial-scale=1, user-scalable=no">
        <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
        <title>map_example_1</title>
    </head>
    <body>
        <div id="rpgContent">
    </body>
    <script src="../../lib/jquery-3.4.1.js"></script>
    <script src="../../lib/jquery.csv.js"></script>
    <script src="./src/web_rpg_framework.min.js"></script>
    <script src="./map_data/init_rpg_world.js"></script>

</html>
```
In order to makes things simple, we'll break things down from top to bottom.
First off you might notice the "viewport" meta tag. This limits the users ability to manipulate the web page so that we can manipulate it ourselves. Its particularly important if you plan to port your game to a mobile environment.

```
<meta name="viewport" content="width=device-width, initial-scale=1, user-scalable=no">
```

The second important characteristic is the "div" element within the body of the document. As you can see, this element has an id "rpgContent"; this allows the framework to know where it will draw all the elements of the game, this includes the map, the entities, and the main character (We'll go more in depth on the difference between these objects later).
```
<body>
    <div id="rpgContent">
</body>
```

Lastly, we have the actual code for the game. As you can see, 4 distinct JavaScript files are imported into the game. The first 2 are jquery and a jquery csv plugin, these are common js libraries used across the web. The framework uses them to download and manipulate the map layout. The third file is the actual framework code, there's no need for you to dive into this file unless you wish to modify/add certain characteristics of the framework to suit your needs. The fourth file contains the characteristics of your game, this is where you will write down all the map, entity, and character properties as well as code their distinct behavior. It's important to place these scripts after the body tag of your document in order to ensure everything loads correctly.
```
<script src="../../lib/jquery-3.4.1.js"></script>
<script src="../../lib/jquery.csv.js"></script>
<script src="./src/web_rpg_framework.min.js"></script>
<script src="./map_data/init_rpg_world.js"></script>
```
Its important to note that your webpage doesn't have to be limited to just the game itself. You can easily include an overlay over your game by adding it to the actual html document. However, you will have to make sure the css z-index is greater than the z-index given to the game elements (By default: the map has an index of 0, the entities have an index of 1, and the main character has an index 2)
