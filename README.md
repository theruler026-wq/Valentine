<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Valentine 💖</title>
<style>
  body {
    margin: 0;
    height: 100vh;
    background: linear-gradient(135deg, #ff9a9e, #fad0c4);
    display: flex;
    justify-content: center;
    align-items: center;
    font-family: 'Poppins', sans-serif;
  }

  .card {
    background: white;
    padding: 30px;
    border-radius: 20px;
    text-align: center;
    box-shadow: 0 10px 30px rgba(0,0,0,0.2);
    max-width: 300px;
  }

  h1 {
    color: #ff4d6d;
  }

  .buttons {
    margin-top: 20px;
    position: relative;
  }

  button {
    padding: 10px 20px;
    border: none;
    border-radius: 20px;
    font-size: 16px;
    cursor: pointer;
  }

  #yes {
    background: #ff4d6d;
    color: white;
  }

  #no {
    background: #ccc;
    position: absolute;
  }
</style>
</head>
<body>

<div class="card">
  <h1>Will you be my Valentine? 💖</h1>
  <div class="buttons">
    <button id="yes" onclick="yesClicked()">Yes 💕</button>
    <button id="no" onmouseover="moveNo()">No 😢</button>
  </div>
</div>

<script>
  function yesClicked() {
    alert("Yayyy! 💘 You just made my day ❤️");
  }

  function moveNo() {
    const noBtn = document.getElementById("no");
    const x = Math.random() * 150;
    const y = Math.random() * 80;
    noBtn.style.left = x + "px";
    noBtn.style.top = y + "px";
  }
</script>

</body>
</html>
