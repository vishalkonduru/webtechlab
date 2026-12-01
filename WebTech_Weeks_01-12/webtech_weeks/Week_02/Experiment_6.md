# Experiment 6
## Aim
To create hyperlinks for navigation between multiple XHTML pages.  

## Procedure
- Create three XHTML files: index.html, about.html, and contact.html.
- Write the XHTML code for each webpage.
- Link the pages using the <a> (anchor) tag.
- Save all the files in the same folder.
- Open index.html in a web browser and verify the navigation between the pages.

## Program (Source Code)
### index.html
```html
<!DOCTYPE html>
<html>
<head>
    <title>Home Page</title>
</head>
<body>
<h1>Welcome to My Website</h1>
<p>Select a page:</p>
<ul>
    <li><a href="about.html">About Us</a></li>
    <li><a href="contact.html">Contact Us</a></li>
</ul>
</body>
</html>
```

### about.html
```html
<!DOCTYPE html>
<html>
<head>
    <title>About</title>
</head>
<body>
<h1>About Us</h1>
<p>This webpage provides information about our website.</p>
<p><a href="index.html">Back to Home</a></p>
</body>
</html>
```

### contact.html
```html
<!DOCTYPE html>
<html>
<head>
    <title>Contact</title>
</head>
<body>
<h1>Contact Us</h1>
<p>Email : info@example.com</p>
<p>Phone : +91 9876543210</p>
<p><a href="index.html">Back to Home</a></p>
</body>
</html>
```
