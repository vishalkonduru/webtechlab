# Experiment 40
## Aim
To modify webpage content dynamically using JavaScript.  

## Procedure
- Create a new HTML file.
- Type the HTML and JavaScript code.
- Save the file with the .html extension.
- Open the file in a web browser.
- Click the button and verify the output.

## Program (Source Code)
### Source
```html
<!DOCTYPE html>
<html>
<head>
    <title>Dynamic Content</title>
</head>
<body>
<h2 id="text">Hello Student!</h2>
<button onclick="changeText()">
Change Text
</button>
<script>
function changeText()
{
    document.getElementById("text").innerHTML = "Welcome to Web Technology Lab!";
}
</script>
</body>
</html>
```
