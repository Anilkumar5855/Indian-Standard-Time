
<html>
<head>
    <title>Digital Clock</title>

    <style>
        body {
            margin: 0;
            padding: 0;
            font-family: Arial, sans-serif;
            background: linear-gradient(135deg, #141e30, #243b55);
            height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            color: Lightgreen;
        }

        .clock-container {
            text-align: center;
            background: rgba(255,255,255,0.1);
            padding: 40px;
            border-radius: 20px;
            box-shadow: 0 0 20px black;
        }

        h1 {
            color: #00ffff;
            font-size: 30px;
        }

        #clock {
            font-size: 55px;
            font-weight: bold;
            color: #00ff99;
            margin: 20px 0;
        }

        #date {
            font-size: 20px;
            color: white;
        }
    </style>
</head>

<body>

    <div class="clock-container">

        <h1>Digital Clock</h1>

        <div id="clock">00:00:00</div>

        <div id="date"></div>

    </div>

    <script>
        function showTime() {

            let now = new Date();

            let hours = now.getHours();
            let minutes = now.getMinutes();
            let seconds = now.getSeconds();

            let ampm = hours >= 12 ? "PM" : "AM";

            hours = hours % 12;
            hours = hours ? hours : 12;

            hours = String(hours).padStart(2, "0");
            minutes = String(minutes).padStart(2, "0");
            seconds = String(seconds).padStart(2, "0");

            document.getElementById("clock").innerHTML =
                hours + ":" + minutes + ":" + seconds + " " + ampm;

            document.getElementById("date").innerHTML =
                now.toDateString();
        }

        setInterval(showTime, 1000);

        showTime();
    </script>

</body>
</html>

