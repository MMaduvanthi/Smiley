# Ex07 Smiley Drawing using HTML5 Canvas
## Date:07.12.2026
## AIM:
To design a web application to draw a smiley face using HTML5 Canvas and JavaScript.
## DESIGN STEPS:
### Step 1:
Create an HTML5 web page with a Canvas element for drawing the smiley face.

### Step 2:
Set the width and height of the Canvas and define its drawing area.

### Step 3:
Use JavaScript to obtain the Canvas context and draw the circular face using the arc() method.

### Step 4:
Use different colors and drawing methods to create the face, eyes, nose and smiling mouth.

### Step 5:
Use CSS to create an attractive webpage and properly align the Canvas.

### Step 6:
Validate the HTML and CSS code and execute the web application in Localhost.

## PROGRAM
```
drawing.html
<html>
<head>
    <title>Smiley Emoji</title>
</head>

<body bgcolor="white">

    <center>
        <canvas id="myCanvas" width="450" height="450"></canvas>
    </center>

    <script>
        var canvas = document.getElementById("myCanvas");
        var ctx = canvas.getContext("2d");

        ctx.beginPath();
        ctx.arc(225, 180, 100, 0, 2 * Math.PI);
        ctx.fillStyle = "yellow";
        ctx.fill();
        ctx.lineWidth = 3;
        ctx.strokeStyle = "black";
        ctx.stroke();

        ctx.beginPath();
        ctx.arc(190, 145, 12, 0, 2 * Math.PI);
        ctx.fillStyle = "black";
        ctx.fill();

        ctx.beginPath();
        ctx.arc(260, 145, 12, 0, 2 * Math.PI);
        ctx.fill();

        ctx.beginPath();
        ctx.arc(225, 190, 45, 0.2, Math.PI - 0.2);
        ctx.lineWidth = 5;
        ctx.strokeStyle = "black";
        ctx.lineCap = "round";
        ctx.stroke();

        ctx.font = "bold 14px Arial";
        ctx.fillStyle = "black";
        ctx.textAlign = "center";
        ctx.fillText("MADUVANTHI M (26004344)", 225, 310);

    </script>

</body>
</html>

```
## OUTPUT
![alt text](<Screenshot 2026-12-20 193111.png>)


## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
