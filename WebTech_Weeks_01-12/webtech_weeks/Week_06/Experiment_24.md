# Experiment 24
## Aim
To create a simple multi-column layout using the CSS float property.  

## Procedure
- Create a new HTML file.
- Type the XHTML program using the CSS float property.
- Save the file with the .html extension.
- Open the file in a web browser.
- Verify the output.

## Program (Source Code)
### Source
```html
<!DOCTYPE html>
<html>
<head>
    <title>Two Column Layout</title>
    <style>
        .left{
            float:left;
            width:40%;
            background-color:lightblue;
            padding:10px;
        }
        .right{
            float:right;
            width:40%;
            background-color:lightgreen;
            padding:10px;
        }
    </style>
</head>
<body>
<h2>Two Column Layout</h2>
<div class="left">
<h3>Left Column</h3>
<p>HTML</p>
</div>
<div class="right">
<h3>Right Column</h3>
<p>CSS</p>
</div>
</body>
</html>
```
