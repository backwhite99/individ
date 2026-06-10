[index.html](https://github.com/user-attachments/files/28802499/index.html)
<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Узбекистан — оглы или дон?</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@300;400;500;700;800&family=Space+Grotesk:wght@500;700&display=swap" rel="stylesheet">
  
  <style>
    :root {
      --bg-dark: #0a0f12;
      --bg-card: #ffffff;
      --text-dark: #121c20;
      --text-light: #f3f7f9;
      --text-muted: #7c8e96;
      --accent-cyan: #00f0ff;
      --accent-gold: #e6c875;
      --border-dark: rgba(255, 255, 255, 0.08);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      font-family: 'Plus Jakarta Sans', sans-serif;
      color: var(--text-dark);
      background-color: var(--bg-dark);
      overflow-x: hidden;
    }

    a {
      color: inherit;
      text-decoration: none;
    }

    .site-header {
      position: fixed;
      z-index: 100;
      top: 20px;
      left: 50%;
      transform: translateX(-50%);
      width: calc(100% - 40px);
      max-width: 1200px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 20px;
      padding: 16px 32px;
      background: rgba(10, 15, 18, 0.7);
      backdrop-filter: blur(20px);
      -webkit-backdrop-filter: blur(20px);
      border: 1px solid var(--border-dark);
      border-radius: 16px;
    }

    .logo {
      font-family: 'Space Grotesk', sans-serif;
      font-weight: 700;
      font-size: 20px;
      letter-spacing: -0.5px;
      color: var(--text-light);
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .logo span {
      color: var(--accent-gold);
    }

    .nav {
      display: flex;
      gap: 8px;
    }

    .nav a {
      font-size: 14px;
      font-weight: 500;
      color: var(--text-muted);
      padding: 8px 16px;
      border-radius: 8px;
      transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
    }

    .nav a:hover,
    .nav a.is-active {
      color: var(--bg-dark);
      background: var(--accent-gold);
      font-weight: 700;
      box-shadow: 0 4px 14px rgba(230, 200, 117, 0.3);
    }

    .hero {
      position: relative;
      min-height: 100vh;
      display: flex;
      align-items: center;
      padding: 140px clamp(20px, 8vw, 120px) 80px;
      color: var(--text-light);
      background-image: url("https://i.pinimg.com/736x/4f/49/44/4f4944550a55fbec9b93ba5a8a9e026e.jpg");
      background-size: cover;
      background-position: center;
    }

    .hero__overlay {
      position: absolute;
      inset: 0;
      background: linear-gradient(180deg, rgba(10,15,18,0.5) 0%, rgba(10,15,18,0.95) 100%);
      z-index: 1;
    }

    .hero__content {
      position: relative;
      z-index: 2;
      max-width: 800px;
    }

    .eyebrow {
      font-family: 'Space Grotesk', sans-serif;
      font-size: 13px;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 2px;
      color: var(--accent-cyan);
      margin-bottom: 16px;
      display: inline-block;
    }

    h1 {
      font-family: 'Space Grotesk', sans-serif;
      font-size: clamp(40px, 7vw, 84px);
      font-weight: 700;
      line-height: 1.05;
      letter-spacing: -2px;
      margin-bottom: 24px;
      background: linear-gradient(120deg, #ffffff 40%, var(--accent-gold));
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    .hero__text {
      font-size: clamp(16px, 2.5vw, 22px);
      line-height: 1.5;
      color: #b0c0c7;
      font-weight: 300;
    }

    .section {
      padding: 120px clamp(20px, 8vw, 120px);
      background-color: var(--bg-dark);
      color: var(--text-light);
    }

    .section--accent {
      background-color: #0d1519;
      border-top: 1px solid var(--border-dark);
      border-bottom: 1px solid var(--border-dark);
    }

    .section__head {
      margin-bottom: 60px;
    }

    h2 {
      font-family: 'Space Grotesk', sans-serif;
      font-size: clamp(32px, 4vw, 48px);
      font-weight: 700;
      letter-spacing: -1px;
    }

    .facts {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 30px;
    }

    .fact {
      background: rgba(255, 255, 255, 0.02);
      border: 1px solid var(--border-dark);
      padding: 40px 32px;
      border-radius: 20px;
      transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
    }

    .fact:hover {
      transform: translateY(-8px);
      background: rgba(255, 255, 255, 0.04);
      border-color: var(--accent-gold);
      box-shadow: 0 20px 40px rgba(230, 200, 117, 0.05);
    }

    .fact span {
      display: block;
      font-family: 'Space Grotesk', sans-serif;
      font-size: 40px;
      font-weight: 700;
      color: var(--accent-gold);
      margin-bottom: 24px;
    }

    h3 {
      font-family: 'Space Grotesk', sans-serif;
      font-size: 22px;
      font-weight: 700;
      margin-bottom: 12px;
    }

    .fact p {
      color: #9cb0b8;
      font-size: 15px;
      line-height: 1.6;
      font-weight: 300;
    }

    .gallery-info {
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
      margin-bottom: 40px;
    }

    .gallery-info span {
      font-size: 13px;
      font-weight: 600;
      padding: 8px 16px;
      background: rgba(255, 255, 255, 0.04);
      border: 1px solid var(--border-dark);
      border-radius: 100px;
      color: #cbdbe1;
    }

    #photoCount { border-color: var(--accent-cyan); color: var(--accent-cyan); }
    #likeCount { border-color: rgba(230, 200, 117, 0.4); }

    .gallery {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 30px;
    }

    .photo-card {
      background: var(--bg-card);
      color: var(--text-dark);
      border-radius: 24px;
      overflow: hidden;
      box-shadow: 0 10px 30px rgba(0,0,0,0.2);
      transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
    }

    .photo-card:hover {
      transform: translateY(-8px) scale(1.02);
      box-shadow: 0 20px 40px rgba(230, 200, 117, 0.15);
    }

    .photo-card img {
      display: block;
      width: 100%;
      aspect-ratio: 16 / 11;
      object-fit: cover;
      background-color: #1a262c;
    }

    .photo-card__body {
      padding: 32px;
    }

    .photo-card__body h3 {
      color: var(--text-dark);
      margin-bottom: 8px;
    }

    .photo-card__body p {
      color: #55656c;
      font-size: 14px;
      line-height: 1.5;
      margin-bottom: 24px;
      min-height: 42px;
    }

    .vote-row {
      display: flex;
      gap: 12px;
    }

    .vote-btn {
      flex: 1;
      height: 48px;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      border: 1px solid #e2e9ec;
      border-radius: 12px;
      background: #f8fafb;
      cursor: pointer;
      font-family: inherit;
      font-size: 14px;
      font-weight: 600;
      color: #55656c;
      transition: all 0.2s ease;
    }

    .vote-btn svg {
      width: 18px;
      height: 18px;
      fill: none;
      stroke: currentColor;
      stroke-width: 2;
      transition: transform 0.2s ease;
    }

    .vote-btn:hover {
      background: #edf2f4;
      color: var(--text-dark);
      border-color: #cbd6da;
    }

    .vote-btn:hover svg {
      transform: scale(1.15);
    }

    .vote-btn.is-active[data-vote="like"] {
      background: #fffbf0;
      color: #b88d14;
      border-color: #f7e3af;
    }
    .vote-btn.is-active[data-vote="like"] svg {
      fill: #e6c875;
      stroke: #e6c875;
    }

    .vote-btn.is-active[data-vote="dislike"] {
      background: #fff5f5;
      color: #e53e3e;
      border-color: #fed7d7;
    }
    .vote-btn.is-active[data-vote="dislike"] svg {
      fill: #e53e3e;
      stroke: #e53e3e;
    }

    .footer {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 20px;
      padding: 40px clamp(20px, 8vw, 120px);
      color: var(--text-muted);
      background: #060a0c;
      border-top: 1px solid var(--border-dark);
      font-size: 14px;
    }

    .footer span:first-child {
      font-family: 'Space Grotesk', sans-serif;
      font-weight: 700;
      color: var(--text-light);
    }

    @media (max-width: 992px) {
      .facts, .gallery {
        grid-template-columns: repeat(2, 1fr);
      }
    }

    @media (max-width: 768px) {
      .site-header {
        top: 0;
        width: 100%;
        border-radius: 0;
        border-left: none;
        border-right: none;
        border-top: none;
        flex-direction: column;
        padding: 16px;
      }

      .nav a {
        padding: 6px 12px;
        font-size: 13px;
      }

      .hero {
        padding-top: 180px;
        text-align: center;
      }

      h1 {
        letter-spacing: -1px;
      }

      .facts, .gallery {
        grid-template-columns: 1fr;
      }

      .footer {
        flex-direction: column;
        text-align: center;
        padding: 40px 20px;
      }
    }
  </style>
</head>
<body>

  <header class="site-header">
    <a class="logo" href="#home">O'zbekiston <span>Marosnya</span></a>
    <nav class="nav">
      <a href="#home" class="is-active">Главная</a>
      <a href="#facts">Наследие</a>
      <a href="#gallery">Галерея</a>
    </nav>
  </header>

  <main>
    <section class="hero" id="home">
      <div class="hero__overlay"></div>
      <div class="hero__content">
        <p class="eyebrow">Жемчужина Шелкового жиес</p>
        <h1>Узбекистан<br>курутик или баран</h1>
        <p class="hero__text">
          Добро пожаловать в колыбель восточной цивилизации. Страна величественных минаретов Самарканда, древних улочек Бухары и богатейшего культурного наследия великих ученых.
        </p>
      </div>
    </section>

    <section class="section" id="facts">
      <div class="section__head">
        <p class="eyebrow">Важнейшие вехи</p>
        <h2>Что прославляет эту землю(планету узбекистон)</h2>
      </div>
      <div class="facts">
        <article class="fact">
          <span>01</span>
          <h3>Центр науки</h3>
          <p>Древний Мавераннахр подарил миру таких гигантов мысли, как Аль-Хорезми (основатель алгебры), Ибн Сина (Авиценна) и астроном Мирзо Улугбек.</p>
        </article>
        <article class="fact">
          <span>02</span>
          <h3>Архитектурный жиес</h3>
          <p>Величественные площади, лазурные купола медресе и грандиозные дворцы эпохи Темуридов до сих пор восхищают путешественников со всего мира.</p>
        </article>
        <article class="fact">
          <span>03</span>
          <h3>Традиции и Кухня</h3>
          <p>Культура Узбекистана пропитана искренним гостеприимством, мастерством ремесленников и легендарным искусством приготовления плова.</p>
        </article>
      </div>
    </section>

    <section class="section section--accent" id="gallery">
      <div class="section__head">
        <p class="eyebrow">Достопримечательности</p>
        <h2>Интерактивная фотогалерея</h2>
      </div>
      
      <div class="gallery-info">
        <span id="photoCount">0 фотооглы</span>
        <span id="likeCount">0 лайковджан</span>
        <span id="dislikeCount">0 дизлайковбек</span>
      </div>

      <div class="gallery" id="galleryGrid"></div>
    </section>
  </main>

  <footer class="footer">
    <span>Узбекистан — Наследие Вассап © 2026</span>
    <span>Гончаренко Никита, 1ВР1</span>
  </footer>

  <script>
    const photos = [
      {
        title: " mogged Площадь Регистандон",
        text: "Сердце древнего Самарканда. Уникальный ансамбль из трех великолепных медресе, признанный шедевром исламской архитектуры.",
        image: "https://i.pinimg.com/1200x/fa/47/b6/fa47b668212826f1ff0514ef211715b8.jpg"
      },
      {
        title: "здравый защитник Арк в Бухаребек",
        text: "Древняя цитадель и настоящий город в городе, веками служивший оплотом для правителей Бухарского эмирата.",
        image: "https://i.pinimg.com/736x/59/25/9a/59259ae8035678ee1f1fc358149cb1c6.jpg"
      },
      {
        title: "Птички узбеков",
        text: "Символ суверенитета и мирного неба. Синий, белый и зеленый цвета олицетворяют историю, чистоту помыслов и возрождение природы.",
        image: "https://i.pinimg.com/736x/24/2d/5a/242d5a4a9ae45fc0011140b78ed9ccf3.jpg"
      }
    ];

    const galleryGrid = document.querySelector("#galleryGrid");
    const photoCount = document.querySelector("#photoCount");
    const likeCount = document.querySelector("#likeCount");
    const dislikeCount = document.querySelector("#dislikeCount");
    const navLinks = document.querySelectorAll(".nav a");
    let likes = 0;
    let dislikes = 0;

    function renderGallery() {
      galleryGrid.innerHTML = photos.map((photo, index) => `
        <article class="photo-card">
          <img src="${photo.image}" alt="${photo.title}">
          <div class="photo-card__body">
            <h3>${photo.title}</h3>
            <p>${photo.text || ""}</p>
            <div class="vote-row">
              <button class="vote-btn" type="button" data-vote="like" data-index="${index}" aria-label="Лайк">
                <svg viewBox="0 0 24 24"><path d="M14 9V5a3 3 0 0 0-3-3l-4 9v11h11.28a2 2 0 0 0 2-1.7l1.38-9a2 2 0 0 0-2-2.3zM7 22H4a2 2 0 0 1-2-2v-7a2 2 0 0 1 2-2h3"/></svg>
                <span>Лайк</span>
              </button>
              <button class="vote-btn" type="button" data-vote="dislike" data-index="${index}" aria-label="Дизлайк">
                <svg viewBox="0 0 24 24"><path d="M10 15v4a3 3 0 0 0 3 3l4-9V2H5.72a2 2 0 0 0-2 1.7l-1.38 9a2 2 0 0 0 2 2.3zm12-13h3a2 2 0 0 1 2 2v7a2 2 0 0 1-2 2h3"/></svg>
                <span>Дизлайк</span>
              </button>
            </div>
          </div>
        </article>
      `).join("");

      photoCount.textContent = `${photos.length} фото`;
    }

    function updateLikes() {
      likeCount.textContent = `${likes} лайков`;
      dislikeCount.textContent = `${dislikes} дизлайков`;
    }

    renderGallery();
    updateLikes();

    galleryGrid.addEventListener("click", (event) => {
      const button = event.target.closest(".vote-btn");

      if (!button || button.classList.contains("is-active")) {
        return;
      }

      const card = button.closest(".photo-card");
      const previous = card.querySelector(".vote-btn.is-active");
      const voteType = button.dataset.vote;

      if (previous) {
        if (previous.dataset.vote === "like") {
          likes -= 1;
        } else {
          dislikes -= 1;
        }
        previous.classList.remove("is-active");
      }

      button.classList.add("is-active");

      if (voteType === "like") {
        likes += 1;
      } else {
        dislikes += 1;
      }

      updateLikes();
    });

    window.addEventListener("scroll", () => {
      let current = null;
      const scrollPos = window.scrollY;

      document.querySelectorAll("main section").forEach((section) => {
        if (scrollPos + 160 >= section.offsetTop) {
          current = section;
        }
      });

      if (scrollPos < 100) {
        current = document.querySelector("#home");
      }

      navLinks.forEach((link) => {
        link.classList.toggle("is-active", current && link.getAttribute("href") === `#${current.id}`);
      });
    });
  </script>
</body>
</html>
