# Experiment 32
## Aim
To use XML for data representation in web pages.  

## Procedure
- Create an XML file named student.xml.
- Create an HTML file named index.html.
- Save both files in the same folder.
- Open the HTML file in a web browser.
- Verify the displayed data.

## Program (Source Code)
### student.xml
```html
<?xml version="1.0" encoding="UTF-8"?>
<?xml-stylesheet type="text/css" href="style1.css"?>
<employees>
    <employee>
        <id>101</id>
        <name>Rahul</name>
        <department>CSE</department>
        <salary>45000</salary>
    </employee>
    <employee>
        <id>102</id>
        <name>Anitha</name>
        <department>ECE</department>
        <salary>42000</salary>
    </employee>
    <employee>
        <id>103</id>
        <name>Rohan</name>
        <department>EEE</department>
        <salary>40000</salary>
    </employee>
</employees>
For the same above experiment
```

### style1.css
```html
employees{
    display:block;
    font-family:Arial;
    background-color:lightyellow;
    padding:20px;
}
employee{
    display:block;
    border:2px solid blue;
    background-color:white;
    padding:10px;
    margin:10px;
}
id,name,department,salary{
    display:block;
    padding:5px;
}
```
