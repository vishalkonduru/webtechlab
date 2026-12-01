# Experiment 15
## Aim
To use element, class, and ID selectors in CSS for styling an XHTML webpage.  

## Procedure
- Create a new HTML file.
- Type the XHTML program using element, class, and ID selectors.
- Save the file with the .html extension.
- Open the file in a web browser.
- Verify the output.

## Program (Source Code)
### Source
```html
<!DOCTYPE html>
<html>
<head>
    <title>CSS Selectors</title>
    <style>
        h1{
            color: blue;
        }
        .text{
            color: green;
        }
        #title{
            background-color: yellow;
        }
    </style>
</head>
<body>
<h1 id="title">CSS Selectors</h1>
<p class="text">This paragraph uses the class selector.</p>
<p>This paragraph uses the element selector.</p>
</body>
</html>
```
