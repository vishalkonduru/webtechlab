# Experiment 14
## Aim
To create an external stylesheet and apply it to multiple XHTML pages.  

## Procedure
- Create three files: style.css, page1.html, and page2.html.
- Write the CSS code in style.css.
- Link the stylesheet to both XHTML pages.
- Save all the files in the same folder.
- Open the webpages in a web browser and verify the output.

## Program (Source Code)
### style.css
```html
body{
    background-color: lightyellow;
    font-family: Arial;
}
h1{
    color: blue;
}
p{
    color: green;
}
```

### page1.html
```html
<!DOCTYPE html>
<html>
<head>
    <title>Page 1</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
<h1>Welcome</h1>
<p>This is Page 1.</p>
</body>
</html>
```

### page2.html
```html
<!DOCTYPE html>
<html>
<head>
    <title>Page 2</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
<h1>About Us</h1>
<p>This is Page 2.</p>
</body>
</html>
```
