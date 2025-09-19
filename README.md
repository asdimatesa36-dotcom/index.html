<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>Universidades Públicas de Colombia</title>
  <style>
    body {
      background-color: black;
      font-family: Arial, sans-serif;
      color: white;
      text-align: center;
      margin: 0;
      padding: 0;
    }
    h1 {
      color: #ff00ff;
      margin-top: 20px;
    }
    p {
      color: #ddd;
    }
    .container {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      margin-top: 30px;
      gap: 20px;
    }
    .card {
      background: #111;
      border-radius: 15px;
      padding: 20px;
      width: 280px;
      text-align: center;
      box-shadow: 0px 0px 20px #ff00ff;
      transition: transform 0.3s;
      cursor: pointer;
    }
    .card:hover {
      transform: scale(1.05);
    }
    .card h2 {
      color: #ff00ff;
    }
    .section {
      display: none;
      padding: 20px;
    }
    .carreras {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 20px;
      margin-top: 20px;
    }
    .carrera {
      background: #111;
      border-radius: 15px;
      padding: 20px;
      width: 300px;
      text-align: left;
      box-shadow: 0px 0px 15px #ff00ff;
    }
    .carrera h3 {
      color: #ff00ff;
    }
    ul {
      text-align: left;
      color: #ddd;
    }
    .back {
      display: block;
      margin-top: 20px;
      color: #ff00ff;
      text-decoration: none;
      font-weight: bold;
      cursor: pointer;
    }
    /* small improvements for long content readability */
    .carrera p, .carrera li { font-size: 14px; line-height: 1.4; }
    .section h1 { margin-bottom: 6px; }
  </style>
  <script>
    function showSection(id) {
      document.querySelectorAll('.section').forEach(sec => sec.style.display = 'none');
      document.getElementById(id).style.display = 'block';
      window.scrollTo(0, 0);
    }
    function goBack() {
      document.querySelectorAll('.section').forEach(sec => sec.style.display = 'none');
      document.getElementById('home').style.display = 'block';
      window.scrollTo(0, 0);
    }
  </script>
</head>
<body>
  <div id="home" class="section" style="display:block;">
    <h1>Universidades Públicas de Colombia</h1>
    <p>Aquí encontrarás información sobre inscripciones, materias y oportunidades de trabajo.</p>

    <div class="container">
      <div class="card" onclick="showSection('umng')">
        <h2>Universidad Militar Nueva Granada</h2>
        <p>Formación con enfoque en ciencia y disciplina</p>
      </div>

      <div class="card" onclick="showSection('upn')">
        <h2>Universidad Pedagógica Nacional</h2>
        <p>Formación para la educación del país</p>
      </div>

      <div class="card" onclick="showSection('ucundinamarca')">
        <h2>Universidad de Cundinamarca</h2>
        <p>Educación pública regional con impacto local</p>
      </div>

      <div class="card" onclick="showSection('unal')">
        <h2>Universidad Nacional de Colombia</h2>
        <p>Universidad pública con amplia oferta académica</p>
      </div>

      <div class="card" onclick="showSection('udistrital')">
        <h2>Universidad Distrital Francisco José de Caldas</h2>
        <p>Universidad pública de Bogotá</p>
      </div>
    </div>
  </div>

  <!-- ========================= UMNG ========================= -->
  <div id="umng" class="section">
    <h1>Universidad Militar Nueva Granada</h1>
    <p>Información completa por carrera (inscripciones, materias y trabajo)</p>
    <div class="carreras">

      <!-- UMNG - ARQUITECTURA -->
      <div class="carrera">
        <h3>Arquitectura</h3>

        <p><b>Inscripciones — Fechas aproximadas y proceso</b></p>
        <ul>
          <li><b>Convocatoria pública:</b> Enero - febrero (publicación oficial de la convocatoria).</li>
          <li><b>Registro / Preinscripción en línea:</b> Febrero - marzo (llenar formulario en la plataforma de admisiones).</li>
          <li><b>Pago derechos de inscripción:</b> Marzo (recibo generado en la plataforma; monto variable ~120.000-140.000 COP).</li>
          <li><b>Exámenes / pruebas:</b> Abril — prueba de aptitud (dibujo técnico y capacidad espacial) y/o examen institucional.</li>
          <li><b>Entrevistas y portafolio:</b> Abril - mayo — entrevista con el comité académico y entrega/defensa de portafolio si aplica.</li>
          <li><b>Resultados provisionales:</b> Mayo.</li>
          <li><b>Matrícula y asignación de cupos:</b> Junio - Julio (inscripción de admitidos y entrega de documentos físicos).</li>
          <li><b>Inicio de clases:</b> Agosto (primer semestre).</li>
        </ul>

        <p><b>Requisitos (documentos y pasos detallados)</b></p>
        <ul>
          <li>Formulario de inscripción en línea completado (datos personales, programa y modalidad).</li>
          <li>Pago de derechos de inscripción y recibo digitalizado.</li>
          <li>Fotocopia legible de la cédula (o tarjeta de identidad para menores según la universidad).</li>
          <li>Diploma de bachiller o acta de grado (fotocopia, autenticada si la universidad lo requiere).</li>
          <li>Certificado de notas de secundaria (últimos años) o historial académico.</li>
          <li>Resultado ICFES (Saber 11) — se recomienda puntaje superior a 300; algunas facultades piden puntajes por áreas (matemáticas, lectura).</li>
          <li>Portafolio de trabajos (dibujos, maquetas, bocetos) en formato PDF o físico según convocatoria (mín. 5 trabajos de calidad representativa).</li>
          <li>Prueba de aptitud en dibujo técnico (puede ser presencial o en línea con ejercicios cronometrados).</li>
          <li>Entrevista individual con profesores (evaluación de motivación, proyecto de vida y habilidades).</li>
          <li>Examen médico o certificado de salud (en algunas convocatorias se pide aptitud física mínima).</li>
          <li>Certificados adicionales si aplica (curso técnico, experiencia laboral relacionada, premios o menciones).</li>
          <li>Para aspirantes extranjeros: copia de pasaporte, visa de estudiante y convalidación del título de bachiller.</li>
        </ul>

        <p><b>Materias (plan típico y materias clave)</b></p>
        <ul>
          <li>Semestres iniciales: Dibujo I & II, Geometría descriptiva, Taller de proyectos I.</li>
          <li>Fundamentales: Historia de la arquitectura, Teoría del diseño, Materiales y técnicas constructivas.</li>
          <li>Técnicas avanzadas: Estructuras, Instalaciones, Tecnología de la construcción.</li>
          <li>Especialización práctica: Urbanismo, Gestión de proyectos, Diseño sostenible y bioclimático.</li>
          <li>Herramientas digitales: AutoCAD, Revit, modelado 3D, BIM, representación digital y maquetación.</li>
        </ul>

        <p><b>Trabajo — Salidas profesionales y recomendaciones</b></p>
        <ul>
          <li>Proyectos en oficinas de arquitectura y estudios de diseño.</li>
          <li>Consultoría en construcción sostenible, gestión patrimonial y urbanismo.</li>
          <li>Cargos en entidades públicas: planeación municipal, secretarías de vivienda y patrimonio.</li>
          <li>Proyectos de infraestructura civil y diseño para entidades de defensa (ámbito propio UMNG).</li>
          <li>Emprendimiento: estudios de diseño, consultorías independientes, construcción modular.</li>
          <li>Recomendaciones: desarrollar portafolio continuo, aprender BIM y habilidades de presentación, realizar prácticas profesionales desde el 3er o 4º año.</li>
        </ul>
      </div>

      <!-- UMNG - LENGUAJE -->
      <div class="carrera">
        <h3>Lenguaje (Filología / Lengua y Literatura)</h3>

        <p><b>Inscripciones — Fechas aproximadas y proceso</b></p>
        <ul>
          <li><b>Convocatoria:</b> Diciembre - Enero (publicación de la Facultad).</li>
          <li><b>Registro:</b> Enero - Febrero (registro en línea y pago de derechos).</li>
          <li><b>Pruebas/ensayos:</b> Febrero - Marzo — entrega de ensayo y/o prueba escrita de comprensión y redacción.</li>
          <li><b>Entrevistas:</b> Marzo — entrevista con el comité de lenguaje (habilidades comunicativas).</li>
          <li><b>Resultados y matrícula:</b> Abril - Mayo; matrícula en Junio - Julio para inicio de semestre en Agosto.</li>
        </ul>

        <p><b>Requisitos (detallado)</b></p>
        <ul>
          <li>Formulario de inscripción online.</li>
          <li>Pago de derechos de inscripción (comprobante).</li>
          <li>Fotocopia de documento de identidad y diploma de bachiller o acta de grado.</li>
          <li>Resultado Saber 11 — se valoran puntajes en Lectura Crítica y Sociales.</li>
          <li>Ensayo original (2-4 páginas) sobre tema de literatura o problemas del lenguaje — algunas convocatorias exigen formato y extensión específica.</li>
          <li>Prueba de comprensión lectora y expresión escrita (puede ser eliminatoria o clasificatoria).</li>
          <li>Entrevista personal (evaluación de motivación académica y aptitudes docentes/investigativas).</li>
          <li>Cartas de recomendación o certificados de cursos afines (opcional pero valorado).</li>
        </ul>

        <p><b>Materias</b></p>
        <ul>
          <li>Lingüística general y aplicada</li>
          <li>Historia de la lengua española</li>
          <li>Teoría y crítica literaria</li>
          <li>Semántica y pragmática</li>
          <li>Didáctica de la lengua y pedagogía</li>
          <li>Metodologías de investigación en humanidades</li>
        </ul>

        <p><b>Trabajo — Salidas y recomendaciones</b></p>
        <ul>
          <li>Docencia (básica, media y superior), diseño curricular y formación de profesores.</li>
          <li>Edición y corrección de estilo en editoriales y medios.</li>
          <li>Investigación académica, producción de proyectos culturales y gestión de bibliotecas.</li>
          <li>Traducción, redacción técnica y consultorías en comunicación institucional.</li>
          <li>Recomendaciones: publicar artículos, participar en proyectos de investigación y prácticas en editoriales o centros culturales.</li>
        </ul>
      </div>

      <!-- UMNG - DISEÑO -->
      <div class="carrera">
        <h3>Diseño Gráfico / Diseño Visual</h3>

        <p><b>Inscripciones — Fechas aproximadas y proceso</b></p>
        <ul>
          <li><b>Convocatoria:</b> Febrero - Marzo (primera convocatoria) y Agosto - Septiembre (segunda convocatoria).</li>
          <li><b>Registro y pago:</b> Marzo / Septiembre — inscripción en línea y cumplimiento de plazos de pago.</li>
          <li><b>Portafolio y prueba práctica:</b> Entrega de portafolio digital (PDF) y realización de prueba creativa presencial o en línea.</li>
          <li><b>Entrevista:</b> Evaluación de trayectoria, motivación y aptitud creativa.</li>
          <li><b>Matrícula:</b> Junio - Julio (según convocatoria) para inicio de semestre en Agosto.</li>
        </ul>

        <p><b>Requisitos (todo lo que piden habitualmente)</b></p>
        <ul>
          <li>Formulario de inscripción completo en la plataforma institucional.</li>
          <li>Comprobante de pago de derechos de inscripción.</li>
          <li>Documento de identidad y diploma/acta de grado de bachiller.</li>
          <li>Portafolio mínimo 5-8 trabajos (ilustración, branding, diseño editorial, UI, fotografía) en PDF o enlace a portafolio en línea.</li>
          <li>Prueba práctica (diseño bajo tiempo limitado, ejercicios de composición y creatividad).</li>
          <li>Entrevista personal o defensa del portafolio.</li>
          <li>Certificados de cursos relacionados (opcional y valorado).</li>
        </ul>

        <p><b>Materias</b></p>
        <ul>
          <li>Fundamentos del diseño</li>
          <li>Tipografía y diagramación</li>
          <li>Ilustración digital y tradicional</li>
          <li>Diseño de interacción (UX/UI)</li>
          <li>Animación 2D/3D y motion graphics</li>
          <li>Producción gráfica e impresión</li>
        </ul>

        <p><b>Trabajo — Ámbitos y consejos</b></p>
        <ul>
          <li>Agencias de publicidad, estudios de branding, departamentos de marketing de empresas.</li>
          <li>Desarrollo de aplicaciones y diseño UX/UI en empresas tecnológicas.</li>
          <li>Freelance: identidad visual, ilustración, diseño editorial y packaging.</li>
          <li>Productoras audiovisuales y estudios de animación.</li>
          <li>Recomendaciones: construir portafolio online (Behance/Dribbble), aprender herramientas Adobe y Figma, y participar en proyectos reales (prácticas, voluntariados, concursos).</li>
        </ul>
      </div>

    </div>
    <span class="back" onclick="goBack()">⬅ Volver</span>
  </div>

  <!-- ========================= UPN ========================= -->
  <div id="upn" class="section">
    <h1>Universidad Pedagógica Nacional</h1>
    <p>Información completa por carrera (inscripciones, materias y trabajo)</p>
    <div class="carreras">

      <!-- UPN - ARQUITECTURA -->
      <div class="carrera">
        <h3>Arquitectura</h3>

        <p><b>Inscripciones — Fechas aproximadas y proceso</b></p>
        <ul>
          <li>Convocatoria: Febrero - Marzo (publicación web y redes). Revísala con anticipación.</li>
          <li>Registro/Preinscripción: Marzo - Abril (formulario en línea y subida de documentos).</li>
          <li>Pago inscripción: aproximadamente durante el periodo de registro (el valor lo indica la convocatoria).</li>
          <li>Pruebas: Abril - Mayo — ejercicios prácticos de diseño y entrevista académica.</li>
          <li>Resultados: Junio.</li>
          <li>Matrícula: Julio - Agosto; inicio de clases en Agosto/Febrero según semestre.</li>
        </ul>

        <p><b>Requisitos (completos)</b></p>
        <ul>
          <li>Formulario de preinscripción debidamente completado.</li>
          <li>Comprobante pago de derechos de inscripción (valor según convocatoria).</li>
          <li>Fotocopia de la cédula, diploma/acta de grado.</li>
          <li>Certificado ICFES (Saber 11) — se recomienda puntaje competitivo.</li>
          <li>Entrega de portafolio (dibujos, proyectos, evidencias de interés por la arquitectura).</li>
          <li>Realización de taller práctico o prueba de aptitud (según convocatoria).</li>
          <li>Entrevista con el comité de admisión (evaluación de perfil y vocación).</li>
          <li>Certificados de cursos o experiencia en autocad, modelado 3D (valorados).</li>
        </ul>

        <p><b>Materias</b></p>
        <ul>
          <li>Taller de proyectos (progresivo por semestres)</li>
          <li>Historia de la arquitectura y patrimonio</li>
          <li>Urbanismo comunitario</li>
          <li>Construcción sostenible y tecnologías</li>
          <li>Prácticas de taller y gestión de obra</li>
        </ul>

        <p><b>Trabajo</b></p>
        <ul>
          <li>Diseño y dirección de proyectos de equipamiento educativo, espacios públicos y comunitarios.</li>
          <li>Investigación en arquitectura pedagógica y diseño de espacios educativos.</li>
          <li>Consultorías en proyectos urbanísticos con enfoque social.</li>
          <li>Docencia y formación en diseño de ambientes de aprendizaje.</li>
        </ul>
      </div>

      <!-- UPN - LENGUAJE -->
      <div class="carrera">
        <h3>Lenguaje</h3>

        <p><b>Inscripciones — Fechas aproximadas y proceso</b></p>
        <ul>
          <li>Convocatoria: Enero - Febrero.</li>
          <li>Registro en línea: Febrero.</li>
          <li>Entrega de ensayo y prueba escrita: Febrero - Marzo.</li>
          <li>Entrevista pedagógica (si aplica): Marzo - Abril.</li>
          <li>Resultados y matrícula: Abril - Mayo.</li>
        </ul>

        <p><b>Requisitos</b></p>
        <ul>
          <li>Formulario de inscripción en la plataforma oficial.</li>
          <li>Comprobante de pago de inscripción.</li>
          <li>Documento de identidad y diploma de bachiller.</li>
          <li>ICFES (Saber 11) — se valoran puntajes en lectura crítica.</li>
          <li>Ensayo crítico o muestra de producción escrita (3 páginas).</li>
          <li>Entrevista sobre vocación pedagógica y experiencia con niños/jóvenes (opcional pero valorada).</li>
        </ul>

        <p><b>Materias</b></p>
        <ul>
          <li>Didáctica de la lengua</li>
          <li>Literatura infantil y juvenil</li>
          <li>Evaluación y planificación curricular</li>
          <li>Políticas educativas y formación docente</li>
        </ul>

        <p><b>Trabajo</b></p>
        <ul>
          <li>Docencia en educación básica y media.</li>
          <li>Formación docente y creación de proyectos pedagógicos.</li>
          <li>Elaboración de material didáctico y editorial educativo.</li>
          <li>Gestión de proyectos culturales y de fomento de lectura.</li>
        </ul>
      </div>

      <!-- UPN - DISEÑO -->
      <div class="carrera">
        <h3>Diseño Gráfico / Diseño para la Educación</h3>

        <p><b>Inscripciones — Fechas aproximadas y proceso</b></p>
        <ul>
          <li>Convocatoria: Mayo - Julio (según calendario académico para ingreso en agosto).</li>
          <li>Registro/portafolio: Julio (subir portafolio online y cumplir requisitos formales).</li>
          <li>Prueba práctica y/o entrevista: Julio - Agosto.</li>
          <li>Matrícula: Agosto (según resultados).</li>
        </ul>

        <p><b>Requisitos</b></p>
        <ul>
          <li>Formulario de inscripción en línea.</li>
          <li>Comprobante de pago (derechos de inscripción).</li>
          <li>Portafolio (mín. 5 trabajos) con proyectos vinculados a la educación o mediación didáctica (valorado).</li>
          <li>Examen práctico: diseño de pieza pedagógica o resolución de reto visual.</li>
          <li>Entrevista sobre interés en educación y diseño.</li>
        </ul>

        <p><b>Materias</b></p>
        <ul>
          <li>Diseño pedagógico</li>
          <li>Producción de recursos didácticos</li>
          <li>Ilustración educativa</li>
          <li>Comunicación visual para la enseñanza</li>
        </ul>

        <p><b>Trabajo</b></p>
        <ul>
          <li>Creación de material educativo, libros y recursos interactivos.</li>
          <li>Asesoría a instituciones educativas y editoriales.</li>
          <li>Gestión cultural y proyectos de comunicación para la educación.</li>
        </ul>
      </div>

    </div>
    <span class="back" onclick="goBack()">⬅ Volver</span>
  </div>

  <!-- ========================= UCUNDINAMARCA ========================= -->
  <div id="ucundinamarca" class="section">
    <h1>Universidad de Cundinamarca</h1>
    <p>Información completa por carrera (inscripciones, materias y trabajo)</p>
    <div class="carreras">

      <!-- CUNDINAMARCA - ARQUITECTURA -->
      <div class="carrera">
        <h3>Arquitectura</h3>

        <p><b>Inscripciones — Fechas aproximadas y proceso</b></p>
        <ul>
          <li>Convocatoria: Enero - Febrero (principal) y Agosto - Septiembre (segunda).</li>
          <li>Registro y pago: Febrero - Marzo o Agosto - Septiembre).</li>
          <li>Evaluaciones: Marzo - Abril — prueba de aptitud y entrevista local con énfasis en proyectos regionales.</li>
          <li>Matrícula: Mayo - Junio; para segundo semestre Octubre - Noviembre.</li>
        </ul>

        <p><b>Requisitos</b></p>
        <ul>
          <li>Inscripción en plataforma institucional y pago del recibo.</li>
          <li>ICFES (recomendado mínimo 280) y certificado de notas.</li>
          <li>Portafolio y/o prueba de dibujo según convocatoria.</li>
          <li>Entrevista con el jurado académico.</li>
          <li>Documentos de identidad y diploma de bachiller.</li>
        </ul>

        <p><b>Materias</b></p>
        <ul>
          <li>Diseño arquitectónico</li>
          <li>Topografía y geotecnia</li>
          <li>Construcción y materiales</li>
          <li>Proyectos municipales y regionales</li>
        </ul>

        <p><b>Trabajo</b></p>
        <ul>
          <li>Diseño y supervisión de obras regionales y municipales.</li>
          <li>Consultoría para proyectos de vivienda de interés social.</li>
          <li>Trabajo en entidades regionales de planeación.</li>
        </ul>
      </div>

      <!-- CUNDINAMARCA - LENGUAJE -->
      <div class="carrera">
        <h3>Lenguaje</h3>

        <p><b>Inscripciones — Fechas aproximadas y proceso</b></p>
        <ul>
          <li>Convocatoria anual: Junio - Julio (según campus).</li>
          <li>Pruebas escritas y entrevista: Julio - Agosto.</li>
          <li>Matrícula: Agosto - Septiembre.</li>
        </ul>

        <p><b>Requisitos</b></p>
        <ul>
          <li>Formulario de inscripción y comprobante de pago.</li>
          <li>ICFES (Saber 11) con desempeño en lectura y comunicación.</li>
          <li>Prueba de redacción o ensayo solicitado por la facultad.</li>
        </ul>

        <p><b>Materias</b></p>
        <ul>
          <li>Comunicación oral y escrita</li>
          <li>Literatura regional y nacional</li>
          <li>Didáctica y pedagogía del lenguaje</li>
        </ul>

        <p><b>Trabajo</b></p>
        <ul>
          <li>Docencia en primaria y secundaria, coordinación de proyectos de lectoescritura.</li>
          <li>Medios de comunicación y producción editorial local.</li>
        </ul>
      </div>

      <!-- CUNDINAMARCA - DISEÑO -->
      <div class="carrera">
        <h3>Diseño</h3>

        <p><b>Inscripciones — Fechas aproximadas y proceso</b></p>
        <ul>
          <li>Convocatoria: Agosto - Septiembre (para ingreso en enero/febrero del siguiente año o segundo semestre).</li>
          <li>Portafolio y prueba práctica: Septiembre - Octubre.</li>
        </ul>

        <p><b>Requisitos</b></p>
        <ul>
          <li>Portafolio mínimo 5 piezas (gráfica, digital, proyecto personal).</li>
          <li>Prueba práctica en herramientas digitales y creatividad.</li>
        </ul>

        <p><b>Materias</b></p>
        <ul>
          <li>Diseño digital y web</li>
          <li>Animación básica</li>
          <li>Identidad visual y branding</li>
          <li>Producción multimedia</li>
        </ul>

        <p><b>Trabajo</b></p>
        <ul>
          <li>Empresas creativas, agencias de publicidad, estudios locales.</li>
          <li>Freelance, emprendimiento digital y proyectos de comunicación regional.</li>
        </ul>
      </div>

    </div>
    <span class="back" onclick="goBack()">⬅ Volver</span>
  </div>

  <!-- ========================= UNAL ========================= -->
  <div id="unal" class="section">
    <h1>Universidad Nacional de Colombia</h1>
    <p>Información completa por carrera (inscripciones, materias y trabajo)</p>
    <div class="carreras">

      <!-- UNAL - ARQUITECTURA -->
      <div class="carrera">
        <h3>Arquitectura</h3>

        <p><b>Inscripciones — Fechas aproximadas y proceso (modelo UNAL)</b></p>
        <ul>
          <li><b>Convocatoria anual:</b> Enero - Febrero (verificación calendario UNAL).</li>
          <li><b>Registro / Pago:</b> Febrero - Marzo (inscripción en la plataforma de admisiones, pago de derechos).</li>
          <li><b>Examen de admisión / pruebas específicas:</b> Marzo - Abril (examen general + evaluación específica para arquitectura).</li>
          <li><b>Recepción de portafolio y entrevistas:</b> Abril - Mayo (según facultad).</li>
          <li><b>Resultados y matrícula:</b> Junio - Julio.</li>
        </ul>

        <p><b>Requisitos</b></p>
        <ul>
          <li>Inscripción en la plataforma UNAL y pago de derechos.</li>
          <li>Fotocopia de documento de identidad y acta de grado.</li>
          <li>Resultado SABER 11 (ICFES) — la UNAL aplica corte por puntaje y examen interno.</li>
          <li>Portafolio recomendando trabajos escolares y personales.</li>
          <li>Examen de admisión (razonamiento cuantitativo, verbal y prueba específica).</li>
        </ul>

        <p><b>Materias</b></p>
        <ul>
          <li>Taller de proyectos I - VIII</li>
          <li>Urbanismo y ciudad</li>
          <li>Estructuras aplicadas a la arquitectura</li>
          <li>Representación digital y BIM</li>
        </ul>

        <p><b>Trabajo</b></p>
        <ul>
          <li>Amplias oportunidades en sector privado y público, investigación y docencia.</li>
          <li>Movilidad internacional y proyectos de cooperación (UNAL tiene convenios con universidades extranjeras).</li>
        </ul>
      </div>

      <!-- UNAL - LENGUAJE -->
      <div class="carrera">
        <h3>Lenguaje</h3>

        <p><b>Inscripciones — Fechas aproximadas y proceso</b></p>
        <ul>
          <li>Convocatoria UNAL: Enero (registro y pago).</li>
          <li>Examen UNAL (admisión general): Marzo - Abril.</li>
          <li>Pruebas adicionales: Ensayo y entrevista (según facultad de humanidades).</li>
          <li>Resultados: Mayo - Junio; matrícula según campus.</li>
        </ul>

        <p><b>Requisitos</b></p>
        <ul>
          <li>Inscripción en la plataforma de admisiones de la UNAL y pago de derechos.</li>
          <li>Documento de identidad y diploma de bachiller.</li>
          <li>Ensayo y/o prueba de aptitud para el programa.</li>
        </ul>

        <p><b>Materias</b></p>
        <ul>
          <li>Lingüística teórica y aplicada</li>
          <li>Literaturas comparadas</li>
          <li>Metodologías de investigación en humanidades</li>
        </ul>

        <p><b>Trabajo</b></p>
        <ul>
          <li>Investigación, docencia a nivel universitario, producción editorial y consultoría lingüística.</li>
        </ul>
      </div>

      <!-- UNAL - DISEÑO -->
      <div class="carrera">
        <h3>Diseño</h3>

        <p><b>Inscripciones — Fechas aproximadas y proceso</b></p>
        <ul>
          <li>Convocatoria: Marzo - Abril (según facultad). Registro y pago en plataforma UNAL.</li>
          <li>Portafolio y examen práctico: Abril - Mayo (presentación y evaluación por docentes).</li>
          <li>Matrícula: Junio - Julio.</li>
        </ul>

        <p><b>Requisitos</b></p>
        <ul>
          <li>Formulario de inscripción UNAL + pago de derechos.</li>
          <li>Portafolio (trabajos personales y académicos).</li>
          <li>Examen práctico de diseño y entrevista.</li>
        </ul>

        <p><b>Materias</b></p>
        <ul>
          <li>Diseño gráfico avanzado</li>
          <li>Diseño de producto</li>
          <li>Teoría del color y experimentación</li>
          <li>Proyectos de diseño integrados</li>
        </ul>

        <p><b>Trabajo</b></p>
        <ul>
          <li>Amplia salida en industria creativa, investigación en diseño, emprendimiento y consultoría.</li>
        </ul>
      </div>

    </div>
    <span class="back" onclick="goBack()">⬅ Volver</span>
  </div>

  <!-- ========================= UDISTRITAL ========================= -->
  <div id="udistrital" class="section">
    <h1>Universidad Distrital Francisco José de Caldas</h1>
    <p>Información completa por carrera (inscripciones, materias y trabajo)</p>
    <div class="carreras">

      <!-- UDISTRITAL - ARQUITECTURA -->
      <div class="carrera">
        <h3>Arquitectura</h3>

        <p><b>Inscripciones — Fechas aproximadas y proceso</b></p>
        <ul>
          <li>Convocatoria: Marzo - Abril (consultar calendario de la Distrital).</li>
          <li>Registro en línea y pago: Abril - Mayo.</li>
          <li>Pruebas de aptitud: Mayo - Junio — examen técnico y entrevista.</li>
          <li>Matrícula: Julio - Agosto.</li>
        </ul>

        <p><b>Requisitos</b></p>
        <ul>
          <li>Formulario en plataforma de admisiones de la Universidad Distrital.</li>
          <li>Comprobante de pago de inscripción.</li>
          <li>Documento de identidad y diploma de bachiller.</li>
          <li>Prueba práctica (dibujo, representación espacial) y entrevista con docentes.</li>
          <li>Portafolio (valorado especialmente para aspirantes con formación artística o técnica previa).</li>
        </ul>

        <p><b>Materias</b></p>
        <ul>
          <li>Arquitectura urbana</li>
          <li>Diseño bioclimático</li>
          <li>Construcción avanzada</li>
          <li>Proyecto integrador final</li>
        </ul>

        <p><b>Trabajo</b></p>
        <ul>
          <li>Planeación urbana en Bogotá, consultorías técnicas, proyectos urbanos y de vivienda social.</li>
        </ul>
      </div>

      <!-- UDISTRITAL - LENGUAJE -->
      <div class="carrera">
        <h3>Lenguaje</h3>

        <p><b>Inscripciones — Fechas aproximadas y proceso</b></p>
        <ul>
          <li>Convocatoria: Mayo - Junio.</li>
          <li>Registro y entrega de prueba / ensayo: Junio - Julio.</li>
          <li>Matrícula: Julio - Agosto.</li>
        </ul>

        <p><b>Requisitos</b></p>
        <ul>
          <li>Formulario de inscripción.</li>
          <li>Ensayo crítico o muestra de escritura (3 páginas mínimo).</li>
          <li>Entrevista y/o prueba oral (según convocatoria).</li>
          <li>ICFES con puntaje destacado en lectura crítica (valorado).</li>
        </ul>

        <p><b>Materias</b></p>
        <ul>
          <li>Comunicación educativa</li>
          <li>Literatura comparada</li>
          <li>Didáctica de la lengua</li>
        </ul>

        <p><b>Trabajo</b></p>
        <ul>
          <li>Docencia, producción de contenidos pedagógicos, trabajo en medios educativos y culturales.</li>
        </ul>
      </div>

      <!-- UDISTRITAL - DISENO -->
      <div class="carrera">
        <h3>Diseño</h3>

        <p><b>Inscripciones — Fechas aproximadas y proceso</b></p>
        <ul>
          <li>Convocatoria anual: Junio - Julio (según programa).</li>
          <li>Registro y portafolio: Julio - Agosto.</li>
          <li>Prueba práctica y entrevista: Agosto - Septiembre.</li>
        </ul>

        <p><b>Requisitos</b></p>
        <ul>
          <li>Portafolio digital mínimo 8 piezas (ilustración, branding, diseño interactivo, motion).</li>
          <li>Examen práctico de creatividad y resolución de problema de diseño.</li>
          <li>Entrevista con el jurado académico.</li>
        </ul>

        <p><b>Materias</b></p>
        <ul>
          <li>Diseño multimedia</li>
          <li>Animación digital</li>
          <li>Diseño de interacción</li>
          <li>Proyectos integradores en medios visuales</li>
        </ul>

        <p><b>Trabajo</b></p>
        <ul>
          <li>Productoras audiovisuales, agencias de publicidad, cine, empresas tecnológicas (UX/UI).</li>
          <li>Recomendación: desarrollar portafolio profesional y saber gestionar clientes y proyectos.</li>
        </ul>
      </div>

    </div>
    <span class="back" onclick="goBack()">⬅ Volver</span>
  </div>

  <script>
    // nada especial en JS: las secciones se muestran con showSection / goBack
    // (código arriba)
  </script>
</body>
</html>
