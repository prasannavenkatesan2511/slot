# Ex04 Slot Time Table
## Date:

## AIM
To write a html webpage page to display your slot timetable.

## ALGORITHM
### STEP 1
Create a Django-admin Interface.

### STEP 2
Create an App inside the Django project.

### STEP 2
Create a static folder uder the created App and insert HTML code.

### STEP 3
Create a simple table using ```<table>``` tag in html with the relevant attributes.

### STEP 4
Add rows using ```<tr>``` tag.

### STEP 5
Add your course schedule using ```<td>``` tag.

### STEP 6
Execute the program using runserver command.

## PROGRAM
```
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Weekly Class Schedule</title>

<style>
    body {
        background-color: #101827;
        color: #e2e8f0;
        font-family: Arial, sans-serif;
        text-align: center;
        padding: 20px;
    }

    h2 {
        color: #22d3ee;
        margin-bottom: 25px;
    }

    .wrap {
        overflow-x: auto;
        margin-bottom: 30px;
    }

    table {
        margin: auto;
        border-collapse: collapse;
        min-width: 650px;
        border: 2px solid #22d3ee;
    }

    th, td {
        padding: 14px;
        border: 1px solid #334155;
    }

    th {
        background-color: #164e63;
        color: white;
    }

    td {
        background-color: #1e293b;
        color: #e2e8f0;
    }

    td.free {
        background-color: #14532d;
        color: #bbf7d0;
    }

    td.lunch {
        background-color: #854d0e;
        color: #fef08a;
        font-weight: bold;
    }

    .subjects td {
        background-color: #1e293b;
    }

    .subjects th {
        background-color: #0e7490;
    }

    tr:hover td {
        background-color: #334155;
    }
</style>
</head>

<body>

<h2>WEEKLY CLASS SCHEDULE - PRASANNA VENKATESAN R</h2>

<div class="wrap">
<table>
    <tr>
        <th>DAY</th>
        <th>8-10 AM</th>
        <th>10-12 PM</th>
        <th>12-1 PM</th>
        <th>1-3 PM</th>
        <th>3-5 PM</th>
    </tr>

    <tr>
        <th>MONDAY</th>
        <td class="free">FREE PERIOD</td>
        <td>WEB TECHNOLOGY</td>
        <td class="lunch" rowspan="6">
            L<br>U<br>N<br>C<br>H
        </td>
        <td>PYTHON</td>
        <td class="free">FREE PERIOD</td>
    </tr>

    <tr>
        <th>TUESDAY</th>
        <td class="free">FREE PERIOD</td>
        <td>STATISTICS</td>
        <td>ENGLISH</td>
        <td class="free">FREE PERIOD</td>
    </tr>

    <tr>
        <th>WEDNESDAY</th>
        <td class="free">FREE PERIOD</td>
        <td class="free">FREE PERIOD</td>
        <td>MENTORING</td>
        <td class="free">FREE PERIOD</td>
    </tr>

    <tr>
        <th>THURSDAY</th>
        <td>MACHINE LEARNING</td>
        <td>STATISTICS</td>
        <td>ENGLISH</td>
        <td class="free">FREE PERIOD</td>
    </tr>

    <tr>
        <th>FRIDAY</th>
        <td>MACHINE LEARNING</td>
        <td>PYTHON</td>
        <td>C PROGRAMMING</td>
        <td class="free">FREE PERIOD</td>
    </tr>

    <tr>
        <th>SATURDAY</th>
        <td>STATISTICS</td>
        <td>C PROGRAMMING</td>
        <td class="free">FREE PERIOD</td>
        <td>WEB TECHNOLOGY</td>
    </tr>
</table>
</div>

<div class="wrap">
<table class="subjects">
    <tr>
        <th>S.NO</th>
        <th>COURSE CODE</th>
        <th>COURSE TITLE</th>
    </tr>

    <tr>
        <th>1</th>
        <td>CS101</td>
        <td>PYTHON PROGRAMMING</td>
    </tr>

    <tr>
        <th>2</th>
        <td>EN102</td>
        <td>COMMUNICATION SKILLS</td>
    </tr>

    <tr>
        <th>3</th>
        <td>ML103</td>
        <td>INTRODUCTION TO MACHINE LEARNING</td>
    </tr>

    <tr>
        <th>4</th>
        <td>CS104</td>
        <td>FUNDAMENTALS OF C PROGRAMMING</td>
    </tr>

    <tr>
        <th>5</th>
        <td>MA105</td>
        <td>STATISTICS AND NUMERICAL METHODS</td>
    </tr>

    <tr>
        <th>6</th>
        <td>WD106</td>
        <td>WEB APPLICATION DEVELOPMENT</td>
    </tr>
</table>
</div>

</body>
</html>

```


## OUTPUT
<img width="1920" height="1080" alt="Screenshot (65)" src="https://github.com/user-attachments/assets/136ddd0e-2967-41de-b776-abfc408d7047" />



## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
