<!DOCTYPE html>
<html>
<head>
  <title>AI Travel Guide India</title>

  <style>
    body {
      margin: 0;
      font-family: Arial;
      background: #0f172a;
      color: white;
      text-align: center;
    }

    header {
      padding: 15px;
      background: #020617;
    }

    button {
      margin: 5px;
      padding: 10px;
      background: #22c55e;
      border: none;
      color: white;
      border-radius: 5px;
      cursor: pointer;
    }

    .section {
      display: none;
      padding: 20px;
    }

    .active {
      display: block;
    }

    .chat-box {
      height: 300px;
      overflow-y: auto;
      border: 1px solid #444;
      padding: 10px;
      margin: 10px auto;
      width: 80%;
      border-radius: 10px;
    }

    input {
      padding: 10px;
      width: 60%;
    }

    .card {
      background: #1e293b;
      padding: 15px;
      margin: 10px;
      border-radius: 10px;
      display: inline-block;
    }
  </style>

</head>
<body>

<header>
  <h1>🇮🇳 AI Travel Guide</h1>
  <button onclick="showSection('home')">Home</button>
  <button onclick="showSection('chat')">AI Assistant</button>
  <button onclick="showSection('explore')">Explore</button>
  <button onclick="upgrade()">Upgrade 🚀</button>
</header>

<!-- HOME -->
<div id="home" class="section active">
  <h2>Plan Your Trip with AI 🤖</h2>
  <p>Hotels, Food, Budget, Travel Plans — All in One</p>
</div>

<!-- CHAT -->
<div id="chat" class="section">
  <h3 id="planText"></h3>

  <div class="chat-box" id="chatBox"></div>

  <input type="text" id="userInput" placeholder="Ask about travel...">
  <button onclick="sendMessage()">Send</button>
</div>

<!-- EXPLORE -->
<div id="explore" class="section">
  <h2>Popular Places</h2>
  <div class="card">Goa 🏖️</div>
  <div class="card">Manali ❄️</div>
  <div class="card">Delhi 🏛️</div>
  <div class="card">Jaipur 🏰</div>
</div>

<script>
let plan = localStorage.getItem("plan") || "free";
let usage = parseInt(localStorage.getItem("usage")) || 0;

document.getElementById("planText").innerText = "Plan: " + plan.toUpperCase();

function showSection(id) {
  document.querySelectorAll(".section").forEach(s => s.classList.remove("active"));
  document.getElementById(id).classList.add("active");
}

function sendMessage() {
  let input = document.getElementById("userInput").value;
  let chatBox = document.getElementById("chatBox");

  chatBox.innerHTML += "<p><b>You:</b> " + input + "</p>";

  if (plan === "free" && usage >= 5) {
    chatBox.innerHTML += "<p style='color:red'>Limit reached! Upgrade 🚀</p>";
    return;
  }

  let reply = smartAI(input);
  chatBox.innerHTML += "<p><b>AI:</b> " + reply + "</p>";

  usage++;
  localStorage.setItem("usage", usage);
}

function smartAI(input) {
  input = input.toLowerCase();

  if (input.includes("goa")) {
    return "🏖️ Goa → ₹3000-₹8000/day | Beaches | Seafood 🍤";
  }
  if (input.includes("manali")) {
    return "❄️ Manali → ₹2000-₹6000/day | Snow | Mountains";
  }
  if (input.includes("delhi")) {
    return "🏛️ Delhi → ₹1500-₹5000/day | Food | History";
  }
  if (input.includes("jaipur")) {
    return "🏰 Jaipur → ₹2000-₹5000/day | Palaces";
  }

  return "Ask about any place in India 🇮🇳";
}

function upgrade() {
  localStorage.setItem("plan", "premium");
  alert("Premium Activated 🎉");
  location.reload();
}
</script>

</body>
</html>
