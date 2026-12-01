# Experiment 42
## Aim
To create an interactive webpage using JavaScript events.  

## Procedure
- Create a new HTML file.
- Type the HTML and JavaScript code.
- Save the file with the .html extension.
- Open the file in a web browser.
- Perform the events and verify the output.

## Program (Source Code)
### Source
```html
<!DOCTYPE html>
<html>
<head>
    <title>JavaScript Events</title>
</head>
<body>
<h2 id="msg">Welcome to Web Technology Lab</h2>
<button onclick="clickEvent()">
Click Me
</button>
<br><br>
<button onmouseover="mouseOverEvent()">
Move Mouse Here
</button>
<br><br>
<button onmouseout="mouseOutEvent()">
Move Mouse Away
</button>
<script>
function clickEvent()
{
    document.getElementById("msg").innerHTML =
    "Button Clicked!";
}
function mouseOverEvent()
{
    document.getElementById("msg").innerHTML =
    "Mouse is Over the Button!";
}
function mouseOutEvent()
{
    document.getElementById("msg").innerHTML =
    "Mouse Left the Button!";
}
</script>
</body>
</html>
```
