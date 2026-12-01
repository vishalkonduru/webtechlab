# Experiment 30
## Aim
To display XML data in a webpage.  

## Procedure
- Create an XML file named student.xml.
- Create an HTML file named index.html.
- Write the XML and HTML code.
- Save both files in the same folder.
- Open the HTML file in a web browser and verify the output.

## Program (Source Code)
### student.xml
```html
<?xml version="1.0" encoding="UTF-8"?>
<?xml-stylesheet type="text/css" href="style.css"?>
<students>
    <student>
        <name>Rahul</name>
        <rollno>101</rollno>
        <department>CSE</department>
    </student>
    <student>
        <name>Anitha</name>
        <rollno>102</rollno>
        <department>ECE</department>
    </student>
    <student>
        <name>Rohan</name>
        <rollno>103</rollno>
        <department>EEE</department>
    </student>
    <student>
        <name>Arjun</name>
        <rollno>105</rollno>
        <department>AIML</department>
    </student>
</students>
```

### style.css
```html
students{
    display:block;
    font-family:Arial;
    background-color:#f4f4f4;
    padding:15px;
}
student{
    display:block;
    border:2px solid blue;
    margin:10px;
    padding:10px;
    background-color:white;
}
name, rollno, department{
    display:block;
    margin:5px;
    font-size:18px;
}
```
