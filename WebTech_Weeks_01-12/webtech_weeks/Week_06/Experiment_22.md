# Experiment 22
## Aim
To design a simple webpage layout using absolute and fixed positioning.  

## Procedure
- Create a new HTML file.
- Type the XHTML program using absolute and fixed positioning.
- Save the file with the .html extension.
- Open the file in a web browser.
- Verify the output.

## Program (Source Code)
### Source
```html
<!DOCTYPE html>
<html>
<head>
    <title>Absolute and Fixed Positioning</title>
    <style>
        .absolute{
            position:absolute;
            top:80px;
            left:50px;
            border:2px solid blue;
            padding:10px;
        }
        .fixed{
            position:fixed;
            bottom:10px;
            right:10px;
            border:2px solid red;
            padding:10px;
            background-color:lightyellow;
        }
    </style>
</head>
<body>
<h2>CSS Positioning</h2>
<div class="absolute">
Absolute Position
</div>
<div class="fixed">
Fixed Position
</div>
</body>
</html>
```
