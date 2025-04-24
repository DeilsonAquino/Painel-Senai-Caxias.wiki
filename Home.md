<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Painel SENAI de AULAS</title>
  <style>
    * {
      box-sizing: border-box;
    }
    body {
      font-family: Arial, sans-serif;
      margin: 0;
      padding: 0;
      background-color: #f4f4f4;
    }
    h1 {
      text-align: center;
      margin-top: 10px;
    }
    .container {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
      gap: 20px;
      max-width: 100vw;
      padding: 20px;
    }
    .section {
      background: #0077c0;
      color: white;
      border-radius: 10px;
      padding: 10px;
    }
    .section h2 {
      text-align: center;
      border-bottom: 2px solid white;
      padding-bottom: 5px;
    }
    .grid {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      justify-content: center;
    }
    .box {
      background-color: #009fe3;
      border-radius: 8px;
      width: 120px;
      height: 80px;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 8px;
      text-align: center;
      cursor: pointer;
    }
    .label {
      font-weight: bold;
      font-size: 16px;
    }
    .instructor {
      font-size: 14px;
    }
    .footer {
      padding: 10px;
      background-color: #f0f0f0;
      width: 100%;
      text-align: center;
      font-size: 14px;
      position: fixed;
      bottom: 0;
      left: 0;
    }
    .footer #datetime {
      font-size: 18px;
      font-weight: bold;
      margin-bottom: 2px;
    }
    .obs-input {
      width: 80%;
      padding: 8px;
      color: black;
      background-color: gold;
      font-size: 22px;
    }
  </style>
</head>
<body>
  <h1>Painel SENAI de AULAS</h1>
  <div class="container">
    <div class="section">
      <h2>Salas de Aula</h2>
      <div class="grid">
        <div class="box"><div class="label">SALA 1</div><div class="instructor" onclick="editInstructor(this)">INSTRUTOR(A)</div></div>
        <div class="box"><div class="label">SALA 2</div><div class="instructor" onclick="editInstructor(this)">INSTRUTOR(A)</div></div>
        <div class="box"><div class="label">SALA 3</div><div class="instructor" onclick="editInstructor(this)">INSTRUTOR(A)</div></div>
        <div class="box"><div class="label">SALA 4</div><div class="instructor" onclick="editInstructor(this)">INSTRUTOR(A)</div></div>
        <div class="box"><div class="label">SALA 6</div><div class="instructor" onclick="editInstructor(this)">INSTRUTOR(A)</div></div>
        <div class="box"><div class="label">SALA 7</div><div class="instructor" onclick="editInstructor(this)">INSTRUTOR(A)</div></div>
        <div class="box"><div class="label">SALA 8</div><div class="instructor" onclick="editInstructor(this)">INSTRUTOR(A)</div></div>
        <div class="box"><div class="label">SALA 10</div><div class="instructor" onclick="editInstructor(this)">INSTRUTOR(A)</div></div>
        <div class="box"><div class="label">SALA 11</div><div class="instructor" onclick="editInstructor(this)">INSTRUTOR(A)</div></div>
        <div class="box"><div class="label">SALA 12</div><div class="instructor" onclick="editInstructor(this)">INSTRUTOR(A)</div></div>
        <div class="box"><div class="label">SALA 13</div><div class="instructor" onclick="editInstructor(this)">INSTRUTOR(A)</div></div>
        <div class="box"><div class="label">SALA 15</div><div class="instructor" onclick="editInstructor(this)">INSTRUTOR(A)</div></div>
        <div class="box"><div class="label">SALA 16</div><div class="instructor" onclick="editInstructor(this)">INSTRUTOR(A)</div></div>
        <div class="box"><div class="label">SALA 17</div><div class="instructor" onclick="editInstructor(this)">INSTRUTOR(A)</div></div>
        <div class="box"><div class="label">SALA 18</div><div class="instructor" onclick="editInstructor(this)">INSTRUTOR(A)</div></div>
        <div class="box"><div class="label">SALA 19</div><div class="instructor" onclick="editInstructor(this)">INSTRUTOR(A)</div></div>
        <div class="box"><div class="label">SALA 20</div><div class="instructor" onclick="editInstructor(this)">INSTRUTOR(A)</div></div>
        <div class="box"><div class="label">SALA 21</div><div class="instructor" onclick="editInstructor(this)">INSTRUTOR(A)</div></div>
        <div class="box"><div class="label">SALA 22</div><div class="instructor" onclick="editInstructor(this)">INSTRUTOR(A)</div></div>
        <div class="box"><div class="label">SALA 23</div><div class="instructor" onclick="editInstructor(this)">INSTRUTOR(A)</div></div>
      </div>
    </div>
    <div class="section">
      <h2>Laboratórios</h2>
      <div class="grid">
        <div class="box"><div class="label">Mecânica</div><div class="instructor" onclick="editInstructor(this)">INSTRUTOR(A)</div></div>
        <div class="box"><div class="label">Industrial</div><div class="instructor" onclick="editInstructor(this)">INSTRUTOR(A)</div></div>
        <div class="box"><div class="label">E. Técnica</div><div class="instructor" onclick="editInstructor(this)">INSTRUTOR(A)</div></div>
        <div class="box"><div class="label">Aut. Ind.</div><div class="instructor" onclick="editInstructor(this)">INSTRUTOR(A)</div></div>
        <div class="box"><div class="label">TI-1</div><div class="instructor" onclick="editInstructor(this)">INSTRUTOR(A)</div></div>
        <div class="box"><div class="label">TI-2</div><div class="instructor" onclick="editInstructor(this)">INSTRUTOR(A)</div></div>
        <div class="box"><div class="label">RH</div><div class="instructor" onclick="editInstructor(this)">INSTRUTOR(A)</div></div>
        <div class="box"><div class="label">M. Pesados</div><div class="instructor" onclick="editInstructor(this)">INSTRUTOR(A)</div></div>
        <div class="box"><div class="label">Metrol.</div><div class="instructor" onclick="editInstructor(this)">INSTRUTOR(A)</div></div>
        <div class="box"><div class="label">TI-3</div><div class="instructor" onclick="editInstructor(this)">INSTRUTOR(A)</div></div>
        <div class="box"><div class="label">Química</div><div class="instructor" onclick="editInstructor(this)">INSTRUTOR(A)</div></div>
        <div class="box"><div class="label">Costura</div><div class="instructor" onclick="editInstructor(this)">INSTRUTOR(A)</div></div>
      </div>
    </div>
    <div class="section">
      <h2>Oficinas</h2>
      <div class="grid">
        <div class="box"><div class="label">Solda</div><div class="instructor" onclick="editInstructor(this)">INSTRUTOR(A)</div></div>
        <div class="box"><div class="label">OFICINA2</div><div class="instructor" onclick="editInstructor(this)">INSTRUTOR(A)</div></div>
        <div class="box"><div class="label">LOGÍSTICA</div><div class="instructor" onclick="editInstructor(this)">INSTRUTOR(A)</div></div>
        <div class="box"><div class="label">Usinagem</div><div class="instructor" onclick="editInstructor(this)">INSTRUTOR(A)</div></div>
        <div class="box"><div class="label">OFICINA</div><div class="instructor" onclick="editInstructor(this)">INSTRUTOR(A)</div></div>
        <div class="box"><div class="label">Marcenaria</div><div class="instructor" onclick="editInstructor(this)">INSTRUTOR(A)</div></div>
        <div class="box"><div class="label">MPM Mecânica</div><div class="instructor" onclick="editInstructor(this)">INSTRUTOR(A)</div></div>
        <div class="box"><div class="label">Olimpíadas</div><div class="instructor" onclick="editInstructor(this)">INSTRUTOR(A)</div></div>
        <div class="box"><div class="label">Auditório</div><div class="instructor" onclick="editInstructor(this)">INSTRUTOR(A)</div></div>
        <div class="box"><div class="label">FABLAB</div><div class="instructor" onclick="editInstructor(this)">INSTRUTOR(A)</div></div>
        <div class="box"><div class="label">LEGO</div><div class="instructor" onclick="editInstructor(this)">INSTRUTOR(A)</div></div>
      </div>
    </div>
  </div>
  <div class="footer">
    <div id="datetime"></div>
    <div>
      <b>Observação:</b> <input type="text" class="obs-input" placeholder="Digite aqui..." />
    </div>
  </div>
  <script>
    function updateDateTime() {
      const now = new Date();
      const options = { day: '2-digit', month: '2-digit', year: 'numeric', hour: '2-digit', minute: '2-digit', second: '2-digit' };
      document.getElementById("datetime").textContent = now.toLocaleDateString("pt-BR", options);
    }

    function editInstructor(element) {
      const current = element.textContent;
      const newName = prompt("Alterar nome do instrutor:", current);
      if (newName !== null) {
        element.textContent = newName;
      }
    }

    setInterval(updateDateTime, 1000);
    updateDateTime();
  </script>
</body>
</html>
