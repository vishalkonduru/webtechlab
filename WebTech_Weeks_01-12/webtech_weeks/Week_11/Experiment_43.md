# Experiment 43
## Aim
To validate input fields using JavaScript.  

## Program (Source Code)
### Source
```html
<!DOCTYPE html>
<html>
<head>
    <title>Input Validation</title>
</head>
<body>
<h2>Student Login</h2>
Name:
<input type="text" id="name"><br><br>
Password:
<input type="password" id="password"><br><br>
<button onclick="validate()">Login</button>
<p id="msg"></p>
<script>
function validate()
{
    let name=document.getElementById("name").value;
    let password=document.getElementById("password").value;
    if(name=="" || password=="")
        document.getElementById("msg").innerHTML="Please fill all fields.";
    else
        document.getElementById("msg").innerHTML="Login Successful!";
}
</script>
</body>
</html>
```
