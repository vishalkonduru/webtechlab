# Experiment 11
## Aim
To create a webpage using frames in XHTML.  

## Procedure
- Create three HTML files: left.html, right.html, and index.html.
- Type the XHTML code for each file.
- Save all the files in the same folder.
- Open index.html in a web browser.
- Verify the output.

## Program (Source Code)
### index.html
```html
<!DOCTYPE html >
<html >
<head>
    <title>Frames Example</title>
</head>
<frameset cols="30%,70%">
    <frame src="left.html" />
    <frame src="right.html" />
</frameset>
</html>
```

### left.html
```html
<html >
<body>
<h3>Menu</h3>
<ul>
    <li>Home</li>
    <li>About</li>
    <li>Contact</li>
</ul>
</body>
</html>
```

### right.html
```html
<html >
<body>
<h2>Welcome</h2>
<p>This is the main content area.</p>
</body>
</html>
```
