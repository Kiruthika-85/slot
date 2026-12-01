# Ex03 Time Table
## Date:01-12-2026

## AIM
To write a html webpage page to display your slot timetable.

## ALGORITHM
### STEP 1
Create a Django-admin Interface.

### STEP 2
Create a static folder and inert HTML code.

### STEP 3
Create a simple table using ```<table>``` tag in html.

### STEP 4
Add header row using ```<th>``` tag.

### STEP 5
Add your timetable using ```<td>``` tag.

### STEP 6
Execute the program using runserver command.

## PROGRAM
```
<html>
    <head>
        <title>Time Table</title>
            <style>
        body {
            
            background-color: #f5f3ff;
            text-align: center;
        }

       

        table {
            width: 85%;
            height: 400px;
            margin: 30px auto;
            border-spacing: 8px;
        }

        th {
            background-color: #6c63a8;
            color: white;
            padding: 15px;
            border-radius: 12px;
            text-align: justify;
        }

        td {
            padding: 15px;
            background-color: white;
            border-radius: 12px;
            border: 1px solid #ddd;
            text-align: center;
        }

        .monday {
            background-color: #ffd6e7;
        }

        .tuesday {
            background-color: #d6eaff;
        }

        .wednesday {
            background-color: #d9f7d6;
        }

        .thursday {
            background-color: #fff0c2;
        }

        .friday {
            background-color: #e5d6ff;
        }

        .saturday {
            background-color: #ffdccc;
        }

        .sunday {
            background-color: #c9f4f0;
        }

        #WEB {
            background-color: rgb(222, 197, 246);
        }

        #CA {
            background-color: rgb(247, 194, 211);
        }

        #SE {
            background-color: rgb(250, 220, 196);
        }

        #MATHS {
            background-color: rgb(204, 234, 244);
        }

        #EMPD {
            background-color: rgb(198, 241, 198);
        }
        </style>
    </head>
    <body>
        <center>
    <img src="logo.png" height="135" width="900" hspace="315" alt="Saveetha college">
            <caption><h2 align="center">TIME TABLE - KIRUTHIKA A (26014363)</h2></caption>
        </center>
            <table>
        <tr>
            <th>Day</th>
            <th>08:00 AM - 09:30 AM</th>
            <th>09:45 AM - 11:15 AM</th>
            <th>11:30 AM - 01:15 PM</th>
            <th>01:30 PM - 02:45 PM</th>
            <th>03:00 PM - 04:30 PM</th>
        </tr>

        <tr>
            <td class="monday">Monday</td>
            <td>English</td>
            <td>Python</td>
            <td>Lunch and Mentor Meet</td>
            <td>Maths</td>
            <td>Web</td>
        </tr>

        <tr>
            <td class="tuesday">Tuesday</td>
            <td>EMPD</td>
            <td>Maths</td>
            <td>Lunch and Mentor Meet</td>
            <td>SE</td>
            <td>Free</td>
        </tr>

        <tr>
            <td class="wednesday">Wednesday</td>
            <td>English</td>
            <td>Free</td>
            <td>Lunch and Mentor Meet</td>
            <td>Free</td>
            <td>CA</td>
        </tr>

        <tr>
            <td class="thursday">Thursday</td>
            <td>Python</td>
            <td>EMPD</td>
            <td>Lunch and Mentor Meet</td>
            <td>Web</td>
            <td>Maths</td>
        </tr>

        <tr>
            <td class="friday">Friday</td>
            <td>EMPD</td>
            <td>Free</td>
            <td>Lunch and Mentor Meet</td>
            <td>CA</td>
            <td>SE</td>
        </tr>

        <tr>
            <td class="saturday">Saturday</td>
            <td>Python</td>
            <td>Carrer</td>
            <td>Lunch and Mentor Meet</td>
            <td>Web</td>
            <td>Free</td>
        </tr>


    </table>
    <table style="width: 70%; height: 400px; text-align: justify;">
        <tr>
            <td id="Web">19AI414</td>
            <td id="Web">Fundamentals of Web Application Development</td>
        </tr>
        <tr>
            <td id="CA">19CS305</td>
            <td id="CA">Computer Architecture</td>
        </tr>
        <tr>
            <td id="SE">19CS408</td>
            <td id="SE">Software Engineering</td>
        </tr>
        <tr>
            <td id="Maths">19MA201</td>
            <td id="Maths">Calculus and Matrix Algebra</td>
        </tr>
        <tr>
            <td id="EMPD">19AI303</td>
            <td id="EMPD">Engineering Mechanics and Product Development</td>
        </tr>
    </table>
    </body>
</html>
```

## OUTPUT
![alt text](timetable/slotapp/table/TimeTable.png)
![alt text](timetable/slotapp/table/TimeTable2.png)
## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
