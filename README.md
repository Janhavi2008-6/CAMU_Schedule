# Ex08 CAMU Schedule using Bootstrap
## Date:09/12/2026

## AIM:
To design a responsive and visually appealing CAMU Schedule using Bootstrap.

## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Add the Bootstrap CDN link inside the ```<head>``` section.

### Step 5:
Insert a table element with Bootstrap table classes.

### Step 6:
Construct the complete table.

### Step 7:
Add a header/footer displaying copyright information.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM :
```
<!DOCTYPE html>
<html>
<head>
    <title>SLOT TIME TABLE - R A JANHAVI</title>

    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
</head>

<body class="bg-light">

    <div class="bg-primary text-white text-center p-3">
        <h2>SLOT TIME TABLE</h2>
        <p>R A JANHAVI (26010800)</p>
    </div>

    <div class="container mt-4 text-center">

        <img src="c:\Users\acer\Pictures\Screenshots\Screenshot 2026-12-10 064323.png" class="img-fluid mb-3" width="400">

        <!-- Weekly Timetable -->
        <table class="table table-bordered table-striped table-hover">
            <caption class="fw-bold">Weekly Schedule</caption>

            <thead class="table-dark">
                <tr>
                    <th>Day/Time</th>
                    <th>Monday</th>
                    <th>Tuesday</th>
                    <th>Wednesday</th>
                    <th>Thursday</th>
                    <th>Friday</th>
                    <th>Saturday</th>
                </tr>
            </thead>

            <tbody>
                <tr class="table-warning">
                    <td>8-10</td>
                    <td>DE</td>
                    <td>FREE SLOT</td>
                    <td>STATS</td>
                    <td>PYTHON</td>
                    <td>PYTHON</td>
                    <td>STATS</td>
                </tr>

                <tr class="table-info">
                    <td>10-12</td>
                    <td>PYTHON</td>
                    <td>FREE SLOT</td>
                    <td>FREE SLOT</td>
                    <td>JAPANESE</td>
                    <td>FREE SLOT</td>
                    <td>DE</td>
                </tr>

                <tr class="table-danger text-center">
                    <td>12-1</td>
                    <td colspan="6"><b>LUNCH</b></td>
                </tr>

                <tr class="table-primary">
                    <td>1-3</td>
                    <td>JAPANESE</td>
                    <td>FWAD</td>
                    <td>FREE SLOT</td>
                    <td>FWAD</td>
                    <td>FREE SLOT</td>
                    <td>CDS</td>
                </tr>

                <tr class="table-warning">
                    <td>3-5</td>
                    <td>FREE SLOT</td>
                    <td>EDM</td>
                    <td>FWAD</td>
                    <td>FREE SLOT</td>
                    <td>FREE SLOT</td>
                    <td>EDM</td>
                </tr>
            </tbody>
        </table>

        <!-- Subjects Table -->
        <h3 class="mt-4">Subjects</h3>

        <table class="table table-bordered mt-4">

            <thead class="table-secondary">
                <tr>
                    <th>S. No.</th>
                    <th>Subject Code</th>
                    <th>Subject Name</th>
                </tr>
            </thead>

            <tbody>
                <tr>
                    <td>1.</td>
                    <td>19AI414</td>
                    <td>Fundamentals of Web Application Development (FWAD)</td>
                </tr>

                <tr>
                    <td>2.</td>
                    <td>19GE624</td>
                    <td>Japanese Language N5 Basic (JAPANESE)</td>
                </tr>

                <tr>
                    <td>3.</td>
                    <td>19AI302</td>
                    <td>Engineering Design And Modelling (EDM)</td>
                </tr>

                <tr>
                    <td>4.</td>
                    <td>19AI301</td>
                    <td>Python Programming (PYTHON)</td>
                </tr>

                <tr>
                    <td>5.</td>
                    <td>19MA211</td>
                    <td>Statistics and Numerical Methods (STATS)</td>
                </tr>

                <tr>
                    <td>6.</td>
                    <td>19EE404</td>
                    <td>Digital Electronics (DE)</td>
                </tr>

                <tr>
                    <td>7.</td>
                    <td>19EY708</td>
                    <td>Career Development Skills (CD)</td>
                </tr>
            </tbody>

        </table>

    </div>

    <div class="bg-dark text-white text-center p-2 mt-4">
        <p>© 2026 Designed by R A JANHAVI</p>
    </div>

</body>
</html>
```

## OUTPUT:
![alt text](<Screenshot 2026-12-10 064605.png>)
![alt text](<Screenshot 2026-12-10 064631.png>)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
