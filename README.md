<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Manfaz Digital | Boutique de guides numériques</title>
<meta name="description" content="Découvrez les guides numériques Manfaz Digital : cybersécurité, intelligence artificielle et vente avec WhatsApp.">
<meta name="theme-color" content="#126b48">

<style>
* {
  box-sizing: border-box;
}

html {
  scroll-behavior: smooth;
}

body {
  margin: 0;
  font-family: system-ui, sans-serif;
  line-height: 1.6;
  color: #17382c;
  background: #f7faf6;
}

a {
  color: inherit;
  text-decoration: none;
}

button {
  font: inherit;
  cursor: pointer;
}

.wrap {
  width: min(1160px, 92%);
  margin: auto;
}

header {
  position: sticky;
  top: 0;
  z-index: 10;
  background: #fffffff2;
  backdrop-filter: blur(16px);
  border-bottom: 1px solid #dbe7dc;
}

.nav {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  min-height: 72px;
}

.brand {
  font-weight: 900;
  font-size: 23px;
  letter-spacing: -1px;
  color: #116746;
}

.brand b {
  color: #e77821;
}

nav {
  display: flex;
  gap: 20px;
  align-items: center;
  font-size: 14px;
  font-weight: 650;
}

.hero {
  overflow: hidden;
  background:
    radial-gradient(ellipse at 80% 35%, #c3e8cd, transparent 50%),
    linear-gradient(125deg, #f6fbef, #e4f3e8);
  padding: 70px 0;
}

.hero-grid {
  display: grid;
  grid-template-columns: 1.05fr 1fr;
  align-items: center;
  gap: 35px;
}

.eyebrow, .category {
  font-weight: 800;
  color: #13734d;
  font-size: 12px;
  letter-spacing: 1.5px;
  text-transform: uppercase;
}

.eyebrow {
  display: inline-block;
  background: #d8eddb;
  border-radius: 30px;
  padding: 6px 14px;
}

h1 {
  font-size: clamp(40px, 6vw, 78px);
  line-height: 1.04;
  letter-spacing: -3px;
  margin: 20px 0;
}

h1 span {
  color: #e37520;
}

h2 {
  font-size: clamp(30px, 4vw, 48px);
  line-height: 1.15;
  letter-spacing: -1.5px;
  margin: 10px 0;
}

h3 {
  line-height: 1.2;
}

p {
  color: #476357;
}

.primary, .outline {
  display: inline-flex;
  justify-content: center;
  align-items: center;
  border-radius: 12px;
  padding: 12px 18px;
  font-weight: 750;
  border: 0;
}

.primary {
  background: #14764e;
  color: white;
}

.primary:hover {
  background: #095638;
}

.outline {
  background: white;
  color: #176846;
  border: 1px solid #bad4c3;
}

.hero .primary {
  margin-top: 12px;
}

.showcase {
  position: relative;
  min-height: 350px;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 12px;
}

.mini {
  width: 29%;
  height: 260px;
  border-radius: 8px 16px 16px 8px;
  background: var(--tint);
  box-shadow: 5px 7px 0 #b6c6bb, 0 20px 40px #24563835;
  overflow: hidden;
  position: relative;
  transform: rotate(-9deg);
}

.mini:nth-child(2) {
  transform: translateY(-22px) rotate(2deg);
}

.mini:nth-child(3) {
  transform: rotate(9deg);
}

.mini img, .visual img {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  object-fit: contain;
}

.fallback {
  display: grid;
  place-items: center;
  background: var(--tint);
  width: 100%;
  height: 100%;
}

.fallback svg {
  width: 60%;
  max-width: 180px;
}

.section {
  padding: 70px 0;
  scroll-margin-top: 70px;
}

.center {
  text-align: center;
}

.products {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 22px;
  margin-top: 32px;
}

.product {
  background: white;
  border: 1px solid #dbe7dd;
  border-radius: 22px;
  overflow: hidden;
  box-shadow: 0 8px 24px #244e3010;
  display: flex;
  flex-direction: column;
  transition: transform .25s, box-shadow .25s;
}

.product:hover {
  transform: translateY(-5px);
  box-shadow: 0 15px 35px #244e3020;
}

.visual {
  height: 270px;
  position: relative;
  background: var(--tint);
  overflow: hidden;
}

.details {
  padding: 22px;
  display: flex;
  flex-direction: column;
  flex: 1;
}

.category {
  color: var(--accent);
  letter-spacing: 1px;
}

.details h3 {
  font-size: 24px;
  margin: 10px 0 0;
}

.details p {
  font-size: 15px;
}

.meta {
  font-size: 13px;
  color: #60776a;
  margin-top: auto;
}

.price {
  font-size: 24px;
  color: #126b48;
  font-weight: 850;
  margin: 12px 0;
}

.price small {
  font-size: 14px;
  color: #60776a;
  font-weight: 500;
}

.actions {
  display: flex;
  gap: 8px;
  flex-wrap: wrap;
}

.actions .primary {
  flex: 1;
}

.band {
  background: #e5f2e5;
}

.features {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 16px;
  margin-top: 24px;
}

.feature {
  background: white;
  border-radius: 18px;
  padding: 22px;
}

.feature strong {
  color: #126b48;
}

.contact {
  background: #124d36;
  color: white;
}

.contact p {
  color: #d9eadd;
}

.contact .primary {
  background: #f4a44b;
  color: #24392c;
}

footer {
  padding: 25px;
  text-align: center;
  background: #103d2c;
  color: white;
  font-size: 14px;
}

dialog {
  border: 0;
  border-radius: 22px;
  max-width: 480px;
  width: 90%;
  padding: 26px;
  color: #17382c;
  box-shadow: 0 20px 70px #0004;
}

dialog::backdrop {
  background: #1238;
}

dialog .close {
  float: right;
  background: #e5f2e5;
  border: 0;
  border-radius: 50%;
  width: 36px;
  height: 36px;
}

a:focus-visible, button:focus-visible {
  outline: 3px solid #e77821;
  outline-offset: 3px;
}

@media (max-width: 760px) {
  .hero-grid, .products, .features {
    grid-template-columns: 1fr;
  }

  .hero {
    padding: 36px 0;
  }

  .showcase {
    min-height: 230px;
  }

  .mini {
    height: 190px;
    max-width: 130px;
  }

  .nav {
    flex-wrap: wrap;
    gap: 3px;
    padding: 10px 0;
  }

  nav {
    gap: 14px;
  }

  .section {
    padding: 42px 0;
  }

  .visual {
    height: 260px;
  }
}

@media (prefers-reduced-motion: reduce) {
  * {
    scroll-behavior: auto !important;
    transition: none !important;
  }
}
</style>
</head>

<body>

<header>
  <div class="wrap nav">
    <a class="brand" href="#accueil">MANFAZ <b>DIGITAL</b></a>
    <nav>
      <a href="#guides">Guides</a>
      <a href="#apropos">À propos</a>
      <a href="#contact">Contact</a>
    </nav>
  </div>
</header>

<main>

<section class="hero" id="accueil">
  <div class="wrap hero-grid">
    <div>
      <span class="eyebrow">Boutique numérique</span>
      <h1>Apprendre aujourd’hui, <span>construire demain.</span></h1>
      <p>Explorez nos guides pratiques pour développer vos compétences numériques, de la sécurité en ligne à la vente sur WhatsApp.</p>
      <a class="primary" href="#guides">Découvrir la collection →</a>
    </div>

    <div class="showcase" aria-label="Collection de trois guides">

      <div class="mini" style="--tint:#dcefe7">
        <div class="fallback">
          <svg viewBox="0 0 200 180" fill="none" stroke="#087a53" stroke-width="5">
            <path d="M100 28 151 48v39c0 37-26 62-51 75-25-13-51-38-51-75V48z"/>
            <path d="m77 94 16 16 32-37"/>
          </svg>
        </div>
        <img src="https://assets.chariowcdn.com/assets/store_cjj5yy7hc6n1/8Gp32cZ8DT0QpUmEJzCSdu194S1MOwR8twfGZdve.jpg"
        alt="Guide cybersécurité" onerror="this.remove()">
      </div>

      <div class="mini" style="--tint:#eee5ff">
        <div class="fallback">
          <svg viewBox="0 0 200 180" fill="none" stroke="#7544bd" stroke-width="5">
            <rect x="54" y="43" width="92" height="92" rx="18"/>
            <rect x="72" y="61" width="56" height="56" rx="9"/>
          </svg>
        </div>
        <img src="https://assets.chariowcdn.com/assets/store_cjj5yy7hc6n1/51juW1zWJEIl7EdZOAGFvtegJa3WrLLOjxlLqdCl.png"
        alt="Guide intelligence artificielle" onerror="this.remove()">
      </div>

      <div class="mini" style="--tint:#e0f4e8">
        <div class="fallback">
          <svg viewBox="0 0 200 180" fill="none" stroke="#16834b" stroke-width="5">
            <rect x="65" y="20" width="70" height="140" rx="15"/>
            <path d="M87 35h26m-22 110h18"/>
          </svg>
        </div>
        <img src="https://assets.chariowcdn.com/assets/store_cjj5yy7hc6n1/ZQJ6kItM4QEFa5DYbBFQ6AyfkFZKtNaZspg7zoMd.jpg"
        alt="Guide vente avec WhatsApp" onerror="this.remove()">
      </div>

    </div>
  </div>
</section>

<section class="section" id="guides">
  <div class="wrap">
    <div class="center">
      <span class="eyebrow">Notre collection</span>
      <h2>Choisissez votre guide</h2>
      <p>Des ressources numériques à découvrir et à télécharger après achat.</p>
    </div>

    <div class="products">

      <article class="product" id="p0"
        style="--tint:#dcefe7;--accent:#087a53">

        <div class="visual">
          <div class="fallback">
            <svg viewBox="0 0 200 180" fill="none" stroke="#087a53" stroke-width="5">
              <path d="M100 28 151 48v39c0 37-26 62-51 75-25-13-51-38-51-75V48z"/>
              <path d="m77 94 16 16 32-37"/>
            </svg>
          </div>
          <img loading="lazy"
          src="https://assets.chariowcdn.com/assets/store_cjj5yy7hc6n1/8Gp32cZ8DT0QpUmEJzCSdu194S1MOwR8twfGZdve.jpg"
          alt="Couverture Cybersécurité au quotidien"
          onerror="this.remove()">
        </div>

        <div class="details">
          <span class="category">Sécurité numérique</span>
          <h3>Cybersécurité au quotidien</h3>
          <p>Apprenez à reconnaître les arnaques et à protéger vos comptes, votre téléphone et vos données.</p>
          <div class="meta">PDF · 40 pages</div>
          <div class="price">3 090 FCFA <small>≈ 4,71 €</small></div>
          <div class="actions">
            <button class="outline" onclick="show(0)">Détails</button>
            <a class="primary"
            href="https://tytrfirq.mychariow.shop/prd_5cd46cp2"
            target="_blank" rel="noopener">Commander ↗</a>
          </div>
        </div>
      </article>

      <article class="product" id="p1"
        style="--tint:#eee5ff;--accent:#7544bd">

        <div class="visual">
          <div class="fallback">
            <svg viewBox="0 0 200 180" fill="none" stroke="#7544bd" stroke-width="5">
              <rect x="54" y="43" width="92" height="92" rx="18"/>
              <rect x="72" y="61" width="56" height="56" rx="9"/>
              <path d="M100 22v21m0 92v22M33 89h21m92 0h21"/>
            </svg>
          </div>
          <img loading="lazy"
          src="https://assets.chariowcdn.com/assets/store_cjj5yy7hc6n1/51juW1zWJEIl7EdZOAGFvtegJa3WrLLOjxlLqdCl.png"
          alt="Couverture Maîtriser l’IA au quotidien"
          onerror="this.remove()">
        </div>

        <div class="details">
          <span class="category">Intelligence artificielle</span>
          <h3>Maîtriser l’IA au quotidien</h3>
          <p>Utilisez l’intelligence artificielle pour apprendre, créer et développer vos projets.</p>
          <div class="meta">PDF · 30 pages</div>
          <div class="price">2 577 FCFA <small>≈ 3,93 €</small></div>
          <div class="actions">
            <button class="outline" onclick="show(1)">Détails</button>
            <a class="primary"
            href="https://tytrfirq.mychariow.shop/prd_sssdsfwy"
            target="_blank" rel="noopener">Commander ↗</a>
          </div>
        </div>
      </article>

      <article class="product" id="p2"
        style="--tint:#e0f4e8;--accent:#16834b">

        <div class="visual">
          <div class="fallback">
            <svg viewBox="0 0 200 180" fill="none" stroke="#16834b" stroke-width="5">
              <rect x="65" y="20" width="70" height="140" rx="15"/>
              <path d="M87 35h26m-22 110h18"/>
              <path d="M80 104l4-14a22 22 0 1 1 12 12z"/>
            </svg>
          </div>
          <img loading="lazy"
          src="https://assets.chariowcdn.com/assets/store_cjj5yy7hc6n1/ZQJ6kItM4QEFa5DYbBFQ6AyfkFZKtNaZspg7zoMd.jpg"
          alt="Couverture Vendre avec WhatsApp"
          onerror="this.remove()">
        </div>

        <div class="details">
          <span class="category">Commerce digital</span>
          <h3>Vendre avec WhatsApp</h3>
          <p>Présentez vos produits, organisez vos commandes et fidélisez vos clients.</p>
          <div class="meta">PDF · 25 pages</div>
          <div class="price">2 060 FCFA <small>≈ 3,14 €</small></div>
          <div class="actions">
            <button class="outline" onclick="show(2)">Détails</button>
            <a class="primary"
            href="https://tytrfirq.mychariow.shop/prd_h2r0gbsm"
            target="_blank" rel="noopener">Commander ↗</a>
          </div>
        </div>
      </article>

    </div>

    <p>Les montants en FCFA sont indicatifs. Le prix final est affiché sur Chariow.</p>
  </div>
</section>

<section class="section band" id="apropos">
  <div class="wrap">
    <span class="eyebrow">Manfaz Digital</span>
    <h2>Des guides pour passer à l’action</h2>

    <div class="features">
      <div class="feature">
        <strong>01 · Explorer</strong>
        <p>Découvrez les sujets et le contenu de chaque guide.</p>
      </div>

      <div class="feature">
        <strong>02 · Commander</strong>
        <p>Accédez à la fiche du produit sur Chariow.</p>
      </div>

      <div class="feature">
        <strong>03 · Apprendre</strong>
        <p>Retrouvez votre ressource numérique après achat.</p>
      </div>
    </div>
  </div>
</section>

<section class="section contact center" id="contact">
  <div class="wrap">
    <h2>Une question sur un guide ?</h2>
    <p>Contactez la boutique sur WhatsApp.</p>

    <a class="primary"
    href="https://wa.me/2250788442139"
    target="_blank" rel="noopener">
      Écrire sur WhatsApp ↗
    </a>
  </div>
</section>

</main>

<footer>
  © <span id="year"></span> Manfaz Digital · Boutique numérique
</footer>

<dialog id="modal">
  <button class="close" aria-label="Fermer"
  onclick="document.getElementById('modal').close()">×</button>
  <div id="modalbody"></div>
</dialog>

<script>
document.getElementById('year').textContent =
  new Date().getFullYear();

function show(i) {
  const product = document.getElementById('p' + i);
  const body = document.getElementById('modalbody');

  body.replaceChildren();

  const visual = product.querySelector('.visual').cloneNode(true);
  body.append(visual);

  const details = product.querySelector('.details').cloneNode(true);
  details.querySelector('button').remove();

  body.append(details);
  document.getElementById('modal').showModal();
}
</script>

</body>
</html>
