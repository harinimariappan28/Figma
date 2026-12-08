# Ex09 Event Registration Web Application
## Date:

## AIM:
To design, develop and deploy a web application for event registration.

## DESIGN STEPS:

### Step 1:
Create a new frame.

### Step 2:
Select any one preset size of your choice.

### Step 3:
Select the shapes you need.

### Step 4:
Import images as needed.

### Step 5:
Create pages based on your need and link them.

### Step 6:

Validate the HTML and CSS code.

### Step 6:

Publish the website in the given URL.

## DESIGN TOOL:
Figma

## CODE:

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Christmas Events - Registration</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    background: #1e1e1e;
    font-family: Georgia, serif;
    color: white;
    padding: 35px;
}

.container {
    display: flex;
    justify-content: center;
    align-items: flex-start;
    flex-wrap: wrap;
    gap: 35px;
}

/* COMMON POSTER DESIGN */

.poster {
    width: 235px;
    height: 420px;
    position: relative;
    overflow: hidden;
    background-color: #500608;
    padding: 20px;
    box-shadow: 0 5px 20px #000;
}

/* CHRISTMAS DECORATIONS */

.poster::before {
    content: "✦     ✧       ✦       ✧";
    position: absolute;
    top: 15px;
    left: 10px;
    color: #e8c98a;
    font-size: 17px;
    letter-spacing: 12px;
    opacity: .8;
}

.poster::after {
    content: "✧       ✦       ✧";
    position: absolute;
    bottom: 15px;
    right: 5px;
    color: #e8c98a;
    font-size: 17px;
    letter-spacing: 10px;
    opacity: .8;
}

/* POSTER 1 */

.poster-one {
    background: linear-gradient(150deg, #760b10, #3d0004);
}

.college-header {
    background: #b56b6d;
    color: #65090d;
    margin: -20px -20px 35px;
    padding: 16px 8px;
    font-family: Arial, sans-serif;
    font-size: 10px;
    font-weight: bold;
    text-align: center;
}

.college-header span {
    display: block;
    font-size: 8px;
    margin-top: 5px;
}

h1 {
    text-align: center;
    font-size: 25px;
    color: #f6d5bd;
    line-height: 1.3;
    margin-bottom: 35px;
}

.register-circle {
    width: 125px;
    height: 125px;
    background: #d7a6a1;
    color: white;
    border-radius: 50%;
    display: flex;
    justify-content: center;
    align-items: center;
    text-align: center;
    font-size: 19px;
    font-weight: bold;
    border: 5px solid #edc5b9;
    cursor: pointer;
    position: relative;
    z-index: 2;
    transition: .3s;
}

.register-circle:hover {
    transform: scale(1.08);
    background: #f0c4b9;
    color: #60070b;
}

.tree {
    position: absolute;
    right: -15px;
    bottom: 0;
    font-size: 135px;
    z-index: 1;
}

/* POSTER 2 */

.poster-two {
    background:
    radial-gradient(circle at 20% 20%, #b28a42 1px, transparent 3px),
    radial-gradient(circle at 80% 60%, #d1a65a 1px, transparent 3px),
    linear-gradient(120deg, #1b190c, #57100d, #18180e);
    display: flex;
    align-items: center;
    justify-content: center;
}

.events-box {
    border: 4px double #d5a65f;
    background: rgba(70, 0, 0, .88);
    width: 100%;
    padding: 18px 12px;
    position: relative;
    z-index: 2;
}

.events-box h2 {
    font-size: 21px;
    margin-bottom: 20px;
    font-style: italic;
}

.events-box ul {
    list-style: disc;
    padding-left: 18px;
    font-size: 19px;
    font-weight: bold;
    line-height: 1.5;
}

.events-box p {
    font-family: Arial, sans-serif;
    font-size: 14px;
    line-height: 1.5;
    margin-top: 35px;
}

/* POSTER 3 */

.poster-three {
    background:
    radial-gradient(circle at 20% 30%, #a84c53 1px, transparent 3px),
    radial-gradient(circle at 80% 70%, #a84c53 1px, transparent 3px),
    linear-gradient(135deg, #640c25, #340018);
}

.poster-three h2 {
    text-align: center;
    font-size: 22px;
    color: #f6d9cf;
    margin: 12px 0 35px;
}

form {
    position: relative;
    z-index: 2;
}

form label {
    display: block;
    background: #e5dada;
    color: #7e171b;
    font-size: 16px;
    font-weight: bold;
    padding: 8px;
    margin-bottom: 5px;
    margin-top: 15px;
}

form input {
    width: 100%;
    padding: 9px;
    border: none;
    outline: none;
    font-size: 13px;
    background: white;
    color: #333;
}

.submit-btn {
    width: 100%;
    padding: 12px;
    margin-top: 22px;
    border: 1px solid #e6c18a;
    background: #e6c18a;
    color: #56070d;
    font-weight: bold;
    font-size: 15px;
    cursor: pointer;
}

.submit-btn:hover {
    background: #fff0d0;
}

/* POSTER 4 */

.poster-four {
    background:
    radial-gradient(ellipse at center, #76120f, #3c0508);
    display: flex;
    align-items: center;
    justify-content: center;
}

.thank-card {
    background: #f4e5c8;
    color: #9d2924;
    text-align: center;
    padding: 40px 15px;
    width: 90%;
    border: 5px double #d4bd91;
    position: relative;
    z-index: 2;
}

.thank-card .small {
    font-family: Arial, sans-serif;
    font-size: 13px;
    margin-bottom: 20px;
}

.thank-card h2 {
    font-size: 25px;
    line-height: 1.3;
}

.thank-card .star {
    font-size: 30px;
    margin-bottom: 12px;
}

@media(max-width: 600px) {
    body {
        padding: 20px 10px;
    }

    .container {
        gap: 25px;
    }

    .poster {
        width: min(85vw, 300px);
        height: auto;
        aspect-ratio: 235 / 420;
    }
}
</style>
</head>

<body>

<div class="container">

    <!-- POSTER 1 -->

    <section class="poster poster-one">

        <div class="college-header">
            SRI SAI ENGINEERING COLLEGE
            <span>AFFILIATED TO ANNA UNIVERSITY</span>
        </div>

        <h1>CHRISTMAS EVENTS</h1>

        <button class="register-circle"
        onclick="document.getElementById('registration').scrollIntoView({behavior:'smooth'})">
            REGISTER<br>NOW!
        </button>

        <div class="tree">🎄</div>

    </section>


    <!-- POSTER 2 -->

    <section class="poster poster-two">

        <div class="events-box">

            <h2>EVENTS:</h2>

            <ul>
                <li>DANCE</li>
                <li>DJ</li>
                <li>TALENT SHOW</li>
                <li>STALLS</li>
                <li>GAMES</li>
            </ul>

            <p>
                "REGISTER NOW AND ENJOY
                WITH YOUR FRIENDS"
            </p>

        </div>

    </section>


    <!-- POSTER 3 -->

    <section class="poster poster-three" id="registration">

        <h2>REGISTRATION FORM:</h2>

        <form id="myForm">

            <label>NAME:</label>
            <input type="text" placeholder="Enter your name" required>

            <label>DEPT:</label>
            <input type="text" placeholder="Enter department" required>

            <label>REG NO:</label>
            <input type="text" placeholder="Registration number" required>

            <label>EMAIL:</label>
            <input type="email" placeholder="Enter email" required>

            <label>MOBILE NO:</label>
            <input type="tel"
            pattern="[0-9]{10}"
            maxlength="10"
            placeholder="10 digit mobile number"
            required>

            <button class="submit-btn" type="submit">
                REGISTER
            </button>

        </form>

    </section>


    <!-- POSTER 4 -->

    <section class="poster poster-four" id="success">

        <div class="thank-card">

            <div class="star">✦ ✧ ✦</div>

            <p class="small" id="success-message">
                REGISTERED SUCCESSFULLY!
            </p>

            <h2>
                THANK<br>YOU!
            </h2>

        </div>

    </section>

</div>


<script>

document.getElementById("myForm").addEventListener("submit",
function(event) {

    event.preventDefault();

    document.getElementById("success").scrollIntoView({
        behavior: "smooth"
    });

    document.getElementById("success-message").innerText =
    "REGISTERED SUCCESSFULLY!";

});

</script>

</body>
</html>



## OUTPUT:
<img width="1700" height="1065" alt="Screenshot 2026-12-08 152309" src="https://github.com/user-attachments/assets/2c3bd245-e5f8-405f-97a3-f04a635e2198" />


## RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
