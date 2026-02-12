<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Valentine</title>
<style>
  body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: #f6f6f6;
  }

  .overlay {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: rgba(0,0,0,0.3);
    display: flex;
    align-items: center;
    justify-content: center;
  }

  .dialog {
    background: white;
    width: 320px;
    padding: 20px;
    border-radius: 6px;
    box-shadow: 0 4px 12px rgba(0,0,0,0.25);
    text-align: center;
  }

  .dialog input {
    width: 90%;
    padding: 6px;
    margin-top: 10px;
  }

  .buttons {
    margin-top: 15px;
  }

  button {
    padding: 6px 14px;
    margin: 5px;
    cursor: pointer;
  }
</style>
</head>
<body>

<div id="app"></div>

<script>
  const app = document.getElementById("app");

  function showDialog(content) {
    app.innerHTML = `
      <div class="overlay">
        <div class="dialog">
          ${content}
        </div>
      </div>
    `;
  }

  // STEP 1: Name input (showInputDialog)
  showDialog(`
    <p>Hey please enter your name</p>
    <input id="nameInput">
    <div class="buttons">
      <button onclick="submitName()">OK</button>
    </div>
  `);

  function submitName() {
    const name = document.getElementById("nameInput").value;

    // STEP 2: Message dialog with "Thank you 💖"
    showDialog(`
      <p>Hi ${name}, happy Valentine's Day 💖</p>
      <div class="buttons">
        <button onclick="askPlan()">Thank you 💖</button>
      </div>
    `);
  }

  function askPlan() {
    // STEP 3: Confirm dialog
    showDialog(`
      <p>Got anything planned?</p>
      <div class="buttons">
        <button onclick="yesPlan()">Yes</button>
        <button onclick="noPlan()">No</button>
      </div>
    `);
  }

  function yesPlan() {
    // YES_OPTION
    showDialog(`
      <p>Wow congratulations — that is equivalent to having a unicorn 🦄</p>
      <div class="buttons">
        <button onclick="closeApp()">OK</button>
      </div>
    `);
  }

  function noPlan() {
    // NO_OPTION
    showDialog(`
      <p>Oh SAME! But all of me loves all of you and that's what matters 🙂</p>
      <div class="buttons">
        <button onclick="closeApp()">OK</button>
      </div>
    `);
  }

  function closeApp() {
    app.innerHTML = "";
  }
</script>

</body>
</html>
