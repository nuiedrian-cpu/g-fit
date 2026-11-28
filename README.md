<!DOCTYPE html>
<html lang="ru" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0" />
  <title>G-Fit — Женский фитнес-клуб • Ердена 192</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', 'sans-serif'],
          },
          colors: {
            gfit: {
              bg: '#08080b',
              card: '#111116',
              elevated: '#181820',
              crimson: '#be123c',
              bright: '#fb7185',
            },
          },
        },
      },
    };
  </script>
  <style>
    html {
      scroll-behavior: smooth;
      background-color: #08080b;
      color: #f8fafc;
    }
    body {
      background-color: #08080b;
      color: #f8fafc;
      overflow-x: hidden;
    }

    /* Уникальный фирменный фон G-Fit: сетка + мягкое пульсирующее свечение */
    .gfit-grid-bg {
      background-image:
        radial-gradient(circle at 18% 12%, rgba(225, 29, 72, 0.22), transparent 45%),
        radial-gradient(circle at 86% 22%, rgba(251, 113, 133, 0.12), transparent 42%),
        linear-gradient(to right, rgba(255, 255, 255, 0.03) 1px, transparent 1px),
        linear-gradient(to bottom, rgba(255, 255, 255, 0.03) 1px, transparent 1px);
      background-size: 100% 100%, 100% 100%, 36px 36px, 36px 36px;
    }

    .trainer-slot-bg {
      background:
        linear-gradient(135deg, rgba(225, 29, 72, 0.28), rgba(159, 18, 57, 0.08) 55%, rgba(24, 24, 32, 0.96));
    }

    /* Плавные анимации появления карточек и панелей */
    @keyframes fadeSlideUp {
      0% {
        opacity: 0;
        transform: translateY(14px) scale(0.985);
      }
      100% {
        opacity: 1;
        transform: translateY(0) scale(1);
      }
    }
    .anim-card-enter {
      opacity: 0;
      animation: fadeSlideUp 0.48s cubic-bezier(0.22, 1, 0.36, 1) forwards;
    }

    @keyframes panelReveal {
      0% {
        opacity: 0;
        transform: translateY(10px);
      }
      100% {
        opacity: 1;
        transform: translateY(0);
      }
    }
    .anim-panel-reveal {
      animation: panelReveal 0.34s cubic-bezier(0.22, 1, 0.36, 1) both;
    }

    /* Живой пульс для открытых слотов */
    @keyframes livePulse {
      0%, 100% {
        transform: scale(1);
        opacity: 1;
      }
      50% {
        transform: scale(1.35);
        opacity: 0.55;
      }
    }
    .live-dot-pulse {
      animation: livePulse 2s ease-in-out infinite;
    }

    /* Переливающийся акцент кнопок */
    @keyframes crimsonSweep {
      0% { background-position: 0% 50%; }
      50% { background-position: 100% 50%; }
      100% { background-position: 0% 50%; }
    }
    .crimson-sweep-btn {
      background-size: 200% 200%;
      animation: crimsonSweep 4s ease infinite;
    }

    /* Анимация гантели и всплывающего очка */
    @keyframes dumbbellLift {
      0% { transform: translateY(0) rotate(0deg) scale(1); }
      40% { transform: translateY(-7px) rotate(-14deg) scale(1.1); }
      75% { transform: translateY(1px) rotate(4deg) scale(0.98); }
      100% { transform: translateY(0) rotate(0deg) scale(1); }
    }
    .dumbbell-lift-anim {
      animation: dumbbellLift 0.42s cubic-bezier(0.22, 1, 0.36, 1);
    }

    @keyframes floatBadgeUp {
      0% { opacity: 0; transform: translateY(4px) scale(0.85); }
      25% { opacity: 1; transform: translateY(-3px) scale(1.05); }
      100% { opacity: 0; transform: translateY(-16px) scale(0.95); }
    }
    .float-badge-anim {
      animation: floatBadgeUp 0.8s ease-out forwards;
    }

    @keyframes modalSlideIn {
      0% { opacity: 0; transform: translateY(18px) scale(0.97); }
      100% { opacity: 1; transform: translateY(0) scale(1); }
    }
    .modal-slide-in {
      animation: modalSlideIn 0.28s cubic-bezier(0.22, 1, 0.36, 1) both;
    }

    .safe-pb-nav {
      padding-bottom: max(0.5rem, env(safe-area-inset-bottom));
    }
    .safe-pb-modal {
      padding-bottom: max(1.25rem, env(safe-area-inset-bottom));
    }

    @media (prefers-reduced-motion: reduce) {
      *, *::before, *::after {
        animation-duration: 0.01ms !important;
        animation-iteration-count: 1 !important;
        transition-duration: 0.01ms !important;
      }
    }
  </style>
</head>
<body class="gfit-grid-bg min-h-screen text-slate-100 antialiased selection:bg-rose-600 selection:text-white">

  <!-- Верхняя панель навигации -->
  <header class="sticky top-0 z-40 border-b border-white/10 bg-gfit-bg/85 backdrop-blur-xl">
    <div class="mx-auto flex max-w-6xl items-center justify-between gap-2 px-3 py-2.5 sm:px-6 sm:py-3.5">
      <a href="#top" class="group flex min-w-0 items-center gap-2.5">
        <div class="relative flex h-10 w-10 shrink-0 items-center justify-center rounded-2xl bg-gradient-to-br from-rose-500 via-rose-700 to-rose-950 text-base font-black text-white shadow-[0_6px_22px_rgba(225,29,72,0.45)] transition-transform duration-300 group-hover:scale-105 group-hover:-rotate-3 sm:h-11 sm:w-11 sm:text-lg">
          G
          <span class="absolute -top-0.5 -right-0.5 h-2.5 w-2.5 rounded-full border-2 border-gfit-bg bg-rose-400 live-dot-pulse"></span>
        </div>
        <div class="min-w-0">
          <div class="truncate text-base font-black tracking-tight text-white sm:text-xl">
            G-Fit <span class="text-gfit-bright">WOMEN</span>
          </div>
          <div class="truncate text-[10px] font-semibold uppercase tracking-wider text-slate-400 sm:text-[11px]">
            Женский клуб • Ердена 192
          </div>
        </div>
      </a>

      <nav class="hidden items-center gap-1 md:flex" aria-label="Основная навигация">
        <button type="button" data-hub-jump="trainers" class="desktop-hub-btn cursor-pointer rounded-xl px-3 py-2 text-xs font-bold uppercase tracking-wider text-slate-300 transition hover:bg-white/5 hover:text-white">
          Тренеры
        </button>
        <button type="button" data-hub-jump="prices" class="desktop-hub-btn cursor-pointer rounded-xl px-3 py-2 text-xs font-bold uppercase tracking-wider text-slate-300 transition hover:bg-white/5 hover:text-white">
          Цены
        </button>
        <button type="button" data-hub-jump="schedule" class="desktop-hub-btn cursor-pointer rounded-xl px-3 py-2 text-xs font-bold uppercase tracking-wider text-slate-300 transition hover:bg-white/5 hover:text-white">
          График
        </button>
        <a href="#contacts" class="rounded-xl px-3 py-2 text-xs font-bold uppercase tracking-wider text-slate-300 transition hover:bg-white/5 hover:text-white">
          Контакты
        </a>
      </nav>

      <button
        type="button"
        data-open-booking="Пробная тренировка / Консультация в G-Fit"
        class="crimson-sweep-btn min-h-[42px] shrink-0 cursor-pointer rounded-2xl bg-gradient-to-r from-rose-700 via-rose-500 to-rose-700 px-3.5 py-2 text-xs font-extrabold uppercase tracking-wider text-white shadow-[0_6px_22px_rgba(225,29,72,0.45)] transition duration-200 hover:-translate-y-0.5 hover:brightness-110 active:translate-y-0 active:scale-[0.98] sm:px-5 sm:py-2.5 sm:text-sm"
      >
        Записаться
      </button>
    </div>
  </header>

  <main id="top" class="mx-auto max-w-6xl space-y-8 px-3.5 pt-4 pb-24 sm:space-y-10 sm:px-6 sm:pt-7 md:pb-12">

    <!-- Главный блок (Hero) -->
    <section class="anim-card-enter relative overflow-hidden rounded-3xl border border-rose-500/25 bg-gradient-to-br from-[#1b1117]/95 via-gfit-card/95 to-[#0b0b0f]/95 p-4 shadow-[0_24px_70px_rgba(0,0,0,0.7)] sm:rounded-[2rem] sm:p-8 lg:p-10">
      <div class="pointer-events-none absolute -top-24 -right-20 h-72 w-72 rounded-full bg-rose-600/20 blur-3xl"></div>
      <div class="pointer-events-none absolute -bottom-24 -left-16 h-64 w-64 rounded-full bg-rose-900/25 blur-3xl"></div>

      <div class="relative grid grid-cols-1 items-center gap-6 lg:grid-cols-12 lg:gap-8">
        <div class="space-y-4 sm:space-y-5 lg:col-span-7">
          <div class="inline-flex flex-wrap items-center gap-2 rounded-full border border-rose-500/35 bg-rose-500/10 px-3 py-1.5 text-[11px] font-bold text-rose-200 sm:text-xs">
            <span class="h-2 w-2 rounded-full bg-rose-500 live-dot-pulse"></span>
            <span>Только для женщин • Пн–Сб 07:30–22:00</span>
          </div>

          <h1 class="text-[1.65rem] font-black leading-[1.12] tracking-tight text-white sm:text-4xl lg:text-5xl">
            Твой сильный женский фитнес в <span class="bg-gradient-to-r from-rose-400 via-rose-500 to-amber-300 bg-clip-text text-transparent">G-Fit</span>
          </h1>

          <p class="max-w-2xl text-sm leading-relaxed text-slate-300 sm:text-base">
            Пространство только для девушек и женщин на <strong class="font-bold text-white">Ердена 192</strong>: персональные тренировки, групповой фитнес и сайкл, ЛФК, танцы, йога и детские занятия.
          </p>

          <div class="grid grid-cols-1 gap-2.5 pt-1 sm:flex sm:flex-wrap sm:gap-3">
            <button
              type="button"
              data-hub-jump="trainers"
              class="crimson-sweep-btn min-h-[46px] w-full cursor-pointer rounded-2xl bg-gradient-to-r from-rose-700 via-rose-500 to-rose-700 px-5 py-3 text-center text-xs font-extrabold uppercase tracking-wider text-white shadow-[0_10px_25px_rgba(225,29,72,0.4)] transition duration-200 hover:-translate-y-0.5 hover:brightness-110 active:translate-y-0 active:scale-[0.99] sm:w-auto sm:px-6 sm:py-3.5 sm:text-sm"
            >
              Тренеры и окошки
            </button>
            <button
              type="button"
              data-hub-jump="prices"
              class="min-h-[46px] w-full cursor-pointer rounded-2xl border border-white/15 bg-gfit-elevated px-5 py-3 text-center text-xs font-extrabold uppercase tracking-wider text-white transition duration-200 hover:-translate-y-0.5 hover:border-rose-500/60 hover:bg-white/10 active:translate-y-0 active:scale-[0.99] sm:w-auto sm:px-6 sm:py-3.5 sm:text-sm"
            >
              Смотреть цены
            </button>
          </div>

          <div class="grid grid-cols-3 gap-2 border-t border-white/10 pt-4 sm:gap-4">
            <div class="rounded-2xl border border-white/5 bg-white/[0.02] p-2.5 transition hover:border-rose-500/30">
              <div class="text-sm font-black text-white sm:text-xl">35 / 50 тыс. ₸</div>
              <div class="text-[11px] leading-snug text-slate-400 sm:text-xs">12 персоналок (Гульнур — 50 тыс.)</div>
            </div>
            <div class="rounded-2xl border border-white/5 bg-white/[0.02] p-2.5 transition hover:border-rose-500/30">
              <div class="text-sm font-black text-gfit-bright sm:text-xl">18 / 23 тыс. ₸</div>
              <div class="text-[11px] leading-snug text-slate-400 sm:text-xs">Фитнес (Гульнур — 23 тыс.)</div>
            </div>
            <div class="rounded-2xl border border-white/5 bg-white/[0.02] p-2.5 transition hover:border-rose-500/30">
              <div class="text-sm font-black text-white sm:text-xl">20 000 ₸</div>
              <div class="text-[11px] leading-snug text-slate-400 sm:text-xs">Безлимит на 30 дней</div>
            </div>
          </div>
        </div>

        <!-- Правый блок: интерактивная разминка-гантель + карточка клуба -->
        <div class="space-y-3 sm:space-y-4 lg:col-span-5">
          <div class="relative overflow-hidden rounded-3xl border border-rose-500/35 bg-gradient-to-b from-[#26121b] to-gfit-elevated p-4 shadow-xl transition hover:border-rose-400/50 sm:p-5">
            <div class="flex items-center justify-between gap-2">
              <span class="rounded-full bg-rose-500/20 px-2.5 py-0.5 text-[10px] font-extrabold uppercase tracking-wider text-rose-300">
                Разминка перед стартом
              </span>
              <button
                type="button"
                id="dumbbellResetBtn"
                class="cursor-pointer rounded-lg px-2 py-1 text-[11px] font-bold text-slate-400 transition hover:bg-white/5 hover:text-white"
              >
                Сброс
              </button>
            </div>

            <div class="mt-3 flex items-center gap-4">
              <button
                type="button"
                id="dumbbellWidgetBtn"
                aria-label="Нажать на гантель для разминки"
                class="relative flex h-16 w-16 shrink-0 cursor-pointer items-center justify-center rounded-2xl border border-rose-400/40 bg-gradient-to-br from-rose-500 via-rose-600 to-rose-950 text-white shadow-[0_8px_24px_rgba(225,29,72,0.5)] transition duration-200 hover:scale-105 active:scale-95"
              >
                <span id="dumbbellPopBadge" class="pointer-events-none absolute -top-2.5 right-0 hidden rounded-full bg-emerald-400 px-1.5 py-0.5 text-[10px] font-black text-slate-950">
                  +1
                </span>
                <svg id="dumbbellWidgetIcon" class="h-8 w-8" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
                  <path d="M6.5 6.5v11" />
                  <path d="M17.5 6.5v11" />
                  <path d="M6.5 12h11" />
                  <rect x="3.5" y="8" width="3" height="8" rx="1" />
                  <rect x="17.5" y="8" width="3" height="8" rx="1" />
                </svg>
              </button>

              <div class="min-w-0 flex-1">
                <div class="flex items-baseline gap-2">
                  <span id="dumbbellCounter" class="text-2xl font-black text-white">0</span>
                  <span class="text-xs font-bold uppercase tracking-wider text-rose-300">повторений</span>
                </div>
                <p id="dumbbellHint" class="mt-1 text-xs leading-snug text-slate-300">
                  Нажимай на гантель — разомнись перед выбором тренировки
                </p>
              </div>
            </div>
          </div>

          <div class="rounded-3xl border border-white/10 bg-gfit-elevated/90 p-4 transition hover:border-white/20 sm:p-5">
            <div class="flex items-center justify-between gap-2">
              <span class="text-xs font-extrabold uppercase tracking-wider text-white">G-Fit • Адрес и связь</span>
              <span class="inline-flex items-center gap-1.5 rounded-full bg-emerald-500/15 px-2.5 py-0.5 text-[11px] font-bold text-emerald-300">
                <span class="h-1.5 w-1.5 rounded-full bg-emerald-400 live-dot-pulse"></span>
                Пн–Сб
              </span>
            </div>
            <p class="mt-2 text-xs leading-relaxed text-slate-300 sm:text-sm">
              Ул. Ердена, 192 • 07:30–22:00 • Воскресенье — выходной.
            </p>
            <div class="mt-3 flex flex-wrap items-center justify-between gap-2 border-t border-white/10 pt-3 text-xs">
              <span class="font-bold text-slate-200">+7 777 048 05 55</span>
              <button
                type="button"
                data-open-booking="Пробная тренировка / Консультация в G-Fit"
                class="cursor-pointer font-extrabold text-gfit-bright transition hover:translate-x-0.5 hover:underline"
              >
                Написать в WhatsApp →
              </button>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Единый хаб: Тренеры / Цены / График (строго клиентский просмотр и запись) -->
    <section id="clubHubSection" class="scroll-mt-20 space-y-5 sm:space-y-6">
      <div class="grid grid-cols-3 gap-1.5 rounded-2xl border border-white/10 bg-gfit-card p-1.5 sm:gap-2 sm:rounded-3xl sm:p-2" role="tablist" aria-label="Разделы клуба G-Fit">
        <button type="button" role="tab" data-hub-tab="trainers" class="hub-tab-btn min-h-[44px] cursor-pointer rounded-xl px-1.5 py-2.5 text-[11px] font-bold uppercase leading-tight tracking-wide text-slate-400 transition hover:text-white sm:rounded-2xl sm:px-2.5 sm:py-3 sm:text-sm sm:tracking-wider">
          Тренеры
        </button>
        <button type="button" role="tab" data-hub-tab="prices" class="hub-tab-btn min-h-[44px] cursor-pointer rounded-xl bg-gfit-crimson px-1.5 py-2.5 text-[11px] font-extrabold uppercase leading-tight tracking-wide text-white shadow-[0_6px_18px_rgba(225,29,72,0.4)] transition sm:rounded-2xl sm:px-2.5 sm:py-3 sm:text-sm sm:tracking-wider">
          Цены
        </button>
        <button type="button" role="tab" data-hub-tab="schedule" class="hub-tab-btn min-h-[44px] cursor-pointer rounded-xl px-1.5 py-2.5 text-[11px] font-bold uppercase leading-tight tracking-wide text-slate-400 transition hover:text-white sm:rounded-2xl sm:px-2.5 sm:py-3 sm:text-sm sm:tracking-wider">
          График
        </button>
      </div>

      <!-- ВКЛАДКА 1: ТРЕНЕРЫ -->
      <div id="hub-panel-trainers" class="tab-panel hidden space-y-6">
        <div class="flex flex-wrap items-end justify-between gap-3">
          <div>
            <span class="text-[11px] font-extrabold uppercase tracking-widest text-gfit-bright">Команда G-Fit • Окошки и места</span>
            <h2 class="mt-0.5 text-2xl font-black text-white sm:text-3xl">Тренеры клуба</h2>
            <p class="mt-1 text-xs text-slate-400 sm:text-sm">
              Актуальное расписание окошек обновляется администратором клуба. Нажми на открытое время для записи в WhatsApp.
            </p>
          </div>
          <span id="liveSyncBadge" class="inline-flex items-center gap-1.5 rounded-xl border border-white/10 bg-gfit-card px-3 py-1.5 text-[11px] font-bold text-slate-300">
            <span id="liveSyncDot" class="h-2 w-2 rounded-full bg-amber-400 live-dot-pulse"></span>
            <span id="liveSyncText">Обновляем расписание...</span>
          </span>
        </div>

        <!-- Быстрый переход между Персоналкой и Групповыми -->
        <div class="grid grid-cols-2 gap-2 rounded-2xl border border-white/10 bg-gfit-card p-1.5">
          <a
            href="#section-personal-trainers"
            class="flex min-h-[42px] items-center justify-center rounded-xl bg-gfit-elevated px-3 py-2 text-center text-xs font-extrabold text-white transition hover:-translate-y-0.5 hover:bg-gfit-crimson"
          >
            Персоналка (10)
          </a>
          <a
            href="#section-group-trainers"
            class="flex min-h-[42px] items-center justify-center rounded-xl bg-gfit-elevated px-3 py-2 text-center text-xs font-extrabold text-white transition hover:-translate-y-0.5 hover:bg-gfit-crimson"
          >
            Групповые: Фитнес и Сайкл (5)
          </a>
        </div>

        <!-- Легенда статусов времени -->
        <div class="flex flex-wrap items-center gap-3 rounded-2xl border border-white/10 bg-gfit-card/70 px-3.5 py-2.5 text-[11px] font-semibold text-slate-300">
          <span class="inline-flex items-center gap-1.5">
            <span class="h-2.5 w-2.5 rounded-full bg-emerald-400 live-dot-pulse"></span> Открыто (есть места)
          </span>
          <span class="inline-flex items-center gap-1.5">
            <span class="h-2.5 w-2.5 rounded-full bg-rose-500"></span> Занято (мест нет)
          </span>
          <span class="text-slate-400">• Нажми на открытое окошко для записи</span>
        </div>

        <!-- РАЗДЕЛ 1: ПЕРСОНАЛЬНЫЕ ТРЕНИРОВКИ -->
        <div id="section-personal-trainers" class="scroll-mt-32 space-y-3">
          <div class="flex items-center justify-between border-b border-white/10 pb-2">
            <div>
              <h3 class="text-lg font-black text-white sm:text-xl">1. Персональные тренировки</h3>
              <p class="text-xs text-slate-400">12 занятий: 35 000 ₸ (у Гульнур — 50 000 ₸)</p>
            </div>
            <span id="personalCountBadge" class="rounded-lg bg-white/5 px-2.5 py-1 text-xs font-extrabold text-rose-300">10 тренеров</span>
          </div>

          <div id="personalTrainersGrid" class="grid grid-cols-1 gap-3 sm:grid-cols-2"></div>
        </div>

        <!-- РАЗДЕЛ 2: ГРУППОВЫЕ (ФИТНЕС + САЙКЛ) -->
        <div id="section-group-trainers" class="scroll-mt-32 space-y-3 pt-2">
          <div class="flex items-center justify-between border-b border-white/10 pb-2">
            <div>
              <h3 class="text-lg font-black text-white sm:text-xl">2. Групповые: Фитнес и Сайкл</h3>
              <p class="text-xs text-slate-400">Фитнес ведут Айдана, Гульнур, Анастасия, Айнагуль • Сайкл ведёт Мөлдір</p>
            </div>
            <span id="groupCountBadge" class="rounded-lg bg-rose-500/15 px-2.5 py-1 text-xs font-extrabold text-rose-300">5 тренеров</span>
          </div>

          <div id="groupTrainersGrid" class="grid grid-cols-1 gap-3 sm:grid-cols-2"></div>
        </div>
      </div>

      <!-- ВКЛАДКА 2: ЦЕНЫ И ФОРМАТЫ -->
      <div id="hub-panel-prices" class="tab-panel space-y-5">
        <div>
          <span class="text-[11px] font-extrabold uppercase tracking-widest text-gfit-bright">Прозрачный прайс</span>
          <h2 class="mt-0.5 text-2xl font-black text-white sm:text-3xl">Цены и абонементы</h2>
          <p class="mt-1 text-xs text-slate-400 sm:text-sm">
            Выберите направление — нажмите на карточку, чтобы записаться в WhatsApp.
          </p>
        </div>

        <div class="flex gap-1.5 overflow-x-auto rounded-2xl border border-white/10 bg-gfit-card p-1.5 sm:grid sm:grid-cols-3 sm:overflow-visible">
          <button type="button" data-price-tab-btn="gym" class="price-tab-btn min-h-[42px] shrink-0 cursor-pointer whitespace-nowrap rounded-xl bg-gfit-crimson px-3.5 py-2.5 text-xs font-extrabold text-white shadow-[0_4px_14px_rgba(225,29,72,0.35)] transition sm:shrink sm:whitespace-normal sm:px-2 sm:text-sm">
            Зал, персоналки и ЛФК
          </button>
          <button type="button" data-price-tab-btn="group" class="price-tab-btn min-h-[42px] shrink-0 cursor-pointer whitespace-nowrap rounded-xl px-3.5 py-2.5 text-xs font-bold text-slate-400 transition hover:text-white sm:shrink sm:whitespace-normal sm:px-2 sm:text-sm">
            Групповые и танцы
          </button>
          <button type="button" data-price-tab-btn="unlimited" class="price-tab-btn min-h-[42px] shrink-0 cursor-pointer whitespace-nowrap rounded-xl px-3.5 py-2.5 text-xs font-bold text-slate-400 transition hover:text-white sm:shrink sm:whitespace-normal sm:px-2 sm:text-sm">
            Безлимит и разовые
          </button>
        </div>

        <div id="groupTeachersNotice" class="hidden rounded-2xl border border-rose-500/30 bg-rose-500/10 px-4 py-3 text-xs leading-relaxed text-rose-100 sm:text-sm">
          <strong class="font-extrabold text-white">Важно:</strong> Сайкл ведёт <strong class="font-bold text-white">Мөлдір</strong>, групповой фитнес — <strong class="font-bold text-white">Айдана, Гульнур, Анастасия, Айнагуль</strong>, а танцы, йогу и детские группы ведут отдельные преподаватели студии.
        </div>

        <div id="priceCardsContainer" class="grid grid-cols-1 gap-3.5 sm:grid-cols-2 sm:gap-4 lg:grid-cols-3"></div>
      </div>

      <!-- ВКЛАДКА 3: ГРАФИК ЗАНЯТИЙ -->
      <div id="hub-panel-schedule" class="tab-panel hidden space-y-5">
        <div>
          <span class="text-[11px] font-extrabold uppercase tracking-widest text-gfit-bright">Расписание по дням</span>
          <h2 class="mt-0.5 text-2xl font-black text-white sm:text-3xl">График тренировок</h2>
          <p class="mt-1 text-xs text-slate-400 sm:text-sm">
            Клуб работает Пн–Сб с 07:30 до 22:00. Выберите день недели.
          </p>
        </div>

        <div id="scheduleDaysBar" class="flex items-center justify-between gap-1.5 overflow-x-auto pb-1 sm:gap-2"></div>
        <div id="scheduleCardsContainer" class="space-y-2.5 sm:space-y-3"></div>
      </div>
    </section>

    <!-- Контакты -->
    <section id="contacts" class="scroll-mt-24 rounded-3xl border border-white/10 bg-gfit-card p-5 transition hover:border-white/20 sm:rounded-[2rem] sm:p-8">
      <div class="grid grid-cols-1 gap-6 md:grid-cols-2 md:items-center">
        <div class="space-y-2.5">
          <span class="text-[11px] font-extrabold uppercase tracking-widest text-gfit-bright">Контакты</span>
          <h2 class="text-2xl font-black text-white sm:text-3xl">Ждём тебя в G-Fit</h2>
          <p class="text-xs leading-relaxed text-slate-300 sm:text-sm">
            <strong class="text-white">Адрес:</strong> ул. Ердена, 192<br />
            <strong class="text-white">Режим работы:</strong> Пн–Сб 07:30–22:00 (Вс — выходной)<br />
            <strong class="text-white">WhatsApp / Телефон:</strong> +7 777 048 05 55
          </p>
        </div>
        <div class="flex flex-col gap-2.5 sm:flex-row md:justify-end">
          <button
            type="button"
            data-open-booking="Пробная тренировка / Консультация в G-Fit"
            class="crimson-sweep-btn min-h-[46px] cursor-pointer rounded-2xl bg-gradient-to-r from-rose-700 via-rose-500 to-rose-700 px-6 py-3.5 text-xs font-extrabold uppercase tracking-wider text-white shadow-[0_8px_24px_rgba(225,29,72,0.4)] transition duration-200 hover:-translate-y-0.5 hover:brightness-110 sm:text-sm"
          >
            Записаться в WhatsApp
          </button>
        </div>
      </div>
    </section>
  </main>

  <!-- Нижняя навигация на мобильных -->
  <nav class="safe-pb-nav fixed inset-x-0 bottom-0 z-40 border-t border-white/10 bg-gfit-bg/95 px-2 pt-1.5 backdrop-blur-xl md:hidden" aria-label="Быстрая навигация">
    <div class="mx-auto grid max-w-md grid-cols-4 gap-1">
      <button type="button" data-hub-jump="trainers" class="bottom-hub-btn flex cursor-pointer flex-col items-center justify-center rounded-2xl py-1.5 text-[11px] font-bold text-slate-400 transition hover:text-white">
        <span>Тренеры</span>
      </button>
      <button type="button" data-hub-jump="prices" class="bottom-hub-btn flex cursor-pointer flex-col items-center justify-center rounded-2xl py-1.5 text-[11px] font-bold text-slate-400 transition hover:text-white">
        <span>Цены</span>
      </button>
      <button type="button" data-hub-jump="schedule" class="bottom-hub-btn flex cursor-pointer flex-col items-center justify-center rounded-2xl py-1.5 text-[11px] font-bold text-slate-400 transition hover:text-white">
        <span>График</span>
      </button>
      <button type="button" data-open-booking="Пробная тренировка / Консультация в G-Fit" class="flex cursor-pointer flex-col items-center justify-center rounded-2xl bg-gfit-crimson py-1.5 text-[11px] font-extrabold text-white">
        <span>WhatsApp</span>
      </button>
    </div>
  </nav>

  <!-- Модальное окно: анкета тренера и расписание окошек (только просмотр и запись) -->
  <div
    id="trainerBioModal"
    role="dialog"
    aria-modal="true"
    aria-labelledby="trainerModalName"
    class="fixed inset-0 z-50 hidden items-end justify-center bg-black/80 p-0 backdrop-blur-md sm:items-center sm:p-4"
  >
    <div class="modal-slide-in safe-pb-modal relative max-h-[92dvh] w-full max-w-lg overflow-y-auto rounded-t-3xl border border-rose-500/45 bg-gfit-card p-5 shadow-[0_-10px_40px_rgba(0,0,0,0.85)] sm:rounded-3xl sm:p-6">
      <div class="mx-auto mb-3 h-1 w-10 rounded-full bg-white/20 sm:hidden" aria-hidden="true"></div>
      <div class="flex items-start justify-between gap-3">
        <span id="trainerModalBadge" class="rounded-full border border-rose-500/40 bg-rose-500/15 px-3 py-1 text-[11px] font-extrabold uppercase tracking-wider text-rose-300">
          Тренер G-Fit
        </span>
        <button
          type="button"
          id="closeTrainerModalBtn"
          aria-label="Закрыть окно тренера"
          class="flex h-9 w-9 cursor-pointer items-center justify-center rounded-xl border border-white/15 bg-gfit-bg text-slate-300 transition hover:border-rose-500 hover:text-white"
        >
          ✕
        </button>
      </div>

      <div class="mt-4 flex flex-col gap-4 sm:flex-row">
        <div
          id="trainerModalPhotoWrap"
          class="trainer-slot-bg flex aspect-square w-28 shrink-0 flex-col items-center justify-center overflow-hidden rounded-2xl border border-white/10 p-3 text-center sm:w-36"
        ></div>

        <div class="flex-1">
          <h3 id="trainerModalName" class="text-xl font-black text-white"></h3>
          <p id="trainerModalRole" class="mt-1 text-xs font-bold text-gfit-bright"></p>
          <p id="trainerModalPriceNote" class="mt-2 inline-block rounded-lg bg-white/5 px-2.5 py-1 text-xs font-semibold text-slate-200"></p>
          <p id="trainerModalPhoneNote" class="mt-1.5 text-[11px] font-medium text-slate-400"></p>
          <p id="trainerModalBio" class="mt-2.5 text-xs leading-relaxed text-slate-300 sm:text-sm"></p>
        </div>
      </div>

      <!-- График времени и мест конкретного тренера -->
      <div class="mt-4 rounded-2xl border border-white/10 bg-gfit-bg p-3.5">
        <div class="flex items-center justify-between">
          <span class="text-xs font-extrabold uppercase tracking-wider text-white">График времени и свободные места</span>
          <span class="text-[11px] text-slate-400">Нажми на свободное время</span>
        </div>
        <div id="trainerModalSlotsList" class="mt-2.5 space-y-2"></div>
      </div>

      <button
        type="button"
        id="trainerModalBookBtn"
        class="crimson-sweep-btn mt-4 min-h-[46px] w-full cursor-pointer rounded-2xl bg-gradient-to-r from-rose-700 via-rose-500 to-rose-700 px-5 py-3.5 text-xs font-extrabold uppercase tracking-wider text-white shadow-[0_8px_24px_rgba(225,29,72,0.4)] transition duration-200 hover:-translate-y-0.5 hover:brightness-110 active:translate-y-0 active:scale-[0.99] sm:text-sm"
      >
        Записаться к этому тренеру в WhatsApp
      </button>
    </div>
  </div>

  <!-- Модальное окно: запись в WhatsApp -->
  <div
    id="whatsappBookingModal"
    role="dialog"
    aria-modal="true"
    aria-labelledby="bookingModalTitle"
    class="fixed inset-0 z-50 hidden items-end justify-center bg-black/80 p-0 backdrop-blur-md sm:items-center sm:p-4"
  >
    <div class="modal-slide-in safe-pb-modal relative max-h-[92dvh] w-full max-w-lg overflow-y-auto rounded-t-3xl border border-rose-500/45 bg-gfit-card p-5 shadow-[0_-10px_40px_rgba(0,0,0,0.85)] sm:rounded-3xl sm:p-6">
      <div class="mx-auto mb-3 h-1 w-10 rounded-full bg-white/20 sm:hidden" aria-hidden="true"></div>
      <div class="flex items-start justify-between gap-3">
        <div>
          <span class="text-[11px] font-extrabold uppercase tracking-widest text-gfit-bright">WhatsApp заявка</span>
          <h3 id="bookingModalTitle" class="mt-0.5 text-xl font-black text-white">Запись в G-Fit</h3>
        </div>
        <button
          type="button"
          id="closeBookingModalBtn"
          aria-label="Закрыть окно записи"
          class="flex h-9 w-9 cursor-pointer items-center justify-center rounded-xl border border-white/15 bg-gfit-bg text-slate-300 transition hover:border-rose-500 hover:text-white"
        >
          ✕
        </button>
      </div>

      <form id="whatsappBookingForm" class="mt-4 space-y-3.5">
        <div>
          <label for="bookingServiceSelect" class="block text-xs font-bold uppercase tracking-wider text-slate-300">
            Направление / тренер
          </label>
          <select
            id="bookingServiceSelect"
            class="mt-1.5 min-h-[44px] w-full rounded-2xl border border-white/15 bg-gfit-bg px-3.5 py-2.5 text-xs font-semibold text-white focus:border-gfit-bright focus:outline-none sm:text-sm"
          ></select>
        </div>

        <div class="grid grid-cols-1 gap-3 sm:grid-cols-2">
          <div>
            <label for="bookingNameInput" class="block text-xs font-bold uppercase tracking-wider text-slate-300">
              Ваше имя
            </label>
            <input
              type="text"
              id="bookingNameInput"
              placeholder="Например, Аружан"
              class="mt-1.5 min-h-[44px] w-full rounded-2xl border border-white/15 bg-gfit-bg px-3.5 py-2.5 text-xs text-white placeholder-slate-500 focus:border-gfit-bright focus:outline-none sm:text-sm"
            />
          </div>
          <div>
            <label for="bookingTimeInput" class="block text-xs font-bold uppercase tracking-wider text-slate-300">
              Удобное время
            </label>
            <input
              type="text"
              id="bookingTimeInput"
              placeholder="Например, Пн/Ср/Пт 18:00"
              class="mt-1.5 min-h-[44px] w-full rounded-2xl border border-white/15 bg-gfit-bg px-3.5 py-2.5 text-xs text-white placeholder-slate-500 focus:border-gfit-bright focus:outline-none sm:text-sm"
            />
          </div>
        </div>

        <div class="rounded-2xl border border-white/10 bg-gfit-bg p-3.5">
          <div class="flex items-center justify-between gap-2 text-[11px] text-slate-400">
            <span>Получатель:</span>
            <span id="whatsappRecipientLabel" class="font-bold text-rose-300"></span>
          </div>
          <pre id="whatsappMessagePreview" class="mt-2 whitespace-pre-wrap font-sans text-xs leading-relaxed text-slate-200"></pre>
        </div>

        <div class="flex flex-col gap-2 sm:flex-row">
          <button
            type="submit"
            class="crimson-sweep-btn min-h-[46px] flex-1 cursor-pointer rounded-2xl bg-gradient-to-r from-rose-700 via-rose-500 to-rose-700 px-5 py-3 text-xs font-extrabold uppercase tracking-wider text-white shadow-[0_8px_24px_rgba(225,29,72,0.4)] transition duration-200 hover:-translate-y-0.5 hover:brightness-110 active:translate-y-0 active:scale-[0.99] sm:text-sm"
          >
            Открыть WhatsApp
          </button>
          <button
            type="button"
            id="copyWhatsappTextBtn"
            class="min-h-[46px] cursor-pointer rounded-2xl border border-white/15 bg-gfit-elevated px-4 py-3 text-xs font-bold text-slate-200 transition hover:border-rose-500/50 hover:text-white"
          >
            Копировать текст
          </button>
        </div>
        <div id="copyFeedbackText" class="text-center text-xs font-semibold text-emerald-400"></div>
      </form>
    </div>
  </div>

  <script>
    (function () {
      const CLUB_WHATSAPP_PHONE = '77770480555';
      // Общий ключ данных, который обновляется ТОЛЬКО со страницы админа (g_fit_admin.html)
      const SHARED_STATE_KEY = 'gfit_shared_state_v1';

      const DEFAULT_TRAINERS_DATA = [
        {
          id: 1,
          name: 'Гульнур',
          hasPersonal: true,
          groupFormat: 'Фитнес',
          role: 'Персональные тренировки • Групповой фитнес',
          priceNote: 'Персоналка (12 зан.): 50 000 ₸ • Фитнес: 23 000 ₸',
          phone: '',
          photo: '',
          bio: 'Ведущий тренер G-Fit. Проводит персональные тренировки в тренажёрном зале и групповой фитнес.',
          personalSlots: [
            { id: 'g-p1', days: 'Пн, Ср, Пт', time: '09:00', booked: 1, capacity: 1, status: 'busy' },
            { id: 'g-p2', days: 'Пн, Ср, Пт', time: '11:00', booked: 0, capacity: 1, status: 'open' },
            { id: 'g-p3', days: 'Вт, Чт, Сб', time: '16:00', booked: 0, capacity: 1, status: 'open' },
          ],
          groupSlots: [
            { id: 'g-g1', days: 'Пн, Ср, Пт', time: '18:00', booked: 7, capacity: 10, status: 'open' },
            { id: 'g-g2', days: 'Вт, Чт, Сб', time: '19:00', booked: 10, capacity: 10, status: 'busy' },
          ],
        },
        {
          id: 2,
          name: 'Мария',
          hasPersonal: true,
          groupFormat: null,
          role: 'Персональные тренировки',
          priceNote: 'Персоналка (12 зан.): 35 000 ₸',
          phone: '',
          photo: '',
          bio: 'Персональный тренер тренажёрного зала G-Fit. Индивидуальные программы под твою цель.',
          personalSlots: [
            { id: 'm-p1', days: 'Пн, Ср, Пт', time: '10:00', booked: 0, capacity: 1, status: 'open' },
            { id: 'm-p2', days: 'Пн, Ср, Пт', time: '15:00', booked: 1, capacity: 1, status: 'busy' },
            { id: 'm-p3', days: 'Вт, Чт', time: '18:00', booked: 0, capacity: 1, status: 'open' },
          ],
          groupSlots: [],
        },
        {
          id: 3,
          name: 'Айнагуль',
          hasPersonal: true,
          groupFormat: 'Фитнес',
          role: 'Персональные тренировки • Групповой фитнес',
          priceNote: 'Персоналка (12 зан.): 35 000 ₸ • Фитнес: 18 000 ₸',
          phone: '',
          photo: '',
          bio: 'Тренер G-Fit: персональные тренировки в зале и энергичный групповой фитнес.',
          personalSlots: [
            { id: 'ain-p1', days: 'Пн, Ср, Пт', time: '10:00', booked: 0, capacity: 1, status: 'open' },
            { id: 'ain-p2', days: 'Вт, Чт', time: '14:00', booked: 1, capacity: 1, status: 'busy' },
          ],
          groupSlots: [
            { id: 'ain-g1', days: 'Пн, Ср, Пт', time: '19:00', booked: 6, capacity: 10, status: 'open' },
          ],
        },
        {
          id: 4,
          name: 'Айдана',
          hasPersonal: true,
          groupFormat: 'Фитнес',
          role: 'Персональные тренировки • Групповой фитнес',
          priceNote: 'Персоналка (12 зан.): 35 000 ₸ • Фитнес: 18 000 ₸',
          phone: '',
          photo: '',
          bio: 'Тренер G-Fit: персональные программы и групповые фитнес-тренировки.',
          personalSlots: [
            { id: 'aid-p1', days: 'Вт, Чт, Сб', time: '11:00', booked: 0, capacity: 1, status: 'open' },
            { id: 'aid-p2', days: 'Пн, Ср, Пт', time: '17:00', booked: 1, capacity: 1, status: 'busy' },
          ],
          groupSlots: [
            { id: 'aid-g1', days: 'Вт, Чт, Сб', time: '10:00', booked: 5, capacity: 10, status: 'open' },
            { id: 'aid-g2', days: 'Вт, Чт, Сб', time: '18:00', booked: 8, capacity: 10, status: 'open' },
          ],
        },
        {
          id: 5,
          name: 'Анастасия',
          hasPersonal: true,
          groupFormat: 'Фитнес',
          role: 'Персональные тренировки • Групповой фитнес',
          priceNote: 'Персоналка (12 зан.): 35 000 ₸ • Фитнес: 18 000 ₸',
          phone: '',
          photo: '',
          bio: 'Тренер G-Fit: персональные тренировки в тренажёрном зале и групповой фитнес.',
          personalSlots: [
            { id: 'ana-p1', days: 'Пн, Ср, Пт', time: '12:00', booked: 0, capacity: 1, status: 'open' },
            { id: 'ana-p2', days: 'Вт, Чт', time: '17:00', booked: 0, capacity: 1, status: 'open' },
          ],
          groupSlots: [
            { id: 'ana-g1', days: 'Пн, Ср, Пт', time: '17:00', booked: 4, capacity: 10, status: 'open' },
          ],
        },
        {
          id: 6,
          name: 'Мөлдір',
          hasPersonal: false,
          groupFormat: 'Сайкл',
          role: 'Инструктор по Сайклу (Групповые)',
          priceNote: 'Сайкл (групповые тренировки)',
          phone: '',
          photo: '',
          bio: 'Инструктор по сайклу в G-Fit. Драйвовые велотренировки под музыку для выносливости и тонуса.',
          personalSlots: [],
          groupSlots: [
            { id: 'mol-g1', days: 'Пн, Ср, Пт', time: '18:30', booked: 6, capacity: 8, status: 'open' },
            { id: 'mol-g2', days: 'Вт, Чт, Сб', time: '19:30', booked: 8, capacity: 8, status: 'busy' },
          ],
        },
        {
          id: 7,
          name: 'Настя',
          hasPersonal: true,
          groupFormat: null,
          role: 'Персональные тренировки',
          priceNote: 'Персоналка (12 зан.): 35 000 ₸',
          phone: '',
          photo: '',
          bio: 'Персональный тренер тренажёрного зала G-Fit.',
          personalSlots: [
            { id: 'nas-p1', days: 'Пн, Ср, Пт', time: '09:00', booked: 0, capacity: 1, status: 'open' },
            { id: 'nas-p2', days: 'Вт, Чт, Сб', time: '15:00', booked: 1, capacity: 1, status: 'busy' },
          ],
          groupSlots: [],
        },
        {
          id: 8,
          name: 'Макпал',
          hasPersonal: true,
          groupFormat: null,
          role: 'Персональные тренировки',
          priceNote: 'Персоналка (12 зан.): 35 000 ₸',
          phone: '',
          photo: '',
          bio: 'Персональный тренер тренажёрного зала G-Fit.',
          personalSlots: [
            { id: 'mak-p1', days: 'Пн, Ср, Пт', time: '11:00', booked: 0, capacity: 1, status: 'open' },
            { id: 'mak-p2', days: 'Вт, Чт', time: '19:00', booked: 0, capacity: 1, status: 'open' },
          ],
          groupSlots: [],
        },
        {
          id: 9,
          name: 'Элеанора',
          hasPersonal: true,
          groupFormat: null,
          role: 'Персональные тренировки',
          priceNote: 'Персоналка (12 зан.): 35 000 ₸',
          phone: '',
          photo: '',
          bio: 'Персональный тренер тренажёрного зала G-Fit.',
          personalSlots: [
            { id: 'ele-p1', days: 'Вт, Чт, Сб', time: '10:00', booked: 0, capacity: 1, status: 'open' },
            { id: 'ele-p2', days: 'Пн, Ср, Пт', time: '18:00', booked: 1, capacity: 1, status: 'busy' },
          ],
          groupSlots: [],
        },
        {
          id: 10,
          name: 'Райля',
          hasPersonal: true,
          groupFormat: null,
          role: 'Персональные тренировки',
          priceNote: 'Персоналка (12 зан.): 35 000 ₸',
          phone: '',
          photo: '',
          bio: 'Персональный тренер тренажёрного зала G-Fit.',
          personalSlots: [
            { id: 'rai-p1', days: 'Пн, Ср, Пт', time: '14:00', booked: 0, capacity: 1, status: 'open' },
            { id: 'rai-p2', days: 'Вт, Чт', time: '16:00', booked: 0, capacity: 1, status: 'open' },
          ],
          groupSlots: [],
        },
        {
          id: 11,
          name: 'Айгерім',
          hasPersonal: true,
          groupFormat: null,
          role: 'Персональные тренировки',
          priceNote: 'Персоналка (12 зан.): 35 000 ₸',
          phone: '',
          photo: '',
          bio: 'Персональный тренер тренажёрного зала G-Fit.',
          personalSlots: [
            { id: 'aig-p1', days: 'Пн, Ср, Пт', time: '16:00', booked: 0, capacity: 1, status: 'open' },
            { id: 'aig-p2', days: 'Вт, Чт, Сб', time: '12:00', booked: 1, capacity: 1, status: 'busy' },
          ],
          groupSlots: [],
        },
      ];

      const SPREADSHEET_ID = '1l17N1b2zAJzUZr2YXNFKcgncI3sUetQXdVMDlFK6mFQ';
      const SHEET_TRAINERS = 'gfit_trainers';
      const SHEET_SLOTS = 'slots';

      function readSharedTrainers() {
        try {
          const raw = localStorage.getItem(SHARED_STATE_KEY);
          if (!raw) return JSON.parse(JSON.stringify(DEFAULT_TRAINERS_DATA));
          const parsed = JSON.parse(raw);
          if (Array.isArray(parsed) && parsed.length > 0) return parsed;
        } catch (e) {}
        return JSON.parse(JSON.stringify(DEFAULT_TRAINERS_DATA));
      }

      let TRAINERS_DATA = readSharedTrainers();

      function parseGvizTable(text) {
        const match = text.match(/google\.visualization\.Query\.setResponse\(([\s\S]+)\);?\s*$/);
        if (!match) throw new Error('Некорректный ответ Google Таблицы');
        const json = JSON.parse(match[1]);
        const cols = json.table.cols.map((c) => (c.label || c.id || '').trim());
        return json.table.rows.map((r) => {
          const obj = {};
          (r.c || []).forEach((cell, idx) => {
            const key = cols[idx] || ('col_' + idx);
            obj[key] = cell ? (cell.f !== undefined && cell.f !== null ? cell.f : cell.v) : '';
          });
          return obj;
        });
      }

      async function fetchSheet(sheetName) {
        const url = `https://docs.google.com/spreadsheets/d/${SPREADSHEET_ID}/gviz/tq?tqx=out:json&sheet=${encodeURIComponent(sheetName)}`;
        const res = await fetch(url, { cache: 'no-store' });
        if (!res.ok) throw new Error('Ошибка загрузки листа ' + sheetName);
        const txt = await res.text();
        return parseGvizTable(txt);
      }

      function toBool(val) {
        if (typeof val === 'boolean') return val;
        const s = String(val || '').trim().toLowerCase();
        return s === 'true' || s === '1' || s === 'да' || s === 'yes';
      }

      function buildTrainersFromRows(trainerRows, slotRows) {
        const map = new Map();
        trainerRows.forEach((r, idx) => {
          const name = String(r.name || '').trim();
          if (!name) return;
          const id = Number(r.id) || (idx + 1);
          map.set(id, {
            id,
            name,
            hasPersonal: toBool(r.hasPersonal),
            groupFormat: r.groupFormat ? String(r.groupFormat).trim() : null,
            role: String(r.role || '').trim(),
            priceNote: String(r.priceNote || '').trim(),
            phone: String(r.phone || '').trim(),
            photo: String(r.photo || '').trim(),
            bio: String(r.bio || '').trim(),
            personalSlots: [],
            groupSlots: [],
          });
        });

        slotRows.forEach((s, idx) => {
          const tid = Number(s.trainerId);
          const tname = String(s.trainerName || '').trim().toLowerCase();
          let trainer = map.get(tid);
          if (!trainer && tname) {
            for (const item of map.values()) {
              if (item.name.toLowerCase() === tname) {
                trainer = item;
                break;
              }
            }
          }
          if (!trainer) return;

          const slotObj = {
            id: String(s.id || ('slot-' + idx)),
            days: String(s.days || '').trim(),
            time: String(s.time || '').trim(),
            booked: Number(s.booked) || 0,
            capacity: Number(s.capacity) || 1,
            status: String(s.status || 'open').trim().toLowerCase() === 'busy' ? 'busy' : 'open',
          };

          if (String(s.type || '').trim().toLowerCase() === 'group') {
            trainer.groupSlots.push(slotObj);
          } else {
            trainer.personalSlots.push(slotObj);
          }
        });

        return Array.from(map.values());
      }

      async function syncTrainersFromGoogleSheets() {
        const dotEl = document.getElementById('liveSyncDot');
        const textEl = document.getElementById('liveSyncText');
        try {
          const [tRows, sRows] = await Promise.all([
            fetchSheet(SHEET_TRAINERS),
            fetchSheet(SHEET_SLOTS),
          ]);
          const loaded = buildTrainersFromRows(tRows, sRows);
          if (loaded.length > 0) {
            TRAINERS_DATA = loaded;
            try {
              localStorage.setItem(SHARED_STATE_KEY, JSON.stringify(loaded));
            } catch (e) {}
            renderAllTrainerSections();
            if (!whatsappBookingModal.classList.contains('hidden')) {
              const currentService = bookingServiceSelect.value;
              fillBookingSelect(currentService, {
                phone: activeRecipientPhone,
                recipientLabel: activeRecipientLabel,
              });
            }
            if (selectedTrainer && !trainerBioModal.classList.contains('hidden')) {
              const refreshed = TRAINERS_DATA.find((t) => t.id === selectedTrainer.id || t.name === selectedTrainer.name);
              if (refreshed) {
                selectedTrainer = refreshed;
                renderTrainerModalSlots();
              }
            }
          }
          if (dotEl) dotEl.className = 'h-2 w-2 rounded-full bg-emerald-400 live-dot-pulse';
          if (textEl) textEl.textContent = 'Расписание актуально (онлайн)';
        } catch (err) {
          console.warn('Не удалось загрузить Google Таблицу, показаны сохранённые данные:', err);
          if (dotEl) dotEl.className = 'h-2 w-2 rounded-full bg-emerald-400 live-dot-pulse';
          if (textEl) textEl.textContent = 'Расписание актуально';
        }
      }

      const PRICE_CATEGORIES = {
        gym: [
          {
            title: 'Абонемент с тренером (12 занятий)',
            price: '35 000 ₸ / 50 000 ₸',
            note: '35 000 ₸ (у тренеров зала) • 50 000 ₸ (у Гульнур)',
            badge: 'Персонально',
            bookingText: 'Абонемент с тренером 12 занятий (35 000 ₸ / 50 000 ₸ у Гульнур)',
          },
          {
            title: 'Фитнес (групповые занятия)',
            price: '18 000 ₸ / 23 000 ₸',
            note: '18 000 ₸ (Айдана, Анастасия, Айнагуль) • 23 000 ₸ (Гульнур)',
            badge: 'Фитнес',
            bookingText: 'Фитнес групповые занятия (18 000 ₸ / 23 000 ₸ у Гульнур)',
          },
          {
            title: 'ЛФК с инструктором (12 занятий)',
            price: '50 000 ₸',
            note: 'Лечебная физкультура с инструктором',
            badge: 'ЛФК',
            bookingText: 'ЛФК с инструктором 12 занятий (50 000 ₸)',
          },
          {
            title: 'Абонемент без тренера (6 занятий)',
            price: '9 000 ₸',
            note: 'Самостоятельные посещения зала',
            badge: 'Зал',
            bookingText: 'Абонемент без тренера 6 занятий (9 000 ₸)',
          },
          {
            title: 'Абонемент без тренера (12 занятий)',
            price: '17 000 ₸',
            note: 'Самостоятельные посещения зала',
            badge: 'Зал',
            bookingText: 'Абонемент без тренера 12 занятий (17 000 ₸)',
          },
        ],
        group: [
          {
            title: 'Сайкл (Мөлдір)',
            price: 'Уточнить в WhatsApp',
            note: 'Групповые велотренировки • Ведёт Мөлдір',
            badge: 'Сайкл',
            bookingText: 'Сайкл — групповая тренировка (тренер Мөлдір)',
          },
          {
            title: 'Камасутра + Фитнес',
            price: '25 000 ₸',
            note: 'Пн, Ср, Пт • 12 занятий',
            badge: '12 занятий',
            bookingText: 'Камасутра + Фитнес (12 занятий — 25 000 ₸, Пн/Ср/Пт)',
          },
          {
            title: 'High Heels',
            price: '20 000 ₸',
            note: 'Вт, Чт • 20:00 • 8 занятий',
            badge: '8 занятий',
            bookingText: 'High Heels (8 занятий — 20 000 ₸, Вт/Чт 20:00)',
          },
          {
            title: 'Бачата',
            price: '20 000 ₸',
            note: 'Вт, Чт • 20:00 • 8 занятий',
            badge: '8 занятий',
            bookingText: 'Бачата (8 занятий — 20 000 ₸, Вт/Чт 20:00)',
          },
          {
            title: 'Стрип',
            price: '12 000 ₸',
            note: 'Пн, Ср, Пт • 14:30 • 6 занятий',
            badge: '6 / 12 зан.',
            bookingText: 'Стрип (6 занятий — 12 000 ₸, Пн/Ср/Пт 14:30)',
          },
          {
            title: 'Современная хореография (Дети)',
            price: '20 000 ₸',
            note: 'Пн, Ср, Пт: +6 лет (16:00), +10 лет (17:00), +3 года (18:00)',
            badge: 'Дети',
            bookingText: 'Современная хореография дети (20 000 ₸, Пн/Ср/Пт)',
          },
          {
            title: 'Хатха-йога',
            price: '25 000 ₸',
            note: 'Вт, Чт, Сб • 07:50 / 19:00 • 12 занятий',
            badge: '12 занятий',
            bookingText: 'Хатха-йога (12 занятий — 25 000 ₸, Вт/Чт/Сб 07:50 или 19:00)',
          },
          {
            title: 'Флай-йога',
            price: '25 000 ₸',
            note: 'Вт, Чт, Сб • 08:55 • 12 занятий',
            badge: '12 занятий',
            bookingText: 'Флай-йога (12 занятий — 25 000 ₸, Вт/Чт/Сб 08:55)',
          },
          {
            title: 'Латиноамериканские танцы 7+',
            price: '16 000 ₸',
            note: 'Вт, Чт, Сб • 10:00 / 18:00',
            badge: '7+ лет',
            bookingText: 'Латиноамериканские танцы 7+ (16 000 ₸, Вт/Чт/Сб 10:00 или 18:00)',
          },
          {
            title: 'Латиноамериканские танцы 18+',
            price: '20 000 ₸',
            note: 'Суббота • 15:00–16:30 (90 минут)',
            badge: '18+ лет',
            bookingText: 'Латиноамериканские танцы 18+ (20 000 ₸, Сб 15:00–16:30, 90 мин)',
          },
          {
            title: 'Lady Style',
            price: '25 000 ₸',
            note: 'Пн, Ср, Пт • 19:00',
            badge: 'Танцы',
            bookingText: 'Lady Style (25 000 ₸, Пн/Ср/Пт 19:00)',
          },
        ],
        unlimited: [
          {
            title: 'Безлимит на 30 дней',
            price: '20 000 ₸',
            note: 'Безлимит на 30 дней',
            badge: '30 дней',
            bookingText: 'Безлимит на 30 дней (20 000 ₸)',
          },
          {
            title: 'Безлимит на 90 дней',
            price: '50 000 ₸',
            note: 'Безлимит на 90 дней',
            badge: '90 дней',
            bookingText: 'Безлимит на 90 дней (50 000 ₸)',
          },
          {
            title: 'Безлимит на 180 дней',
            price: '90 000 ₸',
            note: 'Безлимит на 180 дней',
            badge: '180 дней',
            bookingText: 'Безлимит на 180 дней (90 000 ₸)',
          },
          {
            title: 'Безлимит на 360 дней',
            price: '150 000 ₸',
            note: 'Безлимит на 360 дней',
            badge: '360 дней',
            bookingText: 'Безлимит на 360 дней (150 000 ₸)',
          },
          {
            title: 'Разовое занятие без тренера',
            price: '2 000 ₸',
            note: 'Разовое посещение зала без тренера',
            badge: 'Разово',
            bookingText: 'Разовое занятие без тренера (2 000 ₸)',
          },
          {
            title: 'Разовое занятие с тренером',
            price: '4 000 ₸',
            note: 'Разовое занятие с тренером',
            badge: 'Разово',
            bookingText: 'Разовое занятие с тренером (4 000 ₸)',
          },
        ],
      };

      const DAYS_LIST = [
        { key: 'mon', short: 'Пн', full: 'Понедельник' },
        { key: 'tue', short: 'Вт', full: 'Вторник' },
        { key: 'wed', short: 'Ср', full: 'Среда' },
        { key: 'thu', short: 'Чт', full: 'Четверг' },
        { key: 'fri', short: 'Пт', full: 'Пятница' },
        { key: 'sat', short: 'Сб', full: 'Суббота' },
        { key: 'sun', short: 'Вс', full: 'Воскресенье' },
      ];

      const SCHEDULE_BY_DAY = {
        mon: [
          { time: '07:30–22:00', name: 'Тренажёрный зал и ЛФК', meta: '35 000 / 50 000 ₸ с тренером • ЛФК 50 000 ₸', bookingText: 'Тренажёрный зал / Персоналка / ЛФК (Понедельник)' },
          { time: 'По записи', name: 'Фитнес (групповые: Айдана, Гульнур, Анастасия, Айнагуль)', meta: '18 000 ₸ • у Гульнур — 23 000 ₸', bookingText: 'Фитнес групповые занятия (Понедельник)' },
          { time: '18:30', name: 'Сайкл (Мөлдір)', meta: 'Пн, Ср, Пт • Групповой сайкл', bookingText: 'Сайкл с Мөлдір (Пн/Ср/Пт 18:30)' },
          { time: '14:30', name: 'Стрип', meta: 'Пн, Ср, Пт • 6 занятий — 12 000 ₸', bookingText: 'Стрип (6 занятий — 12 000 ₸, Пн/Ср/Пт 14:30)' },
          { time: '16:00', name: 'Современная хореография дети (+6 лет)', meta: 'Пн, Ср, Пт • 20 000 ₸', bookingText: 'Современная хореография дети +6 лет (16:00 — 20 000 ₸)' },
          { time: '17:00', name: 'Современная хореография дети (+10 лет)', meta: 'Пн, Ср, Пт • 20 000 ₸', bookingText: 'Современная хореография дети +10 лет (17:00 — 20 000 ₸)' },
          { time: '18:00', name: 'Современная хореография дети (+3 года)', meta: 'Пн, Ср, Пт • 20 000 ₸', bookingText: 'Современная хореография дети +3 года (18:00 — 20 000 ₸)' },
          { time: '19:00', name: 'Lady Style', meta: 'Пн, Ср, Пт • 25 000 ₸', bookingText: 'Lady Style (25 000 ₸, Пн/Ср/Пт 19:00)' },
        ],
        tue: [
          { time: '07:50', name: 'Хатха-йога (утро)', meta: 'Вт, Чт, Сб • 12 занятий — 25 000 ₸', bookingText: 'Хатха-йога 07:50 (12 занятий — 25 000 ₸)' },
          { time: '08:55', name: 'Флай-йога', meta: 'Вт, Чт, Сб • 12 занятий — 25 000 ₸', bookingText: 'Флай-йога 08:55 (12 занятий — 25 000 ₸)' },
          { time: '10:00', name: 'Латиноамериканские танцы 7+ (утро)', meta: 'Вт, Чт, Сб • 16 000 ₸', bookingText: 'Латиноамериканские танцы 7+ в 10:00 (16 000 ₸)' },
          { time: '18:00', name: 'Латиноамериканские танцы 7+ (вечер)', meta: 'Вт, Чт, Сб • 16 000 ₸', bookingText: 'Латиноамериканские танцы 7+ в 18:00 (16 000 ₸)' },
          { time: '19:00', name: 'Хатха-йога (вечер)', meta: 'Вт, Чт, Сб • 12 занятий — 25 000 ₸', bookingText: 'Хатха-йога 19:00 (12 занятий — 25 000 ₸)' },
          { time: '19:30', name: 'Сайкл (Мөлдір)', meta: 'Вт, Чт, Сб • Групповой сайкл', bookingText: 'Сайкл с Мөлдір (Вт/Чт/Сб 19:30)' },
          { time: '20:00', name: 'High Heels', meta: 'Вт, Чт • 8 занятий — 20 000 ₸', bookingText: 'High Heels 20:00 (8 занятий — 20 000 ₸)' },
          { time: '20:00', name: 'Бачата', meta: 'Вт, Чт • 8 занятий — 20 000 ₸', bookingText: 'Бачата 20:00 (8 занятий — 20 000 ₸)' },
          { time: '07:30–22:00', name: 'Тренажёрный зал и ЛФК', meta: '35 000 / 50 000 ₸ с тренером', bookingText: 'Тренажёрный зал / Персоналка / ЛФК (Вторник)' },
        ],
        wed: [
          { time: '07:30–22:00', name: 'Тренажёрный зал и ЛФК', meta: '35 000 / 50 000 ₸ с тренером • ЛФК 50 000 ₸', bookingText: 'Тренажёрный зал / Персоналка / ЛФК (Среда)' },
          { time: 'По записи', name: 'Фитнес (групповые: Айдана, Гульнур, Анастасия, Айнагуль)', meta: '18 000 ₸ • у Гульнур — 23 000 ₸', bookingText: 'Фитнес групповые занятия (Среда)' },
          { time: '18:30', name: 'Сайкл (Мөлдір)', meta: 'Пн, Ср, Пт • Групповой сайкл', bookingText: 'Сайкл с Мөлдір (Пн/Ср/Пт 18:30)' },
          { time: '14:30', name: 'Стрип', meta: 'Пн, Ср, Пт • 6 занятий — 12 000 ₸', bookingText: 'Стрип (6 занятий — 12 000 ₸, Пн/Ср/Пт 14:30)' },
          { time: '16:00', name: 'Современная хореография дети (+6 лет)', meta: 'Пн, Ср, Пт • 20 000 ₸', bookingText: 'Современная хореография дети +6 лет (16:00 — 20 000 ₸)' },
          { time: '17:00', name: 'Современная хореография дети (+10 лет)', meta: 'Пн, Ср, Пт • 20 000 ₸', bookingText: 'Современная хореография дети +10 лет (17:00 — 20 000 ₸)' },
          { time: '18:00', name: 'Современная хореография дети (+3 года)', meta: 'Пн, Ср, Пт • 20 000 ₸', bookingText: 'Современная хореография дети +3 года (18:00 — 20 000 ₸)' },
          { time: '19:00', name: 'Lady Style', meta: 'Пн, Ср, Пт • 25 000 ₸', bookingText: 'Lady Style (25 000 ₸, Пн/Ср/Пт 19:00)' },
        ],
        thu: [
          { time: '07:50', name: 'Хатха-йога (утро)', meta: 'Вт, Чт, Сб • 12 занятий — 25 000 ₸', bookingText: 'Хатха-йога 07:50 (12 занятий — 25 000 ₸)' },
          { time: '08:55', name: 'Флай-йога', meta: 'Вт, Чт, Сб • 12 занятий — 25 000 ₸', bookingText: 'Флай-йога 08:55 (12 занятий — 25 000 ₸)' },
          { time: '10:00', name: 'Латиноамериканские танцы 7+ (утро)', meta: 'Вт, Чт, Сб • 16 000 ₸', bookingText: 'Латиноамериканские танцы 7+ в 10:00 (16 000 ₸)' },
          { time: '18:00', name: 'Латиноамериканские танцы 7+ (вечер)', meta: 'Вт, Чт, Сб • 16 000 ₸', bookingText: 'Латиноамериканские танцы 7+ в 18:00 (16 000 ₸)' },
          { time: '19:00', name: 'Хатха-йога (вечер)', meta: 'Вт, Чт, Сб • 12 занятий — 25 000 ₸', bookingText: 'Хатха-йога 19:00 (12 занятий — 25 000 ₸)' },
          { time: '19:30', name: 'Сайкл (Мөлдір)', meta: 'Вт, Чт, Сб • Групповой сайкл', bookingText: 'Сайкл с Мөлдір (Вт/Чт/Сб 19:30)' },
          { time: '20:00', name: 'High Heels', meta: 'Вт, Чт • 8 занятий — 20 000 ₸', bookingText: 'High Heels 20:00 (8 занятий — 20 000 ₸)' },
          { time: '20:00', name: 'Бачата', meta: 'Вт, Чт • 8 занятий — 20 000 ₸', bookingText: 'Бачата 20:00 (8 занятий — 20 000 ₸)' },
          { time: '07:30–22:00', name: 'Тренажёрный зал и ЛФК', meta: '35 000 / 50 000 ₸ с тренером', bookingText: 'Тренажёрный зал / Персоналка / ЛФК (Четверг)' },
        ],
        fri: [
          { time: '07:30–22:00', name: 'Тренажёрный зал и ЛФК', meta: '35 000 / 50 000 ₸ с тренером • ЛФК 50 000 ₸', bookingText: 'Тренажёрный зал / Персоналка / ЛФК (Пятница)' },
          { time: 'По записи', name: 'Фитнес (групповые: Айдана, Гульнур, Анастасия, Айнагуль)', meta: '18 000 ₸ • у Гульнур — 23 000 ₸', bookingText: 'Фитнес групповые занятия (Пятница)' },
          { time: '18:30', name: 'Сайкл (Мөлдір)', meta: 'Пн, Ср, Пт • Групповой сайкл', bookingText: 'Сайкл с Мөлдір (Пн/Ср/Пт 18:30)' },
          { time: '14:30', name: 'Стрип', meta: 'Пн, Ср, Пт • 6 занятий — 12 000 ₸', bookingText: 'Стрип (6 занятий — 12 000 ₸, Пн/Ср/Пт 14:30)' },
          { time: '16:00', name: 'Современная хореография дети (+6 лет)', meta: 'Пн, Ср, Пт • 20 000 ₸', bookingText: 'Современная хореография дети +6 лет (16:00 — 20 000 ₸)' },
          { time: '17:00', name: 'Современная хореография дети (+10 лет)', meta: 'Пн, Ср, Пт • 20 000 ₸', bookingText: 'Современная хореография дети +10 лет (17:00 — 20 000 ₸)' },
          { time: '18:00', name: 'Современная хореография дети (+3 года)', meta: 'Пн, Ср, Пт • 20 000 ₸', bookingText: 'Современная хореография дети +3 года (18:00 — 20 000 ₸)' },
          { time: '19:00', name: 'Lady Style', meta: 'Пн, Ср, Пт • 25 000 ₸', bookingText: 'Lady Style (25 000 ₸, Пн/Ср/Пт 19:00)' },
        ],
        sat: [
          { time: '07:50', name: 'Хатха-йога (утро)', meta: 'Вт, Чт, Сб • 12 занятий — 25 000 ₸', bookingText: 'Хатха-йога 07:50 (12 занятий — 25 000 ₸)' },
          { time: '08:55', name: 'Флай-йога', meta: 'Вт, Чт, Сб • 12 занятий — 25 000 ₸', bookingText: 'Флай-йога 08:55 (12 занятий — 25 000 ₸)' },
          { time: '10:00', name: 'Латиноамериканские танцы 7+ (утро)', meta: 'Вт, Чт, Сб • 16 000 ₸', bookingText: 'Латиноамериканские танцы 7+ в 10:00 (16 000 ₸)' },
          { time: '15:00–16:30', name: 'Латиноамериканские танцы 18+ (90 минут)', meta: 'Суббота • 20 000 ₸', bookingText: 'Латиноамериканские танцы 18+ (20 000 ₸, Сб 15:00–16:30)' },
          { time: '18:00', name: 'Латиноамериканские танцы 7+ (вечер)', meta: 'Вт, Чт, Сб • 16 000 ₸', bookingText: 'Латиноамериканские танцы 7+ в 18:00 (16 000 ₸)' },
          { time: '19:00', name: 'Хатха-йога (вечер)', meta: 'Вт, Чт, Сб • 12 занятий — 25 000 ₸', bookingText: 'Хатха-йога 19:00 (12 занятий — 25 000 ₸)' },
          { time: '19:30', name: 'Сайкл (Мөлдір)', meta: 'Вт, Чт, Сб • Групповой сайкл', bookingText: 'Сайкл с Мөлдір (Вт/Чт/Сб 19:30)' },
          { time: '07:30–22:00', name: 'Тренажёрный зал и ЛФК', meta: '35 000 / 50 000 ₸ с тренером', bookingText: 'Тренажёрный зал / Персоналка / ЛФК (Суббота)' },
        ],
        sun: [],
      };

      let currentScheduleDay = 'mon';
      let selectedTrainer = null;
      let selectedTrainerContext = 'personal';
      let activeRecipientPhone = CLUB_WHATSAPP_PHONE;
      let activeRecipientLabel = 'Клуб G-Fit (+7 777 048 05 55)';

      function normalizePhoneDigits(raw) {
        const digits = String(raw || '').replace(/\D/g, '');
        if (!digits) return CLUB_WHATSAPP_PHONE;
        if (digits.length === 11 && digits.startsWith('8')) {
          return '7' + digits.slice(1);
        }
        return digits;
      }

      function formatPhonePretty(raw) {
        const d = normalizePhoneDigits(raw);
        if (d.length === 11) {
          return `+${d[0]} ${d.slice(1, 4)} ${d.slice(4, 7)} ${d.slice(7, 9)} ${d.slice(9, 11)}`;
        }
        return `+${d}`;
      }

      function getTrainerTargetPhone(trainer) {
        const cleanPersonal = String(trainer?.phone || '').replace(/\D/g, '');
        return cleanPersonal ? normalizePhoneDigits(cleanPersonal) : CLUB_WHATSAPP_PHONE;
      }

      function isSlotOpen(slot) {
        if (!slot) return false;
        if (slot.status === 'busy') return false;
        return Number(slot.booked || 0) < Number(slot.capacity || 1);
      }

      function formatSlotBadgeText(slot) {
        const cap = Math.max(1, Number(slot.capacity || 1));
        const booked = Math.min(cap, Math.max(0, Number(slot.booked || 0)));
        const left = Math.max(0, cap - booked);
        if (!isSlotOpen(slot)) {
          return cap > 1 ? `Занято (${booked}/${cap})` : 'Занято';
        }
        return cap > 1 ? `Открыто • ${left} из ${cap} мест` : 'Открыто • 1 место';
      }

      const clubHubSection = document.getElementById('clubHubSection');
      const hubPanels = {
        trainers: document.getElementById('hub-panel-trainers'),
        prices: document.getElementById('hub-panel-prices'),
        schedule: document.getElementById('hub-panel-schedule'),
      };

      function setActiveHubTab(tabKey, shouldScroll) {
        if (!hubPanels[tabKey]) return;

        Object.entries(hubPanels).forEach(([key, panel]) => {
          const isTarget = key === tabKey;
          panel.classList.toggle('hidden', !isTarget);
          panel.classList.remove('anim-panel-reveal');
          if (isTarget) {
            void panel.offsetWidth;
            panel.classList.add('anim-panel-reveal');
          }
        });

        document.querySelectorAll('.hub-tab-btn').forEach((btn) => {
          const isCurrent = btn.getAttribute('data-hub-tab') === tabKey;
          btn.className = isCurrent
            ? 'hub-tab-btn min-h-[44px] cursor-pointer rounded-xl bg-gfit-crimson px-1.5 py-2.5 text-[11px] font-extrabold uppercase leading-tight tracking-wide text-white shadow-[0_6px_18px_rgba(225,29,72,0.4)] transition sm:rounded-2xl sm:px-2.5 sm:py-3 sm:text-sm sm:tracking-wider'
            : 'hub-tab-btn min-h-[44px] cursor-pointer rounded-xl px-1.5 py-2.5 text-[11px] font-bold uppercase leading-tight tracking-wide text-slate-400 transition hover:text-white sm:rounded-2xl sm:px-2.5 sm:py-3 sm:text-sm sm:tracking-wider';
        });

        document.querySelectorAll('.desktop-hub-btn').forEach((btn) => {
          const isCurrent = btn.getAttribute('data-hub-jump') === tabKey;
          btn.className = isCurrent
            ? 'desktop-hub-btn cursor-pointer rounded-xl bg-gfit-crimson px-3 py-2 text-xs font-extrabold uppercase tracking-wider text-white transition'
            : 'desktop-hub-btn cursor-pointer rounded-xl px-3 py-2 text-xs font-bold uppercase tracking-wider text-slate-300 transition hover:bg-white/5 hover:text-white';
        });

        document.querySelectorAll('.bottom-hub-btn').forEach((btn) => {
          const isCurrent = btn.getAttribute('data-hub-jump') === tabKey;
          btn.className = isCurrent
            ? 'bottom-hub-btn flex cursor-pointer flex-col items-center justify-center rounded-2xl bg-rose-500/15 py-1.5 text-[11px] font-extrabold text-gfit-bright transition'
            : 'bottom-hub-btn flex cursor-pointer flex-col items-center justify-center rounded-2xl py-1.5 text-[11px] font-bold text-slate-400 transition hover:text-white';
        });

        if (shouldScroll && clubHubSection) {
          clubHubSection.scrollIntoView({ behavior: 'smooth', block: 'start' });
        }
      }

      document.querySelectorAll('.hub-tab-btn').forEach((btn) => {
        btn.addEventListener('click', () => {
          setActiveHubTab(btn.getAttribute('data-hub-tab'), false);
        });
      });

      document.querySelectorAll('[data-hub-jump]').forEach((btn) => {
        btn.addEventListener('click', () => {
          setActiveHubTab(btn.getAttribute('data-hub-jump'), true);
        });
      });

      const personalTrainersGrid = document.getElementById('personalTrainersGrid');
      const groupTrainersGrid = document.getElementById('groupTrainersGrid');
      const personalCountBadge = document.getElementById('personalCountBadge');
      const groupCountBadge = document.getElementById('groupCountBadge');

      const trainerBioModal = document.getElementById('trainerBioModal');
      const trainerModalPhotoWrap = document.getElementById('trainerModalPhotoWrap');
      const trainerModalBadge = document.getElementById('trainerModalBadge');
      const trainerModalName = document.getElementById('trainerModalName');
      const trainerModalRole = document.getElementById('trainerModalRole');
      const trainerModalPriceNote = document.getElementById('trainerModalPriceNote');
      const trainerModalPhoneNote = document.getElementById('trainerModalPhoneNote');
      const trainerModalBio = document.getElementById('trainerModalBio');
      const trainerModalSlotsList = document.getElementById('trainerModalSlotsList');
      const trainerModalBookBtn = document.getElementById('trainerModalBookBtn');
      const closeTrainerModalBtn = document.getElementById('closeTrainerModalBtn');

      function buildTrainerCard(trainer, contextType, index) {
        const isGroup = contextType === 'group';
        const slots = isGroup ? trainer.groupSlots || [] : trainer.personalSlots || [];
        const directionLabel = isGroup
          ? trainer.groupFormat === 'Сайкл'
            ? 'Сайкл (групповые)'
            : 'Фитнес (групповые)'
          : 'Персональные тренировки';

        function extractDynamicPriceBadge(tr, groupMode) {
          const note = String(tr.priceNote || '');
          if (groupMode) {
            if (tr.groupFormat === 'Сайкл') {
              const mCycle = note.match(/Сайкл[^:]*:\s*([\d\s]+₸)/i);
              return mCycle ? mCycle[1].trim() : 'Сайкл';
            }
            const mFit = note.match(/Фитнес[^:]*:\s*([\d\s]+₸)/i);
            if (mFit) return mFit[1].trim();
            return tr.name === 'Гульнур' ? '23 000 ₸' : '18 000 ₸';
          } else {
            const mPers = note.match(/Персоналка[^:]*:\s*([\d\s]+₸)/i);
            if (mPers) return mPers[1].trim();
            return tr.name === 'Гульнур' ? '50 000 ₸' : '35 000 ₸';
          }
        }
        const priceBadge = extractDynamicPriceBadge(trainer, isGroup);

        const card = document.createElement('article');
        card.style.animationDelay = `${Math.min(index * 45, 360)}ms`;
        card.className =
          'anim-card-enter flex flex-col justify-between rounded-2xl border border-white/10 bg-gfit-card p-3.5 transition duration-200 hover:-translate-y-0.5 hover:border-rose-500/50 hover:shadow-[0_12px_30px_rgba(225,29,72,0.14)] sm:p-4';

        const photoHtml = trainer.photo
          ? `<img src="${trainer.photo}" alt="${trainer.name}" class="h-full w-full object-cover" />`
          : `<span class="text-xs font-black text-rose-300">${trainer.name.slice(0, 2).toUpperCase()}</span>`;

        const headerDiv = document.createElement('div');
        headerDiv.className = 'flex items-center justify-between gap-2.5';
        headerDiv.innerHTML = `
          <button type="button" class="open-bio-trigger flex min-w-0 flex-1 cursor-pointer items-center gap-3 text-left">
            <div class="trainer-slot-bg flex h-12 w-12 shrink-0 items-center justify-center overflow-hidden rounded-xl border border-white/15">
              ${photoHtml}
            </div>
            <div class="min-w-0 flex-1">
              <div class="flex items-center gap-1.5">
                <h4 class="truncate text-sm font-black text-white sm:text-base">${trainer.name}</h4>
                <span class="shrink-0 rounded-md bg-rose-500/15 px-1.5 py-0.5 text-[10px] font-extrabold text-rose-300">${priceBadge}</span>
              </div>
              <div class="mt-0.5 truncate text-xs font-medium text-slate-400">${directionLabel}</div>
            </div>
          </button>
          <button
            type="button"
            class="open-bio-trigger shrink-0 cursor-pointer rounded-xl border border-white/10 bg-gfit-elevated px-2.5 py-2 text-[11px] font-bold text-slate-300 transition hover:border-rose-500/50 hover:text-white"
          >
            Анкета
          </button>
        `;

        headerDiv.querySelectorAll('.open-bio-trigger').forEach((el) => {
          el.addEventListener('click', () => openTrainerBio(trainer, contextType));
        });

        card.appendChild(headerDiv);

        const slotsWrap = document.createElement('div');
        slotsWrap.className = 'mt-3 space-y-1.5 border-t border-white/10 pt-2.5';

        if (slots.length === 0) {
          slotsWrap.innerHTML = `<div class="text-[11px] text-slate-500">Время уточняется при записи</div>`;
        } else {
          slots.forEach((slot) => {
            const open = isSlotOpen(slot);
            const slotRow = document.createElement('button');
            slotRow.type = 'button';
            slotRow.className = open
              ? 'flex min-h-[38px] w-full cursor-pointer items-center justify-between gap-2 rounded-xl border border-emerald-500/35 bg-emerald-500/10 px-2.5 py-1.5 text-left transition duration-150 hover:border-emerald-400 hover:bg-emerald-500/20 active:scale-[0.99]'
              : 'flex min-h-[38px] w-full cursor-pointer items-center justify-between gap-2 rounded-xl border border-white/10 bg-gfit-bg/70 px-2.5 py-1.5 text-left opacity-75 transition hover:border-rose-500/40';

            slotRow.innerHTML = `
              <div class="flex min-w-0 items-center gap-1.5">
                <span class="h-2 w-2 shrink-0 rounded-full ${open ? 'bg-emerald-400 live-dot-pulse' : 'bg-rose-500'}"></span>
                <span class="text-xs font-extrabold text-white">${slot.time}</span>
                <span class="truncate text-[11px] text-slate-400">${slot.days}</span>
              </div>
              <span class="shrink-0 rounded-lg px-2 py-0.5 text-[10px] font-extrabold ${
                open ? 'bg-emerald-500/20 text-emerald-300' : 'bg-rose-500/20 text-rose-300'
              }">
                ${formatSlotBadgeText(slot)}
              </span>
            `;

            slotRow.addEventListener('click', () => {
              if (!open) {
                openTrainerBio(trainer, contextType);
                return;
              }
              const targetPhone = getTrainerTargetPhone(trainer);
              const hasPersonal = Boolean(String(trainer.phone || '').replace(/\D/g, ''));
              openBookingSheet(
                `Тренер: ${trainer.name} • ${directionLabel} (${slot.days} в ${slot.time})`,
                {
                  phone: targetPhone,
                  recipientLabel: hasPersonal
                    ? `${trainer.name} (${formatPhonePretty(targetPhone)})`
                    : `Клуб G-Fit (${formatPhonePretty(targetPhone)})`,
                },
                `${slot.days} ${slot.time}`
              );
            });

            slotsWrap.appendChild(slotRow);
          });
        }

        card.appendChild(slotsWrap);
        return card;
      }

      function renderAllTrainerSections() {
        personalTrainersGrid.innerHTML = '';
        groupTrainersGrid.innerHTML = '';

        const personalList = TRAINERS_DATA.filter((t) => t.hasPersonal);
        personalCountBadge.textContent = `${personalList.length} тренеров`;
        personalList.forEach((trainer, idx) => {
          personalTrainersGrid.appendChild(buildTrainerCard(trainer, 'personal', idx));
        });

        const groupOrderNames = ['Айдана', 'Гульнур', 'Анастасия', 'Айнагуль', 'Мөлдір'];
        const groupList = groupOrderNames
          .map((name) => TRAINERS_DATA.find((t) => t.name === name && t.groupFormat))
          .filter(Boolean);

        TRAINERS_DATA.forEach((t) => {
          if (t.groupFormat && !groupList.includes(t)) {
            groupList.push(t);
          }
        });

        groupCountBadge.textContent = `${groupList.length} тренеров`;
        groupList.forEach((trainer, idx) => {
          groupTrainersGrid.appendChild(buildTrainerCard(trainer, 'group', idx));
        });
      }

      function renderTrainerModalSlots() {
        if (!selectedTrainer) return;
        const isGroup = selectedTrainerContext === 'group';
        const slots = isGroup ? selectedTrainer.groupSlots : selectedTrainer.personalSlots;
        const directionLabel = isGroup
          ? selectedTrainer.groupFormat === 'Сайкл'
            ? 'Сайкл (групповые)'
            : 'Фитнес (групповые)'
          : 'Персональные тренировки';

        trainerModalSlotsList.innerHTML = '';

        if (!slots || slots.length === 0) {
          trainerModalSlotsList.innerHTML =
            '<p class="text-xs text-slate-400">Окошки уточняются при записи. Нажми «Записаться», чтобы выбрать время в WhatsApp.</p>';
        } else {
          slots.forEach((slot) => {
            const open = isSlotOpen(slot);
            const item = document.createElement('div');
            item.className =
              'flex flex-wrap items-center justify-between gap-2 rounded-xl border border-white/10 bg-gfit-card px-3 py-2.5';

            item.innerHTML = `
              <div>
                <div class="text-xs font-extrabold text-white">${slot.time} <span class="font-medium text-slate-400">(${slot.days})</span></div>
                <div class="mt-0.5 text-[11px] font-bold ${open ? 'text-emerald-400' : 'text-rose-400'}">
                  ${formatSlotBadgeText(slot)}
                </div>
              </div>
            `;

            const bookSlotBtn = document.createElement('button');
            bookSlotBtn.type = 'button';
            bookSlotBtn.textContent = open ? 'Записаться' : 'Занято';
            bookSlotBtn.disabled = !open;
            bookSlotBtn.className = open
              ? 'cursor-pointer rounded-xl bg-gfit-crimson px-3 py-1.5 text-xs font-extrabold text-white transition hover:bg-gfit-bright'
              : 'cursor-not-allowed rounded-xl bg-white/5 px-3 py-1.5 text-xs font-bold text-slate-500';

            if (open) {
              bookSlotBtn.addEventListener('click', () => {
                const trainerRef = selectedTrainer;
                const targetPhone = getTrainerTargetPhone(trainerRef);
                const hasPersonal = Boolean(String(trainerRef.phone || '').replace(/\D/g, ''));
                closeTrainerBio();
                openBookingSheet(
                  `Тренер: ${trainerRef.name} • ${directionLabel} (${slot.days} в ${slot.time})`,
                  {
                    phone: targetPhone,
                    recipientLabel: hasPersonal
                      ? `${trainerRef.name} (${formatPhonePretty(targetPhone)})`
                      : `Клуб G-Fit (${formatPhonePretty(targetPhone)})`,
                  },
                  `${slot.days} ${slot.time}`
                );
              });
            }

            item.appendChild(bookSlotBtn);
            trainerModalSlotsList.appendChild(item);
          });
        }
      }

      function openTrainerBio(trainer, contextType) {
        selectedTrainer = trainer;
        selectedTrainerContext = contextType || (trainer.hasPersonal ? 'personal' : 'group');

        const targetPhone = getTrainerTargetPhone(trainer);
        const hasPersonal = Boolean(String(trainer.phone || '').replace(/\D/g, ''));
        const contextBadge =
          selectedTrainerContext === 'group'
            ? trainer.groupFormat === 'Сайкл'
              ? 'Групповые • Сайкл'
              : 'Групповые • Фитнес'
            : 'Персональные тренировки';

        trainerModalBadge.textContent = `${contextBadge} • G-Fit`;
        trainerModalName.textContent = trainer.name;
        trainerModalRole.textContent = trainer.role;
        trainerModalPriceNote.textContent = trainer.priceNote;
        trainerModalPhoneNote.textContent = hasPersonal
          ? `WhatsApp тренера: ${formatPhonePretty(targetPhone)}`
          : `WhatsApp для записи: ${formatPhonePretty(targetPhone)} (общий номер клуба)`;
        trainerModalBio.textContent = trainer.bio;

        if (trainer.photo) {
          trainerModalPhotoWrap.innerHTML = `<img src="${trainer.photo}" alt="${trainer.name}" class="h-full w-full object-cover" />`;
        } else {
          trainerModalPhotoWrap.innerHTML = `
            <span class="text-xl font-black text-rose-300">${trainer.name.slice(0, 2).toUpperCase()}</span>
            <span class="mt-1 text-[10px] text-slate-400">Тренер G-Fit</span>
          `;
        }

        renderTrainerModalSlots();

        trainerBioModal.classList.remove('hidden');
        trainerBioModal.classList.add('flex');
      }

      function closeTrainerBio() {
        trainerBioModal.classList.add('hidden');
        trainerBioModal.classList.remove('flex');
      }

      closeTrainerModalBtn.addEventListener('click', closeTrainerBio);
      trainerBioModal.addEventListener('click', (e) => {
        if (e.target === trainerBioModal) closeTrainerBio();
      });

      trainerModalBookBtn.addEventListener('click', () => {
        if (!selectedTrainer) return;
        const trainerRef = selectedTrainer;
        const targetPhone = getTrainerTargetPhone(trainerRef);
        const hasPersonal = Boolean(String(trainerRef.phone || '').replace(/\D/g, ''));
        const dirText =
          selectedTrainerContext === 'group'
            ? trainerRef.groupFormat === 'Сайкл'
              ? 'Сайкл (групповые)'
              : 'Фитнес (групповые)'
            : 'Персональные тренировки';
        closeTrainerBio();
        openBookingSheet(`Тренер: ${trainerRef.name} — ${dirText}`, {
          phone: targetPhone,
          recipientLabel: hasPersonal
            ? `${trainerRef.name} (${formatPhonePretty(targetPhone)})`
            : `Клуб G-Fit (${formatPhonePretty(targetPhone)})`,
        });
      });

      const priceCardsContainer = document.getElementById('priceCardsContainer');
      const groupTeachersNotice = document.getElementById('groupTeachersNotice');

      function setPriceTab(tabKey) {
        document.querySelectorAll('.price-tab-btn').forEach((btn) => {
          const isSelected = btn.getAttribute('data-price-tab-btn') === tabKey;
          btn.className = isSelected
            ? 'price-tab-btn min-h-[42px] shrink-0 cursor-pointer whitespace-nowrap rounded-xl bg-gfit-crimson px-3.5 py-2.5 text-xs font-extrabold text-white shadow-[0_4px_14px_rgba(225,29,72,0.35)] transition sm:shrink sm:whitespace-normal sm:px-2 sm:text-sm'
            : 'price-tab-btn min-h-[42px] shrink-0 cursor-pointer whitespace-nowrap rounded-xl px-3.5 py-2.5 text-xs font-bold text-slate-400 transition hover:text-white sm:shrink sm:whitespace-normal sm:px-2 sm:text-sm';
        });

        groupTeachersNotice.classList.toggle('hidden', tabKey !== 'group');

        const items = PRICE_CATEGORIES[tabKey] || [];
        priceCardsContainer.innerHTML = '';

        items.forEach((item, idx) => {
          const card = document.createElement('article');
          card.style.animationDelay = `${Math.min(idx * 45, 320)}ms`;
          card.className =
            'anim-card-enter flex flex-col justify-between rounded-2xl border border-white/10 bg-gfit-card p-4 transition duration-200 hover:-translate-y-0.5 hover:border-rose-500/50 hover:shadow-[0_12px_30px_rgba(225,29,72,0.12)] sm:p-5';

          card.innerHTML = `
            <div>
              <div class="flex items-center justify-between gap-2">
                <span class="rounded-lg bg-rose-500/15 px-2.5 py-0.5 text-[10px] font-extrabold uppercase tracking-wider text-rose-300">
                  ${item.badge}
                </span>
                <span class="text-sm font-black text-gfit-bright sm:text-base">${item.price}</span>
              </div>
              <h3 class="mt-2.5 text-sm font-extrabold text-white sm:text-base">${item.title}</h3>
              <p class="mt-1 text-xs leading-relaxed text-slate-400">${item.note}</p>
            </div>
          `;

          const actionBtn = document.createElement('button');
          actionBtn.type = 'button';
          actionBtn.textContent = 'Записаться в WhatsApp';
          actionBtn.className =
            'mt-4 min-h-[44px] w-full cursor-pointer rounded-xl border border-rose-500/40 bg-gfit-elevated px-4 py-3 text-xs font-extrabold uppercase tracking-wider text-white transition hover:bg-gfit-crimson active:scale-[0.99]';
          actionBtn.addEventListener('click', () => {
            openBookingSheet(item.bookingText, {
              phone: CLUB_WHATSAPP_PHONE,
              recipientLabel: `Клуб G-Fit (${formatPhonePretty(CLUB_WHATSAPP_PHONE)})`,
            });
          });

          card.appendChild(actionBtn);
          priceCardsContainer.appendChild(card);
        });
      }

      document.querySelectorAll('.price-tab-btn').forEach((btn) => {
        btn.addEventListener('click', () => {
          setPriceTab(btn.getAttribute('data-price-tab-btn'));
        });
      });

      const scheduleDaysBar = document.getElementById('scheduleDaysBar');
      const scheduleCardsContainer = document.getElementById('scheduleCardsContainer');

      function renderScheduleDays() {
        scheduleDaysBar.innerHTML = '';
        DAYS_LIST.forEach((day) => {
          const isSelected = day.key === currentScheduleDay;
          const btn = document.createElement('button');
          btn.type = 'button';
          btn.textContent = day.short;
          btn.setAttribute('aria-label', day.full);
          btn.className = isSelected
            ? 'min-h-[44px] min-w-[42px] flex-1 cursor-pointer rounded-2xl bg-gfit-crimson px-2 py-2.5 text-xs font-extrabold uppercase text-white shadow-[0_4px_14px_rgba(225,29,72,0.35)] transition'
            : 'min-h-[44px] min-w-[42px] flex-1 cursor-pointer rounded-2xl border border-white/10 bg-gfit-card px-2 py-2.5 text-xs font-bold uppercase text-slate-300 transition hover:border-rose-500/50 hover:text-white';

          btn.addEventListener('click', () => {
            currentScheduleDay = day.key;
            renderScheduleDays();
            renderScheduleCards();
          });
          scheduleDaysBar.appendChild(btn);
        });
      }

      function renderScheduleCards() {
        scheduleCardsContainer.innerHTML = '';

        if (currentScheduleDay === 'sun') {
          scheduleCardsContainer.innerHTML = `
            <div class="anim-card-enter rounded-3xl border border-white/10 bg-gfit-card p-6 text-center">
              <div class="text-base font-black text-white">Воскресенье — выходной день</div>
              <p class="mt-1.5 text-xs text-slate-400 sm:text-sm">
                Клуб G-Fit работает с понедельника по субботу с 07:30 до 22:00 (Ердена 192).
              </p>
            </div>
          `;
          return;
        }

        const list = SCHEDULE_BY_DAY[currentScheduleDay] || [];
        list.forEach((lesson, idx) => {
          const row = document.createElement('div');
          row.style.animationDelay = `${Math.min(idx * 40, 320)}ms`;
          row.className =
            'anim-card-enter flex flex-col gap-3 rounded-2xl border border-white/10 bg-gfit-card p-4 transition duration-200 hover:border-rose-500/50 sm:flex-row sm:items-center sm:justify-between';

          row.innerHTML = `
            <div class="min-w-0 flex-1">
              <span class="inline-block rounded-lg bg-rose-500/15 px-2.5 py-0.5 text-[11px] font-black text-gfit-bright">
                ${lesson.time}
              </span>
              <div class="mt-1.5 text-sm font-extrabold text-white">${lesson.name}</div>
              <div class="mt-0.5 text-xs text-slate-400">${lesson.meta}</div>
            </div>
          `;

          const btn = document.createElement('button');
          btn.type = 'button';
          btn.textContent = 'Запись';
          btn.className =
            'min-h-[44px] w-full shrink-0 cursor-pointer rounded-xl border border-rose-500/45 bg-gfit-elevated px-4 py-2.5 text-xs font-extrabold uppercase tracking-wider text-white transition hover:bg-gfit-crimson active:scale-[0.98] sm:w-auto';
          btn.addEventListener('click', () => {
            openBookingSheet(lesson.bookingText, {
              phone: CLUB_WHATSAPP_PHONE,
              recipientLabel: `Клуб G-Fit (${formatPhonePretty(CLUB_WHATSAPP_PHONE)})`,
            });
          });

          row.appendChild(btn);
          scheduleCardsContainer.appendChild(row);
        });
      }

      const dumbbellWidgetBtn = document.getElementById('dumbbellWidgetBtn');
      const dumbbellWidgetIcon = document.getElementById('dumbbellWidgetIcon');
      const dumbbellCounter = document.getElementById('dumbbellCounter');
      const dumbbellHint = document.getElementById('dumbbellHint');
      const dumbbellPopBadge = document.getElementById('dumbbellPopBadge');
      const dumbbellResetBtn = document.getElementById('dumbbellResetBtn');

      let repsCount = 0;
      const motivationHints = [
        'Отличное начало! Разогрев пошёл.',
        'Темп супер — женский зал G-Fit ждёт тебя!',
        'Красный драйв включён на максимум!',
        'Серия выполнена — выбирай тренера или направление ниже!',
      ];

      dumbbellWidgetBtn.addEventListener('click', () => {
        repsCount += 1;
        dumbbellCounter.textContent = String(repsCount);

        const idx = Math.min(Math.floor((repsCount - 1) / 3), motivationHints.length - 1);
        dumbbellHint.textContent = motivationHints[idx];

        dumbbellWidgetIcon.classList.remove('dumbbell-lift-anim');
        void dumbbellWidgetIcon.offsetWidth;
        dumbbellWidgetIcon.classList.add('dumbbell-lift-anim');

        dumbbellPopBadge.classList.remove('hidden', 'float-badge-anim');
        void dumbbellPopBadge.offsetWidth;
        dumbbellPopBadge.classList.add('float-badge-anim');
      });

      dumbbellResetBtn.addEventListener('click', () => {
        repsCount = 0;
        dumbbellCounter.textContent = '0';
        dumbbellHint.textContent = 'Нажимай на гантель — разомнись перед выбором тренировки';
        dumbbellPopBadge.classList.add('hidden');
      });

      const whatsappBookingModal = document.getElementById('whatsappBookingModal');
      const closeBookingModalBtn = document.getElementById('closeBookingModalBtn');
      const bookingServiceSelect = document.getElementById('bookingServiceSelect');
      const bookingNameInput = document.getElementById('bookingNameInput');
      const bookingTimeInput = document.getElementById('bookingTimeInput');
      const whatsappRecipientLabel = document.getElementById('whatsappRecipientLabel');
      const whatsappMessagePreview = document.getElementById('whatsappMessagePreview');
      const whatsappBookingForm = document.getElementById('whatsappBookingForm');
      const copyWhatsappTextBtn = document.getElementById('copyWhatsappTextBtn');
      const copyFeedbackText = document.getElementById('copyFeedbackText');

      function buildAllBookingOptions() {
        const list = [
          {
            label: 'Пробная тренировка / Консультация в G-Fit',
            phone: CLUB_WHATSAPP_PHONE,
            recipientLabel: `Клуб G-Fit (${formatPhonePretty(CLUB_WHATSAPP_PHONE)})`,
          },
        ];

        TRAINERS_DATA.forEach((tr) => {
          const targetPhone = getTrainerTargetPhone(tr);
          const hasPersonal = Boolean(String(tr.phone || '').replace(/\D/g, ''));
          if (tr.hasPersonal) {
            list.push({
              label: `Тренер: ${tr.name} — Персональные тренировки`,
              phone: targetPhone,
              recipientLabel: hasPersonal
                ? `${tr.name} (${formatPhonePretty(targetPhone)})`
                : `Клуб G-Fit (${formatPhonePretty(targetPhone)})`,
            });
          }
          if (tr.groupFormat) {
            list.push({
              label: `Тренер: ${tr.name} — ${tr.groupFormat} (групповые)`,
              phone: targetPhone,
              recipientLabel: hasPersonal
                ? `${tr.name} (${formatPhonePretty(targetPhone)})`
                : `Клуб G-Fit (${formatPhonePretty(targetPhone)})`,
            });
          }
        });

        const clubServiceLabels = [
          'Абонемент с тренером 12 занятий (35 000 ₸ / 50 000 ₸ у Гульнур)',
          'Фитнес групповые занятия (18 000 ₸ / 23 000 ₸ у Гульнур)',
          'Сайкл — групповая тренировка (тренер Мөлдір)',
          'ЛФК с инструктором 12 занятий (50 000 ₸)',
          'Абонемент без тренера 6 занятий (9 000 ₸)',
          'Абонемент без тренера 12 занятий (17 000 ₸)',
          'Камасутра + Фитнес (12 занятий — 25 000 ₸, Пн/Ср/Пт)',
          'High Heels (8 занятий — 20 000 ₸, Вт/Чт 20:00)',
          'Бачата (8 занятий — 20 000 ₸, Вт/Чт 20:00)',
          'Стрип (6 занятий — 12 000 ₸, Пн/Ср/Пт 14:30)',
          'Современная хореография дети (20 000 ₸, Пн/Ср/Пт)',
          'Хатха-йога (12 занятий — 25 000 ₸, Вт/Чт/Сб 07:50 или 19:00)',
          'Флай-йога (12 занятий — 25 000 ₸, Вт/Чт/Сб 08:55)',
          'Латиноамериканские танцы 7+ (16 000 ₸, Вт/Чт/Сб 10:00 или 18:00)',
          'Латиноамериканские танцы 18+ (20 000 ₸, Сб 15:00–16:30, 90 мин)',
          'Lady Style (25 000 ₸, Пн/Ср/Пт 19:00)',
          'Безлимит на 30 дней (20 000 ₸)',
          'Безлимит на 90 дней (50 000 ₸)',
          'Безлимит на 180 дней (90 000 ₸)',
          'Безлимит на 360 дней (150 000 ₸)',
          'Разовое занятие без тренера (2 000 ₸)',
          'Разовое занятие с тренером (4 000 ₸)',
        ];

        clubServiceLabels.forEach((lbl) => {
          list.push({
            label: lbl,
            phone: CLUB_WHATSAPP_PHONE,
            recipientLabel: `Клуб G-Fit (${formatPhonePretty(CLUB_WHATSAPP_PHONE)})`,
          });
        });

        return list;
      }

      function fillBookingSelect(preselectedText, customRecipient) {
        const options = buildAllBookingOptions();
        bookingServiceSelect.innerHTML = '';

        let matched = false;
        options.forEach((item) => {
          const opt = document.createElement('option');
          opt.value = item.label;
          opt.textContent = item.label;
          opt.dataset.phone = item.phone;
          opt.dataset.recipientLabel = item.recipientLabel;
          if (item.label === preselectedText) {
            opt.selected = true;
            matched = true;
            activeRecipientPhone = customRecipient?.phone || item.phone;
            activeRecipientLabel = customRecipient?.recipientLabel || item.recipientLabel;
          }
          bookingServiceSelect.appendChild(opt);
        });

        if (preselectedText && !matched) {
          const extraOpt = document.createElement('option');
          extraOpt.value = preselectedText;
          extraOpt.textContent = preselectedText;
          extraOpt.selected = true;
          extraOpt.dataset.phone = customRecipient?.phone || CLUB_WHATSAPP_PHONE;
          extraOpt.dataset.recipientLabel =
            customRecipient?.recipientLabel || `Клуб G-Fit (${formatPhonePretty(CLUB_WHATSAPP_PHONE)})`;
          bookingServiceSelect.insertBefore(extraOpt, bookingServiceSelect.firstChild);

          activeRecipientPhone = extraOpt.dataset.phone;
          activeRecipientLabel = extraOpt.dataset.recipientLabel;
        }
      }

      function syncRecipientFromSelect() {
        const selectedOpt = bookingServiceSelect.options[bookingServiceSelect.selectedIndex];
        if (!selectedOpt) return;
        activeRecipientPhone = selectedOpt.dataset.phone || CLUB_WHATSAPP_PHONE;
        activeRecipientLabel =
          selectedOpt.dataset.recipientLabel || `Клуб G-Fit (${formatPhonePretty(CLUB_WHATSAPP_PHONE)})`;
      }

      function generateWhatsappMessage() {
        const service = bookingServiceSelect.value;
        const clientName = bookingNameInput.value.trim();
        const preferredTime = bookingTimeInput.value.trim();

        const lines = [
          'Здравствуйте! Хочу записаться в женский фитнес-клуб G-Fit (Ердена 192).',
          `Выбрано: ${service}`,
        ];
        if (clientName) lines.push(`Имя: ${clientName}`);
        if (preferredTime) lines.push(`Удобное время: ${preferredTime}`);

        return lines.join('\n');
      }

      function refreshWhatsappPreview() {
        whatsappRecipientLabel.textContent = activeRecipientLabel;
        whatsappMessagePreview.textContent = generateWhatsappMessage();
        copyFeedbackText.textContent = '';
      }

      function openBookingSheet(itemText, customRecipient, prefilledTime) {
        fillBookingSelect(itemText || 'Пробная тренировка / Консультация в G-Fit', customRecipient);
        if (prefilledTime) {
          bookingTimeInput.value = prefilledTime;
        }
        refreshWhatsappPreview();
        whatsappBookingModal.classList.remove('hidden');
        whatsappBookingModal.classList.add('flex');
      }

      function closeBookingSheet() {
        whatsappBookingModal.classList.add('hidden');
        whatsappBookingModal.classList.remove('flex');
      }

      document.querySelectorAll('[data-open-booking]').forEach((btn) => {
        btn.addEventListener('click', () => {
          openBookingSheet(btn.getAttribute('data-booking-item'));
        });
      });

      closeBookingModalBtn.addEventListener('click', closeBookingSheet);
      whatsappBookingModal.addEventListener('click', (e) => {
        if (e.target === whatsappBookingModal) closeBookingSheet();
      });

      bookingServiceSelect.addEventListener('change', () => {
        syncRecipientFromSelect();
        refreshWhatsappPreview();
      });
      bookingNameInput.addEventListener('input', refreshWhatsappPreview);
      bookingTimeInput.addEventListener('input', refreshWhatsappPreview);

      copyWhatsappTextBtn.addEventListener('click', () => {
        const text = generateWhatsappMessage();
        const helper = document.createElement('textarea');
        helper.value = text;
        helper.setAttribute('readonly', '');
        helper.style.position = 'absolute';
        helper.style.left = '-9999px';
        document.body.appendChild(helper);
        helper.select();
        try {
          document.execCommand('copy');
          copyFeedbackText.textContent = 'Текст скопирован.';
        } catch (err) {
          copyFeedbackText.textContent = 'Не удалось скопировать.';
        }
        document.body.removeChild(helper);
      });

      whatsappBookingForm.addEventListener('submit', (e) => {
        e.preventDefault();
        const message = generateWhatsappMessage();
        const cleanPhone = normalizePhoneDigits(activeRecipientPhone);
        const whatsappUrl = `https://wa.me/${cleanPhone}?text=${encodeURIComponent(message)}`;
        window.open(whatsappUrl, '_blank', 'noopener,noreferrer');
      });

      document.addEventListener('keydown', (e) => {
        if (e.key === 'Escape') {
          closeTrainerBio();
          closeBookingSheet();
        }
      });

      // Синхронизация с панелью администратора в реальном времени (если обе открыты в одном браузере)
      window.addEventListener('storage', (event) => {
        if (event.key === SHARED_STATE_KEY) {
          TRAINERS_DATA = readSharedTrainers();
          renderAllTrainerSections();
          if (selectedTrainer && !trainerBioModal.classList.contains('hidden')) {
            const refreshed = TRAINERS_DATA.find((t) => t.id === selectedTrainer.id);
            if (refreshed) {
              selectedTrainer = refreshed;
              renderTrainerModalSlots();
            }
          }
        }
      });

      renderAllTrainerSections();
      setPriceTab('gym');
      renderScheduleDays();
      renderScheduleCards();
      setActiveHubTab('prices', false);
      syncTrainersFromGoogleSheets();
    })();
  </script>
</body>
</html>
