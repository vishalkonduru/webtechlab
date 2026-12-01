# Experiment 25
## Aim
To apply CSS media queries for responsive web design.  

## Procedure
- Create a new HTML file.
- Type the XHTML program using CSS media queries.
- Save the file with the .html extension.
- Open the file in a web browser.
- Resize the browser window and verify the output.

## Program (Source Code)
### Source
```html
<!DOCTYPE html>
<html>
<head>
    <title>Media Query Example</title>
    <style>
        body{
            background-color: lightblue;
            font-family: Arial;
        }
        @media screen and (max-width:600px){
            body{
                background-color: lightgreen;
            }
        }
    </style>
</head>
<body>
<h1>Media Query Example</h1>
<p>Resize the browser window to see the background color change.</p>
</body>
</html>
```
