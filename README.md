# EX-04 Slot Time Table using CSS and HTML

## AIM
To write an HTML webpage to display your slot timetable.

## ALGORITHM
* **STEP 1:** Create a Django-admin Interface.
* **STEP 2:** Create an App inside the Django project.
* **STEP 3:** Create a `static` folder under the created App and insert HTML and CSS code.
* **STEP 4:** Create a simple table using `<table>` tag in HTML with the relevant attributes.
* **STEP 5:** Add rows using table row `<tr>` tag.
* **STEP 6:** Add your course schedule using table tags (`<th>` and `<td>`).
* **STEP 7:** Execute the program using `runserver` command.

## PROGRAM

### `timetable/templates/timetable/index.html`
```html
{% load static %}
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Slot Time Table</title>
    <link rel="stylesheet" href="{% static 'timetable/style.css' %}">
</head>
<body>

    <h2>SLOT TIME TABLE - STUDENT NAME (REG NO: 212224000000)</h2>

    <!-- Timetable Grid -->
    <table>
        <tr>
            <th>Day / Time</th>
            <th>8:00 - 10:00</th>
            <th>10:00 - 12:00</th>
            <th>12:00 - 1:00</th>
            <th>1:00 - 3:00</th>
            <th>3:00 - 5:00</th>
        </tr>
        <tr>
            <td class="day">MONDAY</td>
            <td class="free">FREE SLOT</td>
            <td>19AI414 (FWAD)</td>
            <td rowspan="6" class="lunch">L<br>U<br>N<br>C<br>H</td>
            <td>19AI301 (PYTHON)</td>
            <td class="free">FREE SLOT</td>
        </tr>
        <tr>
            <td class="day">TUESDAY</td>
            <td>19CS404 (DBMS)</td>
            <td class="free">FREE SLOT</td>
            <td>19MA201 (MATHS)</td>
            <td>19AI414 (FWAD)</td>
        </tr>
        <tr>
            <td class="day">WEDNESDAY</td>
            <td>19AI301 (PYTHON)</td>
            <td>19CS404 (DBMS)</td>
            <td>MENTOR MEET</td>
            <td class="free">FREE SLOT</td>
        </tr>
        <tr>
            <td class="day">THURSDAY</td>
            <td class="free">FREE SLOT</td>
            <td>19MA201 (MATHS)</td>
            <td>19AI414 (FWAD)</td>
            <td>19CS404 (DBMS)</td>
        </tr>
        <tr>
            <td class="day">FRIDAY</td>
            <td>19MA201 (MATHS)</td>
            <td>19AI301 (PYTHON)</td>
            <td class="free">FREE SLOT</td>
            <td class="free">FREE SLOT</td>
        </tr>
        <tr>
            <td class="day">SATURDAY</td>
            <td>19CS404 (DBMS)</td>
            <td class="free">FREE SLOT</td>
            <td>19AI301 (PYTHON)</td>
            <td class="free">FREE SLOT</td>
        </tr>
    </table>

    <!-- Course Reference Table -->
    <table>
        <tr>
            <th>S.No</th>
            <th>Course Code</th>
            <th>Course Name</th>
        </tr>
        <tr>
            <td>1</td>
            <td>19AI414</td>
            <td>Fundamentals of Web Application Development</td>
        </tr>
        <tr>
            <td>2</td>
            <td>19AI301</td>
            <td>Python Programming</td>
        </tr>
        <tr>
            <td>3</td>
            <td>19CS404</td>
            <td>Database Management Systems</td>
        </tr>
        <tr>
            <td>4</td>
            <td>19MA201</td>
            <td>Calculus and Matrix Algebra</td>
        </tr>
    </table>

</body>
</html>
```

### `timetable/static/timetable/style.css`
```css
body {
    font-family: Arial, sans-serif;
    background-color: #f9f9f9;
    text-align: center;
    margin: 20px;
}

h2 {
    color: #1a237e;
    margin-bottom: 15px;
}

table {
    width: 85%;
    margin: 0 auto 25px auto;
    border-collapse: collapse;
    background-color: #ffffff;
}

th, td {
    border: 2px solid #333333;
    padding: 10px;
    text-align: center;
}

th {
    background-color: #ffd54f;
    color: #000000;
}

.day {
    background-color: #81d4fa;
    font-weight: bold;
}

.lunch {
    background-color: #e0e0e0;
    font-weight: bold;
}

.free {
    background-color: #f1f8e9;
    color: #555555;
}
```

## OUTPUT
<img width="1910" height="882" alt="{045122DB-AEB4-4A29-AC29-17398CEA99C4}" src="https://github.com/user-attachments/assets/a1813335-ed59-4a9e-8a34-a782d244b86d" />


## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
