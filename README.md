<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Painel de Gastos</title>
  <style>
    body {
      margin: 0;
      font-family: Arial, Helvetica, sans-serif;
      background: linear-gradient(180deg, #e0e7ff, #f8fafc);
    }
    header {
      background: linear-gradient(135deg, #2563eb, #1e3a8a);
      color: #fff;
      padding: 18px;
      text-align: center;
      font-size: 22px;
      font-weight: bold;
    }
    .container {
      max-width: 420px;
      margin: 0 auto;
      padding: 16px;
    }
    .card {
      background: #ffffff;
      border-radius: 18px;
      padding: 16px;
      margin-bottom: 18px;
      box-shadow: 0 6px 14px rgba(0,0,0,0.1);
    }
    .card h2 {
      margin: 0 0 14px 0;
      font-size: 20px;
      text-align: center;
    }
    .linha {
      display: grid;
      grid-template-columns: 1.5fr 1fr auto;
      gap: 6px;
      margin-bottom: 10px;
    }
    input {
      padding: 10px;
      border-radius: 10px;
      border: 1px solid #c7d2fe;
      font-size: 15px;
      width: 100%;
    }
    button {
      border: none;
      border-radius: 10px;
      padding: 10px 12px;
      font-size: 14px;
      cursor: pointer;
      background: #2563eb;
      color: #fff;
    }
    button.remover {
      background: #dc2626;
    }
    .lista {
      margin-top: 10px;
    }
    .item {
      display: grid;
      grid-template-columns: 1.5fr 1fr auto;
      gap: 6px;
      margin-bottom: 8px;
    }
    .total {
      font-size: 18px;
      font-weight: bold;
      text-align: center;
      margin-top: 12px;
    }
    .anderson { border-left: 6px solid #2563eb; }
    .carla { border-left: 6px solid #16a34a; }
    footer {
      text-align: center;
      font-size: 12px;
      color: #555;
      margin-top: 20px;
    }
  </style>
</head>
<body>
  <header>Painel de Gastos Familiar</header>

  <div class="container">

    <div class="card anderson">
      <h2>Anderson</h2>
      <div class="linha">
        <input type="text" id="adesc" placeholder="Com o que gastou">
        <input type="number" id="avalor" placeholder="R$">
        <button onclick="addItem('a')">+</button>
      </div>
      <div class="lista" id="listaA"></div>
      <div class="total">Total: R$ <span id="totalA">0.00</span></div>
    </div>

    <div class="card carla">
      <h2>Carla</h2>
      <div class="linha">
        <input type="text" id="cdesc" placeholder="Com o que gastou">
        <input type="number" id="cvalor" placeholder="R$">
        <button onclick="addItem('c')">+</button>
      </div>
      <div class="lista" id="listaC"></div>
      <div class="total">Total: R$ <span id="totalC">0.00</span></div>
    </div>

    <div class="card">
      <h2>Total Geral</h2>
      <div class="total">R$ <span id="totalG">0.00</span></div>
    </div>

    <footer>Painel simples • Tudo editável • Ideal para celular</footer>
  </div>

  <script>
    let gastosA = [];
    let gastosC = [];

    function addItem(tipo) {
      const desc = document.getElementById(tipo + 'desc');
      const valor = document.getElementById(tipo + 'valor');
      if (!desc.value || !valor.value) return;

      const item = { d: desc.value, v: Number(valor.value) };
      if (tipo === 'a') gastosA.push(item); else gastosC.push(item);

      desc.value = '';
      valor.value = '';
      render();
    }

    function remover(tipo, i) {
      if (tipo === 'a') gastosA.splice(i,1); else gastosC.splice(i,1);
      render();
    }

    function render() {
      const la = document.getElementById('listaA');
      const lc = document.getElementById('listaC');
      la.innerHTML = '';
      lc.innerHTML = '';

      let ta = 0, tc = 0;

      gastosA.forEach((it,i)=>{
        ta += it.v;
        la.innerHTML += `<div class='item'>
          <input value='${it.d}' onchange="gastosA[${i}].d=this.value">
          <input type='number' value='${it.v}' onchange="gastosA[${i}].v=Number(this.value);render()">
          <button class='remover' onclick="remover('a',${i})">x</button>
        </div>`;
      });

      gastosC.forEach((it,i)=>{
        tc += it.v;
        lc.innerHTML += `<div class='item'>
          <input value='${it.d}' onchange="gastosC[${i}].d=this.value">
          <input type='number' value='${it.v}' onchange="gastosC[${i}].v=Number(this.value);render()">
          <button class='remover' onclick="remover('c',${i})">x</button>
        </div>`;
      });

      totalA.innerText = ta.toFixed(2);
      totalC.innerText = tc.toFixed(2);
      totalG.innerText = (ta+tc).toFixed(2);
    }
  </script>
</body>
</html>
