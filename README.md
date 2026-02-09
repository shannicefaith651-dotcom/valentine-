# valentine-<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Be My Valentine 💘</title>
  <style>
    body {
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      font-family: 'Arial', sans-serif;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      margin: 0;
      color: #fff;
      text-align: center;
    }

    .card {
      background: rgba(255, 255, 255, 0.15);
      padding: 40px;
      border-radius: 20px;
      box-shadow: 0 10px 30px rgba(0,0,0,0.2);
      max-width: 400px;
    }

    h1 {
      font-size: 2.2em;
      margin-bottom: 15px;
    }

    p {
      font-size: 1.1em;
      margin-bottom: 25px;
    }

    button {
      background: #ff4b5c;
      border: none;
      padding: 12px 25px;
      margin: 10px;
      border-radius: 25px;
      font-size: 1em;
      color: white;
      cursor: pointer;
      transition: transform 0.2s, background 0.2s;
    }

    button:hover {
      transform: scale(1.05);
      background: #ff2e44;
    }

    #response {
      margin-top: 20px;
      font-size: 1.3em;
      font-weight: bold;
    }
  </style>
</head>
<body>

  <div class="card">
    <h1>Hi my love 💕</h1>
    <p>
      I’m so excited to spend my very first Valentine’s Day with you.
      You make me incredibly happy, and I love you more than words can say.
    </p>

    <h2>Will you be my Valentine? 💌</h2>

    <button onclick="sayYes()">Yes 💖</button>
    <button onclick="sayYes()">Of course 🥰</button>

    <div id="response"></div>
  </div>

  <script>
    function sayYes() {
      document.getElementById("response").innerHTML =
        "YAY!! 💕 I can’t wait to spend Valentine’s Day with you 😘";
    }
  </script>

</body>
</html>
