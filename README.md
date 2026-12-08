8
<!DOCTYPE html>
<html>
<head>
    <title>Student Registration Form</title>

    <style>
        body {
            font-family: Arial;
            background-color: lightblue;
        }

        .container {
            width: 350px;
            margin: 30px auto;
            background: white;
            padding: 20px;
            border-radius: 10px;
        }

        h2 {
            text-align: center;
            color: blue;
        }

        input, select, textarea {
            width: 100%;
            padding: 8px;
            margin: 8px 0;
            box-sizing: border-box;
        }

        button {
            width: 100%;
            padding: 10px;
            background: blue;
            color: white;
            border: none;
            cursor: pointer;
        }

        button:hover {
            background: green;
        }
    </style>
</head>

<body>

<div class="container">

    <h2>Student Registration</h2>

    <form onsubmit="registerStudent(event)">

        <label>Student Name:</label>
        <input type="text" id="name"
        placeholder="Enter your name" required>

        <label>Email:</label>
        <input type="email" id="email"
        placeholder="Enter your email" required>

        <label>Password:</label>
        <input type="password" id="password"
        placeholder="Enter password" required>

        <label>Phone Number:</label>
        <input type="tel" id="phone"
        placeholder="Enter phone number" required>

        <label>Date of Birth:</label>
        <input type="date" id="dob" required>

        <label>Gender:</label>
        <select id="gender" required>
            <option value="">Select Gender</option>
            <option>Male</option>
            <option>Female</option>
            <option>Other</option>
        </select>

        <label>Course:</label>
        <select id="course" required>
            <option value="">Select Course</option>
            <option>BCA</option>
            <option>B.Sc</option>
            <option>B.Com</option>
            <option>BA</option>
            <option>B.Tech</option>
        </select>

        <label>Address:</label>
        <textarea id="address"
        placeholder="Enter your address" required></textarea>

        <button type="submit">Register</button>

    </form>

    <p id="result"></p>

</div>

<script>
function registerStudent(event) {
    event.preventDefault();

    let name = document.getElementById("name").value;
    let course = document.getElementById("course").value;

    document.getElementById("result").innerHTML =
        "Registration Successful!<br>" +
        "Welcome " + name + "<br>" +
        "Course: " + course;

}
</script>

</body>
</html>
