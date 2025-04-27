Welcome to the IAG-UAN_JBR wiki!

<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Landing IA</title>
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <nav class="sidebar" id="sidebar">
    <div class="sidebar-header">
      <h2>IA Hub</h2>
      <button class="toggle-btn" id="toggleBtn">☰</button>
    </div>
    <ul class="menu">
      <li><a href="#inicio">Inicio</a></li>
      <li><a href="#servicios">Servicios</a></li>
      <li><a href="#tecnologia">Tecnología</a></li>
      <li><a href="#contacto">Contacto</a></li>
    </ul>
  </nav>

  <main class="main-content">
    <section id="inicio" class="section">
      <h1>Bienvenido a la Era de la Inteligencia Artificial</h1>
      <p>Explora soluciones innovadoras impulsadas por IA para transformar tu negocio.</p>
    </section>

    <section id="servicios" class="section">
      <h2>Servicios de IA</h2>
      <p>Automatización, análisis predictivo, procesamiento de lenguaje natural, y más.</p>
    </section>

    <section id="tecnologia" class="section">
      <h2>Nuestra Tecnología</h2>
      <p>Utilizamos redes neuronales avanzadas, modelos de machine learning, y visión computacional.</p>
    </section>

    <section id="contacto" class="section">
      <h2>Contacto</h2>
      <p>¿Interesado en colaborar? ¡Contáctanos y llevemos tus ideas al futuro!</p>
    </section>
  </main>

  <script>
    const toggleBtn = document.getElementById('toggleBtn');
    const sidebar = document.getElementById('sidebar');
    
    toggleBtn.addEventListener('click', () => {
      sidebar.classList.toggle('open');
    });
  </script>
</body>
</html>
