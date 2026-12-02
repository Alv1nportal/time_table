# Ex04 Time Table
# Date: 2/12/2026
# AIM
To write a html webpage page to display your slot timetable.

# ALGORITHM
## STEP 1
Create a Django-admin Interface.

## STEP 2
Create a static folder and inert HTML code.

## STEP 3
Create a simple table using `<table>` tag in html.

## STEP 4
Add header row using `<th>` tag.

## STEP 5
Add your timetable using `<td>` tag.

## STEP 6
Execute the program using runserver command.

# PROGRAM
~~~
<head>
    <style>
        h3
        {text-align: center;}
        table
        {margin: auto;
        border-collapse: collapse;
        }
        th
        {
            border: 4px solid black;
            width: 50px;
        }
        td{
            border: 4px solid;
            background-color: rgb(192, 255, 255);
        }
    </style>
</head>



<body>
    <img src="sec-logo.png" height="125px" style="padding: 15px;">
    <h3>SLOT TIMER TABLE - ALVIN GLADIOUS A (26000971)</h3>
    <table style="text-align: center; border: 4px solid; width: 1000px; height: 200px;">
        <tr style="background-color: rgb(255, 173, 50);">
            <th style="background-color: darkgreen;"><b>Day/Time</b></th>
            <th><b>Monday</b></th>
            <th><B>Tuesday</B></th>
            <th><b>Wednesday</b></th>
            <th><b>Thursday</b></th>
            <th><b>Friday</b></th>
            <th><b>Saturday</b></th>
        </tr>
        <tr>
            <td style="background-color: chartreuse;"><b>8.00-9.30</b></td>
            <td colspan="2" style="text-align: center;">FWAd</td>
            <td>Calculas</td>
            <td colspan="2" style="text-align: center;">Python</td>
            <td>Public speaking</td>
        </tr>
        <tr>
            <td style="background-color: chartreuse;"><b>9.45-11.15</b></td>
            <td>Python</td>
            <td>EDM</td>
            <td>NA</td>
            <td>Japanese</td>
            <td>NA</td>
            <td>CDS</td>
        </tr>
        <tr>
            <td style="background-color: chartreuse;"><b>11.30-12.45</b></td>
            <td colspan="6" style="background-color: darkgrey; text-align: center;" >BREAK</td>
        </tr>
        <tr>
            <td style="background-color: chartreuse;"><b>1.15-3.00<b></b></td>
            <td>Japanese</td>
            <td>Calculas</td>
            <td>Mentor meet</td>
            <td>Public speaking</td>
            <td>Na</td>
            <td>FWAd</td>
        </tr>
        <tr>
            <td style="background-color: chartreuse;"><B>3.15-4.30</B></td>
            <td colspan="3">NA</td>
            <td>EDM</td>
            <td colspan="2">NA</td>
        </tr>
    </table >
    <br>
    <table style="width: 1000px; text-align: center;">
        <tr style="background-color: aquamarine;">
            <th>SNO</th>
            <th>Subject Code</th>
            <th>Subject Name</th>
        </tr>
        <tr>
            <td>1</td>
            <td>19AI414</td>
            <td>Fundamental Of Web Applications and Developments (FWAD)</td>
        </tr>
        <tr>
            <td>2</td>
            <td>19GE624</td>
            <td>Japanese Language N5</td>
        </tr>
        <tr>
            <td>3</td>
            <td>19AI302</td>
            <td>Engineering Design and Modeling</td>
        </tr>
        <tr>
            <td>4</td>
            <td>19MA201</td>
            <td>Calculas and Matrix Algebra</td>
        </tr>
        <tr>
            <td>5</td>
            <td>19AI301</td>
            <td>Python Programming</td>
        </tr>
        <tr>
            <td>6</td>
            <td>19EY708</td>
            <td>Career Development Skills</td>
        </tr>
        <tr>
            <td>7</td>
            <td>19EN105</td>
            <td>Public speaking</td>
        </tr>
    </table>
</body>
~~~
# OUTPUT
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/4ef1c54f-9adf-4b0e-85f8-b028e58862d4" />

# RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
