# index.html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Anuncios para tu Negocio | Diseños, Videos y Páginas Web</title>
  <style>
    :root {
      --bg-dark: #0c0e12;
      --bg-navy: #121824;
      --card-bg: rgba(20, 26, 38, 0.92);
      --gold: #e2b857;
      --gold-bright: #f7d988;
      --silver: #cbd5e1;
      --text-main: #f8fafc;
      --text-muted: #94a3b8;
      --border-gold: rgba(226, 184, 87, 0.35);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background: radial-gradient(circle at top, #172033 0%, var(--bg-dark) 65%);
      color: var(--text-main);
      line-height: 1.55;
      padding-bottom: 48px;
    }

    .container {
      width: 100%;
      max-width: 960px;
      margin: 0 auto;
      padding: 0 18px;
    }

    header {
      padding: 40px 0 28px;
      text-align: center;
      border-bottom: 1px solid var(--border-gold);
    }

    .badge {
      display: inline-block;
      padding: 6px 14px;
      border-radius: 999px;
      border: 1px solid var(--border-gold);
      background: rgba(226, 184, 87, 0.1);
      color: var(--gold-bright);
      font-size: 0.8rem;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      margin-bottom: 14px;
    }

    h1 {
      font-size: clamp(1.9rem, 5vw, 3rem);
      font-weight: 800;
      background: linear-gradient(135deg, var(--gold-bright), var(--gold), var(--silver));
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      margin-bottom: 12px;
    }

    .subtitle {
      max-width: 660px;
      margin: 0 auto 22px;
      color: var(--text-muted);
      font-size: 1rem;
    }

    .btn-wa {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      background: linear-gradient(135deg, var(--gold-bright), var(--gold));
      color: #0b0d11;
      font-weight: 700;
      text-decoration: none;
      padding: 13px 22px;
      border-radius: 12px;
      font-size: 0.98rem;
      border: none;
      cursor: pointer;
    }

    section {
      padding-top: 34px;
    }

    h2 {
      font-size: 1.45rem;
      color: var(--gold-bright);
      margin-bottom: 16px;
      border-left: 4px solid var(--gold);
      padding-left: 12px;
    }

    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 16px;
    }

    .card {
      background: var(--card-bg);
      border: 1px solid var(--border-gold);
      border-radius: 16px;
      padding: 20px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 14px;
    }

    .card h3 {
      font-size: 1.12rem;
      color: var(--text-main);
      margin-bottom: 6px;
    }

    .card p {
      color: var(--text-muted);
      font-size: 0.92rem;
    }

    .price {
      font-size: 1.35rem;
      font-weight: 800;
      color: var(--gold-bright);
    }

    .price span {
      font-size: 0.85rem;
      font-weight: 500;
      color: var(--silver);
    }

    .card-actions {
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
    }

    .btn-sm {
      flex: 1;
      text-align: center;
      padding: 10px 12px;
      border-radius: 10px;
      font-size: 0.88rem;
      font-weight: 700;
      cursor: pointer;
      text-decoration: none;
    }

    .btn-add {
      background: rgba(226, 184, 87, 0.14);
      color: var(--gold-bright);
      border: 1px solid var(--border-gold);
    }

    .btn-direct {
      background: var(--gold);
      color: #0c0e12;
      border: none;
    }

    .quote-box {
      background: linear-gradient(160deg, var(--bg-navy), var(--bg-dark));
      border: 1px solid var(--border-gold);
      border-radius: 18px;
      padding: 22px;
    }

    .selected-list {
      list-style: none;
      margin: 14px 0;
      display: flex;
      flex-direction: column;
      gap: 8px;
    }

    .selected-item {
      display: flex;
      justify-content: space-between;
      align-items: center;
      background: rgba(255, 255, 255, 0.03);
      padding: 10px 14px;
      border-radius: 10px;
      font-size: 0.92rem;
    }

    .remove-btn {
      background: transparent;
      border: none;
      color: #fca5a5;
      font-weight: 700;
      cursor: pointer;
      padding: 2px 6px;
    }

    .summary-row {
      display: flex;
      justify-content: space-between;
      margin-top: 10px;
      font-size: 1rem;
    }

    .summary-total {
      font-size: 1.25rem;
      font-weight: 800;
      color: var(--gold-bright);
    }

    .terms {
      margin-top: 16px;
      padding: 16px 20px;
      border-radius: 14px;
      background: rgba(203, 213, 225, 0.05);
      border: 1px solid rgba(203, 213, 225, 0.18);
      color: var(--silver);
      font-size: 0.9rem;
    }

    .terms ul {
      padding-left: 18px;
      margin-top: 6px;
    }
  </style>
</head>
<body>
  <header>
    <div class="container">
      <div class="badge">Estilo Elegante • Cualquier Rubro</div>
      <h1>Anuncios para tu Negocio</h1>
      <p class="subtitle">
        Creamos diseños, videos cortos, logotipos, animaciones GIF y páginas web enfocadas en destacar tu marca y recibir clientes por WhatsApp.
      </p>
      <a class="btn-wa" href="https://wa.me/527207641268?text=Hola%2C%20quiero%20cotizar%20un%20anuncio%20para%20mi%20negocio." target="_blank" rel="noopener">
        Cotizar por WhatsApp (+52 720 764 1268)
      </a>
    </div>
  </header>

  <main class="container">
    <section>
      <h2>Servicios Individuales</h2>
      <div class="grid">
        <article class="card">
          <div>
            <h3>Anuncio en imagen</h3>
            <p>Diseño visual atractivo listo para redes sociales, promociones o estados de WhatsApp.</p>
          </div>
          <div class="price">$200 <span>MXN</span></div>
          <div class="card-actions">
            <button class="btn-sm btn-add" onclick="addItem('Anuncio en imagen', 200)">+ Agregar</button>
            <a class="btn-sm btn-direct" href="https://wa.me/527207641268?text=Hola%2C%20me%20interesa%20el%20servicio%20de%20Anuncio%20en%20imagen%20(%24200%20MXN)." target="_blank" rel="noopener">Pedir</a>
          </div>
        </article>

        <article class="card">
          <div>
            <h3>Anuncio en video corto</h3>
            <p>Clip promocional dinámico para reels, TikTok o WhatsApp (puede ir de $650 a $1,200 MXN según guion o edición).</p>
          </div>
          <div class="price">Desde $500 <span>MXN</span></div>
          <div class="card-actions">
            <button class="btn-sm btn-add" onclick="addItem('Anuncio en video corto (base)', 500)">+ Agregar</button>
            <a class="btn-sm btn-direct" href="https://wa.me/527207641268?text=Hola%2C%20me%20interesa%20un%20Anuncio%20en%20video%20corto%20(desde%20%24500%20MXN)." target="_blank" rel="noopener">Pedir</a>
          </div>
        </article>

        <article class="card">
          <div>
            <h3>Logotipo</h3>
            <p>Identidad visual limpia para perfil, etiquetas, empaques o presencia de marca.</p>
          </div>
          <div class="price">$350 <span>MXN</span></div>
          <div class="card-actions">
            <button class="btn-sm btn-add" onclick="addItem('Logotipo', 350)">+ Agregar</button>
            <a class="btn-sm btn-direct" href="https://wa.me/527207641268?text=Hola%2C%20me%20interesa%20el%20dise%C3%B1o%20de%20Logotipo%20(%24350%20MXN)." target="_blank" rel="noopener">Pedir</a>
          </div>
        </article>

        <article class="card">
          <div>
            <h3>Animación tipo GIF</h3>
            <p>Movimiento ligero ideal para logotipos, ofertas destacadas o estados de WhatsApp.</p>
          </div>
          <div class="price">$250 <span>MXN</span></div>
          <div class="card-actions">
            <button class="btn-sm btn-add" onclick="addItem('Animación tipo GIF', 250)">+ Agregar</button>
            <a class="btn-sm btn-direct" href="https://wa.me/527207641268?text=Hola%2C%20me%20interesa%20una%20Animaci%C3%B3n%20tipo%20GIF%20(%24250%20MXN)." target="_blank" rel="noopener">Pedir</a>
          </div>
        </article>

        <article class="card">
          <div>
            <h3>Página web / Landing page</h3>
            <p>Página enfocada en presentar tu negocio o catálogo y dirigir clientes a WhatsApp. No incluye dominio ni hosting.</p>
          </div>
          <div class="price">$1,800 <span>MXN</span></div>
          <div class="card-actions">
            <button class="btn-sm btn-add" onclick="addItem('Página web / Landing page', 1800)">+ Agregar</button>
            <a class="btn-sm btn-direct" href="https://wa.me/527207641268?text=Hola%2C%20me%20interesa%20una%20P%C3%A1gina%20web%20landing%20page%20(%241%2C800%20MXN)." target="_blank" rel="noopener">Pedir</a>
          </div>
        </article>
      </div>
    </section>

    <section>
      <h2>Paquetes Recomendados</h2>
      <div class="grid">
        <article class="card">
          <div>
            <h3>Paquete Marca y Movimiento</h3>
            <p>Incluye 1 logotipo y 1 animación tipo GIF.</p>
          </div>
          <div class="price">$500 <span>MXN</span></div>
          <div class="card-actions">
            <button class="btn-sm btn-add" onclick="addItem('Paquete Marca y Movimiento', 500)">+ Agregar</button>
            <a class="btn-sm btn-direct" href="https://wa.me/527207641268?text=Hola%2C%20quiero%20el%20Paquete%20Marca%20y%20Movimiento%20(%24500%20MXN)." target="_blank" rel="noopener">Pedir</a>
          </div>
        </article>

        <article class="card">
          <div>
            <h3>Paquete Impulso</h3>
            <p>Incluye 2 anuncios en imagen y 1 anuncio en video corto.</p>
          </div>
          <div class="price">$750 <span>MXN</span></div>
          <div class="card-actions">
            <button class="btn-sm btn-add" onclick="addItem('Paquete Impulso', 750)">+ Agregar</button>
            <a class="btn-sm btn-direct" href="https://wa.me/527207641268?text=Hola%2C%20quiero%20el%20Paquete%20Impulso%20(%24750%20MXN)." target="_blank" rel="noopener">Pedir</a>
          </div>
        </article>

        <article class="card">
          <div>
            <h3>Paquete Lanzamiento</h3>
            <p>Incluye 1 landing page, 2 anuncios en imagen y 1 anuncio en video corto.</p>
          </div>
          <div class="price">$2,300 <span>MXN</span></div>
          <div class="card-actions">
            <button class="btn-sm btn-add" onclick="addItem('Paquete Lanzamiento', 2300)">+ Agregar</button>
            <a class="btn-sm btn-direct" href="https://wa.me/527207641268?text=Hola%2C%20quiero%20el%20Paquete%20Lanzamiento%20(%242%2C300%20MXN)." target="_blank" rel="noopener">Pedir</a>
          </div>
        </article>
      </div>
    </section>

    <section>
      <h2>Armador de Cotización</h2>
      <div class="quote-box">
        <p style="color: var(--text-muted); font-size: 0.92rem;">
          Agrega los servicios o paquetes que deseas para calcular el total y el anticipo del 50%:
        </p>
        <ul id="selectedList" class="selected-list">
          <li class="selected-item" style="color: var(--text-muted);">Aún no has agregado elementos.</li>
        </ul>
        <div class="summary-row">
          <span>Anticipo requerido (50%):</span>
          <strong id="depositAmount">$0 MXN</strong>
        </div>
        <div class="summary-row">
          <span class="summary-total">Total estimado:</span>
          <span id="totalAmount" class="summary-total">$0 MXN</span>
        </div>
        <div style="margin-top: 18px;">
          <button class="btn-wa" style="width: 100%;" onclick="sendQuote()">Enviar cotización por WhatsApp</button>
        </div>
      </div>

      <div class="terms">
        <strong>Condiciones de trabajo:</strong>
        <ul>
          <li>50% de anticipo para iniciar y 50% al entregar el resultado final.</li>
          <li>Incluye 1 ronda de ajustes básicos sin costo extra (cambios mayores o entregas urgentes se cotizan aparte).</li>
          <li>La landing page no incluye compra de dominio ni hosting.</li>
        </ul>
      </div>
    </section>
  </main>

  <script>
    const cart = [];

    function formatMXN(value) {
      return "$" + value.toLocaleString("es-MX") + " MXN";
    }

    function addItem(name, price) {
      cart.push({ name, price });
      renderCart();
    }

    function removeItem(index) {
      cart.splice(index, 1);
      renderCart();
    }

    function renderCart() {
      const list = document.getElementById("selectedList");
      const totalEl = document.getElementById("totalAmount");
      const depositEl = document.getElementById("depositAmount");

      if (cart.length === 0) {
        list.innerHTML = '<li class="selected-item" style="color: var(--text-muted);">Aún no has agregado elementos.</li>';
        totalEl.textContent = "$0 MXN";
        depositEl.textContent = "$0 MXN";
        return;
      }

      list.innerHTML = cart
        .map(
          (item, idx) =>
            `<li class="selected-item">
              <span>${item.name} — <strong>${formatMXN(item.price)}</strong></span>
              <button class="remove-btn" onclick="removeItem(${idx})">Quitar</button>
            </li>`
        )
        .join("");

      const total = cart.reduce((acc, item) => acc + item.price, 0);
      const deposit = Math.round(total * 0.5);

      totalEl.textContent = formatMXN(total);
      depositEl.textContent = formatMXN(deposit);
    }

    function sendQuote() {
      const phone = "527207641268";
      if (cart.length === 0) {
        window.open(`https://wa.me/${phone}?text=${encodeURIComponent("Hola, me gustaría cotizar anuncios para mi negocio.")}`, "_blank", "noopener");
        return;
      }

      const total = cart.reduce((acc, item) => acc + item.price, 0);
      const deposit = Math.round(total * 0.5);
      const lines = cart.map((item) => `- ${item.name}: ${formatMXN(item.price)}`).join("\n");
      const message =
        `Hola, quiero cotizar lo siguiente:\n${lines}\n\nTotal estimado: ${formatMXN(total)}\nAnticipo (50%): ${formatMXN(deposit)}`;

      window.open(`https://wa.me/${phone}?text=${encodeURIComponent(message)}`, "_blank", "noopener");
    }
  </script>
</body>
</html>
