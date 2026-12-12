# Ex07 Smiley Drawing using HTML5 Canvas
## Date:08-12-2026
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

<!DOCTYPE html>
<html>
<head>
<title>Smiley Drawing</title>
<style>
body {
    background: #edf4fb;
    font-family: Arial;
    text-align: center;
    padding: 40px;
}
.card {
    background: white;
    padding: 30px;
    border-radius: 20px;
    width: 400px;
    margin: auto;
    box-shadow: 0 5px 20px #ccc;
}
h2 { color: #174a7e; }
canvas {
    background: #f8fbff;
    border: 2px solid #dbeafe;
    border-radius: 12px;
}
</style>
</head>
<body>
<div class="card">
<h2>Smiley Face</h2>
<p>Drawing using HTML5 Canvas</p>
<canvas id="myCanvas" width="360" height="360"></canvas>
</div>

<script>
let c = document.getElementById("myCanvas");
let ctx = c.getContext("2d");

// Face
ctx.beginPath();
ctx.arc(180,180,125,0,Math.PI*2);
ctx.fillStyle = "yellow";
ctx.fill();
ctx.strokeStyle = "orange";
ctx.lineWidth = 5;
ctx.stroke();

// Eyes
ctx.fillStyle = "black";
ctx.beginPath();
ctx.arc(135,145,12,0,Math.PI*2);
ctx.fill();

ctx.beginPath();
ctx.arc(225,145,12,0,Math.PI*2);
ctx.fill();

// Nose
ctx.beginPath();
ctx.arc(180,185,8,0,Math.PI*2);
ctx.fillStyle = "orange";
ctx.fill();

// Smile
ctx.beginPath();
ctx.arc(180,175,70,0.2*Math.PI,0.8*Math.PI);
ctx.strokeStyle = "brown";
ctx.lineWidth = 8;
ctx.stroke();
</script>
</body>
</html>

## OUTPUT
<img width="1344" height="756" alt="WhatsApp Image 2026-12-10 at 11 11 41 AM" src="https://github.com/user-attachments/assets/4be28587-4ba0-4e31-b663-4ddf630e68d4" />

## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
