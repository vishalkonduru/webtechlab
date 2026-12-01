# Experiment 39
## Aim
To access HTML elements using the Document Object Model (DOM) in JavaScript.  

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
    <title>DOM Example</title>
</head>
<body>
<h2 id="msg">Welcome</h2>
<button onclick="showMessage()">
Click Here
</button>
<script>
function showMessage()
{
    document.getElementById("msg").innerHTML = "Welcome to JavaScript DOM!";
}
</script>
</body>
</html>
```
