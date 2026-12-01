# Experiment 44
## Aim
To create a complete form validation system using JavaScript.  

## Program (Source Code)
### Source
```html
<!DOCTYPE html>
<html>
<head>
    <title>Registration Form</title>
</head>
<body>
<h2>Student Registration</h2>
Name:
<input type="text" id="name"><br><br>
Email:
<input type="text" id="email"><br><br>
Mobile:
<input type="text" id="mobile"><br><br>
<button onclick="validateForm()">Register</button>
<p id="msg"></p>
<script>
function validateForm()
{
    let name=document.getElementById("name").value;
    let email=document.getElementById("email").value;
    let mobile=document.getElementById("mobile").value;
    if(name=="" || email=="" || mobile=="")
        document.getElementById("msg").innerHTML="Please fill all the fields.";
    else
        document.getElementById("msg").innerHTML="Registration Successful!";
}
</script>
</body>
</html>
```
