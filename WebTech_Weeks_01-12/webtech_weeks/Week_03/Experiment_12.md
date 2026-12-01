# Experiment 12
## Aim
To design a multi-frame layout for a website using XHTML.  

## Procedure
- Create four HTML files: header.html, menu.html, content.html, and index.html.
- Type the XHTML code for each file.
- Save all the files in the same folder.
- Open index.html in a web browser.
- Verify the output.

## Program (Source Code)
### index.html
```html
<!DOCTYPE html>
<html >
<head>
    <title>Multi Frame Layout</title>
</head>
<frameset rows="20%,80%">
    <frame src="header.html" />
    <frameset cols="30%,70%">
        <frame src="menu.html" />
        <frame src="content.html" />
    </frameset>
</frameset></html>
```

### header.html
```html
<html >
<body>
<h1 align="center">My Website</h1>
</body></html>
```

### menu.html
```html
<html >
<body>
<h3>Menu</h3>
<ul>
    <li>Home</li>
    <li>Gallery</li>
    <li>Contact</li>
</ul>
</body></html>
```

### content.html
```html
<html >
<body>
<h2>Welcome</h2>
<p>Welcome to our website.</p>
</body></html>
```
