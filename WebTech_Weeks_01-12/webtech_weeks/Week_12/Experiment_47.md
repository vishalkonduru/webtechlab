# Experiment 47
## Aim
To implement alert() and prompt() methods using JavaScript.  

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
    <title>Alert and Prompt</title>
</head>
<body>
<h2>Student Details</h2>
<button onclick="showMessage()">
Start
</button>
<script>
function showMessage()
{
    alert("Welcome to Web Technology Lab!");
    let name = prompt("Enter your Name:");
    alert("Hello " + name);
    alert("Thank You!");
}
</script>
</body>
</html>
```
