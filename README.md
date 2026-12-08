
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Analog and Digital Clock</title>

<style>

/* Basic Page Styling */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    min-height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    font-family: Arial, sans-serif;
    background: linear-gradient(135deg, #141e30, #243b55);
    color: white;
}

/* Main Container */
.container {
    width: 90%;
    max-width: 450px;
    padding: 30px;
    text-align: center;
    background: rgba(255,255,255,0.08);
    border-radius: 25px;
    box-shadow: 0 10px 30px rgba(0,0,0,0.4);
}

h1 {
    color: #00eaff;
    margin-bottom: 25px;
    font-size: 25px;
}

/* Analog Clock */
.clock {
    width: 250px;
    height: 250px;
    border: 8px solid #00eaff;
    border-radius: 50%;
    margin: auto;
    position: relative;
    background: #172b45;
    box-shadow: 0 0 25px rgba(0,234,255,0.3);
}

/* Clock Center */
.center {
    width: 14px;
    height: 14px;
    background: white;
    border-radius: 50%;
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    z-index: 10;
}

/* Clock Numbers */
.number {
    position: absolute;
    font-size: 20px;
    font-weight: bold;
    color: white;
    transform: translate(-50%, -50%);
}

/* Clock Hands */
.hand {
    position: absolute;
    bottom: 50%;
    left: 50%;
    transform-origin: bottom center;
    border-radius: 10px;
}

.hour {
    width: 6px;
    height: 65px;
    background: white;
}

.minute {
    width: 4px;
    height: 90px;
    background: #00eaff;
}

.second {
    width: 2px;
    height: 100px;
    background: red;
}

/* Digital Clock */
.digital-clock {
    margin-top: 30px;
}

#time {
    font-size: 38px;
    font-weight: bold;
    color: #00eaff;
    letter-spacing: 2px;
}

#date {
    margin-top: 10px;
    font-size: 17px;
    color: #ddd;
}

/* Button */
button {
    margin-top: 20px;
    padding: 12px 20px;
    border: none;
    border-radius: 20px;
    background: #00eaff;
    color: #141e30;
    font-weight: bold;
    cursor: pointer;
}

button:hover {
    background: white;
}

/* Responsive Design */
@media(max-width: 400px) {
    .container {
        padding: 20px;
    }

    .clock {
        width: 220px;
        height: 220px;
    }

    #time {
        font-size: 29px;
    }
}

</style>
</head>

<body>

<div class="container">

    <h1>Analog & Digital Clock</h1>

    <!-- Analog Clock -->
    <div class="clock" id="analogClock">

        <!-- Clock Numbers -->
        <div class="number" style="top:10%; left:50%;">12</div>
        <div class="number" style="top:50%; left:90%;">3</div>
        <div class="number" style="top:90%; left:50%;">6</div>
        <div class="number" style="top:50%; left:10%;">9</div>

        <!-- Clock Hands -->
        <div class="hand hour" id="hourHand"></div>
        <div class="hand minute" id="minuteHand"></div>
        <div class="hand second" id="secondHand"></div>

        <!-- Center Point -->
        <div class="center"></div>

    </div>

    <!-- Digital Clock -->
    <div class="digital-clock">

        <div id="time">00:00:00 AM</div>

        <div id="date">Loading Date...</div>

    </div>

    <!-- Format Button -->
    <button onclick="changeFormat()">
        Change 12/24 Hour Format
    </button>

</div>

<script>

// Clock Format
let is24Hour = false;

// Update Clock Function
function updateClock() {

    let now = new Date();

    let hours = now.getHours();
    let minutes = now.getMinutes();
    let seconds = now.getSeconds();

    // Calculate Analog Clock Angles

    let hourAngle = (hours % 12) * 30 +
                    minutes * 0.5;

    let minuteAngle = minutes * 6 +
                      seconds * 0.1;

    let secondAngle = seconds * 6;

    // Rotate Clock Hands

    document.getElementById("hourHand")
        .style.transform =
        `translateX(-50%) rotate(${hourAngle}deg)`;

    document.getElementById("minuteHand")
        .style.transform =
        `translateX(-50%) rotate(${minuteAngle}deg)`;

    document.getElementById("secondHand")
        .style.transform =
        `translateX(-50%) rotate(${secondAngle}deg)`;

    // Digital Clock

    let displayHours = hours;
    let ampm = hours >= 12 ? "PM" : "AM";

    if (is24Hour) {
        displayHours = String(hours).padStart(2, "0");
    } else {
        displayHours = hours % 12 || 12;
        displayHours = String(displayHours).padStart(2, "0");
    }

    let displayMinutes =
        String(minutes).padStart(2, "0");

    let displaySeconds =
        String(seconds).padStart(2, "0");

    let digitalTime =
        displayHours + ":" +
        displayMinutes + ":" +
        displaySeconds;

    if (!is24Hour) {
        digitalTime += " " + ampm;
    }

    document.getElementById("time").innerHTML =
        digitalTime;

    // Display Date

    let options = {
        weekday: "long",
        year: "numeric",
        month: "long",
        day: "numeric"
    };

    document.getElementById("date").innerHTML =
        now.toLocaleDateString("en-US", options);

}

// Change 12/24 Hour Format
function changeFormat() {

    is24Hour = !is24Hour;

    updateClock();

}

// Update Every Second
setInterval(updateClock, 1000);

// Initial Clock Display
updateClock();

</script>

</body>
</html>
