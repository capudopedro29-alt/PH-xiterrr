<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<title>PH Production</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<style>
:root{
  --bg:#0b0f1a;
  --card:#121a2f;
  --neon:#6cf2ff;
  --neon2:#9b6cff;
  --text:#e6e6e6;
  --danger:#ff6c6c;
}

*{box-sizing:border-box;font-family:Arial,Helvetica,sans-serif}

body{
  margin:0;
  background:linear-gradient(160deg,#060914,#0b0f1a);
  color:var(--text);
  height:100vh;
  display:flex;
  align-items:center;
  justify-content:center;
}

.card{
  width:92%;
  max-width:390px;
  background:var(--card);
  border-radius:20px;
  padding:20px;
  box-shadow:0 0 30px rgba(108,242,255,.15);
  animation:entrada .6s ease;
}

h1{text-align:center;margin:0 0 15px;letter-spacing:2px;color:var(--neon);}

input{
  width:100%;padding:12px;margin:8px 0;border:none;outline:none;border-radius:12px;
  background:#0a1020;color:white;
}

button{
  width:100%;padding:14px;margin-top:12px;border:none;border-radius:14px;
  background:linear-gradient(135deg,var(--neon),var(--neon2));color:#000;font-weight:bold;
  letter-spacing:1px;cursor:pointer;transition:.15s;
}

button:active{transform:scale(.92)}

.error{text-align:center;color:var(--danger);display:none;margin-top:6px;font-size:14px;}

#painel{display:none}

.section{margin-top:15px;padding:12px;border-radius:16px;background:#0a1020;}

.label{font-size:14px;margin-bottom:6px;}
.value{float:right;color:var(--neon);}
input[type=range]{width:100%}

.switch{display:flex;justify-content:space-between;align-items:center;margin:8px 0;font-size:14px;}
.switch input{transform:scale(1.1)}

.ativar{margin-top:18px;background:linear-gradient(135deg,#00fff0,#8f5cff);}

.keyBox{margin-top:10px;padding:10px;border-radius:12px;background:#0a1020;text-align:center;color:var(--neon);font-weight:bold;letter-spacing:1px;display:none;}

@keyframes entrada{from{opacity:0;transform:translateY(30px) scale(.9)}to{opacity:1;transform:none}}
</style>
</head>

<body>

<!-- LOGIN -->
<div class="card" id="login">
  <h1>PH</h1>
  <input id="nome" placeholder="Digite seu nome" oninput="gerarKeyAuto()">
  <div class="keyBox" id="keyBox">Sua key: <span id="keyGerada"></span></div>
  <button onclick="entrar()">ACESSAR</button>
  <div class="error" id="erro">Erro</div>
</div>

<!-- PAINEL -->
<div class="card" id="painel">
  <h1>PH PANEL</h1>

  <div class="section">
    <div class="label">FOV <span class="value" id="v1">0</span></div>
    <input type="range" min="0" max="100" oninput="v1.innerText=this.value">
  </div>

  <div class="section">
    <div class="label">Estabilidade <span class="value" id="v2">0</span></div>
    <input type="range" min="0" max="100" oninput="v2.innerText=this.value">
  </div>

  <div class="section">
    <div class="label">Precisão <span class="value" id="v3">0</span></div>
    <input type="range" min="0" max="100" oninput="v3.innerText=this.value">
  </div>

  <div class="section">
    <div class="switch"><span>Precisão dinâmica</span><input type="checkbox"></div>
    <div class="switch"><span>Estabilização</span><input type="checkbox"></div>
    <div class="switch"><span>Resposta rápida</span><input type="checkbox"></div>
    <div class="switch"><span>Campo expandido</span><input type="checkbox"></div>
    <div class="switch"><span>Otimização leve</span><input type="checkbox"></div>
  </div>

  <button class="ativar" onclick="abrirFF()">ATIVAR FUNÇÕES</button>
</div>

<script>
let keyAtual = "";

// Gera key automática
function gerarKeyAuto(){
  const nome = document.getElementById("nome").value.trim();
  if(nome.length >= 3){
    keyAtual = "PH-" + nome.substring(0,3).toUpperCase() + "-2025";
    document.getElementById("keyGerada").innerText = keyAtual;
    document.getElementById("keyBox").style.display = "block";
  }else{
    document.getElementById("keyBox").style.display = "none";
    keyAtual = "";
  }
}

// Login automático
function entrar(){
  const nome = document.getElementById("nome").value.trim();
  const erro = document.getElementById("erro");
  if(nome.length < 3){
    erro.innerText = "Digite pelo menos 3 letras";
    erro.style.display = "block";
    return;
  }
  document.getElementById("login").style.display = "none";
  document.getElementById("painel").style.display = "block";
}

// Abrir Free Fire no WebView (apenas FF)
function abrirFF(){
  var appPackage = "com.dts.freefireth";
  window.location.href = "intent://#Intent;package=" + appPackage + ";end";
}
</script>

</body>
</html>
