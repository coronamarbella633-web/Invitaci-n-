<!doctype html>

<html lang="es">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Ismael & Reyna — Invitación</title>
  <style>
    :root{
      --bg:#0b0b06;
      --olive:#7c8a5a; /* verde olivo */
      --olive-2:#59643f;
      --ivory:#f8f5ef;
      --glass: rgba(255,255,255,0.06);
      font-family: "Inter", system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
    }
    html,body{height:100%;margin:0;background:linear-gradient(180deg,#030303 0%, #0f0f0e 100%);color:var(--ivory);}
    .stage{min-height:100vh;display:flex;align-items:center;justify-content:center;padding:40px;box-sizing:border-box}
    .card{width:100%;max-width:980px;background:linear-gradient(180deg, rgba(250,250,250,0.02), rgba(0,0,0,0.18));border-radius:18px;padding:28px;backdrop-filter: blur(6px);box-shadow:0 10px 40px rgba(2,2,2,0.7);position:relative;overflow:hidden}/* Olive floral SVG frame (CSS placeholder) */
.floral{position:absolute;inset:0;pointer-events:none;}
.floral svg{width:120%;height:120%;position:absolute;left:-10%;top:-10%;opacity:0.95;mix-blend-mode:screen}

header{display:flex;align-items:center;gap:18px}
.initials{width:86px;height:86px;border-radius:50%;display:flex;align-items:center;justify-content:center;background:linear-gradient(135deg,var(--olive),var(--olive-2));font-weight:700;font-size:24px;color:#fff;box-shadow:0 6px 20px rgba(0,0,0,0.5)}
h1{margin:0;font-size:26px;letter-spacing:1px}
p.lead{margin:6px 0 0 0;color:rgba(248,245,239,0.85)}

.content{display:grid;grid-template-columns:1fr 320px;gap:24px;margin-top:22px;align-items:start}
.panel{padding:18px;border-radius:12px;background:linear-gradient(180deg, rgba(255,255,255,0.01), rgba(255,255,255,0.02));border:1px solid rgba(255,255,255,0.03)}

.when{font-size:18px}
.place{margin-top:8px;font-weight:600}

.buttons{display:flex;flex-direction:column;gap:12px}
.btn{display:inline-flex;align-items:center;gap:10px;padding:12px 14px;border-radius:10px;background:var(--glass);border:1px solid rgba(255,255,255,0.04);cursor:pointer;color:var(--ivory);text-decoration:none}
.btn:hover{transform:translateY(-3px)}

.rsvp-form{display:flex;flex-direction:column;gap:8px;margin-top:12px}
.rsvp-form input,.rsvp-form textarea{padding:10px;border-radius:8px;border:1px solid rgba(255,255,255,0.06);background:transparent;color:var(--ivory)}

footer{margin-top:18px;text-align:center;color:rgba(248,245,239,0.7);font-size:13px}

/* soft floating lights */
.lights{position:absolute;inset:0;pointer-events:none}
.light{position:absolute;border-radius:50%;filter:blur(12px);opacity:0.08;mix-blend-mode:screen}

/* small responsive adjustments */
@media (max-width:900px){.content{grid-template-columns:1fr;padding-right:0}.initials{width:68px;height:68px}.card{padding:18px}}

/* animations */
.fade-in{opacity:0;transform:translateY(6px);animation:fadeUp .9s ease forwards}
@keyframes fadeUp{to{opacity:1;transform:none}}

/* modal */
.modal{position:fixed;inset:0;display:none;align-items:center;justify-content:center;background:linear-gradient(rgba(0,0,0,0.5),rgba(0,0,0,0.6));z-index:80}
.modal.show{display:flex}
.modal .box{width:90%;max-width:680px;background:#0b0b06;padding:18px;border-radius:12px}

.close{position:absolute;right:12px;top:12px;cursor:pointer}

  </style>
</head>
<body>
  <div class="stage">
    <div class="card"><!-- Olive floral SVG frame -->
  <div class="floral">
    <svg viewBox="0 0 800 500" preserveAspectRatio="xMidYMid slice" xmlns="http://www.w3.org/2000/svg">
      <defs>
        <linearGradient id="g1" x1="0" x2="1"><stop offset="0%" stop-color="#6e7b4f" stop-opacity="0.95"/><stop offset="100%" stop-color="#47523a" stop-opacity="0.95"/></linearGradient>
      </defs>
      <g transform="translate(-50,-50)">
        <path d="M40 120 C120 20, 300 10, 390 80 C520 180, 600 60, 740 160 L740 560 L20 560 Z" fill="url(#g1)" opacity="0.08"/>
        <g fill="#a9b38a" opacity="0.06">
          <ellipse cx="90" cy="80" rx="38" ry="20"/>
          <ellipse cx="720" cy="420" rx="60" ry="28"/>
        </g>
      </g>
    </svg>
  </div>

  <!-- floating soft lights -->
  <div class="lights" aria-hidden="true">
    <span class="light" style="width:300px;height:300px;left:10%;top:10%;background:radial-gradient(circle,#9aa77a,transparent)"></span>
    <span class="light" style="width:220px;height:220px;left:70%;top:5%;background:radial-gradient(circle,#7b855a,transparent)"></span>
    <span class="light" style="width:160px;height:160px;left:40%;top:60%;background:radial-gradient(circle,#6c754e,transparent)"></span>
  </div>

  <header class="fade-in">
    <div class="initials">I &amp; R</div>
    <div>
      <h1>Ismael &amp; Reyna</h1>
      <p class="lead">Con la bendición de Dios y nuestras familias, te invitamos a celebrar nuestro matrimonio.</p>
    </div>
  </header>

  <main class="content">
    <section class="panel fade-in">
      <div class="when">
        <strong style="font-size:16px">Sábado, 27 de diciembre de 2025</strong>
        <div class="place">Ceremonia religiosa: Parroquia San Luis Tecuatitlán</div>
        <div class="place">Recepción: Auditorio San Luis Tecuatitlán</div>
      </div>

      <p style="margin-top:12px;color:rgba(248,245,239,0.82)">Tu presencia hará de este día algo inolvidable. Te esperamos para compartir alegría, música y amor.</p>

      <div style="margin-top:14px">
        <a class="btn" id="openGalleryBtn">Ver iluminación &amp; detalles</a>
        <a class="btn" id="openProgramBtn">Programa (Breve)</a>
      </div>

    </section>

    <aside class="panel fade-in">
      <div style="display:flex;flex-direction:column;gap:12px">
        <a class="btn" href="https://www.google.com/maps/search/?api=1&query=Auditorio+San+Luis+Tecuatitl%C3%A1n" target="_blank">Ver en Google Maps</a>

        <button class="btn" id="rsvpBtn">Confirmar asistencia (RSVP)</button>

        <div style="margin-top:8px">
          <div style="font-size:13px;color:rgba(248,245,239,0.7)">Música sugerida para ambientar: <em>Hasta mi final — Il Divo</em></div>
        </div>

        <div style="margin-top:8px">
          <button class="btn" id="playMusicBtn">▶️ Reproducir música</button>
        </div>
      </div>

      <!-- hidden audio - replace src with your audio file path -->
      <audio id="weddingSong" loop preload="none">
        <!--
          IMPORTANTE: por derechos de autor no podemos incluir el archivo de audio aquí.
          Reemplaza "hasta_mi_final.mp3" por la ruta de tu archivo con licencia en la misma carpeta
          o usa una URL de streaming autorizada.
        -->
        <source src="hasta_mi_final.mp3" type="audio/mpeg">
        Tu navegador no soporta audio.
      </audio>

    </aside>
  </main>

  <footer>
    <small>Auditorio San Luis Tecuatitlán — 27 de diciembre de 2025 • Traje: formal elegante</small>
  </footer>

</div>

  </div>  <!-- modal (gallery / program / RSVP) -->  <div id="modal" class="modal" role="dialog" aria-modal="true">
    <div class="box">
      <button class="close" id="closeModal">✕</button>
      <div id="modalContent"></div>
    </div>
  </div>  <script>
    // Interactivity
    const modal = document.getElementById('modal');
    const modalContent = document.getElementById('modalContent');
    const closeModal = document.getElementById('closeModal');

    document.getElementById('openGalleryBtn').addEventListener('click', ()=>{
      modalContent.innerHTML = `
        <h2>Iluminación y ambiente</h2>
        <p>La recepción tendrá iluminación suave, centros de mesa con hojas en tonos verde olivo y detalles en dorado. A continuación una vista previa de la iluminación (simulada).</p>
        <div style="display:flex;gap:10px;flex-wrap:wrap;margin-top:12px">
          <div style="flex:1;min-width:120px;height:90px;border-radius:8px;background:linear-gradient(180deg,#6f7d56,#51583a);box-shadow:inset 0 -10px 20px rgba(0,0,0,0.4)"></div>
          <div style="flex:1;min-width:120px;height:90px;border-radius:8px;background:linear-gradient(180deg,#7d8f62,#5d6a49);box-shadow:inset 0 -10px 20px rgba(0,0,0,0.4)"></div>
        </div>
      `;
      modal.classList.add('show');
    });

    document.getElementById('openProgramBtn').addEventListener('click', ()=>{
      modalContent.innerHTML = `
        <h2>Programa (Breve)</h2>
        <ol>
          <li>Ceremonia religiosa — Parroquia San Luis Tecuatitlán</li>
          <li>Coctel de bienvenida</li>
          <li>Recepción en Auditorio San Luis Tecuatitlán — Cena y baile</li>
          <li>Corte del pastel y brindis</li>
        </ol>
      `;
      modal.classList.add('show');
    });

    closeModal.addEventListener('click', ()=> modal.classList.remove('show'));
    modal.addEventListener('click', (e)=>{ if(e.target===modal) modal.classList.remove('show') });

    // RSVP — opens a mailto pre-filled so you can receive confirmations without backend
    document.getElementById('rsvpBtn').addEventListener('click', ()=>{
      const mail = 'confirmaciones@tuemail.com'; // <-- Reemplaza con el correo que recibirÃ¡ las confirmaciones
      const subject = encodeURIComponent('RSVP: Ismael & Reyna - Asistencia');
      const body = encodeURIComponent('Hola,\n\nConfirmo mi asistencia a la boda de Ismael y Reyna.\n\nNombre: \nNúmero de invitados: \nComentario: \n\nGracias!');
      window.location.href = `mailto:${mail}?subject=${subject}&body=${body}`;
    });

    // Music controls
    const audio = document.getElementById('weddingSong');
    const playBtn = document.getElementById('playMusicBtn');
    let playing = false;
    playBtn.addEventListener('click', ()=>{
      if(!playing){
        audio.play().catch(()=>alert('No se pudo reproducir. Asegúrate de subir el archivo "hasta_mi_final.mp3" o usar una URL válida.'));
        playBtn.textContent = '⏸️ Pausar música';
        playing = true;
      } else {
        audio.pause();
        playBtn.textContent = '▶️ Reproducir música';
        playing = false;
      }
    });

    // Accessibility: allow keyboard to close modal
    document.addEventListener('keydown', (e)=>{ if(e.key==='Escape') modal.classList.remove('show') });

    // Simple preloader fade in
    window.addEventListener('load', ()=>{
      document.querySelectorAll('.fade-in').forEach((el,i)=>{ el.style.animationDelay = `${i*120}ms`; });
    });
  </script>  <!--
    INSTRUCCIONES DE USO:
    1) Guarda este archivo como "invitacion_ismael_reyna.html" en una carpeta.
    2) Coloca tu archivo de audio (con licencia) llamado "hasta_mi_final.mp3" en la misma carpeta o cambia la ruta en el elemento <audio>.
    3) Reemplaza el correo en la variable 'mail' dentro del script por el correo real donde quieras recibir los RSVP.
    4) Sube la carpeta a un alojamiento estático (GitHub Pages, Netlify, Vercel) o ábrelo localmente para probar.

    NOTA SOBRE MÚSICA: Por derechos de autor no incluimos la canción. Debes tener los derechos o el archivo autorizado para uso en la invitación.
  --></body>
</html>
