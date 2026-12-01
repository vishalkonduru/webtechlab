# Experiment 13
## Aim
To apply inline and internal CSS styles to an XHTML webpage.  

## Procedure
- Create a new XHTML file.
- Type the XHTML program using inline and internal CSS.
- Save the file with the .html extension.
- Open the file in a web browser.
- Verify the output.

## Program (Source Code)
### Source
```html
<!DOCTYPE html>
<html><head>
    <title>Inline and Internal CSS</title>
    <style>
        h1 {
            color: blue;
            text-align: center;
        }
        p {
            color: green;
            font-size: 18px;
        }
    </style>
</head><body>
<h1>CSS Example</h1>
<p>This paragraph uses Internal CSS.</p>
<p style="color:red;">This paragraph uses Inline CSS.</p>
</body></html>
```
