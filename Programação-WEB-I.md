Aluno: Mailson Gabriel Silva 

<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>EstudaMax - Organize seus Estudos com Inteligência Artificial</title>
<link href="https://cdn.jsdelivr.net/npm/bootstrap@4.6.2/dist/css/bootstrap.min.css" rel="stylesheet" />
<link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/5.15.1/css/all.min.css" rel="stylesheet" />
<style>
  /* Base */
  body {
    background-color: #000000;
    color: #d1d5db; /* cinza claro para corpo */
    font-family: 'Poppins', -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Oxygen,
      Ubuntu, Cantarell, "Open Sans", "Helvetica Neue", sans-serif;
    line-height: 1.6;
  }
  a {
    color: #f3f4f6; /* quase branco */
    text-decoration: none;
    transition: color 0.3s ease;
  }
  a:hover,
  a:focus {
    color: #9ca3af; /* cinza claro hover */
    text-decoration: none;
  }

  /* Navbar */
  .navbar {
    background: #121212;
    box-shadow: 0 1px 5px rgba(255, 255, 255, 0.1);
    padding: 1rem 2rem;
  }
  .navbar-brand {
    font-weight: 800;
    font-size: 1.75rem;
    color: #f3f4f6;
    display: flex;
    align-items: center;
    gap: 0.75rem;
  }

  /* Logo letters styling */
  .logo-circle {
    background: #f3f4f6;
    color: #111827;
    font-weight: 900;
    font-size: 1.5rem;
    width: 3rem;
    height: 3rem;
    border-radius: 0.75rem;
    display: flex;
    align-items: center;
    justify-content: center;
    user-select: none;
    font-family: 'Poppins', sans-serif;
  }

  .navbar-nav .nav-link {
    font-weight: 500;
    font-size: 1rem;
    margin-left: 1.5rem;
    padding: 0.3rem 0;
    color: #d1d5db;
  }
  .navbar-nav .nav-link:hover,
  .navbar-nav .nav-link:focus,
  .navbar-nav .nav-link.active {
    color: #f3f4f6;
    font-weight: 700;
  }
  .navbar-toggler {
    border: none;
    filter: invert(100%);
  }
  .navbar-toggler-icon {
    color: #f3f4f6;
  }

  /* Container max width */
  .container {
    max-width: 1200px;
  }

  /* Hero Section */
  #hero {
    display: flex;
    flex-wrap: wrap;
    padding: 4rem 2rem 5rem 2rem;
    align-items: center;
    justify-content: center;
    gap: 3rem;
  }
  #hero-text {
    flex: 1 1 500px;
    max-width: 600px;
  }
  #hero-text h1 {
    font-size: 3.5rem;
    font-weight: 800;
    color: #f3f4f6;
    margin-bottom: 1rem;
    line-height: 1.15;
  }
  #hero-text p {
    font-size: 1.25rem;
    margin-bottom: 2.5rem;
    color: #d1d5db;
  }
  #hero-text .btn-cta {
    font-size: 1.15rem;
    font-weight: 700;
    background-color: #f3f4f6;
    color: #111827;
    border: none;
    padding: 0.75rem 2rem;
    border-radius: 0.5rem;
    transition: background-color 0.3s ease;
  }
  #hero-text .btn-cta:hover,
  #hero-text .btn-cta:focus {
    background-color: #e5e7eb;
    color: #111827;
  }

  #hero-image {
    flex: 1 1 400px;
    max-width: 500px;
    border-radius: 0.75rem;
    box-shadow: 0 8px 20px rgba(255 255 255 / 0.1);
    overflow: hidden;
  }
  #hero-image img {
    width: 100%;
    height: auto;
    display: block;
  }

  /* Sections */
  section {
    padding-top: 4rem;
    padding-bottom: 5rem;
  }
  h2.section-title {
    font-weight: 700;
    font-size: 2.5rem;
    color: #f3f4f6;
    margin-bottom: 2rem;
    text-align: center;
  }
  p.section-description {
    max-width: 720px;
    margin: 0 auto 3rem auto;
    font-size: 1.125rem;
    color: #9ca3af;
    text-align: center;
  }

  /* Cards */
  .card {
    background: #121212;
    border: none;
    border-radius: 0.75rem;
    box-shadow: 0 4px 10px rgba(255 255 255 / 0.05);
    transition: transform 0.3s ease;
  }
  .card:hover,
  .card:focus-within {
    transform: translateY(-6px);
    box-shadow: 0 12px 24px rgba(255 255 255 / 0.12);
  }
  .card-body {
    padding: 2rem;
    text-align: center;
  }
  .card-body i {
    font-size: 3rem;
    color: #d1d5db;
    margin-bottom: 1rem;
  }
  .card-body h5 {
    font-weight: 700;
    font-size: 1.25rem;
    color: #f3f4f6;
    margin-bottom: 0.75rem;
  }
  .card-body p {
    font-size: 1rem;
    color: #9ca3af;
  }

  /* Planos */
  .price {
    font-size: 1.5rem;
    font-weight: 800;
    color: #f3f4f6;
    margin: 1rem 0 1.5rem 0;
  }
  .btn-select {
    background-color: #f3f4f6;
    color: #111827;
    border-radius: 0.5rem;
    padding: 0.5rem 1.5rem;
    font-weight: 700;
    transition: background-color 0.3s ease;
    border: none;
  }
  .btn-select:hover,
  .btn-select:focus {
    background-color: #e5e7eb;
    color: #111827;
  }

  /* Depoimentos Carousel */
  #depoimentos .carousel-inner {
    padding: 2rem 0;
  }
  #depoimentos .carousel-item p {
    font-style: italic;
    font-size: 1.125rem;
    max-width: 720px;
    margin: 0 auto;
    color: #e5e7eb;
  }
  #depoimentos .carousel-control-prev-icon,
  #depoimentos .carousel-control-next-icon {
    filter: invert(100%);
  }

  /* Formulário */
  form label {
    font-weight: 600;
    color: #e5e7eb;
  }
  form input.form-control {
    background-color: #1f2937;
    border-radius: 0.5rem;
    border: 1px solid #374151;
    transition: border-color 0.3s ease;
    font-size: 1rem;
    color: #e5e7eb;
  }
  form input.form-control::placeholder {
    color: #9ca3af;
  }
  form input.form-control:focus {
    border-color: #f3f4f6;
    box-shadow: none;
    background-color: #111827;
    color: #f3f4f6;
  }
  form button[type="submit"] {
    background-color: #f3f4f6;
    color: #111827;
    font-weight: 700;
    border-radius: 0.5rem;
    padding: 0.6rem 1.8rem;
    border: none;
    transition: background-color 0.3s ease;
  }
  form button[type="submit"]:hover,
  form button[type="submit"]:focus {
    background-color: #e5e7eb;
    color: #111827;
  }

  /* Rodapé */
  footer.footer {
    background: #121212;
    padding: 2rem 0;
    text-align: center;
    font-size: 0.9rem;
    color: #6b7280;
  }
  footer.footer a {
    margin: 0 0.75rem;
    color: #6b7280;
  }
  footer.footer a:hover,
  footer.footer a:focus {
    color: #9ca3af;
  }

  /* Responsive */
  @media (max-width: 768px) {
    #hero {
      flex-direction: column;
      padding: 3rem 1rem 3rem 1rem;
    }
    #hero-text {
      max-width: 100%;
      text-align: center;
    }
    #hero-text h1 {
      font-size: 2.25rem;
    }
    #hero-image {
      max-width: 100%;
      align-self: center;
    }
  }
</style>
</head>
<body>

<!-- Navbar -->
<nav class="navbar navbar-expand-lg sticky-top" role="navigation" aria-label="Menu principal">
  <div class="container">
    <a class="navbar-brand" href="#">
      <div class="logo-circle" aria-label="Logo EstudaMax letras EM" role="img" title="Logo EstudaMax EM">EM</div>
      EstudaMax
    </a>
    <button
      class="navbar-toggler"
      type="button"
      data-toggle="collapse"
      data-target="#navbarNavAltMarkup"
      aria-controls="navbarNavAltMarkup"
      aria-expanded="false"
      aria-label="Alternar navegação"
    >
      <span class="navbar-toggler-icon"></span>
    </button>
    <div class="collapse navbar-collapse justify-content-end" id="navbarNavAltMarkup">
      <div class="navbar-nav font-weight-medium" role="menubar">
        <a class="nav-item nav-link" href="#sobre" role="menuitem">Sobre</a>
        <a class="nav-item nav-link" href="#funcionalidades" role="menuitem">Funcionalidades</a>
        <a class="nav-item nav-link" href="#planos" role="menuitem">Planos</a>
        <a class="nav-item nav-link" href="#depoimentos" role="menuitem">Depoimentos</a>
        <a class="nav-item nav-link" href="#contato" role="menuitem">Contato</a>
      </div>
    </div>
  </div>
</nav>

<!-- Hero -->
<section id="hero" class="container" aria-label="Seção hero">
  <div id="hero-text" >
    <h1>Organize seus Estudos com Inteligência Artificial</h1>
    <p>O EstudaMax é a solução perfeita para otimizar seu tempo e potencializar seu aprendizado.</p>
    <a href="#contato" class="btn btn-cta" role="button">Experimente Grátis</a>
  </div>
  <div id="hero-image">
    <img src="https://images.unsplash.com/photo-1522202176988-66273c2fd55f?auto=format&fit=crop&w=1350&q=80" alt="Pessoa estudando no computador" />
  </div>
</section>

<!-- Sobre -->
<section id="sobre" class="container" aria-label="Seção Sobre o EstudaMax">
  <h2 class="section-title">Sobre o EstudaMax</h2>
  <p class="section-description">O EstudaMax utiliza tecnologia de ponta para ajudar você a organizar seus estudos de forma eficiente e prática.</p>
</section>

<!-- Funcionalidades -->
<section id="funcionalidades" class="container" aria-label="Seção Funcionalidades">
  <h2 class="section-title">Funcionalidades</h2>
  <div class="row">
    <div class="col-md-4 mb-4 d-flex">
      <div class="card flex-fill" tabindex="0">
        <div class="card-body">
          <i class="fas fa-calendar-alt" aria-hidden="true"></i>
          <h5>Planejamento de Estudos</h5>
          <p>Crie um cronograma de estudos personalizado e siga suas metas.</p>
        </div>
      </div>
    </div>
    <div class="col-md-4 mb-4 d-flex">
      <div class="card flex-fill" tabindex="0">
        <div class="card-body">
          <i class="fas fa-chart-line" aria-hidden="true"></i>
          <h5>Análise de Desempenho</h5>
          <p>Acompanhe seu progresso e identifique áreas de melhoria.</p>
        </div>
      </div>
    </div>
    <div class="col-md-4 mb-4 d-flex">
      <div class="card flex-fill" tabindex="0">
        <div class="card-body">
          <i class="fas fa-comments" aria-hidden="true"></i>
          <h5>Suporte ao Usuário</h5>
          <p>Conte com nossa equipe para tirar suas dúvidas e ajudar no que for necessário.</p>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- Planos -->
<section id="planos" class="container" aria-label="Seção Planos e Preços">
  <h2 class="section-title">Planos e Preços</h2>
  <div class="row text-center">
    <div class="col-md-4 mb-4 d-flex">
      <div class="card flex-fill" tabindex="0">
        <div class="card-body">
          <h5>Gratuito</h5>
          <p>Acesso básico às funcionalidades.</p>
          <p class="price">R$0/mês</p>
          <button class="btn btn-select" type="button">Escolher Plano</button>
        </div>
      </div>
    </div>
    <div class="col-md-4 mb-4 d-flex">
      <div class="card flex-fill" tabindex="0">
        <div class="card-body">
          <h5>Premium</h5>
          <p>Acesso completo às funcionalidades.</p>
          <p class="price">R$29/mês</p>
          <button class="btn btn-select" type="button">Escolher Plano</button>
        </div>
      </div>
    </div>
    <div class="col-md-4 mb-4 d-flex">
      <div class="card flex-fill" tabindex="0">
        <div class="card-body">
          <h5>Profissional</h5>
          <p>Recursos avançados para usuários exigentes.</p>
          <p class="price">R$49/mês</p>
          <button class="btn btn-select" type="button">Escolher Plano</button>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- Depoimentos -->
<section id="depoimentos" class="container" aria-label="Seção Depoimentos">
  <h2 class="section-title">Depoimentos</h2>
  <div id="depoimentosCarousel" class="carousel slide" data-ride="carousel" data-interval="6000" aria-label="Depoimentos dos usuários">
    <div class="carousel-inner">
      <div class="carousel-item active">
        <p class="text-center">"O EstudaMax mudou a forma como eu estudo! Agora sou muito mais produtivo!" - João Silva</p>
      </div>
      <div class="carousel-item">
        <p class="text-center">"Adorei a interface e as funcionalidades. Recomendo!" - Maria Oliveira</p>
      </div>
      <div class="carousel-item">
        <p class="text-center">"Excelente aplicativo! Me ajudou a organizar meus estudos de forma eficiente." - Ana Costa</p>
      </div>
    </div>
    <a class="carousel-control-prev" href="#depoimentosCarousel" role="button" data-slide="prev" aria-label="Depoimento anterior">
      <span class="carousel-control-prev-icon" aria-hidden="true"></span>
    </a>
    <a class="carousel-control-next" href="#depoimentosCarousel" role="button" data-slide="next" aria-label="Próximo depoimento">
      <span class="carousel-control-next-icon" aria-hidden="true"></span>
    </a>
  </div>
</section>

<!-- Contato -->
<section id="contato" class="container" aria-label="Seção Contato">
  <h2 class="section-title">Entre em Contato</h2>
  <form novalidate>
    <div class="form-row">
      <div class="form-group col-md-6">
        <label for="nome">Nome</label>
        <input type="text" class="form-control" id="nome" placeholder="Seu Nome" required />
        <div class="invalid-feedback">Por favor, insira seu nome.</div>
      </div>
      <div class="form-group col-md-6">
        <label for="email">E-mail</label>
        <input type="email" class="form-control" id="email" placeholder="Seu E-mail" required />
        <div class="invalid-feedback">Por favor, insira um e-mail válido.</div>
      </div>
    </div>
    <button type="submit" class="btn btn-select">Enviar</button>
  </form>
</section>

<!-- Rodapé -->
<footer class="footer">
  <div class="container">
    <p>© 2025 EstudaMax. Todos os direitos reservados.</p>
    <a href="#">Termos de Uso</a> | <a href="#">Política de Privacidade</a>
  </div>
</footer>

<script src="https://code.jquery.com/jquery-3.5.1.slim.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/bootstrap@4.6.2/dist/js/bootstrap.bundle.min.js"></script>
<script>
  // Form validation bootstrap 4
  (function () {
    'use strict';
    window.addEventListener('load', function () {
      var forms = document.getElementsByTagName('form');
      var validation = Array.prototype.filter.call(forms, function (form) {
        form.addEventListener('submit', function (event) {
          if (form.checkValidity() === false) {
            event.preventDefault();
            event.stopPropagation();
          }
          form.classList.add('was-validated');
        }, false);
      });
    }, false);
  })();
</script>
</body>
</html>


