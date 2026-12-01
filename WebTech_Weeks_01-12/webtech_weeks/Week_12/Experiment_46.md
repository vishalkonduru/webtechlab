# Experiment 46
## Aim
To use JavaScript object methods and properties.  

## Procedure
- Create a new HTML file.
- Type the HTML and JavaScript code.
- Save the file with the .html extension.
- Open the file in a web browser.
- Verify the output.

## Program (Source Code)
### Source
```html
<!DOCTYPE html>
<html>
<head>
    <title>Object Methods</title>
</head>
<body>
<h2>Student Details</h2>
<script>
let student = {
    name: "Rahul",
    department: "CSE",
    display: function()
    {
        return "Name : " + this.name +
               "<br>Department : " + this.department;
    }
};
document.write(student.display());
</script>
</body>
</html>
```
