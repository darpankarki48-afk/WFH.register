<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Work From Home</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <style>
    body{
      margin:0;
      font-family: Arial, sans-serif;
      background:#0f172a;
      color:white;
    }

    /* Top Banner */
    .banner{
      background:#020617;
      padding:15px;
      text-align:center;
      border-bottom:1px solid #1e293b;
    }
    .banner h1{
      margin:0;
      font-size:22px;
      color:#38bdf8;
    }
    .banner p{
      margin:5px 0 0;
      font-size:14px;
      color:#94a3b8;
    }

    /* Form */
    .form-box{
      max-width:400px;
      margin:60px auto;
      padding:25px;
      background:#111827;
      border-radius:15px;
    }
    h2{
      text-align:center;
      margin-bottom:20px;
      color:#38bdf8;
    }
    input{
      width:100%;
      padding:12px;
      margin:10px 0;
      border:none;
      border-radius:8px;
      outline:none;
      font-size:15px;
    }
    button{
      width:100%;
      padding:12px;
      margin-top:15px;
      background:#22c55e;
      color:black;
      border:none;
      border-radius:25px;
      font-size:16px;
      font-weight:bold;
      cursor:pointer;
    }
    button:hover{
      opacity:0.85;
    }
  </style>
</head>
<body>

  <!-- Top Banner -->
  <div class="banner">
    <h1>Work From Home</h1>
    <p>By Darpan.quant</p>
  </div>

  <!-- Form -->
  <div class="form-box">
    <h2>Fill Your Details</h2>

    <input id="name" type="text" placeholder="Name" required>
    <input id="email" type="email" placeholder="Email" required>
    <input id="number" type="tel" placeholder="Number" required>
    <input id="state" type="text" placeholder="State" required>

    <button onclick="sendWhatsApp()">Send</button>
  </div>

<script>
  function sendWhatsApp(){
    var name = document.getElementById("name").value;
    var email = document.getElementById("email").value;
    var number = document.getElementById("number").value;
    var state = document.getElementById("state").value;

    if(name=="" || email=="" || number=="" || state==""){
      alert("Please fill all details");
      return;
    }

    var message =
      "Work From Home Lead%0A%0A" +
      "Name: " + name + "%0A" +
      "Email: " + email + "%0A" +
      "Number: " + number + "%0A" +
      "State: " + state;

    var url = "https://wa.me/9332307996?text=" + message;
    window.open(url, "_blank");
  }
</script>

</body>
</html>
