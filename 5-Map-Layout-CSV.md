Next we'll go over how to create a map layout. This is just a simple CSV file that tells the framework what map element goes where. Each value is a single tile in the game map, and the position is set by the row its in (Y position) and the column its in (X position).

First off, it important to define a list of map element identifiers. The id can be any series of characters that does not include a comma or a semicolon. It can theoretically have other punctuation, however we recommend only using letters and numbers in order to avoid unexpected errors. For this tutorial we'll follow the following identifiers:

* "wall": This will be a solid wall inside the map. It won't have any special behavior. It won't allow entities to go through it.
* "floor": This will be a empty space within the map. It won't have any special behavior. It will allow entities to go through it.
* "teleporter1": This will be will be a empty space on the map. When a entity overlaps with this element, it will teleport it to another location.
* "teleporter2": This will be will be a empty space on the map. When a entity overlaps with this element, it will teleport it to another location.

With these elements defined we can design a simple layout. This is where a spreadsheet editor comes in. For this tutorial we will use Libreoffice as the editor, however any other tool will do. First off, open Libreoffice with a empty spreadsheet.

Next, you will need to make the cells in the spreadsheet square:

1. Select the empty square on the top left corner of the spreadsheet in order to select all the cells in your document.
2. Right-click the column of numbers on the left (Left hand side header) in order to open the context menu for all rows.
3. Select "Row Height"
4. In the pop-up window, set the height to 0.89 inches or 2.26 centimeters in order the match the column width, and select "ok".
5. Zoom out of your document using the slider on the bottom right corner of the window.

Now you have a square layout where you can easily select any position and set the element that you want there. To do this all you have to do is write down the element id we defined earlier ("wall", "flooe", etc). You can also drag a id across the map to define walls or to define open spaces. And perhaps the most useful feature when using this tool, you can set different colors to different ids; this way its easier to visualize what your map will look like when you finally render it.

After you've finished your map layout, all you have to do is save your file as a csv:

1. Select the "File" drop-down menu.
2. Select "Save as..."
3. Change the file type where it says "Save as type:" to a text csv file.
4. Navigate to your project folder and save the file with whatever name you want.

Next we'll learn how to define your games initial properties.