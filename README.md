<!DOCTYPE html>
<html>
<head>
  <title>Guess What 😆</title>
  <style>
    body {
      text-align: center;
      font-family: Arial;
      background-color: #ffe6f0;
    }
    button {
      padding: 10px 20px;
      font-size: 18px;
      margin: 10px;
    }
  </style>
</head>

<body>

  <h1>Hai kamu 😆</h1>
  <p>Klik tombol di bawah ini!</p>

  <button onclick="jawab('iya')">Iya</button>
  <button onclick="jawab('tidak')">Tidak</button>

  <p id="hasil"></p>

  <script>
    function jawab(pilihan) {
      if (pilihan === 'iya') {
        document.getElementById("hasil").innerHTML = "Yay 😍";
      } else {
        document.getElementById("hasil").innerHTML = "Yah 😢 coba lagi";
      }
    }
  </script>

</body>
</html>
