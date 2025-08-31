<!DOCTYPE html>
<html>
<head>
  <title>Banking Demo</title>
  <style>
    body { font-family: Arial, sans-serif; background:#f4f4f4; padding:20px; }
    .login, .dashboard { background:#fff; padding:20px; border-radius:8px; max-width:400px; margin:auto; }
    .hidden { display:none; }
    button { padding:10px; margin-top:10px; cursor:pointer; }
    ul { padding-left:20px; }
  </style>
  <!-- jsPDF library for receipts -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.2/jspdf.umd.min.js"></script>
</head>
<body>
  <div class="login" id="loginBox">
    <h2>Bank Login</h2>
    <input id="user" placeholder="Username"><br>
    <input id="pass" type="password" placeholder="Password"><br>
    <button onclick="login()">Login</button>
  </div>

  <div class="dashboard hidden" id="dashBox">
    <h2>Welcome, Dr. Fernando Gomes Pintos</h2>
    <p id="bal">Balance: $50,000.00 USD</p>
    <h3>Make Transfer</h3>
    <input id="recv" placeholder="Receiver"><br>
    <input id="amt" type="number" placeholder="Amount"><br>
    <button onclick="transfer()">Send</button>
    <h3>Transfers</h3>
    <ul id="history"></ul>
  </div>

<script>
  const { jsPDF } = window.jspdf;
  const USER = "Fernando12";
  const PASS = "Georgia22";
  let balance = 50000;
  let txId = 1000;

  function login() {
    if (document.getElementById("user").value === USER &&
        document.getElementById("pass").value === PASS) {
      document.getElementById("loginBox").classList.add("hidden");
      document.getElementById("dashBox").classList.remove("hidden");
    } else {
      alert("Invalid login");
    }
  }

  function transfer() {
    const recv = document.getElementById("recv").value;
    const amt = parseFloat(document.getElementById("amt").value);
    if (!recv || !amt) { alert("Fill details"); return; }
    if (amt > balance) { alert("Insufficient funds"); return; }

    balance -= amt;
    document.getElementById("bal").innerText = "Balance: $" + balance.toFixed(2) + " USD";

    const id = "TX" + (txId++);
    const date = new Date().toLocaleString();

    let li = document.createElement("li");
    li.innerHTML = `Sent $${amt.toFixed(2)} to ${recv} 
      <button onclick="downloadReceipt('${recv}', ${amt}, '${id}', '${date}')">Download Receipt</button>`;
    document.getElementById("history").appendChild(li);
  }

  function downloadReceipt(recv, amt, id, date) {
    const doc = new jsPDF();
    doc.setFontSize(16);
    doc.text("Banking Demo Receipt", 20, 20);
    doc.setFontSize(12);
    doc.text(`Sender: Dr. Fernando Gomes Pintos`, 20, 40);
    doc.text(`Receiver: ${recv}`, 20, 50);
    doc.text(`Amount: $${amt.toFixed(2)} USD`, 20, 60);
    doc.text(`Transaction ID: ${id}`, 20, 70);
    doc.text(`Date: ${date}`, 20, 80);
    doc.setFontSize(10);
    doc.text("Demo Only - Not Real Bank", 20, 100);
    doc.save(`${id}_receipt.pdf`);
  }
</script>
</body>
</html>
