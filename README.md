<!DOCTYPE html>
<html lang="it">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <meta name="theme-color" content="#132a1c" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <meta name="apple-mobile-web-app-title" content="Avvento Run" />
  <title>Calendario dell'Avvento di Corsa — Noi Due 🎄🏃‍♂️🏃‍♀️</title>

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Google Fonts: Inter & Plus Jakarta Sans -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Plus+Jakarta+Sans:wght@700;800&display=swap" rel="stylesheet">

  <!-- Lucide Icons -->
  <script src="https://unpkg.com/lucide@latest"></script>

  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
            display: ['Plus Jakarta Sans', 'sans-serif'],
          },
          colors: {
            pine: {
              950: '#0b1911',
              900: '#132a1c',
              800: '#1b3d29',
              700: '#255238',
            },
            berry: {
              600: '#c92a2a',
              500: '#e03131',
              400: '#ff6b6b',
            },
            gold: {
              400: '#fcc419',
              500: '#fab005',
            }
          }
        }
      }
    }
  </script>

  <style>
    body {
      background: radial-gradient(circle at top, #1b3d29 0%, #0b1911 75%);
      color: #f8fafc;
      min-height: 100vh;
      overflow-x: hidden;
      -webkit-tap-highlight-color: transparent;
    }

    /* Neve leggera di sfondo */
    .snowflake {
      position: fixed;
      top: -10px;
      color: rgba(255, 255, 255, 0.35);
      user-select: none;
      pointer-events: none;
      z-index: 1;
      animation: fall linear infinite;
    }

    @keyframes fall {
      0% { transform: translateY(-10px) rotate(0deg); }
      100% { transform: translateY(105vh) rotate(360deg); }
    }

    /* Animazione coriandoli al completamento */
    .confetti-piece {
      position: fixed;
      width: 10px;
      height: 10px;
      z-index: 100;
      pointer-events: none;
      animation: confettiFall 2.2s ease-out forwards;
    }

    @keyframes confettiFall {
      0% {
        transform: translateY(0) rotate(0deg) scale(1);
        opacity: 1;
      }
      100% {
        transform: translateY(65vh) rotate(720deg) scale(0.5);
        opacity: 0;
      }
    }

    /* Effetto glass card */
    .glass-card {
      background: rgba(255, 255, 255, 0.06);
      backdrop-filter: blur(12px);
      -webkit-backdrop-filter: blur(12px);
      border: 1px solid rgba(255, 255, 255, 0.12);
    }

    .glass-modal {
      background: rgba(15, 34, 23, 0.96);
      backdrop-filter: blur(18px);
      -webkit-backdrop-filter: blur(18px);
      border: 1px solid rgba(255, 255, 255, 0.16);
    }

    /* Scrollbar pulita */
    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    ::-webkit-scrollbar-track {
      background: transparent;
    }
    ::-webkit-scrollbar-thumb {
      background: rgba(255, 255, 255, 0.2);
      border-radius: 9999px;
    }
  </style>
</head>
<body class="antialiased pb-12">

  <!-- Contenitore neve -->
  <div id="snow-container" aria-hidden="true"></div>

  <!-- Toast / Messaggio di notifica personalizzato (no alert) -->
  <div id="toast" class="fixed bottom-5 left-1/2 -translate-x-1/2 z-50 hidden transition-all duration-300 transform translate-y-4 opacity-0">
    <div class="bg-emerald-600 text-white px-4 py-2.5 rounded-2xl shadow-xl border border-emerald-400/30 text-sm font-medium flex items-center gap-2 whitespace-nowrap">
      <i data-lucide="sparkles" class="w-4 h-4 text-gold-400"></i>
      <span id="toast-text">Messaggio</span>
    </div>
  </div>

  <!-- App Wrapper -->
  <div class="relative z-10 max-w-2xl mx-auto px-4 pt-5 sm:pt-8">

    <!-- Top Action Bar: Condivisione Coppia & Guida Installazione -->
    <div class="flex items-center justify-between gap-2 mb-5">
      <button id="btn-open-couple" class="glass-card hover:bg-white/10 active:scale-95 transition px-3.5 py-2 rounded-2xl flex items-center gap-2 text-xs sm:text-sm font-semibold text-emerald-100 shadow-sm">
        <span class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse" id="sync-dot"></span>
        <i data-lucide="users" class="w-4 h-4 text-gold-400"></i>
        <span id="couple-badge-label">Noi Due • Stanza</span>
      </button>

      <button id="btn-open-install" class="glass-card hover:bg-white/10 active:scale-95 transition px-3.5 py-2 rounded-2xl flex items-center gap-1.5 text-xs sm:text-sm font-semibold text-amber-200 shadow-sm">
        <i data-lucide="smartphone" class="w-4 h-4 text-gold-400"></i>
        <span>Installa App</span>
      </button>
    </div>

    <!-- Header Principale -->
    <header class="text-center mb-6">
      <div class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-berry-600/30 border border-berry-400/30 text-berry-200 text-xs font-semibold mb-2">
        <span>🎄 1 Dicembre — 1 Gennaio</span>
      </div>
      <h1 class="font-display text-2xl sm:text-4xl font-extrabold tracking-tight text-white leading-tight">
        Avvento di Corsa <span class="text-gold-400">Noi Due</span>
      </h1>
      <p id="header-subtitle" class="text-emerald-200/80 text-xs sm:text-sm mt-1.5">
        32 corse serali e avventure nel weekend fino al 1° Gennaio 🏃‍♀️🏃‍♂️
      </p>
    </header>

    <!-- Scheda Statistiche di Coppia -->
    <section class="glass-card rounded-3xl p-4 sm:p-5 mb-6 shadow-xl">
      <div class="grid grid-cols-3 gap-2 sm:gap-4 text-center mb-4">
        <div class="bg-black/25 rounded-2xl p-3 border border-white/5">
          <div class="text-[11px] uppercase tracking-wider text-emerald-300/80 font-semibold mb-0.5">Uscite</div>
          <div class="font-display text-xl sm:text-2xl font-extrabold text-white">
            <span id="stat-days">0</span><span class="text-sm font-semibold text-emerald-300/70">/32</span>
          </div>
        </div>
        <div class="bg-black/25 rounded-2xl p-3 border border-white/5">
          <div class="text-[11px] uppercase tracking-wider text-emerald-300/80 font-semibold mb-0.5">Km Insieme</div>
          <div class="font-display text-xl sm:text-2xl font-extrabold text-gold-400">
            <span id="stat-km">0</span> <span class="text-xs font-bold">km</span>
          </div>
        </div>
        <div class="bg-black/25 rounded-2xl p-3 border border-white/5">
          <div class="text-[11px] uppercase tracking-wider text-emerald-300/80 font-semibold mb-0.5">Obiettivo</div>
          <div class="font-display text-xl sm:text-2xl font-extrabold text-emerald-300">
            <span id="stat-percent">0</span><span class="text-sm">%</span>
          </div>
        </div>
      </div>

      <!-- Barra di avanzamento -->
      <div>
        <div class="flex justify-between items-center text-xs text-emerald-200/80 mb-1.5 font-medium">
          <span>Cammino verso il 1° Gennaio</span>
          <span id="stat-remaining-km">152,5 km totali</span>
        </div>
        <div class="w-full h-3 bg-black/40 rounded-full overflow-hidden p-0.5 border border-white/10">
          <div id="progress-bar" class="h-full bg-gradient-to-r from-berry-500 via-gold-400 to-emerald-400 rounded-full transition-all duration-500" style="width: 0%"></div>
        </div>
      </div>
    </section>

    <!-- Filtri Rapidi -->
    <div class="flex items-center justify-between gap-2 mb-4">
      <div class="flex bg-black/30 p-1 rounded-2xl border border-white/10 w-full sm:w-auto">
        <button data-filter="all" class="filter-btn flex-1 sm:flex-initial px-3.5 py-1.5 rounded-xl text-xs font-semibold transition bg-emerald-600 text-white shadow">
          Tutti (32)
        </button>
        <button data-filter="todo" class="filter-btn flex-1 sm:flex-initial px-3.5 py-1.5 rounded-xl text-xs font-semibold transition text-emerald-200/75 hover:text-white">
          Da fare
        </button>
        <button data-filter="done" class="filter-btn flex-1 sm:flex-initial px-3.5 py-1.5 rounded-xl text-xs font-semibold transition text-emerald-200/75 hover:text-white">
          Completati
        </button>
      </div>

      <button id="btn-jump-today" class="shrink-0 glass-card hover:bg-white/10 active:scale-95 transition px-3 py-2 rounded-2xl text-xs font-semibold text-gold-400 flex items-center gap-1">
        <i data-lucide="calendar-check" class="w-3.5 h-3.5"></i>
        <span>Oggi</span>
      </button>
    </div>

    <!-- Griglia delle 32 Caselle -->
    <main id="calendar-grid" class="grid grid-cols-2 sm:grid-cols-4 gap-3 sm:gap-3.5">
      <!-- Generato dinamicamente via JS -->
    </main>

    <!-- Footer Consigli Generali -->
    <footer class="mt-8 glass-card rounded-3xl p-4 sm:p-5 text-xs text-emerald-200/80 space-y-2">
      <div class="flex items-center gap-2 text-gold-400 font-bold text-sm">
        <i data-lucide="lightbulb" class="w-4 h-4"></i>
        <span>Promemoria per le corse serali di coppia</span>
      </div>
      <ul class="space-y-1.5 list-disc list-inside leading-relaxed">
        <li><strong>Visibilità:</strong> con il buio invernale usate lucine LED, fasce riflettenti o giacche fluo.</li>
        <li><strong>Vestiti a cipolla:</strong> meglio sentire un filo di fresco nei primi 5 minuti che sudare troppo dopo.</li>
        <li><strong>Zero sensi di colpa:</strong> se piove forte o avete una cena, scambiate pure il giorno con il venerdì!</li>
      </ul>
    </footer>
  </div>

  <!-- MODALE DETTAGLIO GIORNO -->
  <div id="day-modal" class="fixed inset-0 z-40 hidden items-end sm:items-center justify-center bg-black/75 backdrop-blur-sm p-0 sm:p-4">
    <div class="glass-modal w-full max-w-lg rounded-t-3xl sm:rounded-3xl p-5 sm:p-6 shadow-2xl max-h-[92vh] overflow-y-auto transform transition-all">
      <!-- Handle mobile -->
      <div class="w-12 h-1.5 bg-white/20 rounded-full mx-auto mb-4 sm:hidden"></div>

      <!-- Header Modale -->
      <div class="flex items-start justify-between gap-3 mb-4">
        <div>
          <div class="flex items-center gap-2 mb-1">
            <span id="modal-date-badge" class="px-2.5 py-0.5 rounded-lg bg-berry-600 text-white text-xs font-bold">1 Dic</span>
            <span id="modal-weekday" class="text-xs font-semibold uppercase tracking-wider text-emerald-300">Martedì</span>
            <span id="modal-today-tag" class="hidden px-2 py-0.5 rounded-md bg-gold-400/20 text-gold-400 border border-gold-400/40 text-[10px] font-bold uppercase">Oggi</span>
          </div>
          <h2 id="modal-km-title" class="font-display text-2xl sm:text-3xl font-extrabold text-white">2,5 km</h2>
        </div>
        <button id="btn-close-day-modal" class="p-2 rounded-xl bg-white/10 hover:bg-white/20 text-white transition">
          <i data-lucide="x" class="w-5 h-5"></i>
        </button>
      </div>

      <!-- Box Allenamento -->
      <div class="bg-black/30 rounded-2xl p-4 border border-white/10 mb-3.5">
        <div class="flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-emerald-300 mb-1">
          <i data-lucide="footprints" class="w-4 h-4 text-emerald-400"></i>
          <span>Allenamento del giorno</span>
        </div>
        <p id="modal-workout" class="text-white font-semibold text-base leading-snug"></p>
      </div>

      <!-- Box Sfida / Tema Natalizio -->
      <div class="bg-gradient-to-br from-berry-600/25 to-amber-500/15 rounded-2xl p-4 border border-gold-400/30 mb-4">
        <div class="flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-gold-400 mb-1">
          <i data-lucide="gift" class="w-4 h-4"></i>
          <span>Sfida / Tema di Coppia</span>
        </div>
        <p id="modal-challenge" class="text-amber-50 text-sm leading-relaxed font-medium"></p>
      </div>

      <!-- Toggle Consigli Serali -->
      <div class="mb-4">
        <button id="btn-toggle-tips" type="button" class="w-full flex items-center justify-between px-3.5 py-2.5 rounded-xl bg-white/5 hover:bg-white/10 border border-white/10 text-xs font-semibold text-emerald-200 transition">
          <span class="flex items-center gap-2">
            <i data-lucide="moon-star" class="w-4 h-4 text-gold-400"></i>
            <span>Consigli rapidi per l'uscita serale</span>
          </span>
          <i id="tips-chevron" data-lucide="chevron-down" class="w-4 h-4 transition-transform"></i>
        </button>
        <div id="modal-tips-box" class="hidden mt-2 p-3 rounded-xl bg-black/30 border border-white/5 text-xs text-emerald-200/85 space-y-1.5">
          <p>• <strong>Riscaldamento:</strong> 3 minuti di camminata veloce o mobilità caviglie prima di partire.</p>
          <p>• <strong>Sicurezza:</strong> tenetevi visibili con lucine o bande riflettenti.</p>
          <p>• <strong>Ritmo chiacchiera:</strong> se riuscite a parlare senza fiatone, il passo è quello giusto!</p>
        </div>
      </div>

      <!-- Spazio Nota / Ricordo & Tempo -->
      <div class="space-y-3 mb-5">
        <div>
          <label for="modal-time-input" class="block text-xs font-semibold text-emerald-200 mb-1">
            Tempo impiegato o passo (opzionale)
          </label>
          <input id="modal-time-input" type="text" placeholder="Es. 24:30 min • 5:45/km" class="w-full px-3.5 py-2.5 rounded-xl bg-black/35 border border-white/15 text-sm text-white placeholder-white/35 focus:outline-none focus:border-gold-400" />
        </div>
        <div>
          <label for="modal-note-input" class="block text-xs font-semibold text-emerald-200 mb-1">
            Nota / Ricordo della serata insieme ❤️
          </label>
          <textarea id="modal-note-input" rows="2" placeholder="Es. Freddissimo ma abbiamo visto un albero gigante in piazza!" class="w-full px-3.5 py-2.5 rounded-xl bg-black/35 border border-white/15 text-sm text-white placeholder-white/35 focus:outline-none focus:border-gold-400 resize-none"></textarea>
        </div>
      </div>

      <!-- Azioni Salvataggio / Completamento -->
      <div class="flex flex-col sm:flex-row gap-2.5">
        <button id="btn-toggle-complete" type="button" class="flex-1 py-3.5 px-4 rounded-2xl font-bold text-sm shadow-lg transition active:scale-95 flex items-center justify-center gap-2 bg-gradient-to-r from-emerald-500 to-emerald-600 hover:from-emerald-400 hover:to-emerald-500 text-white">
          <i data-lucide="check-circle-2" class="w-5 h-5"></i>
          <span id="btn-complete-label">Completata insieme! ✅</span>
        </button>
        <button id="btn-save-note" type="button" class="py-3.5 px-4 rounded-2xl font-semibold text-sm bg-white/10 hover:bg-white/20 text-white transition active:scale-95">
          Salva nota
        </button>
      </div>
    </div>
  </div>

  <!-- MODALE IMPOSTAZIONI COPPIA / STANZA CONDIVISA -->
  <div id="couple-modal" class="fixed inset-0 z-40 hidden items-end sm:items-center justify-center bg-black/75 backdrop-blur-sm p-0 sm:p-4">
    <div class="glass-modal w-full max-w-md rounded-t-3xl sm:rounded-3xl p-5 sm:p-6 shadow-2xl max-h-[92vh] overflow-y-auto">
      <div class="w-12 h-1.5 bg-white/20 rounded-full mx-auto mb-4 sm:hidden"></div>

      <div class="flex items-center justify-between mb-4">
        <div class="flex items-center gap-2">
          <div class="p-2 rounded-xl bg-berry-600/30 text-berry-300">
            <i data-lucide="heart" class="w-5 h-5"></i>
          </div>
          <div>
            <h3 class="font-display text-lg font-extrabold text-white">Modalità Coppia</h3>
            <p class="text-xs text-emerald-200/75">Sincronizza il calendario sui due telefoni</p>
          </div>
        </div>
        <button id="btn-close-couple-modal" class="p-2 rounded-xl bg-white/10 hover:bg-white/20 text-white">
          <i data-lucide="x" class="w-5 h-5"></i>
        </button>
      </div>

      <!-- Nomi della coppia -->
      <div class="grid grid-cols-2 gap-3 mb-4">
        <div>
          <label class="block text-xs font-semibold text-emerald-200 mb-1">Il tuo nome</label>
          <input id="input-name-1" type="text" maxlength="16" placeholder="Io" class="w-full px-3 py-2.5 rounded-xl bg-black/35 border border-white/15 text-sm text-white focus:outline-none focus:border-gold-400" />
        </div>
        <div>
          <label class="block text-xs font-semibold text-emerald-200 mb-1">Nome del moroso</label>
          <input id="input-name-2" type="text" maxlength="16" placeholder="Lui" class="w-full px-3 py-2.5 rounded-xl bg-black/35 border border-white/15 text-sm text-white focus:outline-none focus:border-gold-400" />
        </div>
      </div>

      <!-- Codice Stanza Condiviso -->
      <div class="bg-black/30 rounded-2xl p-4 border border-white/10 mb-4">
        <div class="flex items-center justify-between mb-1.5">
          <span class="text-xs font-bold uppercase tracking-wider text-gold-400">Codice Stanza Coppia</span>
          <span id="cloud-status-badge" class="text-[11px] px-2 py-0.5 rounded-full bg-emerald-500/20 text-emerald-300 font-semibold">
            Sincronizzazione attiva
          </span>
        </div>
        <p class="text-xs text-emerald-200/80 mb-3 leading-relaxed">
          Inserite lo <strong>stesso codice</strong> su entrambi i telefoni (oppure invia il link al tuo moroso) per spuntare insieme le corse!
        </p>

        <div class="flex gap-2 mb-3">
          <input id="input-room-code" type="text" maxlength="10" uppercase placeholder="ES. RUN26" class="flex-1 px-3.5 py-2.5 rounded-xl bg-black/50 border border-gold-400/40 text-center font-display font-extrabold tracking-widest text-base text-gold-400 uppercase focus:outline-none focus:border-gold-400" />
          <button id="btn-generate-code" type="button" title="Genera nuovo codice" class="px-3 py-2.5 rounded-xl bg-white/10 hover:bg-white/20 text-white text-xs font-semibold">
            <i data-lucide="refresh-cw" class="w-4 h-4"></i>
          </button>
        </div>

        <button id="btn-copy-invite" type="button" class="w-full py-2.5 px-3 rounded-xl bg-gold-400 hover:bg-gold-500 text-pine-950 font-bold text-xs flex items-center justify-center gap-2 transition active:scale-95">
          <i data-lucide="share-2" class="w-4 h-4"></i>
          <span>Copia messaggio e link per il moroso</span>
        </button>
      </div>

      <button id="btn-save-couple" type="button" class="w-full py-3.5 rounded-2xl bg-emerald-600 hover:bg-emerald-500 text-white font-bold text-sm shadow-lg transition active:scale-95">
        Salva e Collega Stanza
      </button>
    </div>
  </div>

  <!-- MODALE GUIDA INSTALLAZIONE SU TELEFONO -->
  <div id="install-modal" class="fixed inset-0 z-40 hidden items-end sm:items-center justify-center bg-black/75 backdrop-blur-sm p-0 sm:p-4">
    <div class="glass-modal w-full max-w-md rounded-t-3xl sm:rounded-3xl p-5 sm:p-6 shadow-2xl">
      <div class="w-12 h-1.5 bg-white/20 rounded-full mx-auto mb-4 sm:hidden"></div>

      <div class="flex items-center justify-between mb-4">
        <div class="flex items-center gap-2">
          <div class="p-2 rounded-xl bg-gold-400/20 text-gold-400">
            <i data-lucide="smartphone" class="w-5 h-5"></i>
          </div>
          <h3 class="font-display text-lg font-extrabold text-white">Mettila sulla Home del cel</h3>
        </div>
        <button id="btn-close-install-modal" class="p-2 rounded-xl bg-white/10 hover:bg-white/20 text-white">
          <i data-lucide="x" class="w-5 h-5"></i>
        </button>
      </div>

      <div class="space-y-3 text-xs sm:text-sm text-emerald-100/90 mb-5">
        <div class="bg-black/30 p-3.5 rounded-2xl border border-white/10">
          <div class="font-bold text-white mb-1 flex items-center gap-1.5">
            <span>🍎 Su iPhone (Safari):</span>
          </div>
          <p class="text-emerald-200/80 leading-relaxed">
            Tocca l'icona <strong>Condividi</strong> (il quadrato con la freccia verso l'alto in basso) e scegli <strong>"Aggiungi alla schermata Home"</strong>.
          </p>
        </div>

        <div class="bg-black/30 p-3.5 rounded-2xl border border-white/10">
          <div class="font-bold text-white mb-1 flex items-center gap-1.5">
            <span>🤖 Su Android (Chrome):</span>
          </div>
          <p class="text-emerald-200/80 leading-relaxed">
            Tocca i <strong>3 puntini in alto a destra</strong> e seleziona <strong>"Aggiungi a schermata Home"</strong> o <strong>"Installa app"</strong>.
          </p>
        </div>
      </div>

      <button id="btn-close-install-ok" class="w-full py-3 rounded-2xl bg-emerald-600 hover:bg-emerald-500 text-white font-bold text-sm">
        Perfetto, ho capito!
      </button>
    </div>
  </div>

  <!-- Firebase & Logica Applicazione -->
  <script type="module">
    import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
    import { getAuth, signInAnonymously, signInWithCustomToken } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
    import { getFirestore, doc, setDoc, onSnapshot } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

    // ==========================================
    // 1. DATI DEI 32 ALLENAMENTI (1 DIC - 1 GEN)
    // ==========================================
    const ADVENT_DAYS = [
      { id: 1, date: "1 Dic", month: 12, day: 1, weekday: "Martedì", km: 2.5, workout: "2,5 km corsa facile", challenge: "Partenza! Scegliete la playlist natalizia che vi accompagnerà questo mese." },
      { id: 2, date: "2 Dic", month: 12, day: 2, weekday: "Mercoledì", km: 4.5, workout: "4,5 km corsa lenta + 4 allunghi finali", challenge: "Caccia alle luci: contate quante finestre o balconi addobbati vedete." },
      { id: 3, date: "3 Dic", month: 12, day: 3, weekday: "Giovedì", km: 4.0, workout: "4 km corsa progressiva (ultimo km più veloce)", challenge: "Senza orologio: correte a sensazione, provando a indovinare il passo." },
      { id: 4, date: "4 Dic", month: 12, day: 4, weekday: "Venerdì", km: 2.0, workout: "2 km jogging leggerissimo (o riposo)", challenge: "Serata relax: preparate una tisana calda o cioccolata insieme." },
      { id: 5, date: "5 Dic", month: 12, day: 5, weekday: "Sabato", km: 8.0, workout: "8 km corsa lunga lenta", challenge: "Esplorazione: cambiate percorso rispetto al solito giro serale." },
      { id: 6, date: "6 Dic", month: 12, day: 6, weekday: "Domenica", km: 6.5, workout: "6,5 km corsa facile collinare o su sterrato", challenge: "Colazione meritata: caffè e brioche insieme subito dopo la corsa." },
      { id: 7, date: "7 Dic", month: 12, day: 7, weekday: "Lunedì", km: 4.5, workout: "4,5 km corsa lenta", challenge: "Scambio di ruolo: chi di solito sta dietro oggi fa l'andatura." },
      { id: 8, date: "8 Dic", month: 12, day: 8, weekday: "Martedì", km: 3.0, workout: "3 km corsa rigenerante (Immacolata)", challenge: "Dress code: indossate almeno un accessorio rosso o natalizio." },
      { id: 9, date: "9 Dic", month: 12, day: 9, weekday: "Mercoledì", km: 4.5, workout: "4,5 km con Fartlek (5 x 200 m veloci / 200 m lenti)", challenge: "Gioco dei lampioni: accelerate da un lampione all'altro a sorpresa." },
      { id: 10, date: "10 Dic", month: 12, day: 10, weekday: "Giovedì", km: 4.0, workout: "4 km corsa media", challenge: "Podcast condiviso: ascoltate lo stesso episodio e commentatelo a cena." },
      { id: 11, date: "11 Dic", month: 12, day: 11, weekday: "Venerdì", km: 2.5, workout: "2,5 km corsa facile", challenge: "Zero stress: vietato guardare il cronometro, solo chiacchiere." },
      { id: 12, date: "12 Dic", month: 12, day: 12, weekday: "Sabato", km: 9.0, workout: "9 km corsa lunga", challenge: "Tappa mercatini: passate vicino a un mercatino o alle luminarie del centro." },
      { id: 13, date: "13 Dic", month: 12, day: 13, weekday: "Domenica", km: 7.0, workout: "7 km corsa lenta + mobilità a casa", challenge: "Santa Lucia: piccola sorpresa post-corsa l'uno per l'altra." },
      { id: 14, date: "14 Dic", month: 12, day: 14, weekday: "Lunedì", km: 4.5, workout: "4,5 km corsa lenta", challenge: "Gratitudine: raccontatevi la cosa migliore della giornata mentre correte." },
      { id: 15, date: "15 Dic", month: 12, day: 15, weekday: "Martedì", km: 2.5, workout: "2,5 km corsa facile", challenge: "Semaforo verde: se trovate un semaforo rosso, 10 squat sul posto." },
      { id: 16, date: "16 Dic", month: 12, day: 16, weekday: "Mercoledì", km: 4.5, workout: "4,5 km con 1,5 km a ritmo sostenuto al centro", challenge: "Sfida del silenzio: 5 minuti di corsa concentrati solo sul respiro." },
      { id: 17, date: "17 Dic", month: 12, day: 17, weekday: "Giovedì", km: 4.0, workout: "4 km corsa lenta", challenge: "Foto ricordo: selfie sotto l'albero di Natale più grande del quartiere." },
      { id: 18, date: "18 Dic", month: 12, day: 18, weekday: "Venerdì", km: 2.0, workout: "2 km jogging (o riposo)", challenge: "Serata film: maratona film di Natale sul divano." },
      { id: 19, date: "19 Dic", month: 12, day: 19, weekday: "Sabato", km: 10.0, workout: "10 km corsa lunga (il lungo più lungo dell'Avvento!)", challenge: "Rifornimento: portatevi un gel o una caramella da condividere a metà." },
      { id: 20, date: "20 Dic", month: 12, day: 20, weekday: "Domenica", km: 6.5, workout: "6,5 km corsa rigenerante", challenge: "Panorama: cercate un punto alto o un ponte per vedere le luci della città." },
      { id: 21, date: "21 Dic", month: 12, day: 21, weekday: "Lunedì", km: 4.5, workout: "4,5 km corsa lenta", challenge: "Solstizio d'inverno: celebrate la notte più lunga dell'anno con le frontali." },
      { id: 22, date: "22 Dic", month: 12, day: 22, weekday: "Martedì", km: 3.0, workout: "3 km corsa facile + 4 allunghi", challenge: "Lista dei desideri: ognuno dice un obiettivo sportivo per il 2027." },
      { id: 23, date: "23 Dic", month: 12, day: 23, weekday: "Mercoledì", km: 4.5, workout: "4,5 km corsa progressiva", challenge: "Pre-vigilia: correndo ripassate i regali o il menù delle feste." },
      { id: 24, date: "24 Dic", month: 12, day: 24, weekday: "Giovedì", km: 4.0, workout: "4 km corsa della Vigilia (meglio nel pomeriggio)", challenge: "Brindisi anticipato: corsa con cappellino di Babbo Natale obbligatorio!" },
      { id: 25, date: "25 Dic", month: 12, day: 25, weekday: "Venerdì", km: 2.0, workout: "2 km passeggiata / corsa digestiva (o riposo)", challenge: "Buon Natale! Nessun obbligo, solo relax e buon cibo." },
      { id: 26, date: "26 Dic", month: 12, day: 26, weekday: "Sabato", km: 7.5, workout: "7,5 km corsa lenta \"smalti-panettone\"", challenge: "Ritmo libero: chiacchierata post-pranzo di Natale." },
      { id: 27, date: "27 Dic", month: 12, day: 27, weekday: "Domenica", km: 8.5, workout: "8,5 km corsa lunga facile", challenge: "Ultima domenica dell'anno: scegliete il vostro percorso preferito del mese." },
      { id: 28, date: "28 Dic", month: 12, day: 28, weekday: "Lunedì", km: 4.5, workout: "4,5 km corsa lenta", challenge: "Bilancio 2026: i 3 momenti più belli dell'anno passati insieme." },
      { id: 29, date: "29 Dic", month: 12, day: 29, weekday: "Martedì", km: 2.5, workout: "2,5 km corsa facile", challenge: "Defaticamento: tenete i battiti bassissimi, puro piacere." },
      { id: 30, date: "30 Dic", month: 12, day: 30, weekday: "Mercoledì", km: 4.5, workout: "4,5 km Fartlek leggero (6 x 150 m veloci / 250 m lenti)", challenge: "Ultima serale: salutate il 2026 con un po' di brio." },
      { id: 31, date: "31 Dic", month: 12, day: 31, weekday: "Giovedì", km: 4.0, workout: "4 km Corsa di San Silvestro (pomeriggio)", challenge: "Ultimo chilometro: correte gli ultimi 500 metri mano nella mano!" },
      { id: 32, date: "1 Gen", month: 1, day: 1, weekday: "Venerdì", km: 3.5, workout: "3,5 km Corsa del Primo dell'Anno (tarda mattinata)", challenge: "Buon 2027! La prima corsa dell'anno insieme vale doppio." }
    ];

    const TOTAL_PROGRAM_KM = ADVENT_DAYS.reduce((acc, d) => acc + d.km, 0);

    // ==========================================
    // 2. STATO DELL'APPLICAZIONE
    // ==========================================
    let state = {
      name1: "Io",
      name2: "Lui",
      roomCode: "",
      days: {} // es: { "1": { completed: true, note: "...", time: "..." } }
    };

    let currentFilter = "all";
    let selectedDayId = null;
    let db = null;
    let auth = null;
    let currentUser = null;
    let unsubscribeRoom = null;
    let isCloudReady = false;

    const appId = typeof __app_id !== 'undefined' ? __app_id : 'avvento-corsa-coppia';

    // Genera un codice stanza casuale di 5 caratteri
    function generateRoomCode() {
      const chars = "ABCDEFGHJKLMNPQRSTUVWXYZ23456789";
      let code = "";
      for (let i = 0; i < 5; i++) {
        code += chars.charAt(Math.floor(Math.random() * chars.length));
      }
      return code;
    }

    // Leggi eventuale parametro ?room=XXXX dall'URL
    function getInitialRoomCode() {
      const params = new URLSearchParams(window.location.search);
      const urlRoom = params.get("room");
      if (urlRoom && urlRoom.trim().length >= 3) {
        return urlRoom.trim().toUpperCase().slice(0, 10);
      }
      return generateRoomCode();
    }

    // ==========================================
    // 3. INIZIALIZZAZIONE FIREBASE & SYNC STANZA
    // ==========================================
    async function initCloud() {
      state.roomCode = getInitialRoomCode();

      try {
        if (typeof __firebase_config !== 'undefined' && __firebase_config) {
          const firebaseConfig = JSON.parse(__firebase_config);
          const app = initializeApp(firebaseConfig);
          db = getFirestore(app);
          auth = getAuth(app);

          if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
            const cred = await signInWithCustomToken(auth, __initial_auth_token);
            currentUser = cred.user;
          } else {
            const cred = await signInAnonymously(auth);
            currentUser = cred.user;
          }

          isCloudReady = true;
          updateSyncBadge(true);
          subscribeToRoom(state.roomCode);
        } else {
          updateSyncBadge(false);
        }
      } catch (err) {
        console.error("Errore inizializzazione cloud:", err);
        updateSyncBadge(false);
      }
    }

    function subscribeToRoom(roomCode) {
      if (!isCloudReady || !currentUser || !db) return;
      if (unsubscribeRoom) {
        unsubscribeRoom();
      }

      const cleanCode = roomCode.trim().toUpperCase();
      state.roomCode = cleanCode;

      // Aggiorna URL senza ricaricare per facilitare la condivisione
      try {
        const newUrl = new URL(window.location.href);
        newUrl.searchParams.set("room", cleanCode);
        window.history.replaceState({}, "", newUrl);
      } catch (e) {}

      // Percorso pubblico condiviso dalla coppia secondo le regole Firestore
      const roomDocRef = doc(db, 'artifacts', appId, 'public', 'data', 'avvento_rooms', cleanCode);

      unsubscribeRoom = onSnapshot(
        roomDocRef,
        (snapshot) => {
          if (snapshot.exists()) {
            const data = snapshot.data();
            state.name1 = data.name1 || "Io";
            state.name2 = data.name2 || "Lui";
            state.days = data.days || {};
          } else {
            // Inizializza la stanza se non esiste ancora
            saveRoomToCloud();
          }
          renderAll();
        },
        (error) => {
          console.error("Errore ascolto stanza:", error);
          updateSyncBadge(false);
        }
      );
    }

    async function saveRoomToCloud() {
      renderAll();
      if (!isCloudReady || !currentUser || !db || !state.roomCode) return;

      try {
        const roomDocRef = doc(db, 'artifacts', appId, 'public', 'data', 'avvento_rooms', state.roomCode);
        await setDoc(roomDocRef, {
          name1: state.name1,
          name2: state.name2,
          days: state.days,
          updatedAt: Date.now()
        }, { merge: true });
      } catch (err) {
        console.error("Errore salvataggio stanza:", err);
      }
    }

    function updateSyncBadge(connected) {
      const dot = document.getElementById("sync-dot");
      const statusBadge = document.getElementById("cloud-status-badge");
      if (connected) {
        dot.className = "w-2 h-2 rounded-full bg-emerald-400 animate-pulse";
        statusBadge.textContent = "Sincronizzazione attiva";
        statusBadge.className = "text-[11px] px-2 py-0.5 rounded-full bg-emerald-500/20 text-emerald-300 font-semibold";
      } else {
        dot.className = "w-2 h-2 rounded-full bg-amber-400";
        statusBadge.textContent = "Modalità sessione locale";
        statusBadge.className = "text-[11px] px-2 py-0.5 rounded-full bg-amber-500/20 text-amber-300 font-semibold";
      }
    }

    // ==========================================
    // 4. LOGICA DATA CORRENTE & RENDERING
    // ==========================================
    function getTodayAdventId() {
      const now = new Date();
      const m = now.getMonth() + 1;
      const d = now.getDate();
      if (m === 12) return d; // 1..31
      if (m === 1 && d === 1) return 32; // 1 Gennaio
      return 1; // Default al giorno 1 se fuori dal periodo
    }

    function renderHeaderAndStats() {
      const n1 = state.name1 || "Io";
      const n2 = state.name2 || "Lui";

      document.getElementById("couple-badge-label").textContent = `${n1} & ${n2} • ${state.roomCode}`;
      document.getElementById("header-subtitle").textContent =
        `32 corse serali per ${n1} & ${n2} fino al 1° Gennaio 🏃‍♀️🏃‍♂️`;

      let completedCount = 0;
      let completedKm = 0;

      ADVENT_DAYS.forEach((item) => {
        const entry = state.days[String(item.id)];
        if (entry && entry.completed) {
          completedCount++;
          completedKm += item.km;
        }
      });

      const percent = Math.round((completedCount / ADVENT_DAYS.length) * 100);
      const formattedKm = completedKm.toLocaleString("it-IT", { maximumFractionDigits: 1 });
      const formattedTotalKm = TOTAL_PROGRAM_KM.toLocaleString("it-IT", { maximumFractionDigits: 1 });

      document.getElementById("stat-days").textContent = completedCount;
      document.getElementById("stat-km").textContent = formattedKm;
      document.getElementById("stat-percent").textContent = percent;
      document.getElementById("stat-remaining-km").textContent = `${formattedKm} / ${formattedTotalKm} km`;
      document.getElementById("progress-bar").style.width = `${percent}%`;
    }

    function renderGrid() {
      const grid = document.getElementById("calendar-grid");
      const todayId = getTodayAdventId();
      grid.innerHTML = "";

      const filteredDays = ADVENT_DAYS.filter((item) => {
        const isDone = Boolean(state.days[String(item.id)]?.completed);
        if (currentFilter === "done") return isDone;
        if (currentFilter === "todo") return !isDone;
        return true;
      });

      if (filteredDays.length === 0) {
        grid.innerHTML = `
          <div class="col-span-full glass-card rounded-3xl p-8 text-center text-emerald-200/80">
            <p class="text-base font-bold text-white mb-1">Nessuna casella qui!</p>
            <p class="text-xs">Cambia filtro in alto per rivedere tutti i giorni dell'Avvento.</p>
          </div>
        `;
        return;
      }

      filteredDays.forEach((item) => {
        const entry = state.days[String(item.id)] || {};
        const isDone = Boolean(entry.completed);
        const hasNote = Boolean(entry.note && entry.note.trim().length > 0);
        const isToday = item.id === todayId;
        const isWeekend = item.weekday === "Sabato" || item.weekday === "Domenica";

        const card = document.createElement("button");
        card.type = "button";
        card.id = `day-card-${item.id}`;
        card.onclick = () => openDayModal(item.id);

        let cardClasses = "relative text-left rounded-3xl p-3.5 sm:p-4 transition-all duration-200 active:scale-95 flex flex-col justify-between min-h-[132px] shadow-md ";

        if (isDone) {
          cardClasses += "bg-gradient-to-br from-emerald-600/40 to-emerald-900/60 border-2 border-emerald-400/70 ";
        } else if (isToday) {
          cardClasses += "bg-gradient-to-br from-berry-600/45 to-pine-900/90 border-2 border-gold-400 shadow-gold-400/15 ";
        } else if (isWeekend) {
          cardClasses += "glass-card hover:bg-white/10 border border-amber-300/25 ";
        } else {
          cardClasses += "glass-card hover:bg-white/10 ";
        }

        card.className = cardClasses;

        const kmFormatted = item.km.toLocaleString("it-IT", { maximumFractionDigits: 1 });

        card.innerHTML = `
          <div>
            <div class="flex items-center justify-between gap-1 mb-1.5">
              <span class="font-display font-extrabold text-sm sm:text-base ${isToday ? 'text-gold-400' : 'text-white'}">
                ${item.date}
              </span>
              ${
                isDone
                  ? `<span class="w-6 h-6 rounded-full bg-emerald-500 text-white flex items-center justify-center shadow"><i data-lucide="check" class="w-3.5 h-3.5 stroke-[3]"></i></span>`
                  : isToday
                  ? `<span class="px-1.5 py-0.5 rounded-md bg-gold-400 text-pine-950 text-[9px] font-extrabold uppercase">Oggi</span>`
                  : `<span class="text-[10px] font-semibold px-1.5 py-0.5 rounded-md ${isWeekend ? 'bg-amber-400/15 text-amber-200' : 'bg-white/10 text-emerald-200/80'}">${item.weekday.slice(0, 3)}</span>`
              }
            </div>

            <div class="font-display text-xl sm:text-2xl font-extrabold ${isDone ? 'text-emerald-200' : 'text-gold-400'} leading-none mb-1.5">
              ${kmFormatted} <span class="text-xs font-bold">km</span>
            </div>

            <p class="text-[11px] sm:text-xs text-emerald-100/85 line-clamp-2 leading-snug">
              ${item.workout}
            </p>
          </div>

          <div class="mt-2.5 pt-2 border-t border-white/10 flex items-center justify-between text-[10px] text-emerald-200/75">
            <span class="truncate pr-1">🎁 ${item.challenge.split(":")[0]}</span>
            ${hasNote ? `<i data-lucide="message-heart" class="w-3.5 h-3.5 text-berry-400 shrink-0"></i>` : ''}
          </div>
        `;

        grid.appendChild(card);
      });

      lucide.createIcons();
    }

    function renderAll() {
      renderHeaderAndStats();
      renderGrid();
    }

    // ==========================================
    // 5. GESTIONE MODALI & INTERAZIONI
    // ==========================================
    function openDayModal(dayId) {
      selectedDayId = dayId;
      const item = ADVENT_DAYS.find((d) => d.id === dayId);
      if (!item) return;

      const entry = state.days[String(dayId)] || {};
      const isDone = Boolean(entry.completed);
      const isToday = dayId === getTodayAdventId();

      document.getElementById("modal-date-badge").textContent = item.date;
      document.getElementById("modal-weekday").textContent = item.weekday;
      document.getElementById("modal-today-tag").classList.toggle("hidden", !isToday);

      const kmFormatted = item.km.toLocaleString("it-IT", { maximumFractionDigits: 1 });
      document.getElementById("modal-km-title").textContent = `${kmFormatted} km`;
      document.getElementById("modal-workout").textContent = item.workout;
      document.getElementById("modal-challenge").textContent = item.challenge;

      document.getElementById("modal-time-input").value = entry.time || "";
      document.getElementById("modal-note-input").value = entry.note || "";

      // Reset toggle consigli
      document.getElementById("modal-tips-box").classList.add("hidden");
      document.getElementById("tips-chevron").style.transform = "rotate(0deg)";

      updateCompleteButtonUI(isDone);

      const modal = document.getElementById("day-modal");
      modal.classList.remove("hidden");
      modal.classList.add("flex");
      lucide.createIcons();
    }

    function updateCompleteButtonUI(isDone) {
      const btn = document.getElementById("btn-toggle-complete");
      const label = document.getElementById("btn-complete-label");
      if (isDone) {
        btn.className = "flex-1 py-3.5 px-4 rounded-2xl font-bold text-sm shadow-lg transition active:scale-95 flex items-center justify-center gap-2 bg-white/15 hover:bg-white/20 text-emerald-200 border border-emerald-400/40";
        label.textContent = "Completata! (Annulla spunta)";
      } else {
        btn.className = "flex-1 py-3.5 px-4 rounded-2xl font-bold text-sm shadow-lg transition active:scale-95 flex items-center justify-center gap-2 bg-gradient-to-r from-emerald-500 to-emerald-600 hover:from-emerald-400 hover:to-emerald-500 text-white";
        label.textContent = "Completata insieme! ✅";
      }
    }

    function closeDayModal() {
      const modal = document.getElementById("day-modal");
      modal.classList.add("hidden");
      modal.classList.remove("flex");
      selectedDayId = null;
    }

    function saveCurrentDayData(toggleComplete = false) {
      if (!selectedDayId) return;
      const key = String(selectedDayId);
      const prev = state.days[key] || {};
      const nextCompleted = toggleComplete ? !prev.completed : Boolean(prev.completed);

      state.days[key] = {
        completed: nextCompleted,
        time: document.getElementById("modal-time-input").value.trim(),
        note: document.getElementById("modal-note-input").value.trim()
      };

      saveRoomToCloud();

      if (toggleComplete && nextCompleted) {
        triggerConfetti();
        showToast("Grandi! Corsa completata insieme 🎉");
        closeDayModal();
      } else if (toggleComplete && !nextCompleted) {
        updateCompleteButtonUI(false);
        showToast("Spunta rimossa");
      } else {
        showToast("Ricordo salvato ❤️");
        closeDayModal();
      }
    }

    // Effetto coriandoli festosi
    function triggerConfetti() {
      const colors = ["#fcc419", "#e03131", "#40c057", "#ffffff", "#ff922b"];
      for (let i = 0; i < 42; i++) {
        const piece = document.createElement("div");
        piece.className = "confetti-piece rounded-sm";
        piece.style.left = `${15 + Math.random() * 70}vw`;
        piece.style.top = `${15 + Math.random() * 25}vh`;
        piece.style.backgroundColor = colors[Math.floor(Math.random() * colors.length)];
        piece.style.animationDuration = `${1.4 + Math.random() * 1.2}s`;
        document.body.appendChild(piece);
        setTimeout(() => piece.remove(), 2600);
      }
    }

    // Toast notifiche
    let toastTimer = null;
    function showToast(msg) {
      const toast = document.getElementById("toast");
      document.getElementById("toast-text").textContent = msg;
      toast.classList.remove("hidden");
      requestAnimationFrame(() => {
        toast.classList.remove("translate-y-4", "opacity-0");
      });

      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        toast.classList.add("translate-y-4", "opacity-0");
        setTimeout(() => toast.classList.add("hidden"), 300);
      }, 2500);
    }

    // Neve leggera di sfondo
    function createSnow() {
      const container = document.getElementById("snow-container");
      const flakes = ["❄", "•", "❅"];
      for (let i = 0; i < 22; i++) {
        const el = document.createElement("div");
        el.className = "snowflake";
        el.textContent = flakes[i % flakes.length];
        el.style.left = `${Math.random() * 100}vw`;
        el.style.fontSize = `${10 + Math.random() * 10}px`;
        el.style.animationDuration = `${9 + Math.random() * 12}s`;
        el.style.animationDelay = `${-Math.random() * 15}s`;
        container.appendChild(el);
      }
    }

    // ==========================================
    // 6. EVENT LISTENERS
    // ==========================================
    document.getElementById("btn-close-day-modal").addEventListener("click", closeDayModal);
    document.getElementById("day-modal").addEventListener("click", (e) => {
      if (e.target.id === "day-modal") closeDayModal();
    });

    document.getElementById("btn-toggle-complete").addEventListener("click", () => saveCurrentDayData(true));
    document.getElementById("btn-save-note").addEventListener("click", () => saveCurrentDayData(false));

    document.getElementById("btn-toggle-tips").addEventListener("click", () => {
      const box = document.getElementById("modal-tips-box");
      const chev = document.getElementById("tips-chevron");
      const isHidden = box.classList.contains("hidden");
      box.classList.toggle("hidden", !isHidden);
      chev.style.transform = isHidden ? "rotate(180deg)" : "rotate(0deg)";
    });

    // Filtri
    document.querySelectorAll(".filter-btn").forEach((btn) => {
      btn.addEventListener("click", () => {
        currentFilter = btn.dataset.filter;
        document.querySelectorAll(".filter-btn").forEach((b) => {
          b.className = "filter-btn flex-1 sm:flex-initial px-3.5 py-1.5 rounded-xl text-xs font-semibold transition text-emerald-200/75 hover:text-white";
        });
        btn.className = "filter-btn flex-1 sm:flex-initial px-3.5 py-1.5 rounded-xl text-xs font-semibold transition bg-emerald-600 text-white shadow";
        renderGrid();
      });
    });

    // Salta ad oggi
    document.getElementById("btn-jump-today").addEventListener("click", () => {
      currentFilter = "all";
      document.querySelectorAll(".filter-btn").forEach((b) => {
        b.className = b.dataset.filter === "all"
          ? "filter-btn flex-1 sm:flex-initial px-3.5 py-1.5 rounded-xl text-xs font-semibold transition bg-emerald-600 text-white shadow"
          : "filter-btn flex-1 sm:flex-initial px-3.5 py-1.5 rounded-xl text-xs font-semibold transition text-emerald-200/75 hover:text-white";
      });
      renderGrid();
      const todayId = getTodayAdventId();
      const el = document.getElementById(`day-card-${todayId}`);
      if (el) {
        el.scrollIntoView({ behavior: "smooth", block: "center" });
        openDayModal(todayId);
      }
    });

    // Modale Coppia
    const coupleModal = document.getElementById("couple-modal");
    document.getElementById("btn-open-couple").addEventListener("click", () => {
      document.getElementById("input-name-1").value = state.name1;
      document.getElementById("input-name-2").value = state.name2;
      document.getElementById("input-room-code").value = state.roomCode;
      coupleModal.classList.remove("hidden");
      coupleModal.classList.add("flex");
    });

    document.getElementById("btn-close-couple-modal").addEventListener("click", () => {
      coupleModal.classList.add("hidden");
      coupleModal.classList.remove("flex");
    });

    coupleModal.addEventListener("click", (e) => {
      if (e.target.id === "couple-modal") {
        coupleModal.classList.add("hidden");
        coupleModal.classList.remove("flex");
      }
    });

    document.getElementById("btn-generate-code").addEventListener("click", () => {
      document.getElementById("input-room-code").value = generateRoomCode();
    });

    document.getElementById("btn-copy-invite").addEventListener("click", () => {
      const code = (document.getElementById("input-room-code").value || state.roomCode).trim().toUpperCase();
      const shareUrl = new URL(window.location.href);
      shareUrl.searchParams.set("room", code);

      const inviteText = `🎄🏃‍♂️🏃‍♀️ Ecco il nostro Calendario dell'Avvento di Corsa! Apri il link o inserisci il codice stanza ${code}: ${shareUrl.toString()}`;

      // Copia affidabile via execCommand (compatibile iframe/mobile)
      const tempInput = document.createElement("textarea");
      tempInput.value = inviteText;
      document.body.appendChild(tempInput);
      tempInput.select();
      try {
        document.execCommand("copy");
        showToast("Invito e codice copiati! Incollali su WhatsApp 💚");
      } catch (err) {
        showToast(`Codice stanza: ${code}`);
      }
      document.body.removeChild(tempInput);
    });

    document.getElementById("btn-save-couple").addEventListener("click", () => {
      const n1 = document.getElementById("input-name-1").value.trim() || "Io";
      const n2 = document.getElementById("input-name-2").value.trim() || "Lui";
      const rawCode = document.getElementById("input-room-code").value.trim().toUpperCase();
      const newCode = rawCode.length >= 3 ? rawCode : generateRoomCode();

      state.name1 = n1;
      state.name2 = n2;

      if (newCode !== state.roomCode) {
        state.days = {};
        subscribeToRoom(newCode);
      } else {
        saveRoomToCloud();
      }

      coupleModal.classList.add("hidden");
      coupleModal.classList.remove("flex");
      showToast(`Stanza "${newCode}" collegata!`);
    });

    // Modale Installazione
    const installModal = document.getElementById("install-modal");
    document.getElementById("btn-open-install").addEventListener("click", () => {
      installModal.classList.remove("hidden");
      installModal.classList.add("flex");
    });
    document.getElementById("btn-close-install-modal").addEventListener("click", () => {
      installModal.classList.add("hidden");
      installModal.classList.remove("flex");
    });
    document.getElementById("btn-close-install-ok").addEventListener("click", () => {
      installModal.classList.add("hidden");
      installModal.classList.remove("flex");
    });
    installModal.addEventListener("click", (e) => {
      if (e.target.id === "install-modal") {
        installModal.classList.add("hidden");
        installModal.classList.remove("flex");
      }
    });

    // Avvio
    createSnow();
    lucide.createIcons();
    renderAll();
    initCloud();
  </script>
</body>
</html>
