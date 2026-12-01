# Experiment 26
## Aim
To design a simple responsive webpage using CSS media queries.  

## Procedure
- Create a new HTML file.
- Type the XHTML program using CSS media queries.
- Save the file with the .html extension.
- Open the file in a web browser.
- Resize the browser window and verify the responsive layout.

## Program (Source Code)
### Source
```html
<!DOCTYPE html>
<html>
<head>
    <title>Responsive Webpage</title>
    <style>
        .box{
            width:60%;
            margin:auto;
            padding:20px;
            background-color:lightblue;
            text-align:center;
        }
        @media screen and (max-width:600px){
            .box{
                width:90%;
                background-color:lightyellow;
            }
        }
    </style>
</head>
<body>
<div class="box">
<h2>Responsive Webpage</h2>
<p>This webpage adjusts according to the screen size.</p>
</div>
</body>
</html>
```
