# Experiment 10
## Aim
To design a registration form with validation requirements using XHTML.  

## Procedure
- Create a new XHTML file.
- Type the XHTML program using form elements.
- Add validation using the required attribute.
- Save the file with the .html extension.
- Open the file in a web browser and verify the validation.

## Program (Source Code)
### Source
```html
<!DOCTYPE html>
<html >
<head>
    <title>Registration Form</title>
</head>
<body>
<h1>Student Registration Form</h1>
<form>
Name :
<input type="text" name="name" required="required" />
<br /><br />
Email :
<input type="email" name="email" required="required" />
<br /><br />
Password :
<input type="password" name="password" required="required" />
<br /><br />
<input type="submit" value="Register" />
<input type="reset" value="Clear" />
</form>
</body>
</html>
```
