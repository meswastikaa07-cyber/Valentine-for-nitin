# Valentine-for-nitin
Surprisee!!! 
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Kuchupuchu Baby ❤️</title>
  <style>
    body {
      background-color: #020617;
      color: #e5e7eb;
      font-family: "Courier New", monospace;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      height: 100vh;
      text-align: center;
    }

    h1 {
      color: #f43f5e;
      margin-bottom: 20px;
    }

    button {
      padding: 10px 20px;
      border-radius: 8px;
      border: none;
      background-color: #f43f5e;
      color: white;
      font-family: inherit;
      font-size: 16px;
      cursor: pointer;
      margin: 5px;
    }

    button:hover {
      background-color: #fb7185;
    }
  </style>
</head>
<body ondblclick="secretMessage()">

  <h1>💻 Valentine_For_Nitin.exe 💖</h1>

  <p>> User detected: Nitin (Kuchupuchu Baby) 😏</p>
  <p>> Initializing love module...</p>
  <p>> Debugging emotions... ✔ No bugs found</p>

  <button onclick="runLove()">Run Love Script</button>

  <div id="output" style="display:none; margin-top:20px;">
    <p>> ERROR 404: Other boys not found ❌</p>
    <p>> WARNING: Nitin is dangerously cute 💘</p>
    <p>> STATUS: Official Valentine ✔</p>
    <p>> License: Lifetime (non-transferable 😌)</p>
    <p>> Final Output: I LOVE YOU, KUCHUPUCHU BABY ❤️</p>

    <p>> Question: Will you be my Valentine?</p>
    <button onclick="yes()">YES 💖</button>
    <button id="no" onmouseover="moveNo()">NO 😒</button>
  </div>

  <script>
    function runLove() {
      document.getElementById("output").style.display = "block";
    }

    function yes() {
      alert("Approved 💘 Kuchupuchu Baby forever 😌❤️");
    }

    function moveNo() {
      const no = document.getElementById("no");
      no.style.position = "absolute";
      no.style.left = Math.random() * 80 + "vw";
      no.style.top = Math.random() * 80 + "vh";
    }

    function secretMessage() {
      alert("💌 Secret Message: Nitin, you’re my favorite human & my safest place 🫶");
    }

    console.log("👀 Hey Nitin, stalking the code?");
    console.log("Fun fact: You are the only variable my heart accepts ❤️");
  </script>

</body>
</html>
