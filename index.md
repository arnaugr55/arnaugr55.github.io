---
---

<link rel="stylesheet" href="/custom.css">

<nav class="site-nav" aria-label="Navegació principal">
  <a class="site-nav__brand" href="/">AG<span>.</span></a>
  <div class="site-nav__links">
    <a href="#projectes">Projectes</a>
    <a href="#skills">Skills</a>
    <a href="#sobre-mi">Sobre mi</a>
    <a href="#contacte">Contacte</a>
  </div>
</nav>

<div class="portfolio">
  <section class="hero" id="inici">
    <p class="eyebrow"><span class="status-dot"></span> Portfolio personal</p>
    <h1>Arnau Garriga Riba<br><span>Data Portfolio</span></h1>
    <p class="hero__intro">Apassionat pel món de les dades. Dedico part del meu temps lliure a desenvolupar projectes personals amb l'objectiu d'ampliar els meus coneixements, explorar noves eines i tecnologies, i aprofundir en temes que m'interessen.</p>
    <div class="hero__actions">
      <a class="button button--primary" href="#projectes">Explora els projectes <span aria-hidden="true">↓</span></a>
      <a class="button button--text" href="mailto:agarrigariba@gmail.com">Parlem <span aria-hidden="true">↗</span></a>
    </div>
    <div class="hero__socials">
      <a href="https://github.com/arnaugr55">GitHub <span aria-hidden="true">↗</span></a>
      <a href="https://www.linkedin.com/in/arnau-garriga-riba-9304a5216/">LinkedIn <span aria-hidden="true">↗</span></a>
      <a href="mailto:agarrigariba@gmail.com">Email <span aria-hidden="true">↗</span></a>
    </div>
  </section>

  <section class="section" id="projectes">
    <div class="section-heading">
      <div>
        <p class="eyebrow">Una selecció del que he fet</p>
        <h2>Projectes destacats</h2>
      </div>
      <span class="section-count">01 — 06</span>
    </div>

    <div class="roulette">
      <div class="roulette__machine">
        <p class="roulette__caption">Deixa que la sort triï</p>
        <div class="roulette__wheel-wrap">
          <span class="roulette__pointer" aria-hidden="true"></span>
          <div class="roulette__wheel" id="project-wheel" role="img" aria-label="Ruleta amb sis projectes">
            <span class="roulette__label roulette__label--one">STRAVA</span>
            <span class="roulette__label roulette__label--two">UCL</span>
            <span class="roulette__label roulette__label--three">FLAGS</span>
            <span class="roulette__label roulette__label--four">XAPES</span>
            <span class="roulette__label roulette__label--five">WORDLE</span>
            <span class="roulette__label roulette__label--six">PUZZLE</span>
            <span class="roulette__hub">GIRA</span>
          </div>
        </div>
        <button class="button button--primary roulette__button" id="spin-project" type="button">Gira la ruleta <span aria-hidden="true">↻</span></button>
      </div>

      <article class="roulette-result" id="roulette-result" aria-live="polite" aria-busy="false">
        <div class="roulette-result__visual">
          <img class="roulette-result__image" id="roulette-image" alt="" hidden>
          <p class="roulette-result__placeholder" id="roulette-placeholder">Gira la ruleta i descobreix un projecte.</p>
        </div>
        <div class="roulette-result__body">
          <p class="project-card__type" id="roulette-type">El projecte aleatori</p>
          <h3 id="roulette-title">Quin serà el següent?</h3>
          <p id="roulette-description">Hi trobaràs una breu presentació i una imatge del projecte escollit.</p>
          <a class="text-link roulette-result__link" id="roulette-link" href="#" hidden>Veure el projecte <span aria-hidden="true">↗</span></a>
        </div>
      </article>
    </div>

    <div class="project-grid">
      <a class="project-card project-card--featured" href="/Strava/">
        <div class="project-card__top"><span class="project-number">01</span><span class="project-arrow" aria-hidden="true">↗</span></div>
        <p class="project-card__type">Dades · Visualització</p>
        <h3>Strava Dashboard</h3>
        <p>Un dashboard interactiu per explorar activitats, rutes, muntanyes i estadístiques personals a partir de dades de Strava.</p>
        <div class="tag-list"><span>Python</span><span>Power BI</span><span>Data viz</span></div>
      </a>

      <a class="project-card" href="/Simulació%20UCL/">
        <div class="project-card__top"><span class="project-number">02</span><span class="project-arrow" aria-hidden="true">↗</span></div>
        <p class="project-card__type">Simulació · Esports</p>
        <h3>Simulació de la Champions</h3>
        <p>Simulació de la competició, des de la fase de lliga fins a la final, amb resultats i classificacions generats automàticament.</p>
        <div class="tag-list"><span>Python</span><span>Flask</span><span>Simulació</span></div>
      </a>

      <a class="project-card" href="/Flags_Similarity/">
        <div class="project-card__top"><span class="project-number">03</span><span class="project-arrow" aria-hidden="true">↗</span></div>
        <p class="project-card__type">Machine learning · Grafs</p>
        <h3>Flags Similarity</h3>
        <p>Quines banderes s’assemblen més? Un model KNN troba similituds i les connecta en visualitzacions de grafs.</p>
        <div class="tag-list"><span>Python</span><span>KNN</span><span>Jupyter</span></div>
      </a>

      <a class="project-card" href="/Xapes/">
        <div class="project-card__top"><span class="project-number">04</span><span class="project-arrow" aria-hidden="true">↗</span></div>
        <p class="project-card__type">Automatització · Dades</p>
        <h3>Col·lecció de xapes</h3>
        <p>Eines per organitzar una col·lecció, obtenir imatges, explorar mapes i calcular la probabilitat de trobar xapes repetides.</p>
        <div class="tag-list"><span>Python</span><span>Excel</span><span>Web scraping</span></div>
      </a>

      <a class="project-card" href="https://github.com/arnaugr55/Wordle-solver">
        <div class="project-card__top"><span class="project-number">05</span><span class="project-arrow" aria-hidden="true">↗</span></div>
        <p class="project-card__type">Algorismes · Joc</p>
        <h3>Wordle Solver</h3>
        <p>Un assistent que analitza les possibles solucions i proposa la millor paraula per al següent intent.</p>
        <div class="tag-list"><span>Python</span><span>Algorismes</span></div>
      </a>

      <a class="project-card" href="https://github.com/arnaugr55/Puzzle_solver-CAT-">
        <div class="project-card__top"><span class="project-number">06</span><span class="project-arrow" aria-hidden="true">↗</span></div>
        <p class="project-card__type">Visió per computador</p>
        <h3>Solucionador de puzzles</h3>
        <p>Un projecte de visió per computador que separa les peces d’un puzzle i n’identifica la posició correcta.</p>
        <div class="tag-list"><span>MATLAB</span><span>Computer vision</span></div>
      </a>
    </div>
  </section>

  <section class="section skills-section" id="skills">
    <div class="section-heading">
      <div>
        <p class="eyebrow">On aporto més valor</p>
        <h2>Skills i eines</h2>
      </div>
      <span class="section-count">01 — 03 · PRINCIPALS</span>
    </div>

    <div class="skill-grid">
      <article class="skill-card skill-card--featured">
        <span class="skill-card__number">01</span>
        <p class="skill-card__label">Skill principal</p>
        <h3>Python</h3>
        <p>El meu llenguatge principal per treballar amb dades, crear eines i automatitzar tasques.</p>
        <div class="tag-list"><span>Pandas</span><span>Jupyter</span><span>Automatització</span></div>
      </article>

      <article class="skill-card">
        <span class="skill-card__number">02</span>
        <p class="skill-card__label">Dades</p>
        <h3>Anàlisi de dades</h3>
        <p>Preparar, analitzar i connectar dades per respondre preguntes i trobar-hi patrons.</p>
        <div class="tag-list"><span>Data wrangling</span><span>Estadística</span><span>KNN</span></div>
      </article>

      <article class="skill-card">
        <span class="skill-card__number">03</span>
        <p class="skill-card__label">Comunicació</p>
        <h3>Visualització de dades</h3>
        <p>Convertir resultats en dashboards, mapes i visualitzacions interactives i fàcils d’explorar.</p>
        <div class="tag-list"><span>Power BI</span><span>Dashboards</span><span>Mapes</span></div>
      </article>
    </div>

    <div class="skills-more">
      <h3>Altres àrees i eines</h3>
      <div class="skill-chips" aria-label="Altres skills i eines">
        <span>Machine learning</span>
        <span>Algorismes</span>
        <span>Web scraping</span>
        <span>Flask</span>
        <span>Excel</span>
        <span>Computer vision</span>
        <span>MATLAB</span>
        <span>Jupyter Notebook</span>
      </div>
    </div>
  </section>

  <section class="about-section" id="sobre-mi">
    <div>
      <p class="eyebrow">Una mica sobre mi</p>
      <h2>Idees, dades i ganes d'explorar</h2>
    </div>
    <div class="about-section__copy">
      <p>Aquest portfolio recull projectes personals i acadèmics en què experimento amb dades, codi i visualització. M’agrada aprendre fent i convertir preguntes en projectes que es puguin explorar.</p>
      <p>Actualment, els meus interessos passen per Python, l’anàlisi de dades i les eines que ajuden a comunicar resultats de manera clara.</p>
      <p>També incorporo la intel·ligència artificial en el meu procés de treball, utilitzant-la com a eina de suport per agilitzar el desenvolupament, explorar noves idees, resoldre problemes i facilitar l'aprenentatge de nous conceptes.</p>
    </div>
  </section>

  <section class="map-section">
    <div class="section-heading">
      <div>
        <p class="eyebrow">Projecte en curs</p>
        <h2>Música i llocs de Catalunya</h2>
      </div>
      <a class="text-link" href="/resources/Spotify/mapa_artistes.html">Obre el mapa <span aria-hidden="true">↗</span></a>
    </div>
    <p class="map-section__intro">Un mapa interactiu d’artistes i grups, creat a partir de dades de Spotify.</p>
    <div class="map-frame">
      <button class="map-fullscreen" type="button" aria-label="Obre el mapa a pantalla completa">⛶</button>
      <iframe src="/resources/Spotify/mapa_artistes.html" title="Mapa interactiu d'artistes de Catalunya" loading="lazy"></iframe>
    </div>
  </section>

</div>

<script>
  const mapFrame = document.querySelector(".map-frame");
  const fullscreenButton = document.querySelector(".map-fullscreen");

  fullscreenButton.addEventListener("click", async () => {
    if (document.fullscreenElement) {
      await document.exitFullscreen();
    } else {
      await mapFrame.requestFullscreen();
    }
  });

  document.addEventListener("fullscreenchange", () => {
    const isFullscreen = document.fullscreenElement === mapFrame;
    fullscreenButton.textContent = isFullscreen ? "×" : "⛶";
    fullscreenButton.setAttribute(
      "aria-label",
      isFullscreen ? "Surt de pantalla completa" : "Obre el mapa a pantalla completa"
    );
  });

  const projects = [
    {
      title: "Strava Dashboard",
      type: "Dades · Visualització",
      description: "Un dashboard interactiu per explorar activitats, rutes, muntanyes i estadístiques personals a partir de dades de Strava.",
      image: "/Strava/resources/running_people.jpg",
      imageAlt: "Captura del dashboard d'activitats de Strava",
      url: "/Strava/"
    },
    {
      title: "Simulació de la Champions",
      type: "Simulació · Esports",
      description: "Simulació de la competició, des de la fase de lliga fins a la final, amb resultats i classificacions generats automàticament.",
      image: "/Simulació%20UCL/resources/ucl_sorteo.jpg",
      imageAlt: "Imatge de la fase de lliga de la simulació de la Champions",
      url: "/Simulació%20UCL/"
    },
    {
      title: "Flags Similarity",
      type: "Machine learning · Grafs",
      description: "Un model KNN troba les banderes més semblants i les relaciona en visualitzacions de grafs.",
      image: "/Flags_Similarity/resources/world_flags.jpg",
      imageAlt: "Exemple de banderes similars a la bandera d'Espanya",
      url: "/Flags_Similarity/"
    },
    {
      title: "Col·lecció de xapes",
      type: "Automatització · Dades",
      description: "Eines per organitzar una col·lecció, obtenir imatges, explorar mapes i calcular la probabilitat de trobar xapes repetides.",
      image: "/Xapes/resources/plaques_cava.jpg",
      imageAlt: "Exemple de l'inventari de xapes en un full de càlcul",
      url: "/Xapes/"
    },
    {
      title: "Wordle Solver",
      type: "Algorismes · Joc",
      description: "Un assistent que analitza les possibles solucions i proposa la millor paraula per al següent intent.",
      image: "/Wordle_Solver/resources/wordle-joining-times-graphic.png",
      imageAlt: "Exemple d'ús del solucionador de Wordle",
      url: "https://github.com/arnaugr55/Wordle-solver"
    },
    {
      title: "Solucionador de puzzles",
      type: "Visió per computador",
      description: "Un projecte de visió per computador que separa les peces d’un puzzle i n’identifica la posició correcta.",
      image: "/Puzzle_Solver/resources/foto_final.jpg",
      imageAlt: "Imatge final del projecte de resolució de puzzles",
      url: "https://github.com/arnaugr55/Puzzle_solver-CAT-"
    }
  ];

  const wheel = document.querySelector("#project-wheel");
  const spinButton = document.querySelector("#spin-project");
  const result = document.querySelector("#roulette-result");
  const resultImage = document.querySelector("#roulette-image");
  const resultPlaceholder = document.querySelector("#roulette-placeholder");
  const resultType = document.querySelector("#roulette-type");
  const resultTitle = document.querySelector("#roulette-title");
  const resultDescription = document.querySelector("#roulette-description");
  const resultLink = document.querySelector("#roulette-link");
  let lastProjectIndex = -1;

  spinButton.addEventListener("click", () => {
    let projectIndex = Math.floor(Math.random() * projects.length);
    if (projects.length > 1 && projectIndex === lastProjectIndex) {
      projectIndex = (lastProjectIndex + 1) % projects.length;
    }
    lastProjectIndex = projectIndex;

    const project = projects[projectIndex];
    const currentRotation = Number(wheel.dataset.rotation || 0);
    const centerAngle = projectIndex * 60 + 30;
    const targetOffset = (360 - centerAngle) % 360;
    const turns = Math.ceil((currentRotation + 1800 - targetOffset) / 360);
    const targetRotation = turns * 360 + targetOffset;

    spinButton.disabled = true;
    result.setAttribute("aria-busy", "true");
    wheel.dataset.rotation = String(targetRotation);
    wheel.style.transform = "rotate(" + targetRotation + "deg)";

    wheel.addEventListener("transitionend", (event) => {
      if (event.propertyName !== "transform") {
        return;
      }

      resultImage.src = project.image;
      resultImage.alt = project.imageAlt;
      resultImage.hidden = false;
      resultPlaceholder.hidden = true;
      resultType.textContent = project.type;
      resultTitle.textContent = project.title;
      resultDescription.textContent = project.description;
      resultLink.href = project.url;
      resultLink.hidden = false;
      result.setAttribute("aria-busy", "false");
      spinButton.disabled = false;
    }, { once: true });
  });
</script>

<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-TDPH3JHKE7"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-TDPH3JHKE7');
</script>
