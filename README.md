
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#050914">
<title>ILENNON</title>

<style>
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
  font-family: Arial, sans-serif;
}

body {
  background: #050914;
  color: white;
  min-height: 100vh;
}

header {
  padding: 20px;
  background: #080f20;
  border-bottom: 1px solid #142b50;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.logo {
  font-size: 25px;
  font-weight: bold;
  color: #168cff;
  letter-spacing: 2px;
}

button {
  background: #087bdf;
  color: white;
  border: none;
  padding: 12px 18px;
  border-radius: 9px;
  cursor: pointer;
  font-weight: bold;
}

input {
  width: 100%;
  padding: 14px;
  margin: 8px 0;
  border-radius: 9px;
  border: 1px solid #18365e;
  background: #0b162a;
  color: white;
  outline: none;
}

main {
  max-width: 500px;
  margin: auto;
  padding: 20px;
}

.auth {
  margin-top: 65px;
  background: #0a1427;
  padding: 25px;
  border-radius: 16px;
  border: 1px solid #17345b;
}

.auth h2 {
  margin-bottom: 12px;
  color: #269aff;
}

.auth p {
  color: #9aaac1;
  margin-bottom: 18px;
}

.auth button {
  width: 100%;
  margin-top: 12px;
}

.switch {
  text-align: center;
  margin-top: 20px;
  color: #299aff;
  cursor: pointer;
}

#app {
  display: none;
}

.feed {
  margin-top: 20px;
  background: #0a1427;
  border: 1px solid #17345b;
  border-radius: 13px;
  padding: 17px;
}

.feed p {
  margin: 12px 0;
  color: #d1dced;
}

nav {
  display: flex;
  justify-content: space-around;
  background: #080f20;
  padding: 15px 5px;
  position: fixed;
  bottom: 0;
  left: 0;
  width: 100%;
  border-top: 1px solid #17345b;
}

nav button {
  background: transparent;
  padding: 8px;
  font-size: 13px;
}

nav button:hover {
  color: #269aff;
}

section {
  margin-bottom: 80px;
}

.hidden {
  display: none;
}

#message {
  color: #ff7373;
  margin-top: 10px;
  font-size: 13px;
}

</style>
</head>

<body>

<header>
  <div class="logo">ILENNON</div>
  <span>● Online</span>
</header>

<main>

<div id="login" class="auth">
  <h2>Bem-vindo ao ILENNON</h2>
  <p>Conecte-se com o mundo.</p>

  <input id="username" placeholder="Seu username">
  <input id="password" type="password" placeholder="Sua senha">

  <button onclick="enter()">Entrar</button>

  <div class="switch" onclick="showRegister()">
    Criar uma conta
  </div>

  <div id="message"></div>
</div>

<div id="register" class="auth hidden">
  <h2>Criar conta</h2>
  <p>Faça parte do ILENNON.</p>

  <input id="newuser" placeholder="Escolha seu username">
  <input id="newpass" type="password" placeholder="Crie uma senha">

  <button onclick="register()">Cadastrar</button>

  <div class="switch" onclick="showLogin()">
    Já tenho uma conta
  </div>

  <div id="regmessage"></div>
</div>

<div id="app">

<section id="home">
  <h2>Início</h2>

  <div class="feed">
    <h3>ILENNON</h3>
    <p>Bem-vindo à sua nova rede social!</p>
    <p>Em breve você poderá compartilhar fotos, vídeos e momentos.</p>
  </div>
</section>

<section id="profile" class="hidden">
  <h2>Meu perfil</h2>
  <div class="feed">
    <h3 id="profileName"></h3>
    <p>Usuário do ILENNON</p>
    <button onclick="logout()">Sair da conta</button>
  </div>
</section>

<section id="messages" class="hidden">
  <h2>Mensagens</h2>
  <div class="feed">
    <p>Mensagens privadas chegarão em breve.</p>
  </div>
</section>

<section id="browser" class="hidden">
  <h2>Navegador</h2>
  <div class="feed">
    <p>Área do navegador ILENNON.</p>
    <input id="site" placeholder="Digite um endereço ou pesquisa">
    <button onclick="browse()">Abrir no Chrome</button>
  </div>
</section>

</div>

</main>

<nav id="menu" class="hidden">
  <button onclick="tab('home')">Início</button>
  <button onclick="tab('messages')">Mensagens</button>
  <button onclick="tab('browser')">Navegador</button>
  <button onclick="tab('profile')">Perfil</button>
</nav>

<script>

function showRegister() {
  login.style.display = "none";
  register.style.display = "block";
}

function showLogin() {
  register.style.display = "none";
  login.style.display = "block";
}

function register() {
  let u = newuser.value.trim();
  let p = newpass.value;

  if (!u || !p) {
    regmessage.innerText = "Preencha todos os campos.";
    return;
  }

  if (localStorage.getItem("user_" + u)) {
    regmessage.innerText = "Username já utilizado.";
    return;
  }

  localStorage.setItem("user_" + u, p);
  regmessage.style.color = "#38c77b";
  regmessage.innerText = "Conta criada! Faça login.";
}

function enter() {
  let u = username.value.trim();
  let p = password.value;

  if (localStorage.getItem("user_" + u) === p && u) {
    localStorage.setItem("session", u);
    startApp(u);
  } else {
    message.innerText = "Username ou senha incorretos.";
  }
}

function startApp(u) {
  login.style.display = "none";
  register.style.display = "none";
  app.style.display = "block";
  menu.style.display = "flex";
  profileName.innerText = "@" + u;
}

function logout() {
  localStorage.removeItem("session");
  location.reload();
}

function tab(name) {
  document.querySelectorAll("#app section").forEach(s => {
    s.classList.add("hidden");
  });
  document.getElementById(name).classList.remove("hidden");
}

function browse() {
  let url = site.value.trim();
  if (!url) return;

  if (!url.includes(".") && !url.includes(" ")) {
    url += ".com";
  }

  if (url.includes(" ") || !url.includes(".")) {
    url = "https://www.google.com/search?q=" + encodeURIComponent(url);
  } else if (!url.startsWith("http")) {
    url = "https://" + url;
  }

  window.open(url, "_blank");
}

window.onload = function() {
  let session = localStorage.getItem("session");
  if (session) startApp(session);
};

</script>

</body>
</html>
