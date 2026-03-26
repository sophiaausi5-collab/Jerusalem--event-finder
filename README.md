
<!DOCTYPE html>
<html>
<head>
    <title>Jerusalem School Event Finder</title>
    <style>
        body {
            font-family: Arial;
            background: #eef2f7;
            text-align: center;
        }

        h1 {
            color: #2c3e50;
        }

        input, button {
            padding: 10px;
            margin: 5px;
            border-radius: 8px;
            border: 1px solid #ccc;
        }

        button {
            cursor: pointer;
            background: #3498db;
            color: white;
            border: none;
        }

        .event {
            background: white;
            margin: 10px auto;
            padding: 15px;
            border-radius: 10px;
            width: 80%;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        }

        #adminPanel {
            display: none;
        }
    </style>
</head>

<body>

<h1>🎓 Jerusalem School Event Finder</h1>

<!-- LOGIN -->
<h3>🔐 Login</h3>
<input type="text" id="username" placeholder="Username"><br>
<input type="password" id="password" placeholder="Password"><br>
<button onclick="login()">Login</button>

<hr>

<!-- ADD EVENT -->
<h3>➕ Add Event</h3>
<input type="text" id="eventName" placeholder="Event Name">
<input type="text" id="eventDate" placeholder="Date (e.g. 26/03)">
<input type="text" id="eventLocation" placeholder="Location">
<button onclick="addEvent()">Submit Event</button>

<hr>

<!-- EVENTS -->
<h3>📅 Events</h3>
<div id="events"></div>

<!-- ADMIN PANEL -->
<div id="adminPanel">
    <h2>🛠 Admin Panel</h2>
    <div id="pending"></div>
</div>

<script>
let isAdmin = false;

let events = [
    { name: "Football Day", date: "26/03", location: "School Field" },
    { name: "Prayers", date: "27/03", location: "Assembly Ground" },
    { name: "Opening Day", date: "08/04", location: "Main Hall" },
    { name: "Closing Day", date: "27/03", location: "School Compound" }
];

let pendingEvents = [];

// LOGIN
function login() {
    const username = document.getElementById("username").value;
    const password = document.getElementById("password").value;

    if (username === "admin" && password === "Karl666max") {
        isAdmin = true;
        document.getElementById("adminPanel").style.display = "block";
        alert("✅ Admin login successful");
        displayPending();
    } else {
        alert("❌ Wrong login details");
    }
}

// ADD EVENT (Student submits)
function addEvent() {
    const name = document.getElementById("eventName").value;
    const date = document.getElementById("eventDate").value;
    const location = document.getElementById("eventLocation").value;

    if (name && date && location) {
        pendingEvents.push({ name, date, location });
        alert("📩 Event submitted for approval");
        displayPending();
    } else {
        alert("⚠️ Fill all fields");
    }
}

// DISPLAY EVENTS
function displayEvents() {
    const container = document.getElementById("events");
    container.innerHTML = "";

    events.forEach(e => {
        container.innerHTML += `
            <div class="event">
                <h3>${e.name}</h3>
                <p>📅 ${e.date}</p>
                <p>📍 ${e.location}</p>
            </div>
        `;
    });
}

// DISPLAY PENDING (ADMIN)
function displayPending() {
    const container = document.getElementById("pending");
    container.innerHTML = "<h3>Pending Events</h3>";

    pendingEvents.forEach((e, index) => {
        container.innerHTML += `
            <div class="event">
                <h4>${e.name}</h4>
                <p>📅 ${e.date}</p>
                <p>📍 ${e.location}</p>
                <button onclick="approve(${index})">Approve</button>
                <button onclick="reject(${index})">Reject</button>
            </div>
        `;
    });
}

// APPROVE
function approve(index) {
    if (!isAdmin) return alert("Admin only!");

    events.push(pendingEvents[index]);
    pendingEvents.splice(index, 1);

    displayEvents();
    displayPending();
}

// REJECT
function reject(index) {
    if (!isAdmin) return alert("Admin only!");

    pendingEvents.splice(index, 1);
    displayPending();
}

// INIT
displayEvents();
</script>

</body>
</html>
