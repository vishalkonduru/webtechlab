# Experiment 48
## Aim
To create a dynamic pop-up-based interaction using JavaScript.  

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
    <title>Dynamic Popup</title>
</head>
<body>
<h2>Student Registration</h2>
<button onclick="register()">
Register
</button>
<p id="msg"></p>
<script>
function register()
{
    let name = prompt("Enter your Name:");
    let age = prompt("Enter your Age:");
    let choice = confirm("Do you want to submit the details?");
    if(choice)
    {
        alert("Registration Successful!");
        document.getElementById("msg").innerHTML =
        "Name : " + name +
        "<br>Age : " + age;
    }
    else
    {
        alert("Registration Cancelled!");
        document.getElementById("msg").innerHTML =
        "No details submitted.";
    }
}
</script>
</body>
</html>
```
