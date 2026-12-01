# Experiment 21
## Aim
To demonstrate the use of static and relative positioning in CSS.  

## Procedure
- Create a new HTML file.
- Type the XHTML program using static and relative positioning.
- Save the file with the .html extension.
- Open the file in a web browser.
- Verify the output.

## Program (Source Code)
### Source
```html
<!DOCTYPE html>
<html>
<head>
    <title>Static and Relative Positioning</title>
    <style>
        .static{
            border:2px solid blue;
            padding:10px;
        }
        .relative{
            border:2px solid green;
            padding:10px;
            position:relative;
            left:30px;
        }
    </style>
</head>
<body>
<div class="static">
Static Position
</div>
<br>
<div class="relative">
Relative Position
</div></body></html>
```
