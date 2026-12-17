<!DOCTYPE html>
<html>
<head>
    <title>Student Database Management</title>
    <style>
        body {
            font-family: Arial;
            background: #f0f4f8;
            margin: 0;
            padding: 20px;
        }

        h1 {
            text-align: center;
            color: #243b64;
        }

        .container {
            max-width: 900px;
            margin: auto;
            background: white;
            padding: 25px;
            border-radius: 10px;
            box-shadow: 0 0 10px #ccc;
        }

        input {
            width: 95%;
            padding: 10px;
            margin: 8px 0;
            border: 1px solid #ccc;
            border-radius: 5px;
        }

        button {
            padding: 10px 18px;
            background: #2563eb;
            color: white;
            border: none;
            border-radius: 5px;
            cursor: pointer;
        }

        button:hover {
            background: #1d4ed8;
        }

        table {
            width: 100%;
            margin-top: 25px;
            border-collapse: collapse;
        }

        th, td {
            border: 1px solid #ddd;
            padding: 10px;
            text-align: center;
        }

        th {
            background: #243b64;
            color: white;
        }

        .delete {
            background: red;
        }

        .edit {
            background: green;
        }
    </style>
</head>

<body>

<h1>Student Data Management System</h1>

<div class="container">

    <h2>Student Registration</h2>

    <input type="text" id="name" placeholder="Enter the Student Name">
    <input type="text" id="roll" placeholder="Enter the Roll Number">
    <input type="text" id="dept" placeholder="Enter Department">
    <input type="email" id="email" placeholder="Enter Email">
    <input type="text" id="phone" placeholder="Enter Phone Number">

    <button onclick="addStudent()" id="addBtn">
        Add Student
    </button>

    <h2>Student Details</h2>

    <table>
        <thead>
            <tr>
                <th>Name</th>
                <th>Roll No</th>
                <th>Department</th>
                <th>Email</th>
                <th>Phone</th>
                <th>Action</th>
            </tr>
        </thead>

        <tbody id="studentList"></tbody>
    </table>

</div>

<script>
    let students = JSON.parse(
        localStorage.getItem("students") || "[]"
    );

    let editIndex = -1;

    function displayStudents() {
        let list = document.getElementById("studentList");
        list.innerHTML = "";

        students.forEach((s, index) => {
            list.innerHTML += `
                <tr>
                    <td>${s.name}</td>
                    <td>${s.roll}</td>
                    <td>${s.dept}</td>
                    <td>${s.email}</td>
                    <td>${s.phone}</td>
                    <td>
                        <button class="edit"
                        onclick="editStudent(${index})">
                        Edit</button>

                        <button class="delete"
                        onclick="deleteStudent(${index})">
                        Delete</button>
                    </td>
                </tr>
            `;
        });
    }

    function addStudent() {
        let name = document.getElementById("name").value.trim();
        let roll = document.getElementById("roll").value.trim();
        let dept = document.getElementById("dept").value.trim();
        let email = document.getElementById("email").value.trim();
        let phone = document.getElementById("phone").value.trim();

        if (!name || !roll || !dept || !email || !phone) {
            alert("Please fill all fields!");
            return;
        }

        let student = {name, roll, dept, email, phone};

        if (editIndex === -1) {
            students.push(student);
        } else {
            students[editIndex] = student;
            editIndex = -1;
            document.getElementById("addBtn").innerText = "Add Student";
        }

        localStorage.setItem("students", JSON.stringify(students));

        clearFields();
        displayStudents();
    }

    function editStudent(index) {
        let s = students[index];

        document.getElementById("name").value = s.name;
        document.getElementById("roll").value = s.roll;
        document.getElementById("dept").value = s.dept;
        document.getElementById("email").value = s.email;
        document.getElementById("phone").value = s.phone;

        editIndex = index;
        document.getElementById("addBtn").innerText = "Update Student";
    }

    function deleteStudent(index) {
        if (confirm("Are you sure you want to delete?")) {
            students.splice(index, 1);
            localStorage.setItem("students", JSON.stringify(students));
            displayStudents();
        }
    }

    function clearFields() {
        document.getElementById("name").value = "";
        document.getElementById("roll").value = "";
        document.getElementById("dept").value = "";
        document.getElementById("email").value = "";
        document.getElementById("phone").value = "";
    }

    displayStudents();
</script>

</body>
</html>
