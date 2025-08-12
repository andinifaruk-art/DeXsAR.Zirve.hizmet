<!DOCTYPE html>
<html lang="tr">
<head>
  <meta charset="UTF-8" />
  <title>DeXsAR Zirve - Kayıt Formu</title>
  <style>
    body {
      background-color: black;
      color: #00ff00;
      font-family: monospace;
      padding: 20px;
    }
    input, button {
      background: black;
      color: #00ff00;
      border: 1px solid #00ff00;
      padding: 8px;
      margin: 5px 0;
      font-family: monospace;
    }
    button {
      cursor: pointer;
    }
    label {
      display: block;
      margin-top: 10px;
    }
    #message {
      margin-top: 15px;
    }
  </style>
</head>
<body>
  <h1>DeXsAR Zirve - Kayıt Ol</h1>
  <form id="registerForm">
    <label for="username">Kullanıcı Adı:</label>
    <input type="text" id="username" name="username" required />

    <label for="email">E-posta:</label>
    <input type="email" id="email" name="email" required />

    <label for="password">Şifre:</label>
    <input type="password" id="password" name="password" required />

    <button type="submit">Kayıt Ol</button>
  </form>

  <div id="message"></div>

  <script>
    const form = document.getElementById('registerForm');
    const message = document.getElementById('message');

    form.addEventListener('submit', function(e) {
      e.preventDefault();

      const username = form.username.value.trim();
      const email = form.email.value.trim();
      const password = form.password.value.trim();

      if(username && email && password) {
        message.style.color = '#00ff00';
        message.textContent = 'Kayıt başarılı! Hoş geldin, ' + username;

        form.reset();
      } else {
