# Dynamic2.html<!DOCTYPE html>
<html>
    <head>
        <tittle> Dynamic Website Examples</tittle>
    </head>
    <body>
        <h2>Dynamic Background Color Change</h2>
        <button onclick="changeColor()">Change Background Color</button>
        <script> 
         function changeColor() {
            let colors = ["lightblue", "lightgreen", "lightpink", "lightyellow"];
            let randomIndex = Math.floor(Math.random() * colors.length);
            document.body.style.backgroundColor = colors[randomIndex];
         }
            </script>
    </body>
</html>
