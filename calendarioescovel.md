`<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Visitas a Tomás Juan y María Antonia</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Font Awesome Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['"Plus Jakarta Sans"', 'sans-serif'],
          },
          colors: {
            calRed: '#E52535',
            calDarkRed: '#B81826',
            calCream: '#FAF8F5',
            calBeige: '#F3EFEA',
          }
        }
      }
    }
  </script>
  <style>
    /* Efecto de taco de calendario */
    .calendar-ring {
      background: linear-gradient(180deg, #9ca3af 0%, #d1d5db 50%, #6b7280 100%);
      box-shadow: inset 0 2px 4px rgba(0,0,0,0.3), 0 3px 6px rgba(0,0,0,0.25);
    }
    .custom-scrollbar::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    .custom-scrollbar::-webkit-scrollbar-track {
      background: #f1f1f1;
      border-radius: 999px;
    }
    .custom-scrollbar::-webkit-scrollbar-thumb {
      background: #cbd5e1;
      border-radius: 999px;
    }
    .custom-scrollbar::-webkit-scrollbar-thumb:hover {
      background: #94a3b8;
    }
  </style>
</head>
<body class="bg-[#F4F1EA] text-slate-800 min-h-screen py-6 px-3 sm:px-6 font-sans antialiased selection:bg-red-500 selection:text-white">

  <!-- Contenedor Principal Estilo Taco de Calendario -->
  <div class="max-w-5xl mx-auto">

    <header class="relative bg-gradient-to-b from-calRed to-calDarkRed rounded-t-3xl shadow-xl pt-7 pb-6 px-5 sm:px-8 text-white overflow-hidden border-b-4 border-red-700">
      <!-- Anillas de anillado superior -->
      <div class="absolute -top-3 left-0 right-0 flex justify-center gap-6 sm:gap-10 pointer-events-none">
        <div class="w-4 sm:w-5 h-8 sm:h-9 calendar-ring rounded-full"></div>
        <div class="w-4 sm:w-5 h-8 sm:h-9 calendar-ring rounded-full"></div>
        <div class="w-4 sm:w-5 h-8 sm:h-9 calendar-ring rounded-full"></div>
        <div class="w-4 sm:w-5 h-8 sm:h-9 calendar-ring rounded-full"></div>
      </div>

      <div class="flex flex-col md:flex-row items-center justify-between gap-4 mt-2">
        <div class="text-center md:text-left">
          <div class="inline-flex items-center gap-2 bg-black/20 backdrop-blur-sm px-3 py-1 rounded-full text-xs font-semibold tracking-wider uppercase text-red-100 mb-2">
            <i class="fa-solid fa-house-chimney-heart"></i>
            <span>Agenda de Visitas • 2026</span>
          </div>
          <h1 class="text-2xl sm:text-3xl lg:text-4xl font-extrabold tracking-tight drop-shadow-sm flex items-center justify-center md:justify-start gap-2">
            <span>Visitas a Tomás Juan y María Antonia</span>
          </h1>
          <p class="text-red-100 text-sm sm:text-base mt-1 max-w-xl font-medium">
            ¡Elige el día que quieras ir a compartir con nosotros y anota tu nombre para coordinar la mejor bienvenida!
          </p>
        </div>

        <!-- Estado de Sincronización & Botón de Nube -->
        <div class="flex flex-col items-center md:items-end gap-2 shrink-0">
          <div id="syncBadge" class="flex items-center gap-2 text-xs font-semibold px-3 py-1.5 rounded-full bg-white/15 backdrop-blur-md text-white border border-white/20 shadow-sm transition-all">
            <span class="w-2.5 h-2.5 rounded-full bg-emerald-400 animate-pulse"></span>
            <span id="syncText">Conectando con la nube...</span>
          </div>
          <button id="openConfigBtn" type="button" class="inline-flex items-center gap-2 text-xs font-bold bg-white text-calDarkRed hover:bg-red-50 active:scale-95 transition-all px-3 py-1.5 rounded-xl shadow-md cursor-pointer">
            <i class="fa-solid fa-cloud text-red-600"></i>
            <span id="configBtnLabel">☁️ Nube Activa</span>
          </button>
        </div>
      </div>
    </header>

    <div class="bg-white px-4 sm:px-6 py-4 shadow-md border-x border-slate-200 flex flex-wrap items-center justify-between gap-3">
      <!-- Selector de Meses (Sep a Dic) -->
      <nav class="flex items-center gap-1.5 sm:gap-2 overflow-x-auto pb-1 sm:pb-0 w-full sm:w-auto" aria-label="Meses">
        <button type="button" data-month="8" class="month-tab px-3.5 sm:px-4 py-2 rounded-xl text-xs sm:text-sm font-bold transition-all bg-calRed text-white shadow-sm cursor-pointer">
          Septiembre
        </button>
        <button type="button" data-month="9" class="month-tab px-3.5 sm:px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold transition-all bg-slate-100 text-slate-700 hover:bg-slate-200 cursor-pointer">
          Octubre
        </button>
        <button type="button" data-month="10" class="month-tab px-3.5 sm:px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold transition-all bg-slate-100 text-slate-700 hover:bg-slate-200 cursor-pointer">
          Noviembre
        </button>
        <button type="button" data-month="11" class="month-tab px-3.5 sm:px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold transition-all bg-slate-100 text-slate-700 hover:bg-slate-200 cursor-pointer">
          Diciembre
        </button>
      </nav>

      <!-- Botón para Agendar Rápido -->
      <div class="flex items-center gap-2 w-full sm:w-auto justify-end">
        <button id="quickAddBtn" type="button" class="w-full sm:w-auto inline-flex items-center justify-center gap-2 bg-calRed hover:bg-calDarkRed active:scale-95 text-white font-bold text-xs sm:text-sm px-4 py-2.5 rounded-xl shadow-md transition-all cursor-pointer">
          <i class="fa-solid fa-circle-plus"></i>
          <span>Anotar mi visita</span>
        </button>
      </div>
    </div>

    <main class="bg-calCream rounded-b-3xl shadow-xl border-x border-b border-slate-200 p-4 sm:p-6 lg:p-8">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">

        <!-- Columna Izquierda: El Calendario (8 cols) -->
        <section class="lg:col-span-8 bg-white p-4 sm:p-6 rounded-2xl shadow-sm border border-slate-200/80">
          
          <!-- Encabezado del Mes Actual -->
          <div class="flex items-center justify-between mb-5 pb-3 border-b border-slate-100">
            <div>
              <h2 id="currentMonthTitle" class="text-xl sm:text-2xl font-extrabold text-slate-900 tracking-tight">
                Septiembre 2026
              </h2>
              <span id="monthVisitsCount" class="text-xs font-semibold text-calRed bg-red-50 px-2.5 py-0.5 rounded-full mt-1 inline-block">
                0 visitas agendadas
              </span>
            </div>

            <!-- Flechas anterior / siguiente -->
            <div class="flex items-center gap-1.5 bg-slate-100 p-1 rounded-xl">
              <button id="prevMonthBtn" type="button" class="w-8 h-8 flex items-center justify-center rounded-lg hover:bg-white text-slate-600 hover:text-slate-900 transition-all cursor-pointer" title="Mes anterior">
                <i class="fa-solid fa-chevron-left text-xs"></i>
              </button>
              <button id="nextMonthBtn" type="button" class="w-8 h-8 flex items-center justify-center rounded-lg hover:bg-white text-slate-600 hover:text-slate-900 transition-all cursor-pointer" title="Mes siguiente">
                <i class="fa-solid fa-chevron-right text-xs"></i>
              </button>
            </div>
          </div>

          <!-- Nombres de los Días de la Semana -->
          <div class="grid grid-cols-7 gap-1 sm:gap-2 mb-2 text-center text-xs font-bold tracking-wider">
            <span class="text-slate-500 py-1">LUN</span>
            <span class="text-slate-500 py-1">MAR</span>
            <span class="text-slate-500 py-1">MIÉ</span>
            <span class="text-slate-500 py-1">JUE</span>
            <span class="text-slate-500 py-1">VIE</span>
            <span class="text-calRed py-1">SÁB</span>
            <span class="text-calRed py-1">DOM</span>
          </div>

          <!-- Cuadrícula interactiva de Días (Se renderiza siempre por JS) -->
          <div id="calendarDaysGrid" class="grid grid-cols-7 gap-1 sm:gap-2 min-h-[380px]">
            <!-- Inyectado dinámicamente -->
          </div>

          <!-- Leyenda de colores -->
          <div class="mt-4 pt-3 border-t border-slate-100 flex flex-wrap items-center justify-between gap-3 text-xs font-medium text-slate-500">
            <div class="flex items-center gap-4">
              <span class="inline-flex items-center gap-1.5">
                <span class="w-2.5 h-2.5 rounded-full bg-calRed"></span> Con visitas
              </span>
              <span class="inline-flex items-center gap-1.5">
                <span class="w-2.5 h-2.5 rounded-full bg-emerald-500"></span> Día libre
              </span>
            </div>
            <span class="text-slate-400 text-[11px] flex items-center gap-1">
              <i class="fa-solid fa-hand-pointer text-calRed"></i> Haz clic en cualquier día para agendar
            </span>
          </div>
        </section>

        <aside class="lg:col-span-4 flex flex-col gap-4">
          <div class="bg-white p-5 rounded-2xl shadow-sm border border-slate-200/80 flex flex-col h-full">
            <div class="flex items-center justify-between pb-3 border-b border-slate-100">
              <div class="flex items-center gap-2">
                <div class="w-8 h-8 rounded-xl bg-red-100 text-calRed flex items-center justify-center font-bold">
                  <i class="fa-solid fa-clipboard-user"></i>
                </div>
                <div>
                  <h3 class="font-bold text-slate-900 text-sm sm:text-base">Próximas Visitas</h3>
                  <p class="text-[11px] text-slate-500">Cuatrimestre 2026</p>
                </div>
              </div>
              <span id="totalVisitsBadge" class="bg-slate-900 text-white text-xs font-extrabold px-2.5 py-1 rounded-full">
                0
              </span>
            </div>

            <!-- Buscador de personas -->
            <div class="my-3 relative">
              <i class="fa-solid fa-magnifying-glass absolute left-3 top-1/2 -translate-y-1/2 text-slate-400 text-xs"></i>
              <input type="text" id="searchInput" placeholder="Buscar por persona o nota..." class="w-full pl-8 pr-3 py-1.5 bg-slate-50 border border-slate-200 rounded-xl text-xs text-slate-700 focus:outline-none focus:border-calRed focus:bg-white transition-all">
            </div>

            <!-- Lista con scroll de visitas confirmadas -->
            <div id="confirmedVisitsList" class="flex-1 overflow-y-auto max-h-[380px] custom-scrollbar space-y-2.5 pr-1">
              <!-- Renderizado dinámicamente -->
            </div>
          </div>
        </aside>

      </div>
    </main>
  </div>

  <div id="dayModal" class="fixed inset-0 bg-black/60 backdrop-blur-sm z-50 hidden flex items-center justify-center p-3 sm:p-4 animate-fade-in">
    <div class="bg-white w-full max-w-lg rounded-3xl shadow-2xl overflow-hidden border border-slate-100 max-h-[92vh] flex flex-col">
      <!-- Modal Header -->
      <div class="bg-gradient-to-r from-calRed to-calDarkRed px-6 py-4 text-white flex items-center justify-between">
        <div class="flex items-center gap-3">
          <div class="w-10 h-10 rounded-2xl bg-white/20 flex items-center justify-center text-lg font-bold">
            <i class="fa-solid fa-calendar-day"></i>
          </div>
          <div>
            <h4 id="modalDayTitle" class="font-extrabold text-base sm:text-lg">Sábado, 12 de Septiembre</h4>
            <p id="modalDaySubtitle" class="text-xs text-red-100 font-medium">Coordinación de visitas</p>
          </div>
        </div>
        <button id="closeDayModalBtn" type="button" class="w-8 h-8 rounded-full bg-white/10 hover:bg-white/20 flex items-center justify-center text-white transition-all cursor-pointer">
          <i class="fa-solid fa-xmark"></i>
        </button>
      </div>

      <!-- Modal Body -->
      <div class="p-5 sm:p-6 overflow-y-auto custom-scrollbar flex-1 space-y-5">
        
        <!-- Visitas ya anotadas para este día -->
        <div>
          <h5 class="text-xs font-bold uppercase tracking-wider text-slate-500 mb-2.5 flex items-center justify-between">
            <span>Visitas agendadas para este día</span>
            <span id="dayModalCounter" class="text-calRed font-extrabold">0</span>
          </h5>
          <div id="dayModalExistingList" class="space-y-2 max-h-40 overflow-y-auto custom-scrollbar">
            <!-- Inyectado dinámicamente -->
          </div>
        </div>

        <!-- Formulario para agregar una visita -->
        <div class="bg-slate-50 p-4 rounded-2xl border border-slate-200/80">
          <h5 class="font-bold text-slate-800 text-xs sm:text-sm mb-3 flex items-center gap-2">
            <i class="fa-solid fa-user-plus text-calRed"></i>
            <span>Anotarme para visitar este día</span>
          </h5>

          <form id="addVisitForm" class="space-y-3">
            <input type="hidden" id="selectedDateKey" value="">

            <div>
              <label for="visitorNameInput" class="block text-xs font-bold text-slate-700 mb-1">
                ¿Quién o quiénes van? <span class="text-calRed">*</span>
              </label>
              <input type="text" id="visitorNameInput" required placeholder="Ej: Tío Carlos y Familia" class="w-full px-3 py-2 bg-white border border-slate-200 rounded-xl text-xs sm:text-sm text-slate-800 focus:outline-none focus:border-calRed focus:ring-1 focus:ring-calRed transition-all">
            </div>

            <div class="grid grid-cols-2 gap-2">
              <div>
                <label for="visitMomentSelect" class="block text-xs font-bold text-slate-700 mb-1">
                  Momento / Horario
                </label>
                <select id="visitMomentSelect" class="w-full px-3 py-2 bg-white border border-slate-200 rounded-xl text-xs sm:text-sm text-slate-800 focus:outline-none focus:border-calRed transition-all">
                  <option value="Mañana / Desayuno">☀️ Mañana / Desayuno</option>
                  <option value="Almuerzo">🍽️ Almuerzo</option>
                  <option value="Tarde / Café" selected>☕ Tarde / Café</option>
                  <option value="Cena">🌙 Cena</option>
                  <option value="Todo el día">✨ Todo el día</option>
                </select>
              </div>

              <div>
                <label for="visitorCountSelect" class="block text-xs font-bold text-slate-700 mb-1">
                  N° de Personas
                </label>
                <select id="visitorCountSelect" class="w-full px-3 py-2 bg-white border border-slate-200 rounded-xl text-xs sm:text-sm text-slate-800 focus:outline-none focus:border-calRed transition-all">
                  <option value="1">1 persona</option>
                  <option value="2" selected>2 personas</option>
                  <option value="3">3 personas</option>
                  <option value="4">4 personas</option>
                  <option value="5+">5 o más</option>
                </select>
              </div>
            </div>

            <div>
              <label for="visitNoteInput" class="block text-xs font-bold text-slate-700 mb-1">
                Nota o detalle (opcional)
              </label>
              <input type="text" id="visitNoteInput" placeholder="Ej: Llevamos postre o algo para compartir" class="w-full px-3 py-2 bg-white border border-slate-200 rounded-xl text-xs sm:text-sm text-slate-800 focus:outline-none focus:border-calRed transition-all">
            </div>

            <button type="submit" id="saveVisitBtn" class="w-full py-2.5 px-4 bg-calRed hover:bg-calDarkRed active:scale-98 text-white font-bold text-xs sm:text-sm rounded-xl shadow-md transition-all flex items-center justify-center gap-2 cursor-pointer mt-2">
              <i class="fa-solid fa-check"></i>
              <span>Confirmar Mi Visita</span>
            </button>
          </form>
        </div>

      </div>
    </div>
  </div>

  <div id="configModal" class="fixed inset-0 bg-black/65 backdrop-blur-sm z-50 hidden flex items-center justify-center p-3 sm:p-4">
    <div class="bg-white w-full max-w-lg rounded-3xl shadow-2xl overflow-hidden border border-slate-200 max-h-[95vh] flex flex-col">
      <!-- Modal Header -->
      <div class="bg-slate-900 px-6 py-4 text-white flex items-center justify-between">
        <div class="flex items-center gap-2.5">
          <div class="w-9 h-9 rounded-xl bg-calRed flex items-center justify-center text-base">
            <i class="fa-solid fa-cloud-arrow-up"></i>
          </div>
          <div>
            <h4 class="font-extrabold text-base">Conexión en la Nube</h4>
            <p class="text-xs text-slate-400">Sincronización multi-dispositivo</p>
          </div>
        </div>
        <button id="closeConfigModalBtn" type="button" class="w-8 h-8 rounded-full bg-slate-800 hover:bg-slate-700 flex items-center justify-center text-slate-300 transition-all cursor-pointer">
          <i class="fa-solid fa-xmark"></i>
        </button>
      </div>

      <!-- Modal Body -->
      <div class="p-6 overflow-y-auto custom-scrollbar space-y-4 text-xs sm:text-sm">
        <div id="configStatusAlert" class="p-3.5 rounded-2xl bg-amber-50 border border-amber-200 text-amber-900 flex items-start gap-3">
          <i class="fa-solid fa-circle-info text-amber-600 text-base mt-0.5"></i>
          <div>
            <p class="font-bold">Proyecto detectado: <span class="font-mono text-xs bg-white/80 px-1 py-0.5 rounded">calendario-familia-escovel</span></p>
            <p class="text-xs text-amber-800 mt-1 leading-relaxed">
              En tu intento anterior se copió todo excepto la línea de <strong class="font-semibold text-amber-950">apiKey</strong>. Pega aquí el bloque completo para activar el guardado en vivo.
            </p>
          </div>
        </div>

        <div>
          <label class="block font-bold text-slate-800 mb-1">
            Pega tu bloque <code class="bg-slate-100 text-calRed px-1 rounded">firebaseConfig</code> completo:
          </label>
          <textarea id="firebaseRawInput" rows="6" placeholder='const firebaseConfig = {
  apiKey: "AIzaSyD-xxxxxxxxxxxxxxxxxxxx",
  authDomain: "calendario-familia-escovel.firebaseapp.com",
  projectId: "calendario-familia-escovel",
  storageBucket: "calendario-familia-escovel.firebasestorage.app",
  messagingSenderId: "482667554968",
  appId: "1:482667554968:web:8d4c6f80fad4a8faa788ed"
};' class="w-full p-3 font-mono text-[11px] sm:text-xs bg-slate-50 border border-slate-300 rounded-xl focus:outline-none focus:border-calRed focus:bg-white text-slate-800 leading-relaxed"></textarea>
        </div>

        <!-- Botones del modal de config -->
        <div class="flex items-center justify-end gap-2 pt-2 border-t border-slate-100">
          <button id="cancelConfigBtn" type="button" class="px-4 py-2 rounded-xl text-slate-600 hover:bg-slate-100 font-semibold cursor-pointer">
            Cerrar
          </button>
          <button id="saveFirebaseConfigBtn" type="button" class="px-5 py-2 rounded-xl bg-calRed hover:bg-calDarkRed active:scale-95 text-white font-bold transition-all shadow-md cursor-pointer flex items-center gap-2">
            <i class="fa-solid fa-bolt"></i>
            <span>Guardar y Probar Conexión</span>
          </button>
        </div>
      </div>
    </div>
  </div>

  <div id="toastNotification" class="fixed bottom-5 right-5 max-w-sm bg-slate-900 text-white px-4 py-3 rounded-2xl shadow-2xl border border-slate-800 transform translate-y-24 opacity-0 transition-all duration-300 z-50 flex items-center gap-3 pointer-events-none">
    <div id="toastIcon" class="w-7 h-7 rounded-xl bg-emerald-500 text-white flex items-center justify-center shrink-0">
      <i class="fa-solid fa-check text-xs"></i>
    </div>
    <div class="text-xs">
      <p id="toastTitle" class="font-bold text-white">¡Visita Agendada!</p>
      <p id="toastMessage" class="text-slate-300 text-[11px]">Guardado correctamente.</p>
    </div>
  </div>

  <script type="module">
    // Importaciones oficiales de Firebase SDK v11
    import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
    import { getAuth, signInAnonymously } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
    import { 
      getFirestore, 
      collection, 
      doc, 
      setDoc, 
      deleteDoc, 
      onSnapshot 
    } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

    /* --- ESTADO GENERAL DE LA APLICACIÓN --- */
    const STATE = {
      year: 2026,
      currentMonth: 8, // 8 = Septiembre (0-index: 8=Sep, 9=Oct, 10=Nov, 11=Dic)
      visits: {}, // Formato: { "2026-09-12": [ { id, name, count, moment, note, createdAt } ] }
      isFirebaseActive: false,
      firebaseApp: null,
      db: null,
      auth: null,
      unsubscribeSnapshot: null,
    };

    // Configuración oficial incrustada de Firebase para calendario-familia-escovel
    const BUILTIN_FIREBASE_CONFIG = {
      apiKey: "AIzaSyAYB3qz_Yag86SAXFC1Eup6k1sbtU39d6w",
      authDomain: "calendario-familia-escovel.firebaseapp.com",
      projectId: "calendario-familia-escovel",
      storageBucket: "calendario-familia-escovel.firebasestorage.app",
      messagingSenderId: "482667554968",
      appId: "1:482667554968:web:8d4c6f80fad4a8faa788ed",
      measurementId: "G-76F9DT1T9Y"
    };

    const MONTH_NAMES = [
      "Enero", "Febrero", "Marzo", "Abril", "Mayo", "Junio",
      "Julio", "Agosto", "Septiembre", "Octubre", "Noviembre", "Diciembre"
    ];

    const DAYS_OF_WEEK = ["Domingo", "Lunes", "Martes", "Miércoles", "Jueves", "Viernes", "Sábado"];

    /* --- ELEMENTOS DEL DOM --- */
    const calendarDaysGrid = document.getElementById('calendarDaysGrid');
    const currentMonthTitle = document.getElementById('currentMonthTitle');
    const monthVisitsCount = document.getElementById('monthVisitsCount');
    const prevMonthBtn = document.getElementById('prevMonthBtn');
    const nextMonthBtn = document.getElementById('nextMonthBtn');
    const monthTabs = document.querySelectorAll('.month-tab');
    const totalVisitsBadge = document.getElementById('totalVisitsBadge');
    const confirmedVisitsList = document.getElementById('confirmedVisitsList');
    const searchInput = document.getElementById('searchInput');
    const quickAddBtn = document.getElementById('quickAddBtn');

    // Modales
    const dayModal = document.getElementById('dayModal');
    const modalDayTitle = document.getElementById('modalDayTitle');
    const modalDaySubtitle = document.getElementById('modalDaySubtitle');
    const modalDayCounter = document.getElementById('dayModalCounter');
    const dayModalExistingList = document.getElementById('dayModalExistingList');
    const selectedDateKeyInput = document.getElementById('selectedDateKey');
    const addVisitForm = document.getElementById('addVisitForm');
    const visitorNameInput = document.getElementById('visitorNameInput');
    const visitMomentSelect = document.getElementById('visitMomentSelect');
    const visitorCountSelect = document.getElementById('visitorCountSelect');
    const visitNoteInput = document.getElementById('visitNoteInput');
    const closeDayModalBtn = document.getElementById('closeDayModalBtn');

    // Config Modal
    const configModal = document.getElementById('configModal');
    const openConfigBtn = document.getElementById('openConfigBtn');
    const closeConfigModalBtn = document.getElementById('closeConfigModalBtn');
    const cancelConfigBtn = document.getElementById('cancelConfigBtn');
    const saveFirebaseConfigBtn = document.getElementById('saveFirebaseConfigBtn');
    const firebaseRawInput = document.getElementById('firebaseRawInput');
    const syncBadge = document.getElementById('syncBadge');
    const syncText = document.getElementById('syncText');


    /**
     * Dibuja los días del mes actual en la cuadrícula
     * Totalmente blindado: NO DEPENDE DE NINGÚN SERVICIO EXTERNO
     */
    function renderCalendar() {
      const year = STATE.year;
      const month = STATE.currentMonth;

      // 1. Título del Mes
      currentMonthTitle.textContent = `${MONTH_NAMES[month]} ${year}`;

      // 2. Actualizar pestañas activas
      monthTabs.forEach(tab => {
        const tabMonth = parseInt(tab.getAttribute('data-month'));
        if (tabMonth === month) {
          tab.className = "month-tab px-3.5 sm:px-4 py-2 rounded-xl text-xs sm:text-sm font-bold transition-all bg-calRed text-white shadow-sm cursor-pointer";
        } else {
          tab.className = "month-tab px-3.5 sm:px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold transition-all bg-slate-100 text-slate-700 hover:bg-slate-200 cursor-pointer";
        }
      });

      // 3. Cálculos de fechas para Septiembre - Diciembre 2026
      // Primer día del mes
      const firstDay = new Date(year, month, 1);
      // getDay(): 0 = Domingo, 1 = Lunes... Queremos Lunes como primer día (0) y Domingo como último (6)
      let startingDayIndex = firstDay.getDay() - 1;
      if (startingDayIndex === -1) startingDayIndex = 6; // Domingo pasa a ser índice 6

      // Total de días del mes
      const daysInMonth = new Date(year, month + 1, 0).getDate();

      // Días del mes anterior para rellenar
      const prevMonthDays = new Date(year, month, 0).getDate();

      calendarDaysGrid.innerHTML = '';
      let visitsInThisMonth = 0;

      // Días del mes anterior (grises)
      for (let i = startingDayIndex - 1; i >= 0; i--) {
        const dayNum = prevMonthDays - i;
        const cell = document.createElement('div');
        cell.className = "min-h-[64px] sm:min-h-[82px] p-1.5 sm:p-2 bg-slate-50/50 rounded-xl border border-dashed border-slate-200 opacity-40 text-slate-400 text-xs font-semibold select-none flex flex-col justify-between";
        cell.innerHTML = `<span>${dayNum}</span>`;
        calendarDaysGrid.appendChild(cell);
      }

      for (let day = 1; day <= daysInMonth; day++) {
        const dateKey = formatDateKey(year, month, day);
        const dayVisits = STATE.visits[dateKey] || [];
        const hasVisits = dayVisits.length > 0;
        if (hasVisits) visitsInThisMonth += dayVisits.length;

        // Determinar si es fin de semana (Sábado = 5, Domingo = 6 en nuestro offset)
        const currentDayOfWeek = (startingDayIndex + day - 1) % 7;
        const isWeekend = currentDayOfWeek === 5 || currentDayOfWeek === 6;

        const cell = document.createElement('div');
        cell.className = `group relative min-h-[68px] sm:min-h-[84px] p-1.5 sm:p-2 rounded-2xl border transition-all duration-200 cursor-pointer flex flex-col justify-between select-none ${
          hasVisits 
            ? 'bg-red-50/70 border-red-200 hover:border-calRed hover:shadow-md' 
            : 'bg-white border-slate-200/80 hover:border-slate-400 hover:bg-slate-50/80 hover:shadow-sm'
        }`;

        // Contenido de la celda del día
        let visitsBadgesHtml = '';
        if (hasVisits) {
          const firstVisitor = dayVisits[0].name;
          const extraCount = dayVisits.length - 1;
          visitsBadgesHtml = `
            <div class="mt-1 space-y-1 w-full">
              <div class="truncate text-[10px] sm:text-[11px] font-bold bg-calRed text-white px-1.5 py-0.5 rounded-lg shadow-xs flex items-center gap-1">
                <i class="fa-solid fa-user-check text-[9px]"></i>
                <span class="truncate">${escapeHtml(firstVisitor)}</span>
              </div>
              ${extraCount > 0 ? `
                <div class="text-[9px] font-bold text-calDarkRed bg-red-100/90 px-1 py-0.5 rounded text-center">
                  +${extraCount} más
                </div>
              ` : ''}
            </div>
          `;
        } else {
          visitsBadgesHtml = `
            <div class="mt-auto hidden group-hover:block text-right">
              <span class="text-[10px] text-slate-400 font-semibold">+ Agendar</span>
            </div>
          `;
        }

        cell.innerHTML = `
          <div class="flex items-center justify-between">
            <span class="text-xs sm:text-sm font-extrabold ${isWeekend ? 'text-calRed' : 'text-slate-800'} ${hasVisits ? 'bg-white px-1.5 py-0.5 rounded-md shadow-xs' : ''}">
              ${day}
            </span>
            ${hasVisits ? `
              <span class="w-2 h-2 rounded-full bg-calRed ring-2 ring-red-200 animate-pulse"></span>
            ` : ''}
          </div>
          ${visitsBadgesHtml}
        `;

        // Evento de clic en el día
        cell.addEventListener('click', () => {
          openDayModal(dateKey, year, month, day);
        });

        calendarDaysGrid.appendChild(cell);
      }

      // Días del mes siguiente para completar la cuadrícula (hasta 35 o 42 celdas)
      const totalCells = startingDayIndex + daysInMonth;
      const nextMonthCells = totalCells > 35 ? 42 - totalCells : 35 - totalCells;
      for (let day = 1; day <= nextMonthCells; day++) {
        const cell = document.createElement('div');
        cell.className = "min-h-[64px] sm:min-h-[82px] p-1.5 sm:p-2 bg-slate-50/50 rounded-xl border border-dashed border-slate-200 opacity-40 text-slate-400 text-xs font-semibold select-none flex flex-col justify-between";
        cell.innerHTML = `<span>${day}</span>`;
        calendarDaysGrid.appendChild(cell);
      }

      // Contador de visitas del mes
      monthVisitsCount.textContent = `${visitsInThisMonth} visita${visitsInThisMonth === 1 ? '' : 's'} agendada${visitsInThisMonth === 1 ? '' : 's'}`;

      // Actualizar lista lateral de visitas
      renderConfirmedList();
    }

    function renderConfirmedList() {
      const searchTerm = (searchInput.value || '').toLowerCase().trim();
      confirmedVisitsList.innerHTML = '';

      // Ordenar todas las visitas cronológicamente
      const allVisits = [];
      Object.keys(STATE.visits).sort().forEach(dateKey => {
        STATE.visits[dateKey].forEach(visit => {
          allVisits.push({ dateKey, ...visit });
        });
      });

      totalVisitsBadge.textContent = allVisits.length;

      // Filtrar por término de búsqueda
      const filtered = allVisits.filter(v => {
        if (!searchTerm) return true;
        const nameMatch = (v.name || '').toLowerCase().includes(searchTerm);
        const noteMatch = (v.note || '').toLowerCase().includes(searchTerm);
        const momentMatch = (v.moment || '').toLowerCase().includes(searchTerm);
        return nameMatch || noteMatch || momentMatch;
      });

      if (filtered.length === 0) {
        confirmedVisitsList.innerHTML = `
          <div class="text-center py-8 text-slate-400 px-4">
            <i class="fa-regular fa-calendar-check text-3xl mb-2 text-slate-300"></i>
            <p class="text-xs font-bold text-slate-600">${searchTerm ? 'No hay resultados' : 'Aún no hay visitas'}</p>
            <p class="text-[11px] text-slate-400 mt-0.5">${searchTerm ? 'Prueba con otro nombre' : 'Haz clic en cualquier día para sumar tu visita'}</p>
          </div>
        `;
        return;
      }

      filtered.forEach(item => {
        const [y, m, d] = item.dateKey.split('-').map(Number);
        const dateObj = new Date(y, m - 1, d);
        const dayName = DAYS_OF_WEEK[dateObj.getDay()];
        const monthName = MONTH_NAMES[m - 1];

        const card = document.createElement('div');
        card.className = "bg-slate-50 hover:bg-red-50/50 p-3 rounded-xl border border-slate-200/90 transition-all flex flex-col gap-1.5 group";
        card.innerHTML = `
          <div class="flex items-start justify-between gap-2">
            <div class="flex items-center gap-2">
              <span class="w-8 h-8 rounded-lg bg-calRed text-white flex flex-col items-center justify-center font-extrabold text-xs shrink-0 shadow-xs">
                <span>${d}</span>
              </span>
              <div>
                <h4 class="font-bold text-xs sm:text-sm text-slate-900 leading-tight">${escapeHtml(item.name)}</h4>
                <p class="text-[10px] text-slate-500 font-semibold">${dayName}, ${d} de ${monthName}</p>
              </div>
            </div>
            <button data-date="${item.dateKey}" data-id="${item.id}" class="delete-visit-btn opacity-0 group-hover:opacity-100 text-slate-400 hover:text-calRed transition-all p-1" title="Eliminar visita">
              <i class="fa-solid fa-trash-can text-xs"></i>
            </button>
          </div>

          <div class="flex flex-wrap items-center gap-1.5 text-[10px] text-slate-600 pt-1 border-t border-slate-200/50">
            <span class="bg-white px-2 py-0.5 rounded-md border border-slate-200 font-medium">
              <i class="fa-regular fa-clock text-slate-400 mr-1"></i>${escapeHtml(item.moment || 'Por confirmar')}
            </span>
            <span class="bg-white px-2 py-0.5 rounded-md border border-slate-200 font-medium">
              <i class="fa-solid fa-users text-slate-400 mr-1"></i>${item.count || '1'} pers.
            </span>
            ${item.note ? `
              <span class="bg-amber-50 text-amber-900 border border-amber-200 px-2 py-0.5 rounded-md font-medium truncate max-w-[170px]" title="${escapeHtml(item.note)}">
                📝 ${escapeHtml(item.note)}
              </span>
            ` : ''}
          </div>
        `;

        // Evento para eliminar visita
        const deleteBtn = card.querySelector('.delete-visit-btn');
        deleteBtn.addEventListener('click', (e) => {
          e.stopPropagation();
          deleteVisit(item.dateKey, item.id);
        });

        // Al hacer clic en la tarjeta, navegar a ese mes y abrir modal
        card.addEventListener('click', () => {
          STATE.currentMonth = m - 1;
          renderCalendar();
          openDayModal(item.dateKey, y, m - 1, d);
        });

        confirmedVisitsList.appendChild(card);
      });
    }


    function openDayModal(dateKey, year, month, day) {
      selectedDateKeyInput.value = dateKey;
      const dateObj = new Date(year, month, day);
      const dayName = DAYS_OF_WEEK[dateObj.getDay()];
      const monthName = MONTH_NAMES[month];

      modalDayTitle.textContent = `${dayName}, ${day} de ${monthName}`;
      modalDaySubtitle.textContent = `Coordinación para visitar a Tomás Juan y María Antonia`;

      // Renderizar visitas ya agendadas de este día
      renderModalDayVisits(dateKey);

      // Limpiar inputs del formulario
      visitorNameInput.value = '';
      visitNoteInput.value = '';
      visitorCountSelect.value = '2';
      visitMomentSelect.value = 'Tarde / Café';

      dayModal.classList.remove('hidden');
      visitorNameInput.focus();
    }

    function renderModalDayVisits(dateKey) {
      const dayVisits = STATE.visits[dateKey] || [];
      modalDayCounter.textContent = `${dayVisits.length} persona${dayVisits.length === 1 ? '' : 's'}/familia${dayVisits.length === 1 ? '' : 's'}`;
      dayModalExistingList.innerHTML = '';

      if (dayVisits.length === 0) {
        dayModalExistingList.innerHTML = `
          <p class="text-xs text-slate-500 italic bg-slate-50 p-2.5 rounded-xl border border-dashed border-slate-200 text-center">
            Este día aún no tiene visitas agendadas. ¡Sé el primero en anotarte!
          </p>
        `;
        return;
      }

      dayVisits.forEach(v => {
        const item = document.createElement('div');
        item.className = "flex items-center justify-between p-2.5 bg-white rounded-xl border border-slate-200 text-xs shadow-xs";
        item.innerHTML = `
          <div>
            <span class="font-bold text-slate-900">${escapeHtml(v.name)}</span>
            <span class="text-slate-500 text-[11px] ml-1.5 font-medium">(${v.count || 1} pers. • ${escapeHtml(v.moment || 'Tarde')})</span>
            ${v.note ? `<p class="text-[11px] text-slate-600 mt-0.5">Nota: ${escapeHtml(v.note)}</p>` : ''}
          </div>
          <button data-id="${v.id}" class="modal-delete-btn text-slate-400 hover:text-calRed p-1 transition-all" title="Eliminar">
            <i class="fa-solid fa-trash-can text-xs"></i>
          </button>
        `;

        item.querySelector('.modal-delete-btn').addEventListener('click', () => {
          deleteVisit(dateKey, v.id);
          renderModalDayVisits(dateKey);
        });

        dayModalExistingList.appendChild(item);
      });
    }


    async function handleSaveVisit(e) {
      e.preventDefault();
      const dateKey = selectedDateKeyInput.value;
      const name = visitorNameInput.value.trim();
      const moment = visitMomentSelect.value;
      const count = visitorCountSelect.value;
      const note = visitNoteInput.value.trim();

      if (!name) {
        visitorNameInput.focus();
        return;
      }

      const newVisit = {
        id: 'vis_' + Date.now() + '_' + Math.random().toString(36).substring(2, 7),
        name,
        moment,
        count,
        note,
        createdAt: new Date().toISOString()
      };

      // 1. Guardar de inmediato en el estado en memoria
      if (!STATE.visits[dateKey]) {
        STATE.visits[dateKey] = [];
      }
      STATE.visits[dateKey].push(newVisit);

      // 2. Persistir localmente de respaldo
      saveLocalBackup();

      // 3. Si Firebase está activo, enviar a la nube
      if (STATE.isFirebaseActive && STATE.db) {
        try {
          const docRef = doc(STATE.db, 'visitas', dateKey);
          await setDoc(docRef, {
            items: STATE.visits[dateKey],
            updatedAt: new Date().toISOString()
          });
        } catch (err) {
          console.warn("Error al enviar a Firebase, preservado localmente:", err);
        }
      }

      // Refrescar vistas
      renderCalendar();
      renderModalDayVisits(dateKey);
      visitorNameInput.value = '';
      visitNoteInput.value = '';

      showToast("¡Visita agendada!", `${name} quedó anotado para el día ${dateKey}.`);
    }

    async function deleteVisit(dateKey, visitId) {
      if (!STATE.visits[dateKey]) return;

      STATE.visits[dateKey] = STATE.visits[dateKey].filter(v => v.id !== visitId);
      if (STATE.visits[dateKey].length === 0) {
        delete STATE.visits[dateKey];
      }

      // Guardar local
      saveLocalBackup();

      // Si Firebase está activo
      if (STATE.isFirebaseActive && STATE.db) {
        try {
          const docRef = doc(STATE.db, 'visitas', dateKey);
          if (STATE.visits[dateKey] && STATE.visits[dateKey].length > 0) {
            await setDoc(docRef, {
              items: STATE.visits[dateKey],
              updatedAt: new Date().toISOString()
            });
          } else {
            await deleteDoc(docRef);
          }
        } catch (err) {
          console.warn("Error al borrar en Firebase:", err);
        }
      }

      renderCalendar();
      showToast("Visita eliminada", "Se actualizó la agenda correctamente.");
    }

    function saveLocalBackup() {
      try {
        localStorage.setItem('visitas_tomas_maria_backup', JSON.stringify(STATE.visits));
      } catch (e) {
        console.warn("No se pudo escribir en localStorage", e);
      }
    }

    function loadLocalBackup() {
      try {
        const raw = localStorage.getItem('visitas_tomas_maria_backup');
        if (raw) {
          STATE.visits = JSON.parse(raw);
        }
      } catch (e) {
        console.warn("No se pudo leer localStorage", e);
      }
    }


    function getSavedFirebaseConfig() {
      try {
        const saved = localStorage.getItem('firebase_config_tomas_maria');
        if (saved) {
          const parsed = JSON.parse(saved);
          if (parsed && parsed.apiKey) return parsed;
        }
      } catch (e) {}
      return BUILTIN_FIREBASE_CONFIG;
    }

    async function connectFirebase(configObj) {
      const config = configObj || BUILTIN_FIREBASE_CONFIG;
      if (!config || !config.apiKey) {
        setSyncStatus('local', 'Guardando en este dispositivo');
        return false;
      }

      setSyncStatus('loading', 'Conectando a la nube...');

      try {
        STATE.firebaseApp = initializeApp(config);
        STATE.auth = getAuth(STATE.firebaseApp);
        STATE.db = getFirestore(STATE.firebaseApp);

        // Autenticación anónima protegida por si no está activada en la consola
        try {
          await signInAnonymously(STATE.auth);
        } catch (authErr) {
          console.warn("Nota sobre Auth: Continuando con acceso directo de Firestore:", authErr.message);
        }

        // Suscripción en tiempo real a la colección de visitas
        const visitasColl = collection(STATE.db, 'visitas');
        
        if (STATE.unsubscribeSnapshot) {
          STATE.unsubscribeSnapshot();
        }

        STATE.unsubscribeSnapshot = onSnapshot(visitasColl, (snapshot) => {
          const cloudVisits = {};
          snapshot.forEach(docSnap => {
            const data = docSnap.data();
            if (data && Array.isArray(data.items)) {
              cloudVisits[docSnap.id] = data.items;
            }
          });

          // Mezclar con los datos en memoria para no perder visitas
          STATE.visits = { ...STATE.visits, ...cloudVisits };
          saveLocalBackup();
          renderCalendar();
          setSyncStatus('connected', 'Sincronizado en la nube');
        }, (error) => {
          console.warn("Error en snapshot de Firestore:", error);
          setSyncStatus('warning', 'Revisa las reglas de Firestore (Modo Local activo)');
        });

        STATE.isFirebaseActive = true;
        return true;
      } catch (err) {
        console.error("Fallo al inicializar Firebase:", err);
        setSyncStatus('warning', 'Error de conexión (Guardando local)');
        return false;
      }
    }

    function parseFirebaseInput(rawText) {
      if (!rawText) return null;
      let cleaned = rawText.trim();

      // Si empieza con 'const firebaseConfig =', retirarlo
      cleaned = cleaned.replace(/^(const|let|var)\s+firebaseConfig\s*=\s*/, '');
      cleaned = cleaned.replace(/;\s*$/, '');

      // Intentar JSON directo
      try {
        return JSON.parse(cleaned);
      } catch (e) {}

      // Extracción por expresiones regulares (más tolerante a copias parciales de JS)
      const extract = (key) => {
        const regex = new RegExp(`${key}\\s*:\\s*["']([^"']+)["']`);
        const match = rawText.match(regex);
        return match ? match[1].trim() : null;
      };

      const apiKey = extract('apiKey');
      const authDomain = extract('authDomain') || "calendario-familia-escovel.firebaseapp.com";
      const projectId = extract('projectId') || "calendario-familia-escovel";
      const storageBucket = extract('storageBucket') || "calendario-familia-escovel.firebasestorage.app";
      const messagingSenderId = extract('messagingSenderId') || "482667554968";
      const appId = extract('appId') || "1:482667554968:web:8d4c6f80fad4a8faa788ed";

      if (!apiKey) {
        return { error: 'FALTA_API_KEY' };
      }

      return {
        apiKey,
        authDomain,
        projectId,
        storageBucket,
        messagingSenderId,
        appId
      };
    }

    function setSyncStatus(type, label) {
      syncText.textContent = label;
      if (type === 'connected') {
        syncBadge.className = "flex items-center gap-2 text-xs font-semibold px-3 py-1.5 rounded-full bg-emerald-500/20 backdrop-blur-md text-emerald-100 border border-emerald-400/40 shadow-sm";
        syncBadge.querySelector('span').className = "w-2.5 h-2.5 rounded-full bg-emerald-400 ring-2 ring-emerald-300";
      } else if (type === 'loading') {
        syncBadge.className = "flex items-center gap-2 text-xs font-semibold px-3 py-1.5 rounded-full bg-amber-500/20 backdrop-blur-md text-amber-100 border border-amber-400/40 shadow-sm";
        syncBadge.querySelector('span').className = "w-2.5 h-2.5 rounded-full bg-amber-400 animate-ping";
      } else {
        syncBadge.className = "flex items-center gap-2 text-xs font-semibold px-3 py-1.5 rounded-full bg-white/20 backdrop-blur-md text-white border border-white/20 shadow-sm";
        syncBadge.querySelector('span').className = "w-2.5 h-2.5 rounded-full bg-amber-300";
      }
    }

    function showToast(title, message) {
      const toast = document.getElementById('toastNotification');
      document.getElementById('toastTitle').textContent = title;
      document.getElementById('toastMessage').textContent = message;
      toast.classList.remove('translate-y-24', 'opacity-0');
      setTimeout(() => {
        toast.classList.add('translate-y-24', 'opacity-0');
      }, 3500);
    }

    function formatDateKey(year, month, day) {
      const mStr = String(month + 1).padStart(2, '0');
      const dStr = String(day).padStart(2, '0');
      return `${year}-${mStr}-${dStr}`;
    }

    function escapeHtml(str) {
      if (!str) return '';
      return String(str)
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;")
        .replace(/'/g, "&#039;");
    }


    // Cambio de meses por pestañas (Septiembre a Diciembre)
    monthTabs.forEach(tab => {
      tab.addEventListener('click', () => {
        STATE.currentMonth = parseInt(tab.getAttribute('data-month'));
        renderCalendar();
      });
    });

    // Flechas anterior y siguiente (limitadas de Septiembre a Diciembre)
    prevMonthBtn.addEventListener('click', () => {
      if (STATE.currentMonth > 8) {
        STATE.currentMonth--;
        renderCalendar();
      } else {
        showToast("Límite de calendario", "El calendario comienza en Septiembre.");
      }
    });

    nextMonthBtn.addEventListener('click', () => {
      if (STATE.currentMonth < 11) {
        STATE.currentMonth++;
        renderCalendar();
      } else {
        showToast("Límite de calendario", "El calendario finaliza en Diciembre 2026.");
      }
    });

    // Botón de agendar rápido (Abre el primer día libre o hoy)
    quickAddBtn.addEventListener('click', () => {
      const today = new Date();
      let targetMonth = STATE.currentMonth;
      let targetDay = 1;
      if (today.getFullYear() === 2026 && today.getMonth() >= 8 && today.getMonth() <= 11) {
        targetMonth = today.getMonth();
        targetDay = today.getDate();
      }
      const key = formatDateKey(STATE.year, targetMonth, targetDay);
      openDayModal(key, STATE.year, targetMonth, targetDay);
    });

    // Envío del formulario de visita
    addVisitForm.addEventListener('submit', handleSaveVisit);

    // Cierre de modal de día
    closeDayModalBtn.addEventListener('click', () => {
      dayModal.classList.add('hidden');
    });

    dayModal.addEventListener('click', (e) => {
      if (e.target === dayModal) dayModal.classList.add('hidden');
    });

    // Apertura y Cierre de Modal de Configuración
    openConfigBtn.addEventListener('click', () => {
      configModal.classList.remove('hidden');
    });
    closeConfigModalBtn.addEventListener('click', () => {
      configModal.classList.add('hidden');
    });
    cancelConfigBtn.addEventListener('click', () => {
      configModal.classList.add('hidden');
    });
    configModal.addEventListener('click', (e) => {
      if (e.target === configModal) configModal.classList.add('hidden');
    });

    // Guardado de configuración de Firebase desde el modal
    saveFirebaseConfigBtn.addEventListener('click', async () => {
      const rawText = firebaseRawInput.value.trim();
      if (!rawText) {
        showToast("Atención", "Por favor pega tu configuración de Firebase.");
        return;
      }

      const parsed = parseFirebaseInput(rawText);

      if (!parsed || parsed.error === 'FALTA_API_KEY') {
        const alertBox = document.getElementById('configStatusAlert');
        alertBox.className = "p-3.5 rounded-2xl bg-red-50 border border-red-200 text-red-900 flex items-start gap-3";
        alertBox.innerHTML = `
          <i class="fa-solid fa-triangle-exclamation text-calRed text-base mt-0.5"></i>
          <div>
            <p class="font-bold">Falta la línea 'apiKey'</p>
            <p class="text-xs text-red-800 mt-1">
              Copia desde tu consola de Google Firebase la primera propiedad que empieza por <code class="bg-white/80 px-1 py-0.5 rounded font-mono">apiKey: "AIzaSy..."</code>. Sin ella Google no autoriza el acceso.
            </p>
          </div>
        `;
        return;
      }

      // Guardar y conectar
      try {
        localStorage.setItem('firebase_config_tomas_maria', JSON.stringify(parsed));
        configModal.classList.add('hidden');
        showToast("Configuración Guardada", "Iniciando enlace con la nube...");
        await connectFirebase(parsed);
      } catch (err) {
        showToast("Error", "No se pudo conectar. Verifica tus claves.");
      }
    });

    // Búsqueda en tiempo real
    searchInput.addEventListener('input', renderConfirmedList);

    // ESC para cerrar modales
    window.addEventListener('keydown', (e) => {
      if (e.key === 'Escape') {
        dayModal.classList.add('hidden');
        configModal.classList.add('hidden');
      }
    });

    /* --- INICIO DE LA APLICACIÓN --- */
    window.addEventListener('DOMContentLoaded', async () => {
      // 1. Cargar visitas previas locales inmediatamente
      loadLocalBackup();

      // 2. Pintar el calendario de Septiembre 2026 de inmediato (sin bloqueos)
      renderCalendar();

      // 3. Intentar conectar Firebase si hay configuración previa
      const savedConfig = getSavedFirebaseConfig();
      if (savedConfig) {
        await connectFirebase(savedConfig);
      } else {
        setSyncStatus('local', 'Guardando en este dispositivo');
      }
    });
  </script>
</body>
</html>`