<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>DSS+</title>
  <style>
    :root {
      --primaria: #3a74c5;
      --secundaria: #f4f4f4;
      --branco: #ffffff;
      --cinza: #eeeeee;
    }
    body {
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      margin: 0;
      padding: 0;
      background-color: var(--secundaria);
      color: #333;
    }
    header {
      background-color: var(--branco);
      color: var(--primaria);
      padding: 20px;
      text-align: center;
      font-size: 2.5rem;
      font-weight: bold;
      letter-spacing: 1px;
      box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
    }
    nav {
      background-color: var(--primaria);
      display: flex;
      justify-content: center;
      flex-wrap: wrap;
      padding: 10px 0;
    }
    nav a {
      color: var(--branco);
      text-decoration: none;
      margin: 10px 15px;
      font-weight: bold;
      transition: 0.3s;
    }
    nav a:hover {
      text-decoration: underline;
      color: #dce7ff;
    }
    main {
      padding: 40px 20px;
      max-width: 1000px;
      margin: auto;
    }
    section {
      margin-bottom: 40px;
      background-color: var(--branco);
      padding: 25px;
      border-radius: 10px;
      box-shadow: 0 2px 6px rgba(0, 0, 0, 0.1);
    }
    section h2 {
      color: var(--primaria);
    }
    ul {
      padding-left: 20px;
    }
    .btn {
      display: inline-block;
      padding: 10px 20px;
      background-color: var(--primaria);
      color: var(--branco);
      text-decoration: none;
      border: none;
      border-radius: 5px;
      margin-top: 15px;
      transition: background-color 0.3s ease;
      cursor: pointer;
    }
    .btn:hover {
      background-color: #2f5e9d;
    }
    footer {
      background-color: var(--primaria);
      color: var(--branco);
      text-align: center;
      padding: 15px;
      margin-top: 50px;
    }
    /* Estilo do pop-up */
    .popup {
      display: none;
      position: fixed;
      z-index: 999;
      left: 0;
      top: 0;
      width: 100%;
      height: 100%;
      overflow: auto;
      background-color: rgba(0,0,0,0.5);
    }
    .popup-content {
      background-color: #fff;
      margin: 10% auto;
      padding: 20px;
      border-radius: 10px;
      width: 90%;
      max-width: 500px;
      box-shadow: 0 0 10px rgba(0,0,0,0.3);
    }
    .popup-close {
      float: right;
      font-size: 20px;
      cursor: pointer;
      color: #888;
    }
    .popup-close:hover {
      color: #000;
    }
    .popup label {
      display: block;
      margin-top: 10px;
    }
    .popup input, .popup textarea {
      width: 100%;
      padding: 8px;
      margin-top: 5px;
      border-radius: 4px;
      border: 1px solid #ccc;
    }
  </style>
</head>
<body>
  <header>DSS+</header>

  <nav>
    <a href="#home">Home</a>
    <a href="#quem-somos">Quem somos</a>
    <a href="#setores">Setores</a>
    <a href="#servicos">Serviços</a>
    <a href="#blog">Blog</a>
    <a href="#depoimentos">Depoimentos</a>
    <a href="#contato">Contato</a>
    <a href="#" onclick="openPopup()">Orçamento</a>
  </nav>

  <main>
    <section id="home">
      <h2>Bem-vindo à DSS+</h2>
      <p>
        A DSS+ é uma empresa de consultoria especializada em transformar dados em decisões inteligentes.
        Utilizamos Sistemas de Suporte à Decisão (DSS) para orientar empresas na tomada de decisões estratégicas,
        operacionais e financeiras.
      </p>
      <button class="btn" onclick="openPopup()">Solicitar Orçamento</button>
    </section>
    <section id="servicos">
      <h2>Pacotes e Serviços</h2>
      <ul>
        <li>Consultoria em Modelagem Multicritério (AHP, SMART, PROMETHEE)</li>
        <li>Desenvolvimento de Dashboards com Power BI</li>
        <li>Workshops e Treinamentos em Decisão com Dados</li>
        <li>Simuladores de Cenário com DSS Customizado</li>
      </ul>
      <p>
        Oferecemos consultorias pontuais que variam de <strong>R$ 5.000 a R$ 50.000 por projeto</strong>, permitindo que empresas de diferentes portes tenham acesso a nossas soluções especializadas.
      </p>
      <p>
        As <strong>assinaturas mensais de DSS customizados</strong> são oferecidas em um modelo SaaS, com tarifas a partir de <strong>R$ 499/mês</strong>, possibilitando acesso contínuo a ferramentas de suporte à decisão.
      </p>
      <p>
        Nossos <strong>treinamentos corporativos</strong> são projetados para capacitar as equipes dos clientes, ajudando a integrar e otimizar o uso de DSS nas operações diárias.
      </p>
      <button class="btn" onclick="openPopup()">Ver Planos de Serviço</button>
    </section>

    <!-- Demais seções mantidas -->
  </main>

  <div id="orcamentoPopup" class="popup">
    <div class="popup-content">
      <span class="popup-close" onclick="closePopup()">&times;</span>
      <h2>Solicitar Orçamento</h2>
      <form>
        <label for="nome">Nome:</label>
        <input type="text" id="nome" name="nome" required>

        <label for="email">Email:</label>
        <input type="email" id="email" name="email" required>

        <label for="empresa">Empresa:</label>
        <input type="text" id="empresa" name="empresa">

        <label for="mensagem">Descreva sua necessidade:</label>
        <textarea id="mensagem" name="mensagem" rows="4" required></textarea>

        <button class="btn" type="submit">Enviar</button>
      </form>
    </div>
  </div>

  <footer>
    <p>&copy; 2025 DSS+ Consultoria. Todos os direitos reservados.</p>
  </footer>

  <script>
    function openPopup() {
      document.getElementById('orcamentoPopup').style.display = 'block';
    }
    function closePopup() {
      document.getElementById('orcamentoPopup').style.display = 'none';
    }
    window.onclick = function(event) {
      const popup = document.getElementById('orcamentoPopup');
      if (event.target == popup) {
        closePopup();
      }
    }
  </script>
</body>
</html>
