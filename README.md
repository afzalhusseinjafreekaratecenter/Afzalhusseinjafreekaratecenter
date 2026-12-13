```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>AFZAL HUSSAIN JAFRI KARATE CENTER — Dojo Portal &amp; Enrollment</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link
    href="https://fonts.googleapis.com/css2?family=Chakra+Petch:ital,wght@0,600;0,700;1,700&family=Inter:wght@400;500;600;700;800&display=swap"
    rel="stylesheet"
  />
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            display: ['"Chakra Petch"', 'sans-serif'],
            sans: ['"Inter"', 'sans-serif'],
          },
          colors: {
            spacebg: '#050814',
            royal: '#1a56db',
            electric: '#258cff',
            goldlight: '#ffd24c',
            golddeep: '#ff9d1c',
          },
        },
      },
    };
  </script>
  <style>
    /* =========================================================================
       DARK FUTURISTIC BANNER THEME (#050814, #1a56db, #258cff, #ffd24c, #ff9d1c)
       Zero <img> tags, zero portraits, zero logos/emblems, zero <a> links.
       ========================================================================= */
    :root {
      --bg-space: #050814;
      --royal-blue: #1a56db;
      --electric-blue: #258cff;
      --gold-light: #ffd24c;
      --gold-deep: #ff9d1c;
    }

    body {
      font-family: 'Inter', sans-serif;
      background-color: var(--bg-space);
      color: #f8fafc;
      overflow-x: hidden;
    }

    .futuristic-banner-bg {
      background-color: #050814;
      background-image:
        radial-gradient(circle at 14% 12%, rgba(37, 140, 255, 0.24) 0%, transparent 42%),
        radial-gradient(circle at 86% 14%, rgba(255, 157, 28, 0.22) 0%, transparent 42%),
        radial-gradient(circle at 50% 48%, rgba(26, 86, 219, 0.18) 0%, transparent 60%),
        radial-gradient(circle at 80% 85%, rgba(255, 210, 76, 0.14) 0%, transparent 45%),
        radial-gradient(circle at 18% 84%, rgba(37, 140, 255, 0.16) 0%, transparent 45%),
        linear-gradient(180deg, #050814 0%, #081126 52%, #050814 100%);
    }

    .futuristic-grid {
      background-image:
        linear-gradient(to right, rgba(37, 140, 255, 0.06) 1px, transparent 1px),
        linear-gradient(to bottom, rgba(26, 86, 219, 0.06) 1px, transparent 1px),
        repeating-linear-gradient(
          0deg,
          rgba(255, 255, 255, 0.015) 0px,
          rgba(255, 255, 255, 0.015) 1px,
          transparent 1px,
          transparent 4px
        );
      background-size: 40px 40px, 40px 40px, 100% 4px;
    }

    .banner-card {
      background: linear-gradient(155deg, rgba(11, 21, 46, 0.94) 0%, rgba(5, 8, 20, 0.98) 100%);
      border: 1px solid rgba(37, 140, 255, 0.38);
      box-shadow:
        0 0 0 1px rgba(255, 210, 76, 0.12) inset,
        0 18px 40px -14px rgba(0, 0, 0, 0.9),
        0 0 26px rgba(26, 86, 219, 0.18);
    }

    .banner-header-bar {
      background: linear-gradient(90deg, rgba(26, 86, 219, 0.3), rgba(37, 140, 255, 0.18), rgba(255, 157, 28, 0.25));
      border-top: 1px solid rgba(37, 140, 255, 0.45);
      border-bottom: 1px solid rgba(255, 210, 76, 0.45);
    }

    .gold-title {
      background: linear-gradient(180deg, #ffffff 0%, #ffd24c 48%, #ff9d1c 100%);
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
      filter: drop-shadow(0 2px 10px rgba(255, 157, 28, 0.22));
    }

    .electric-title {
      background: linear-gradient(180deg, #e0f2fe 0%, #258cff 58%, #1a56db 100%);
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
    }

    .page-switch-btn.is-active-page {
      background: linear-gradient(90deg, rgba(255, 157, 28, 0.28), rgba(26, 86, 219, 0.38));
      border-color: #ffd24c;
      color: #ffd24c;
      box-shadow: 0 0 18px rgba(255, 210, 76, 0.22);
    }

    .visitor-field {
      background-color: rgba(5, 8, 20, 0.92);
      border: 1px solid rgba(37, 140, 255, 0.42);
      color: #f8fafc;
      transition: border-color 0.2s ease, box-shadow 0.2s ease, background-color 0.2s ease;
    }

    .visitor-field::placeholder {
      color: rgba(148, 163, 184, 0.65);
    }

    .visitor-field:focus {
      outline: none;
      border-color: #ffd24c;
      background-color: rgba(11, 21, 46, 0.98);
      box-shadow: 0 0 0 3px rgba(255, 210, 76, 0.22);
    }

    .locked-club-text {
      user-select: none;
    }

    @media print {
      body,
      .futuristic-banner-bg {
        background: #ffffff !important;
        color: #0f172a !important;
      }
      .futuristic-grid,
      .no-print,
      header[role="banner"],
      footer {
        display: none !important;
      }
      .banner-card,
      .banner-header-bar {
        background: #ffffff !important;
        color: #0f172a !important;
        border-color: #334155 !important;
        box-shadow: none !important;
      }
      .gold-title,
      .electric-title {
        background: none !important;
        color: #0f172a !important;
        filter: none !important;
      }
      .visitor-field {
        background: #f8fafc !important;
        color: #0f172a !important;
        border: 1px solid #64748b !important;
        box-shadow: none !important;
      }
      .text-slate-200,
      .text-slate-300,
      .text-slate-400,
      .text-sky-200,
      .text-sky-300,
      .text-amber-200,
      .text-amber-300,
      .text-amber-400 {
        color: #0f172a !important;
      }
      #printableSummaryCard {
        display: block !important;
        break-inside: avoid;
      }
    }
  </style>
</head>
<body class="futuristic-banner-bg min-h-screen flex flex-col">
  <!-- Decorative Futuristic Frame & Grid (Zero <img> tags, zero portraits, zero logos) -->
  <div class="futuristic-grid pointer-events-none fixed inset-0 z-0" aria-hidden="true"></div>
  <div
    class="pointer-events-none fixed inset-2 sm:inset-4 rounded-2xl border border-[#258cff]/20 z-0"
    style="box-shadow: 0 0 28px rgba(26, 86, 219, 0.14) inset, 0 0 0 1px rgba(255, 210, 76, 0.12) inset;"
    aria-hidden="true"
  ></div>

  <!-- =========================================================================
       TOP HEADER & TWO-PAGE SWITCH BAR (BUTTONS ONLY — ZERO <a> TAGS)
       ========================================================================= -->
  <header
    role="banner"
    class="sticky top-0 z-40 backdrop-blur-md bg-[#050814]/92 border-b border-[#258cff]/35 shadow-xl shadow-black/75 locked-club-text"
  >
    <div class="max-w-7xl mx-auto px-3 sm:px-6 lg:px-8 py-3">
      <div class="flex flex-col lg:flex-row lg:items-center lg:justify-between gap-3">
        <div class="flex items-center justify-between gap-3">
          <button
            type="button"
            data-switch-page="1"
            class="switch-page-trigger text-left min-w-0 group cursor-pointer"
          >
            <p class="font-display text-xs sm:text-base font-bold uppercase tracking-wider text-white group-hover:text-[#ffd24c] transition truncate">
              AFZAL HUSSAIN JAFRI KARATE CENTER
            </p>
            <p class="text-[11px] text-sky-300 font-medium truncate">
              Under Supervision Of PKF &amp; JKA • Ashir Sagheer • Timings: 6 TO 8 PM
            </p>
          </button>

          <span
            id="topPageIndicator"
            class="lg:hidden shrink-0 px-2.5 py-1 rounded-lg text-[11px] font-display font-bold uppercase tracking-wider bg-[#ff9d1c]/15 text-[#ffd24c] border border-[#ffd24c]/45"
          >
            Page 1
          </span>
        </div>

        <nav aria-label="Three-Page Navigation" class="flex flex-wrap items-center gap-2">
          <button
            type="button"
            data-switch-page="1"
            id="navPage1Btn"
            class="page-switch-btn switch-page-trigger is-active-page rounded-xl border border-[#258cff]/45 bg-[#0b152e]/90 hover:border-[#ffd24c]/70 px-3.5 py-2 text-xs font-display font-bold uppercase tracking-wider text-sky-100 transition cursor-pointer"
          >
            Page 1: Dojo &amp; Registration
          </button>

          <button
            type="button"
            data-switch-page="2"
            id="navPage2Btn"
            class="page-switch-btn switch-page-trigger rounded-xl border border-[#ffd24c]/55 bg-[#ff9d1c]/15 hover:bg-[#ff9d1c]/25 px-3.5 py-2 text-xs font-display font-bold uppercase tracking-wider text-[#ffd24c] transition cursor-pointer"
          >
            Page 2: Players Diary
          </button>

          <button
            type="button"
            data-switch-page="3"
            id="navPage3Btn"
            class="page-switch-btn switch-page-trigger rounded-xl border border-[#258cff]/55 bg-[#1a56db]/20 hover:bg-[#1a56db]/35 px-3.5 py-2 text-xs font-display font-bold uppercase tracking-wider text-sky-200 transition cursor-pointer"
          >
            Page 3: Saved Slips
          </button>

          <button
            type="button"
            id="headerPrintBtn"
            class="no-print rounded-xl bg-gradient-to-r from-[#1a56db] to-[#258cff] hover:from-[#258cff] hover:to-[#38bdf8] px-3.5 py-2 text-xs font-display font-bold uppercase tracking-wider text-white shadow-md shadow-[#1a56db]/30 transition cursor-pointer"
          >
            Print / Save
          </button>
        </nav>
      </div>
    </div>
  </header>

  <!-- =========================================================================
       MAIN CONTAINER (PAGE 1: PUBLIC DOJO | PAGE 2 & PAGE 3: PASSKEY 13579)
       ========================================================================= -->
  <main class="relative z-10 flex-1 max-w-7xl w-full mx-auto px-3 sm:px-6 lg:px-8 py-6 sm:py-9 space-y-8">
    <!-- =======================================================================
         PAGE 1 (OPEN / PUBLIC DOJO PAGE)
         ======================================================================= -->
    <div id="page1Container" class="space-y-8">
      <!-- 1. LOCKED BANNER HERO, LEADERSHIP & OFFICIALS, TIMINGS & CONTACT -->
      <section aria-labelledby="page1-main-heading" class="banner-card rounded-2xl p-5 sm:p-8 lg:p-10 locked-club-text">
        <div class="text-center max-w-4xl mx-auto">
          <div class="inline-flex flex-wrap items-center justify-center gap-2 px-4 py-1.5 rounded-full bg-[#1a56db]/25 border border-[#258cff]/50 text-sky-200 text-xs sm:text-sm font-semibold mb-4">
            <span>Under Supervision Of PKF &amp; JKA</span>
            <span class="text-[#ffd24c]">•</span>
            <span>Timings: 6 TO 8 PM</span>
          </div>

          <h1 id="page1-main-heading" class="font-display text-3xl sm:text-5xl lg:text-6xl font-bold uppercase tracking-wide gold-title leading-tight">
            AFZAL HUSSAIN JAFRI KARATE CENTER
          </h1>

          <p class="mt-3 font-display text-sm sm:text-lg font-bold uppercase tracking-wider text-[#258cff]">
            Ashir Sagheer • Grand Master Afzal Hussain Jafri
          </p>

          <p class="mt-3 text-xs sm:text-base text-slate-200 leading-relaxed max-w-3xl mx-auto">
            Dedicated Shotokan Karate, self-defense, gymnastics, and stamina conditioning at Shahbaz Sharif Sports Complex Near Rawalpindi Cricket Stadium Double Road Rawalpindi.
          </p>

          <div class="mt-6 flex flex-wrap items-center justify-center gap-3 no-print">
            <button
              type="button"
              id="jumpToFormBtn"
              class="rounded-xl bg-gradient-to-r from-[#ffd24c] to-[#ff9d1c] hover:brightness-105 text-[#050814] font-display font-bold text-xs sm:text-sm uppercase tracking-wider px-6 py-3 shadow-lg shadow-[#ff9d1c]/25 transition cursor-pointer"
            >
              Registration Form
            </button>
            <button
              type="button"
              data-switch-page="2"
              class="switch-page-trigger rounded-xl border border-[#ffd24c]/55 bg-[#ff9d1c]/15 hover:bg-[#ff9d1c]/25 text-[#ffd24c] font-display font-bold text-xs sm:text-sm uppercase tracking-wider px-5 py-3 transition cursor-pointer"
            >
              Open Page 2: Players Diary
            </button>
            <button
              type="button"
              data-switch-page="3"
              class="switch-page-trigger rounded-xl border border-[#258cff]/55 bg-[#1a56db]/25 hover:bg-[#1a56db]/40 text-sky-100 font-display font-bold text-xs sm:text-sm uppercase tracking-wider px-5 py-3 transition cursor-pointer"
            >
              Open Page 3: Saved Slips
            </button>
          </div>
        </div>

        <!-- Locked Leadership & Officials (Names & Titles Only — Zero Portraits) -->
        <div class="mt-8 pt-7 border-t border-[#258cff]/25">
          <div class="text-center mb-5">
            <span class="inline-block banner-header-bar rounded-lg px-4 py-1 font-display text-xs font-bold uppercase tracking-widest text-[#ffd24c]">
              Leadership &amp; Officials
            </span>
          </div>
          <div id="officialsCardsGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-5 gap-4"></div>
        </div>

        <!-- Locked Timings, Phone & Address Strip -->
        <div class="mt-8 pt-6 border-t border-[#258cff]/25 grid grid-cols-1 md:grid-cols-3 gap-4">
          <div class="rounded-xl bg-[#050814]/90 border border-[#ffd24c]/45 p-4 flex items-center gap-3.5">
            <div class="w-12 h-12 shrink-0 rounded-xl bg-[#ff9d1c]/15 border border-[#ffd24c]/50 flex items-center justify-center font-display text-xs font-bold text-[#ffd24c]">
              6-8 PM
            </div>
            <div>
              <p class="text-[11px] uppercase tracking-wider text-slate-400 font-semibold">Club Timings</p>
              <p class="font-display text-lg font-bold text-[#ffd24c]">6 TO 8 PM</p>
            </div>
          </div>

          <div class="rounded-xl bg-[#050814]/90 border border-[#258cff]/50 p-4 flex items-center gap-3.5">
            <div class="w-12 h-12 shrink-0 rounded-xl bg-[#1a56db]/25 border border-[#258cff]/50 flex items-center justify-center font-display text-xs font-bold text-sky-300">
              PHONE
            </div>
            <div>
              <p class="text-[11px] uppercase tracking-wider text-slate-400 font-semibold">Contact Number</p>
              <p class="font-display text-lg font-bold text-sky-300">0315 50 70 537</p>
            </div>
          </div>

          <div class="rounded-xl bg-[#050814]/90 border border-[#258cff]/50 p-4 flex items-center gap-3.5">
            <div class="w-12 h-12 shrink-0 rounded-xl bg-[#1a56db]/25 border border-[#258cff]/50 flex items-center justify-center font-display text-xs font-bold text-sky-300">
              ADDR
            </div>
            <div>
              <p class="text-[11px] uppercase tracking-wider text-slate-400 font-semibold">Dojo Address</p>
              <p class="text-xs sm:text-sm font-semibold text-slate-100 leading-snug">
                Shahbaz Sharif Sports Complex Near Rawalpindi Cricket Stadium Double Road Rawalpindi
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- 2. WHY SHOULD YOU JOIN US & WHAT DO WE OFFER -->
      <section aria-labelledby="join-offer-heading" class="grid grid-cols-1 lg:grid-cols-2 gap-6 locked-club-text">
        <div class="banner-card rounded-2xl p-5 sm:p-7 border-[#ffd24c]/45">
          <div class="banner-header-bar rounded-lg px-4 py-1.5 mb-4 inline-block">
            <h2 id="join-offer-heading" class="font-display text-base sm:text-xl font-bold uppercase tracking-wider text-[#ffd24c]">
              Why Should You Join Us
            </h2>
          </div>
          <ul class="list-disc pl-5 space-y-2.5 text-xs sm:text-sm text-slate-200 leading-relaxed">
            <li>Guided under PKF &amp; JKA supervision with Grand Master Afzal Hussain Jafri and Ashir Sagheer.</li>
            <li>Cultivates discipline, self-control, focus, humility, and respect for instructors and senior colour belt holders.</li>
            <li>Builds physical resilience, coordination, agility, and practical self-defense readiness.</li>
            <li>Consistent evening training (6 TO 8 PM) at Shahbaz Sharif Sports Complex Near Rawalpindi Cricket Stadium Double Road Rawalpindi.</li>
          </ul>
        </div>

        <div class="banner-card rounded-2xl p-5 sm:p-7 border-[#258cff]/50">
          <div class="banner-header-bar rounded-lg px-4 py-1.5 mb-4 inline-block">
            <h2 class="font-display text-base sm:text-xl font-bold uppercase tracking-wider text-sky-300">
              What Do We Offer
            </h2>
          </div>
          <ul class="list-disc pl-5 space-y-2.5 text-xs sm:text-sm text-slate-200 leading-relaxed">
            <li><span class="font-bold text-white">Karate:</span> Core stances, blocks, punches, kicks, kata forms, and controlled kumite practice.</li>
            <li><span class="font-bold text-white">Self Defense:</span> Practical awareness, balance control, and defensive movement fundamentals.</li>
            <li><span class="font-bold text-white">Gymnastics:</span> Flexibility, mobility, balance, and athletic body control.</li>
            <li><span class="font-bold text-white">Stamina Building:</span> Progressive endurance conditioning, speed drills, and sustained energy training.</li>
          </ul>
        </div>
      </section>

      <!-- 3. WHAT IS KARATE, WHAT IS KATA, WHAT IS KUMITE -->
      <section aria-labelledby="disciplines-heading" class="space-y-4 locked-club-text">
        <div class="banner-card rounded-2xl p-5 sm:p-6 text-center">
          <h2 id="disciplines-heading" class="font-display text-xl sm:text-3xl font-bold uppercase tracking-wider electric-title">
            What Is Karate, What Is Kata &amp; What Is Kumite
          </h2>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
          <article class="banner-card rounded-2xl p-5 sm:p-6 border-[#ffd24c]/45">
            <span class="inline-block px-3 py-1 rounded-lg bg-[#ff9d1c]/15 border border-[#ffd24c]/45 font-display text-xs font-bold uppercase tracking-wider text-[#ffd24c] mb-3">
              Martial Art
            </span>
            <h3 class="font-display text-lg sm:text-xl font-bold uppercase text-white mb-2">
              What Is Karate
            </h3>
            <p class="text-xs sm:text-sm text-slate-200 leading-relaxed">
              Karate is a martial art centered on coordinated strikes, blocks, kicks, and stances combined with mental discipline, self-restraint, courtesy, and strength of character.
            </p>
          </article>

          <article class="banner-card rounded-2xl p-5 sm:p-6 border-[#258cff]/50">
            <span class="inline-block px-3 py-1 rounded-lg bg-[#1a56db]/25 border border-[#258cff]/50 font-display text-xs font-bold uppercase tracking-wider text-sky-300 mb-3">
              Defined Forms
            </span>
            <h3 class="font-display text-lg sm:text-xl font-bold uppercase text-white mb-2">
              What Is Kata
            </h3>
            <p class="text-xs sm:text-sm text-slate-200 leading-relaxed">
              Kata is a structured sequence of stances, blocks, strikes, and turns performed in a set pattern to train alignment, breathing rhythm, concentration, and technical accuracy.
            </p>
          </article>

          <article class="banner-card rounded-2xl p-5 sm:p-6 border-[#ffd24c]/45">
            <span class="inline-block px-3 py-1 rounded-lg bg-[#ff9d1c]/15 border border-[#ffd24c]/45 font-display text-xs font-bold uppercase tracking-wider text-[#ffd24c] mb-3">
              Sparring Practice
            </span>
            <h3 class="font-display text-lg sm:text-xl font-bold uppercase text-white mb-2">
              What Is Kumite
            </h3>
            <p class="text-xs sm:text-sm text-slate-200 leading-relaxed">
              Kumite is controlled sparring training where students apply defensive and offensive techniques safely with proper distance, timing, restraint, and respect under supervision.
            </p>
          </article>
        </div>
      </section>

      <!-- 4. VISITOR-ONLY REGISTRATION FORM + LOCKED TERMS, OATH & CONTACT -->
      <section id="visitorRegistrationSection" aria-labelledby="form-section-heading" class="banner-card rounded-2xl p-5 sm:p-8 lg:p-10 space-y-7">
        <!-- Locked Club Form Header -->
        <div class="locked-club-text pb-6 border-b border-[#258cff]/25">
          <div class="grid grid-cols-1 sm:grid-cols-3 items-center gap-4 mb-5">
            <div class="rounded-xl bg-[#050814]/90 border border-[#ffd24c]/45 px-4 py-3 text-center">
              <p class="font-display text-sm sm:text-base font-bold text-[#ffd24c]">Grand Master Afzal Hussain Jafri</p>
              <p class="text-xs text-sky-200 mt-0.5">Chairman JKA</p>
            </div>

            <div class="flex flex-col items-center text-center rounded-xl bg-[#050814]/90 border border-[#258cff]/45 px-4 py-3">
              <span class="font-display text-xs sm:text-sm font-bold text-[#ffd24c] uppercase tracking-wider">AFZAL HUSSAIN JAFRI KARATE CENTER</span>
              <span class="text-[11px] font-bold text-sky-300 mt-1 uppercase tracking-wider">Under Supervision Of PKF &amp; JKA</span>
            </div>

            <div class="rounded-xl bg-[#050814]/90 border border-[#258cff]/45 px-4 py-3 text-center">
              <p class="font-display text-sm sm:text-base font-bold text-sky-300">Ashir Sagheer</p>
              <p class="text-xs text-[#ffd24c] mt-0.5">Club Instructor</p>
            </div>
          </div>

          <div class="text-center">
            <div class="inline-block banner-header-bar rounded-lg px-5 py-2 mb-2">
              <h2 id="form-section-heading" class="font-display text-xl sm:text-3xl font-bold uppercase tracking-wider text-[#ffd24c]">
                STUDENT REGISTRATION &amp; ENROLLMENT FORM
              </h2>
            </div>
            <p class="text-xs text-sky-200 mt-1">
              Timings: 6 TO 8 PM • Phone: 0315 50 70 537 • Address: Shahbaz Sharif Sports Complex Near Rawalpindi Cricket Stadium Double Road Rawalpindi
            </p>
          </div>
        </div>

        <!-- Visitor-Only Editable Inputs -->
        <form id="visitorRegistrationForm" class="space-y-6" autocomplete="off" novalidate>
          <!-- 1. Student Information & Passport Photo Note (Zero Images / Zero File Upload Tags) -->
          <div class="rounded-2xl bg-[#050814]/85 border border-[#258cff]/35 p-4 sm:p-6">
            <div class="flex flex-col lg:flex-row gap-6 items-start">
              <div class="w-full lg:flex-1 space-y-4">
                <div class="banner-header-bar rounded-lg px-4 py-1.5 inline-block locked-club-text">
                  <h3 class="font-display text-sm sm:text-base font-bold uppercase tracking-wider text-[#ffd24c]">
                    1. Student Information
                  </h3>
                </div>

                <div>
                  <label for="regFullName" class="block text-xs sm:text-sm font-semibold text-sky-200 mb-1.5">
                    Full Name <span class="text-[#ffd24c]">*</span>
                  </label>
                  <input
                    type="text"
                    id="regFullName"
                    name="regFullName"
                    required
                    placeholder="Enter student full name"
                    class="visitor-field w-full rounded-xl px-4 py-2.5 text-sm sm:text-base"
                  />
                </div>

                <div>
                  <label for="regGender" class="block text-xs sm:text-sm font-semibold text-sky-200 mb-1.5">
                    Gender <span class="text-[#ffd24c]">*</span>
                  </label>
                  <select
                    id="regGender"
                    name="regGender"
                    required
                    class="visitor-field w-full rounded-xl px-4 py-2.5 text-sm sm:text-base"
                  >
                    <option value="">Select Gender</option>
                    <option value="Male">Male</option>
                    <option value="Female">Female</option>
                    <option value="Other">Other</option>
                  </select>
                </div>
              </div>

              <!-- Passport-Size Photo Note Box (Text & Checkbox Only — Zero Images) -->
              <div class="w-full lg:w-72 rounded-xl border border-dashed border-[#258cff]/60 bg-[#0b152e]/90 p-4 space-y-3 shrink-0">
                <p class="font-display text-xs font-bold uppercase tracking-wider text-[#ffd24c] locked-club-text">
                  Passport-Size Photo Note
                </p>
                <p class="text-[11px] text-slate-300 leading-snug locked-club-text">
                  Passport-size photograph to be attached with printed enrollment record at the dojo.
                </p>
                <label class="flex items-start gap-2.5 cursor-pointer">
                  <input
                    type="checkbox"
                    id="regPhotoNoteCheck"
                    name="regPhotoNoteCheck"
                    class="mt-0.5 h-4 w-4 shrink-0 rounded border-[#258cff] bg-[#050814] text-[#ffd24c] focus:ring-[#ffd24c]"
                  />
                  <span class="text-xs text-slate-200 leading-snug">
                    Passport-size photo note confirmed
                  </span>
                </label>
                <div>
                  <label for="regPhotoNoteText" class="block text-[11px] font-semibold text-sky-200 mb-1">
                    Photo Note
                  </label>
                  <input
                    type="text"
                    id="regPhotoNoteText"
                    name="regPhotoNoteText"
                    placeholder="e.g. Ready for printed slip"
                    class="visitor-field w-full rounded-lg px-3 py-2 text-xs"
                  />
                </div>
              </div>
            </div>
          </div>

          <!-- 2. Personal Information -->
          <div class="rounded-2xl bg-[#050814]/85 border border-[#258cff]/35 p-4 sm:p-6">
            <div class="banner-header-bar rounded-lg px-4 py-1.5 mb-4 inline-block locked-club-text">
              <h3 class="font-display text-sm sm:text-base font-bold uppercase tracking-wider text-[#ffd24c]">
                2. Personal Information
              </h3>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
              <div>
                <label for="regDob" class="block text-xs sm:text-sm font-semibold text-sky-200 mb-1.5">
                  Date of Birth <span class="text-[#ffd24c]">*</span>
                </label>
                <input
                  type="date"
                  id="regDob"
                  name="regDob"
                  required
                  class="visitor-field w-full rounded-xl px-4 py-2.5 text-sm sm:text-base"
                />
              </div>

              <div>
                <label for="regGradeSchool" class="block text-xs sm:text-sm font-semibold text-sky-200 mb-1.5">
                  Current Academic Grade / School <span class="text-[#ffd24c]">*</span>
                </label>
                <input
                  type="text"
                  id="regGradeSchool"
                  name="regGradeSchool"
                  required
                  placeholder="Grade / School Name"
                  class="visitor-field w-full rounded-xl px-4 py-2.5 text-sm sm:text-base"
                />
              </div>

              <div>
                <label for="regCnic" class="block text-xs sm:text-sm font-semibold text-sky-200 mb-1.5">
                  B-Form / CNIC Number <span class="text-[#ffd24c]">*</span>
                </label>
                <input
                  type="text"
                  id="regCnic"
                  name="regCnic"
                  required
                  placeholder="e.g. 37405-1234567-1"
                  class="visitor-field w-full rounded-xl px-4 py-2.5 text-sm sm:text-base"
                />
              </div>
            </div>
          </div>

          <!-- 3. Emergency & Contact Details -->
          <div class="rounded-2xl bg-[#050814]/85 border border-[#258cff]/35 p-4 sm:p-6">
            <div class="banner-header-bar rounded-lg px-4 py-1.5 mb-4 inline-block locked-club-text">
              <h3 class="font-display text-sm sm:text-base font-bold uppercase tracking-wider text-[#ffd24c]">
                3. Emergency &amp; Contact Details
              </h3>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-2 gap-5">
              <div class="space-y-4">
                <div>
                  <label for="regGuardianName" class="block text-xs sm:text-sm font-semibold text-sky-200 mb-1.5">
                    Parent / Guardian Name <span class="text-[#ffd24c]">*</span>
                  </label>
                  <input
                    type="text"
                    id="regGuardianName"
                    name="regGuardianName"
                    required
                    placeholder="Enter parent or guardian name"
                    class="visitor-field w-full rounded-xl px-4 py-2.5 text-sm sm:text-base"
                  />
                </div>

                <div>
                  <label for="regRelationship" class="block text-xs sm:text-sm font-semibold text-sky-200 mb-1.5">
                    Relationship <span class="text-[#ffd24c]">*</span>
                  </label>
                  <input
                    type="text"
                    id="regRelationship"
                    name="regRelationship"
                    required
                    placeholder="e.g. Father / Mother / Guardian"
                    class="visitor-field w-full rounded-xl px-4 py-2.5 text-sm sm:text-base"
                  />
                </div>

                <div>
                  <label for="regEmergencyStudentName" class="block text-xs sm:text-sm font-semibold text-sky-200 mb-1.5">
                    Student Name <span class="text-[#ffd24c]">*</span>
                  </label>
                  <input
                    type="text"
                    id="regEmergencyStudentName"
                    name="regEmergencyStudentName"
                    required
                    placeholder="Enter student name"
                    class="visitor-field w-full rounded-xl px-4 py-2.5 text-sm sm:text-base"
                  />
                </div>

                <div>
                  <label for="regAddress" class="block text-xs sm:text-sm font-semibold text-sky-200 mb-1.5">
                    Address <span class="text-[#ffd24c]">*</span>
                  </label>
                  <input
                    type="text"
                    id="regAddress"
                    name="regAddress"
                    required
                    placeholder="Enter residential address"
                    class="visitor-field w-full rounded-xl px-4 py-2.5 text-sm sm:text-base"
                  />
                </div>
              </div>

              <div class="space-y-4">
                <div>
                  <label for="regPhone1" class="block text-xs sm:text-sm font-semibold text-sky-200 mb-1.5">
                    Phone 1 <span class="text-[#ffd24c]">*</span>
                  </label>
                  <input
                    type="tel"
                    id="regPhone1"
                    name="regPhone1"
                    required
                    placeholder="03XX-XXXXXXX"
                    class="visitor-field w-full rounded-xl px-4 py-2.5 text-sm sm:text-base"
                  />
                </div>

                <div>
                  <label for="regPhone2" class="block text-xs sm:text-sm font-semibold text-sky-200 mb-1.5">
                    Phone 2
                  </label>
                  <input
                    type="tel"
                    id="regPhone2"
                    name="regPhone2"
                    placeholder="03XX-XXXXXXX"
                    class="visitor-field w-full rounded-xl px-4 py-2.5 text-sm sm:text-base"
                  />
                </div>

                <div>
                  <label for="regPhone3" class="block text-xs sm:text-sm font-semibold text-sky-200 mb-1.5">
                    Phone 3
                  </label>
                  <input
                    type="tel"
                    id="regPhone3"
                    name="regPhone3"
                    placeholder="03XX-XXXXXXX"
                    class="visitor-field w-full rounded-xl px-4 py-2.5 text-sm sm:text-base"
                  />
                </div>
              </div>
            </div>
          </div>

          <!-- 4. Locked Terms & Conditions + 5. Locked Oath + Visitor Agreement & Date -->
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
            <div class="rounded-2xl bg-[#050814]/90 border border-[#ffd24c]/40 p-5 sm:p-6 locked-club-text">
              <div class="banner-header-bar rounded-lg px-4 py-1.5 mb-4 inline-block">
                <h3 class="font-display text-sm sm:text-base font-bold uppercase tracking-wider text-[#ffd24c]">
                  4. Terms &amp; Conditions
                </h3>
              </div>
              <ul class="list-disc pl-5 space-y-2 text-xs sm:text-sm text-slate-200 leading-relaxed">
                <li>Misuse of the Art is strictly prohibited.</li>
                <li>Students are to obey the coach and pay due respect to senior colour belt holders.</li>
                <li>Coach reserves the right to punish or cancel the membership of ill-mannered students.</li>
                <li>Students are not allowed to teach non-members or open a club without permission of the chief.</li>
                <li>All fees are to be paid in advance and are non-refundable.</li>
                <li>
                  Club will not be liable for any injury or physical disability in the following conditions: Practice of Karate before or after club timings or outside the Dojo.
                </li>
              </ul>
            </div>

            <div class="rounded-2xl bg-[#050814]/90 border border-[#258cff]/45 p-5 sm:p-6 flex flex-col justify-between gap-5">
              <div class="locked-club-text">
                <div class="banner-header-bar rounded-lg px-4 py-1.5 mb-4 inline-block">
                  <h3 class="font-display text-sm sm:text-base font-bold uppercase tracking-wider text-[#ffd24c]">
                    5. Oath
                  </h3>
                </div>
                <p class="text-xs sm:text-sm text-slate-200 leading-relaxed">
                  In the Name of ALLAH Almighty (The Compassionate), I hereby confirm that I am in full agreement with the above mentioned Terms &amp; Conditions of the Dojo (club), and I will agree by all existing rules and regulations, and rules which may come into force from time to time. I am not a member of any political / religious group and I will never participate in activities harmful to the Dojo (club), or against the spirit of these Arts.
                </p>
              </div>

              <div class="space-y-4 pt-3 border-t border-[#258cff]/25">
                <label class="flex items-start gap-2.5 cursor-pointer">
                  <input
                    type="checkbox"
                    id="regAgreeBox"
                    name="regAgreeBox"
                    required
                    class="mt-1 h-4 w-4 shrink-0 rounded border-[#258cff] bg-[#050814] text-[#ffd24c] focus:ring-[#ffd24c]"
                  />
                  <span class="text-xs sm:text-sm text-sky-100 font-medium">
                    I agree to the Terms &amp; Conditions and Oath of the Dojo. <span class="text-[#ffd24c]">*</span>
                  </span>
                </label>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                  <div>
                    <label for="regDate" class="block text-xs font-semibold text-sky-200 mb-1">
                      Date <span class="text-[#ffd24c]">*</span>
                    </label>
                    <input
                      type="date"
                      id="regDate"
                      name="regDate"
                      required
                      class="visitor-field w-full rounded-xl px-3.5 py-2 text-xs sm:text-sm"
                    />
                  </div>

                  <div class="rounded-xl bg-[#0b152e]/85 border border-[#ffd24c]/35 px-3.5 py-2 locked-club-text">
                    <p class="text-[11px] font-bold uppercase tracking-wider text-[#ffd24c]">
                      Instructor Signature
                    </p>
                    <div class="h-7 border-b border-dashed border-sky-300/50 flex items-end pb-0.5">
                      <span class="text-[10px] text-slate-400">Ashir Sagheer</span>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>

          <!-- Feedback Banner -->
          <div
            id="visitorFormFeedback"
            role="status"
            aria-live="polite"
            class="hidden rounded-xl border px-4 py-3 text-xs sm:text-sm font-medium"
          ></div>

          <!-- Action Buttons: Generate Slip, Copy Summary, Print / Save, Clear Entries -->
          <div class="no-print flex flex-wrap items-center justify-center sm:justify-end gap-3 pt-2">
            <button
              type="submit"
              id="generateSlipBtn"
              class="rounded-xl bg-gradient-to-r from-[#ffd24c] to-[#ff9d1c] hover:brightness-105 text-[#050814] font-display font-bold text-xs sm:text-sm uppercase tracking-wider px-5 py-3 shadow-lg shadow-[#ff9d1c]/25 transition cursor-pointer"
            >
              Generate Slip
            </button>

            <button
              type="button"
              id="copySummaryBtn"
              class="rounded-xl bg-gradient-to-r from-[#1a56db] to-[#258cff] hover:brightness-110 text-white font-display font-bold text-xs sm:text-sm uppercase tracking-wider px-5 py-3 shadow-md transition cursor-pointer"
            >
              Copy Summary
            </button>

            <button
              type="button"
              id="printFormBtn"
              class="rounded-xl border border-[#258cff]/60 bg-[#0b152e]/90 hover:bg-[#1a56db]/35 text-sky-100 font-display font-bold text-xs sm:text-sm uppercase tracking-wider px-5 py-3 transition cursor-pointer"
            >
              Print / Save
            </button>

            <button
              type="button"
              id="clearEntriesBtn"
              class="rounded-xl border border-slate-500/70 bg-[#0b152e]/90 hover:bg-slate-800 text-slate-200 font-display font-bold text-xs sm:text-sm uppercase tracking-wider px-5 py-3 transition cursor-pointer"
            >
              Clear Entries
            </button>
          </div>
        </form>

        <!-- Generated Slip / Summary Card -->
        <div id="printableSummaryCard" class="hidden rounded-2xl bg-[#050814]/95 border-2 border-[#ffd24c]/65 p-5 sm:p-7 space-y-4">
          <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 pb-4 border-b border-[#258cff]/30">
            <div>
              <span class="inline-block px-3 py-0.5 rounded-full text-[11px] font-bold uppercase tracking-wider bg-emerald-500/20 text-emerald-300 border border-emerald-400/40 mb-1">
                Registration Slip Generated &amp; Saved to Page 3
              </span>
              <h3 class="font-display text-lg sm:text-2xl font-bold uppercase text-[#ffd24c]">
                Student Enrollment Slip
              </h3>
            </div>
            <span id="generatedSlipId" class="font-display text-xs sm:text-sm font-bold text-sky-300"></span>
          </div>
          <div id="generatedSlipGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-3 text-xs sm:text-sm"></div>
        </div>
      </section>

      <!-- Test-Website Dispatch Status & Log for Dojo Number 0315 50 70 537 -->
      <section
        id="dojoSlipStorageSection"
        aria-labelledby="dojo-storage-heading"
        class="banner-card rounded-2xl p-5 sm:p-6 border border-[#258cff]/45 space-y-4"
      >
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
          <div class="locked-club-text">
            <h2 id="dojo-storage-heading" class="font-display text-base sm:text-lg font-bold uppercase tracking-wider text-[#ffd24c]">
              Test-Website Dispatch Status &amp; Saved Slips (0315 50 70 537)
            </h2>
            <p id="dojoStorageStatusText" class="text-xs sm:text-sm text-slate-200 mt-1">
              Test-website dispatch target: <span class="font-semibold text-sky-300">0315 50 70 537</span>. In this standalone browser test page, generating a slip logs a local test-website dispatch record and saves the slip to persistent browser storage for Page 3; real external SMS/WhatsApp delivery requires a backend server or messaging API integration.
            </p>
          </div>
          <button
            type="button"
            data-switch-page="3"
            class="switch-page-trigger no-print shrink-0 rounded-xl border border-[#ffd24c]/55 bg-[#ff9d1c]/15 hover:bg-[#ff9d1c]/25 px-4 py-2.5 text-xs font-display font-bold uppercase tracking-wider text-[#ffd24c] transition cursor-pointer"
          >
            Open Page 3 Saved Slips
          </button>
        </div>

        <div class="rounded-xl bg-[#050814]/90 border border-[#258cff]/30 p-4 space-y-2">
          <p class="font-display text-xs font-bold uppercase tracking-wider text-sky-300">
            Test Dispatch Log (Target: 0315 50 70 537)
          </p>
          <div id="testDispatchLogList" class="space-y-1.5 text-xs text-slate-300">
            <p class="text-slate-400">No test dispatch recorded yet in this session.</p>
          </div>
        </div>
      </section>
    </div>

    <!-- =======================================================================
         SHARED PASSKEY GATE FOR PAGE 2 & PAGE 3 (PASSKEY: 13579 — NO HINT)
         ======================================================================= -->
    <section
      id="sharedProtectedGateSection"
      aria-labelledby="shared-gate-heading"
      class="hidden banner-card rounded-2xl p-6 sm:p-10 max-w-2xl mx-auto border-2 border-[#ffd24c]/55"
    >
      <div class="text-center mb-6">
        <span class="inline-block px-3.5 py-1 rounded-full text-[11px] font-display font-bold uppercase tracking-wider bg-rose-500/20 text-rose-200 border border-rose-400/50 mb-3">
          Protected Page Locked
        </span>
        <h1 id="shared-gate-heading" class="font-display text-2xl sm:text-4xl font-bold uppercase gold-title">
          Passkey Verification Required
        </h1>
        <p id="sharedGateTargetLabel" class="mt-2 text-xs sm:text-sm text-sky-200 font-semibold">
          Enter the passkey to unlock this protected page.
        </p>
      </div>

      <form id="sharedPasskeyForm" class="space-y-4" autocomplete="off">
        <div>
          <label for="sharedPasskeyInput" class="block text-xs sm:text-sm font-semibold text-sky-200 mb-1.5">
            Passkey
          </label>
          <input
            type="password"
            id="sharedPasskeyInput"
            name="sharedPasskeyInput"
            inputmode="numeric"
            autocomplete="off"
            required
            placeholder="Enter passkey"
            class="visitor-field w-full rounded-xl px-4 py-3 text-sm sm:text-base"
          />
        </div>

        <div
          id="sharedGateFeedback"
          role="alert"
          aria-live="polite"
          class="hidden rounded-xl border px-4 py-3 text-xs sm:text-sm font-medium"
        ></div>

        <div class="flex flex-wrap items-center justify-between gap-3 pt-1">
          <button
            type="button"
            data-switch-page="1"
            class="switch-page-trigger rounded-xl border border-slate-500/70 bg-[#0b152e]/90 hover:bg-slate-800 text-slate-200 font-display font-bold text-xs uppercase tracking-wider px-4 py-3 transition cursor-pointer"
          >
            Back to Page 1
          </button>

          <button
            type="submit"
            id="unlockProtectedPagesBtn"
            class="rounded-xl bg-gradient-to-r from-[#ffd24c] to-[#ff9d1c] hover:brightness-105 text-[#050814] font-display font-bold text-xs sm:text-sm uppercase tracking-wider px-6 py-3 shadow-lg shadow-[#ff9d1c]/25 transition cursor-pointer"
          >
            Unlock Protected Page
          </button>
        </div>
      </form>

      <p class="mt-6 pt-4 border-t border-[#258cff]/25 text-[11px] text-slate-400 leading-relaxed">
        Client-Side Security Note: Passkey checks and browser storage run locally in the client browser rather than on a server, so client-side passkeys are not server-enforced.
      </p>
    </section>

    <!-- =======================================================================
         PAGE 2 (PROTECTED PLAYERS DIARY — NAME:, RANK:, CONTACT:, ADDRESS:)
         ======================================================================= -->
    <div id="page2Container" class="hidden space-y-6">
      <section id="page2DiarySection" aria-labelledby="page2-heading" class="banner-card rounded-2xl p-5 sm:p-8 border-2 border-[#ffd24c]/55 space-y-6">
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 pb-4 border-b border-[#258cff]/30">
          <div>
            <span class="inline-block px-3 py-1 rounded-full text-[11px] font-display font-bold uppercase tracking-wider bg-emerald-500/20 text-emerald-200 border border-emerald-400/50 mb-1.5">
              Unlocked • Players Diary
            </span>
            <h1 id="page2-heading" class="font-display text-xl sm:text-3xl font-bold uppercase gold-title">
              Page 2: Players Diary
            </h1>
            <p class="text-xs sm:text-sm text-slate-300 mt-1">
              Dojo Diary Record • AFZAL HUSSAIN JAFRI KARATE CENTER • Ashir Sagheer • Timings: 6 TO 8 PM
            </p>
          </div>

          <div class="no-print flex flex-wrap items-center gap-2">
            <button
              type="button"
              id="addPage2DiaryEntryBtn"
              class="rounded-xl bg-gradient-to-r from-[#ffd24c] to-[#ff9d1c] hover:brightness-105 text-[#050814] font-display font-bold text-xs uppercase tracking-wider px-4 py-2.5 shadow transition cursor-pointer"
            >
              Add Diary Entry
            </button>
            <button
              type="button"
              id="savePage2DiaryBtn"
              class="rounded-xl bg-gradient-to-r from-[#1a56db] to-[#258cff] hover:brightness-110 text-white font-display font-bold text-xs uppercase tracking-wider px-4 py-2.5 shadow transition cursor-pointer"
            >
              Save Diary
            </button>
            <button
              type="button"
              id="resetPage2DiarySampleBtn"
              class="rounded-xl border border-[#ffd24c]/60 bg-[#ff9d1c]/15 hover:bg-[#ff9d1c]/25 text-[#ffd24c] font-display font-bold text-xs uppercase tracking-wider px-4 py-2.5 transition cursor-pointer"
            >
              Reset Sample Entries
            </button>
            <button
              type="button"
              class="lock-protected-pages-btn rounded-xl bg-gradient-to-r from-[#ffd24c] to-[#ff9d1c] hover:brightness-105 text-[#050814] font-display font-bold text-xs uppercase tracking-wider px-4 py-2.5 shadow transition cursor-pointer"
            >
              Lock Page
            </button>
            <button
              type="button"
              data-switch-page="3"
              class="switch-page-trigger rounded-xl border border-[#258cff]/60 bg-[#1a56db]/25 hover:bg-[#1a56db]/40 text-sky-200 font-display font-bold text-xs uppercase tracking-wider px-4 py-2.5 transition cursor-pointer"
            >
              Page 3: Saved Slips
            </button>
            <button
              type="button"
              data-switch-page="1"
              class="switch-page-trigger rounded-xl border border-slate-500/70 bg-[#0b152e]/90 hover:bg-slate-800 text-slate-200 font-display font-bold text-xs uppercase tracking-wider px-4 py-2.5 transition cursor-pointer"
            >
              Page 1: Dojo &amp; Registration
            </button>
          </div>
        </div>

        <div
          id="page2DiaryStatus"
          role="status"
          aria-live="polite"
          class="hidden rounded-xl border px-4 py-2.5 text-xs sm:text-sm font-medium"
        ></div>

        <!-- Clean Diary Entries Format (Name:, Rank:, Contact:, Address:) -->
        <div id="page2DiaryEntriesContainer" class="space-y-5"></div>

        <p class="pt-3 border-t border-[#258cff]/25 text-[11px] text-slate-400 leading-relaxed">
          Client-Side Storage &amp; Security Note: Diary entries are saved locally in browser storage (localStorage) on this device, and passkey verification runs in the client browser rather than on a server, so client-side passkeys are not server-enforced.
        </p>
      </section>
    </div>

    <!-- =======================================================================
         PAGE 3 (PROTECTED SAVED REGISTRATION SLIPS ARCHIVE — 0315 50 70 537)
         ======================================================================= -->
    <div id="page3Container" class="hidden space-y-6">
      <section aria-labelledby="page3-heading" class="banner-card rounded-2xl p-5 sm:p-8 border-2 border-[#ffd24c]/55 space-y-6">
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 pb-4 border-b border-[#258cff]/30">
          <div>
            <span class="inline-block px-3 py-1 rounded-full text-[11px] font-display font-bold uppercase tracking-wider bg-emerald-500/20 text-emerald-200 border border-emerald-400/50 mb-1.5">
              Unlocked • Saved Registration Slips Archive
            </span>
            <h1 id="page3-heading" class="font-display text-xl sm:text-3xl font-bold uppercase gold-title">
              Page 3: Saved Registration Slips
            </h1>
            <p class="text-xs sm:text-sm text-slate-300 mt-1">
              Dojo Phone: <span class="font-semibold text-sky-300">0315 50 70 537</span> • Automatically stores slips generated on Page 1 in persistent browser storage.
            </p>
          </div>

          <div class="no-print flex flex-wrap items-center gap-2">
            <button
              type="button"
              id="copySelectedSlipBtn"
              class="rounded-xl bg-gradient-to-r from-[#1a56db] to-[#258cff] hover:brightness-110 text-white font-display font-bold text-xs uppercase tracking-wider px-4 py-2.5 shadow transition cursor-pointer"
            >
              Copy Slip
            </button>
            <button
              type="button"
              id="printSelectedSlipBtn"
              class="rounded-xl border border-[#258cff]/60 bg-[#0b152e]/90 hover:bg-[#1a56db]/35 text-sky-100 font-display font-bold text-xs uppercase tracking-wider px-4 py-2.5 transition cursor-pointer"
            >
              Print Slip
            </button>
            <button
              type="button"
              id="deleteSelectedSlipBtn"
              class="rounded-xl border border-amber-400/60 bg-amber-950/45 hover:bg-amber-900/65 text-amber-200 font-display font-bold text-xs uppercase tracking-wider px-4 py-2.5 transition cursor-pointer"
            >
              Delete Slip
            </button>
            <button
              type="button"
              id="clearSavedSlipsLogBtn"
              class="rounded-xl border border-rose-400/60 bg-rose-950/50 hover:bg-rose-900/70 text-rose-200 font-display font-bold text-xs uppercase tracking-wider px-4 py-2.5 transition cursor-pointer"
            >
              Clear All Slips
            </button>
            <button
              type="button"
              class="lock-protected-pages-btn rounded-xl bg-gradient-to-r from-[#ffd24c] to-[#ff9d1c] hover:brightness-105 text-[#050814] font-display font-bold text-xs uppercase tracking-wider px-4 py-2.5 shadow transition cursor-pointer"
            >
              Lock Page
            </button>
            <button
              type="button"
              data-switch-page="2"
              class="switch-page-trigger rounded-xl border border-[#258cff]/60 bg-[#1a56db]/25 hover:bg-[#1a56db]/40 text-sky-200 font-display font-bold text-xs uppercase tracking-wider px-4 py-2.5 transition cursor-pointer"
            >
              Page 2: Players Diary
            </button>
            <button
              type="button"
              data-switch-page="1"
              class="switch-page-trigger rounded-xl border border-slate-500/70 bg-[#0b152e]/90 hover:bg-slate-800 text-slate-200 font-display font-bold text-xs uppercase tracking-wider px-4 py-2.5 transition cursor-pointer"
            >
              Page 1: Dojo &amp; Registration
            </button>
          </div>
        </div>

        <div
          id="page3SlipStatus"
          role="status"
          aria-live="polite"
          class="hidden rounded-xl border px-4 py-2.5 text-xs sm:text-sm font-medium"
        ></div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">
          <!-- Saved Slips List -->
          <div class="lg:col-span-5 rounded-2xl bg-[#050814]/90 border border-[#258cff]/35 p-4 sm:p-5 space-y-3">
            <div class="flex items-center justify-between gap-2">
              <h2 class="font-display text-sm sm:text-base font-bold uppercase tracking-wider text-[#ffd24c]">
                Saved Slips (0315 50 70 537)
              </h2>
              <span id="page3SlipCountBadge" class="px-2.5 py-0.5 rounded-full text-[11px] font-bold bg-[#1a56db]/25 text-sky-200 border border-[#258cff]/45">
                0 Saved
              </span>
            </div>
            <div id="page3SavedSlipsList" class="space-y-2.5">
              <div class="rounded-xl bg-[#0b152e]/70 border border-[#258cff]/25 p-4 text-xs text-slate-400">
                No saved registration slips yet. Generate a slip on Page 1 to save it here automatically.
              </div>
            </div>
          </div>

          <!-- Selected Slip Detail Card -->
          <div class="lg:col-span-7 rounded-2xl bg-[#050814]/90 border border-[#ffd24c]/45 p-4 sm:p-6 space-y-4">
            <div class="flex flex-wrap items-center justify-between gap-2 pb-3 border-b border-[#258cff]/25">
              <div>
                <h2 class="font-display text-sm sm:text-base font-bold uppercase tracking-wider text-[#ffd24c]">
                  Selected Registration Slip Details
                </h2>
                <p id="page3SelectedSlipMeta" class="text-xs text-sky-300 mt-0.5">
                  Dojo Phone: 0315 50 70 537
                </p>
              </div>
              <span id="page3SelectedSlipCode" class="font-display text-xs font-bold text-[#ffd24c]">
                None Selected
              </span>
            </div>

            <div id="page3SelectedSlipFields" class="grid grid-cols-1 sm:grid-cols-2 gap-3 text-xs sm:text-sm">
              <div class="rounded-xl bg-[#0b152e]/80 border border-[#258cff]/25 p-4 text-slate-400 sm:col-span-2">
                No slip selected yet.
              </div>
            </div>

            <pre
              id="page3SelectedSlipPreview"
              class="rounded-xl bg-[#0b152e]/95 border border-[#258cff]/30 p-4 text-xs text-slate-200 whitespace-pre-wrap break-words font-sans"
            >No slip text available.</pre>
          </div>
        </div>

        <p class="pt-3 border-t border-[#258cff]/25 text-[11px] text-slate-400 leading-relaxed">
          Client-Side Storage &amp; Security Note: Saved slips are stored locally in browser storage (localStorage) on this device and passkey checks run in the client browser rather than on a server, so client-side passkeys are not server-enforced.
        </p>
      </section>
    </div>
  </main>

  <!-- =========================================================================
       LOCKED FOOTER (ZERO <a> TAGS, ZERO URLS, ZERO IMAGES)
       ========================================================================= -->
  <footer class="relative z-10 border-t border-[#258cff]/30 bg-[#050814]/95 py-6 px-4 text-center locked-club-text">
    <p class="font-display text-xs sm:text-sm font-bold uppercase tracking-wider text-[#ffd24c]">
      AFZAL HUSSAIN JAFRI KARATE CENTER • Under Supervision Of PKF &amp; JKA
    </p>
    <p class="text-xs text-slate-300 mt-1">
      Ashir Sagheer • Timings: 6 TO 8 PM • Phone: 0315 50 70 537
    </p>
    <p class="text-[11px] text-slate-400 mt-1">
      Shahbaz Sharif Sports Complex Near Rawalpindi Cricket Stadium Double Road Rawalpindi
    </p>
  </footer>

  <!-- =========================================================================
       APPLICATION SCRIPT (THREE-PAGE SWITCHING, SLIPS ON PAGE 2, PLAYERS ON PAGE 3, PASSKEY 13579)
       ========================================================================= -->
  <script>
    (function () {
      'use strict';

      var REQUIRED_PASSKEY = '13579';
      var DOJO_PHONE = '0315 50 70 537';
      var SAVED_SLIPS_STORAGE_KEY = 'ahjkc_saved_registration_slips_v2';
      var PLAYERS_DIARY_STORAGE_KEY = 'ahjkc_players_diary_v3';
      var DISPATCH_LOG_STORAGE_KEY = 'ahjkc_test_dispatch_log_v2';

      var OFFICIALS = [
        { name: 'Grand Master Afzal Hussain Jafri', role: 'Chairman JKA' },
        { name: 'Ashir Sagheer', role: 'Club Instructor' },
        { name: 'Muhammad Jahangir', role: 'Chairman PKF' },
        { name: 'Naseem Qureshi', role: 'Chief Referee PKF' },
        { name: 'Andleep Sandhu', role: 'Sec. General PKF' }
      ];

      function escapeHtml(str) {
        return String(str)
          .replace(/&/g, '&amp;')
          .replace(/</g, '&lt;')
          .replace(/>/g, '&gt;')
          .replace(/"/g, '&quot;');
      }

      // Render Officials (Names & Titles Only — Zero Portraits, No "chief instructor" phrase)
      var officialsGrid = document.getElementById('officialsCardsGrid');
      if (officialsGrid) {
        OFFICIALS.forEach(function (item, idx) {
          var card = document.createElement('div');
          var borderClass = idx % 2 === 0 ? 'border-[#ffd24c]/45' : 'border-[#258cff]/50';
          var roleClass = idx % 2 === 0 ? 'text-[#ffd24c]' : 'text-sky-300';
          card.className = 'rounded-xl bg-[#050814]/90 border ' + borderClass + ' p-4 text-center';
          card.innerHTML =
            '<p class="font-display text-sm sm:text-base font-bold text-white leading-snug">' +
            escapeHtml(item.name) +
            '</p>' +
            '<p class="text-xs font-semibold ' +
            roleClass +
            ' mt-1">' +
            escapeHtml(item.role) +
            '</p>';
          officialsGrid.appendChild(card);
        });
      }

      // Three-Page Navigation & Shared Protected Gate (Page 2 = Saved Slips, Page 3 = Players Directory)
      var page1Container = document.getElementById('page1Container');
      var page2Container = document.getElementById('page2Container');
      var page3Container = document.getElementById('page3Container');
      var sharedProtectedGateSection = document.getElementById('sharedProtectedGateSection');
      var sharedGateTargetLabel = document.getElementById('sharedGateTargetLabel');
      var navPage1Btn = document.getElementById('navPage1Btn');
      var navPage2Btn = document.getElementById('navPage2Btn');
      var navPage3Btn = document.getElementById('navPage3Btn');
      var topPageIndicator = document.getElementById('topPageIndicator');

      var activePage = '1';
      var isProtectedUnlocked = false;

      function syncPageVisibility() {
        var isPage1 = activePage === '1';
        var isPage2 = activePage === '2';
        var isPage3 = activePage === '3';
        var needsGate = (isPage2 || isPage3) && !isProtectedUnlocked;

        if (page1Container) page1Container.classList.toggle('hidden', !isPage1);
        if (sharedProtectedGateSection) sharedProtectedGateSection.classList.toggle('hidden', !needsGate);
        if (page2Container) page2Container.classList.toggle('hidden', !(isPage2 && isProtectedUnlocked));
        if (page3Container) page3Container.classList.toggle('hidden', !(isPage3 && isProtectedUnlocked));

        if (navPage1Btn) navPage1Btn.classList.toggle('is-active-page', isPage1);
        if (navPage2Btn) navPage2Btn.classList.toggle('is-active-page', isPage2);
        if (navPage3Btn) navPage3Btn.classList.toggle('is-active-page', isPage3);
        if (topPageIndicator) topPageIndicator.textContent = 'Page ' + activePage;

        if (needsGate && sharedGateTargetLabel) {
          sharedGateTargetLabel.textContent = isPage2
            ? 'Enter the passkey to unlock Page 2 (Players Diary).'
            : 'Enter the passkey to unlock Page 3 (Saved Registration Slips).';
        }
      }

      function switchToPage(pageNumber) {
        var target = String(pageNumber);
        if (target !== '1' && target !== '2' && target !== '3') target = '1';
        activePage = target;
        syncPageVisibility();
        window.scrollTo({ top: 0, behavior: 'smooth' });
      }

      document.querySelectorAll('.switch-page-trigger').forEach(function (btn) {
        btn.addEventListener('click', function () {
          switchToPage(btn.getAttribute('data-switch-page'));
        });
      });

      var jumpToFormBtn = document.getElementById('jumpToFormBtn');
      var visitorRegistrationSection = document.getElementById('visitorRegistrationSection');
      if (jumpToFormBtn && visitorRegistrationSection) {
        jumpToFormBtn.addEventListener('click', function () {
          switchToPage('1');
          setTimeout(function () {
            visitorRegistrationSection.scrollIntoView({ behavior: 'smooth', block: 'start' });
          }, 80);
        });
      }

      var headerPrintBtn = document.getElementById('headerPrintBtn');
      if (headerPrintBtn) {
        headerPrintBtn.addEventListener('click', function () {
          window.print();
        });
      }

      // =====================================================================
      // PAGE 1: REGISTRATION FORM, TEST DISPATCH LOG & PERSISTENT PAGE 2 SLIPS
      // =====================================================================
      var form = document.getElementById('visitorRegistrationForm');
      var feedback = document.getElementById('visitorFormFeedback');
      var summaryCard = document.getElementById('printableSummaryCard');
      var generatedSlipId = document.getElementById('generatedSlipId');
      var generatedSlipGrid = document.getElementById('generatedSlipGrid');
      var copySummaryBtn = document.getElementById('copySummaryBtn');
      var printFormBtn = document.getElementById('printFormBtn');
      var clearEntriesBtn = document.getElementById('clearEntriesBtn');
      var dojoStorageStatusText = document.getElementById('dojoStorageStatusText');
      var testDispatchLogList = document.getElementById('testDispatchLogList');

      var page3SlipCountBadge = document.getElementById('page3SlipCountBadge');
      var page3SavedSlipsList = document.getElementById('page3SavedSlipsList');
      var page3SelectedSlipCode = document.getElementById('page3SelectedSlipCode');
      var page3SelectedSlipMeta = document.getElementById('page3SelectedSlipMeta');
      var page3SelectedSlipFields = document.getElementById('page3SelectedSlipFields');
      var page3SelectedSlipPreview = document.getElementById('page3SelectedSlipPreview');
      var page3SlipStatus = document.getElementById('page3SlipStatus');
      var copySelectedSlipBtn = document.getElementById('copySelectedSlipBtn');
      var printSelectedSlipBtn = document.getElementById('printSelectedSlipBtn');
      var deleteSelectedSlipBtn = document.getElementById('deleteSelectedSlipBtn');
      var clearSavedSlipsLogBtn = document.getElementById('clearSavedSlipsLogBtn');

      var latestSummaryText = '';
      var savedSlipsArchive = [];
      var testDispatchLog = [];
      var selectedSlipId = '';

      function persistSlipsAndLog() {
        try {
          window.localStorage.setItem(SAVED_SLIPS_STORAGE_KEY, JSON.stringify(savedSlipsArchive));
          window.localStorage.setItem(DISPATCH_LOG_STORAGE_KEY, JSON.stringify(testDispatchLog));
        } catch (err) {
          // Ignore storage restrictions
        }
      }

      function restoreSlipsAndLog() {
        try {
          var rawSlips = window.localStorage.getItem(SAVED_SLIPS_STORAGE_KEY);
          if (rawSlips) {
            var parsedSlips = JSON.parse(rawSlips);
            if (Array.isArray(parsedSlips)) {
              savedSlipsArchive = parsedSlips;
              if (savedSlipsArchive.length > 0) {
                selectedSlipId = savedSlipsArchive[0].slipCode;
                latestSummaryText = savedSlipsArchive[0].summaryText;
              }
            }
          }
          var rawLog = window.localStorage.getItem(DISPATCH_LOG_STORAGE_KEY);
          if (rawLog) {
            var parsedLog = JSON.parse(rawLog);
            if (Array.isArray(parsedLog)) {
              testDispatchLog = parsedLog;
            }
          }
        } catch (parseErr) {
          savedSlipsArchive = [];
          testDispatchLog = [];
        }
      }

      function renderTestDispatchLog() {
        if (dojoStorageStatusText) {
          dojoStorageStatusText.innerHTML =
            'Test-website dispatch target: <span class="font-semibold text-sky-300">' +
            escapeHtml(DOJO_PHONE) +
            '</span> • <span class="font-semibold text-[#ffd24c]">' +
            escapeHtml(String(savedSlipsArchive.length)) +
            '</span> slip(s) saved for Page 3. Browser test mode logs dispatches locally and stores slips in browser storage; live external SMS/WhatsApp delivery requires a backend server or messaging API.';
        }

        if (!testDispatchLogList) return;
        if (!testDispatchLog.length) {
          testDispatchLogList.innerHTML =
            '<p class="text-slate-400">No test dispatch recorded yet in this session for ' +
            escapeHtml(DOJO_PHONE) +
            '.</p>';
          return;
        }

        testDispatchLogList.innerHTML = testDispatchLog
          .slice(0, 6)
          .map(function (entry) {
            return (
              '<div class="rounded-lg bg-[#0b152e]/85 border border-[#258cff]/25 px-3 py-2 flex flex-col sm:flex-row sm:items-center sm:justify-between gap-1">' +
              '<span><strong class="text-[#ffd24c]">' +
              escapeHtml(entry.slipCode) +
              '</strong> — ' +
              escapeHtml(entry.studentName) +
              ' → <span class="text-sky-300">' +
              escapeHtml(DOJO_PHONE) +
              '</span> (Browser Test Log)</span>' +
              '<span class="text-[11px] text-slate-400">' +
              escapeHtml(entry.timestamp) +
              '</span>' +
              '</div>'
            );
          })
          .join('');
      }

      function showFormStatus(msg, isError) {
        if (!feedback) return;
        feedback.textContent = msg;
        feedback.classList.remove('hidden');
        feedback.className = isError
          ? 'rounded-xl border border-rose-400/60 bg-rose-950/75 text-rose-200 px-4 py-3 text-xs sm:text-sm font-medium'
          : 'rounded-xl border border-emerald-400/60 bg-emerald-950/75 text-emerald-200 px-4 py-3 text-xs sm:text-sm font-medium';
      }

      function showPage3SlipStatus(msg, isError) {
        if (!page3SlipStatus) return;
        page3SlipStatus.textContent = msg;
        page3SlipStatus.classList.remove('hidden');
        page3SlipStatus.className = isError
          ? 'rounded-xl border border-rose-400/60 bg-rose-950/75 text-rose-200 px-4 py-2.5 text-xs sm:text-sm font-medium'
          : 'rounded-xl border border-emerald-400/60 bg-emerald-950/75 text-emerald-200 px-4 py-2.5 text-xs sm:text-sm font-medium';
      }

      function copyTextToClipboard(text, onDone) {
        try {
          var helper = document.createElement('textarea');
          helper.value = text;
          helper.setAttribute('readonly', '');
          helper.style.position = 'fixed';
          helper.style.left = '-9999px';
          document.body.appendChild(helper);
          helper.select();
          var ok = document.execCommand('copy');
          document.body.removeChild(helper);
          onDone(Boolean(ok));
        } catch (copyErr) {
          onDone(false);
        }
      }

      function getSelectedSlipRecord() {
        if (!savedSlipsArchive.length) return null;
        return (
          savedSlipsArchive.find(function (rec) {
            return rec.slipCode === selectedSlipId;
          }) || savedSlipsArchive[0]
        );
      }

      function renderPage3SavedSlips() {
        if (page3SlipCountBadge) {
          page3SlipCountBadge.textContent = savedSlipsArchive.length + ' Saved';
        }
        renderTestDispatchLog();

        if (!page3SavedSlipsList || !page3SelectedSlipCode || !page3SelectedSlipMeta || !page3SelectedSlipFields || !page3SelectedSlipPreview) {
          return;
        }

        if (!savedSlipsArchive.length) {
          page3SavedSlipsList.innerHTML =
            '<div class="rounded-xl bg-[#0b152e]/70 border border-[#258cff]/25 p-4 text-xs text-slate-400">' +
            'No saved registration slips yet. Generate a slip on Page 1 to save it here automatically.' +
            '</div>';
          page3SelectedSlipCode.textContent = 'None Selected';
          page3SelectedSlipMeta.textContent = 'Dojo Phone: ' + DOJO_PHONE;
          page3SelectedSlipFields.innerHTML =
            '<div class="rounded-xl bg-[#0b152e]/80 border border-[#258cff]/25 p-4 text-slate-400 sm:col-span-2">' +
            'No slip selected yet.' +
            '</div>';
          page3SelectedSlipPreview.textContent = 'No slip text available.';
          return;
        }

        var currentRecord = getSelectedSlipRecord();
        selectedSlipId = currentRecord.slipCode;

        page3SavedSlipsList.innerHTML = savedSlipsArchive
          .map(function (rec) {
            var isSelected = rec.slipCode === selectedSlipId;
            var activeStyle = isSelected
              ? 'border-[#ffd24c] bg-[#0b152e]'
              : 'border-[#258cff]/30 bg-[#0b152e]/60 hover:border-[#258cff]/70';
            return (
              '<button type="button" data-select-slip="' +
              escapeHtml(rec.slipCode) +
              '" class="select-saved-slip-btn w-full text-left rounded-xl border ' +
              activeStyle +
              ' p-3.5 transition cursor-pointer">' +
              '<div class="flex items-center justify-between gap-2">' +
              '<span class="font-display text-xs font-bold text-[#ffd24c]">' +
              escapeHtml(rec.slipCode) +
              '</span>' +
              '<span class="text-[11px] text-slate-400">' +
              escapeHtml(rec.savedDateTime) +
              '</span>' +
              '</div>' +
              '<p class="text-xs sm:text-sm font-semibold text-white mt-1">' +
              escapeHtml(rec.studentName) +
              '</p>' +
              '<p class="text-[11px] text-sky-300 mt-0.5">Dojo Phone: ' +
              escapeHtml(DOJO_PHONE) +
              '</p>' +
              '</button>'
            );
          })
          .join('');

        page3SelectedSlipCode.textContent = currentRecord.slipCode;
        page3SelectedSlipMeta.textContent =
          'Dojo Phone: ' + DOJO_PHONE + ' • Saved: ' + currentRecord.savedDateTime;

        var detailPairs = [
          { label: 'Dojo Phone', value: DOJO_PHONE },
          { label: 'Saved Date / Time', value: currentRecord.savedDateTime },
          { label: 'Full Name', value: currentRecord.studentName },
          { label: 'Gender', value: currentRecord.gender || '—' },
          { label: 'Date of Birth', value: currentRecord.dob || '—' },
          { label: 'Academic Grade / School', value: currentRecord.gradeSchool || '—' },
          { label: 'B-Form / CNIC Number', value: currentRecord.cnic || '—' },
          { label: 'Parent / Guardian Name', value: currentRecord.guardianName || '—' },
          { label: 'Relationship', value: currentRecord.relationship || '—' },
          { label: 'Student Name', value: currentRecord.emergencyStudentName || '—' },
          { label: 'Phone 1', value: currentRecord.phone1 || '—' },
          { label: 'Phone 2 / Phone 3', value: (currentRecord.phone2 || '—') + ' / ' + (currentRecord.phone3 || '—') },
          { label: 'Address', value: currentRecord.address || '—' },
          { label: 'Form Date', value: currentRecord.formDate || '—' }
        ];

        page3SelectedSlipFields.innerHTML = detailPairs
          .map(function (item) {
            return (
              '<div class="rounded-xl bg-[#0b152e]/85 border border-[#258cff]/30 p-3">' +
              '<p class="text-[10px] font-bold uppercase tracking-wider text-sky-300">' +
              escapeHtml(item.label) +
              '</p>' +
              '<p class="font-semibold text-white mt-0.5 break-words">' +
              escapeHtml(item.value) +
              '</p>' +
              '</div>'
            );
          })
          .join('');

        page3SelectedSlipPreview.textContent = currentRecord.summaryText;

        document.querySelectorAll('.select-saved-slip-btn').forEach(function (btn) {
          btn.addEventListener('click', function () {
            selectedSlipId = btn.getAttribute('data-select-slip');
            renderPage3SavedSlips();
          });
        });
      }

      function saveSlipToPage3Archive(v, slipCode, summaryText, nowStamp) {
        var record = {
          slipCode: slipCode,
          dojoPhone: DOJO_PHONE,
          savedDateTime: nowStamp,
          studentName: v.fullName,
          gender: v.gender,
          dob: v.dob,
          gradeSchool: v.gradeSchool,
          cnic: v.cnic,
          guardianName: v.guardianName,
          relationship: v.relationship,
          emergencyStudentName: v.emergencyStudentName,
          address: v.address,
          phone1: v.phone1,
          phone2: v.phone2,
          phone3: v.phone3,
          photoNote: v.photoNote,
          formDate: v.date,
          summaryText: summaryText
        };

        savedSlipsArchive.unshift(record);
        testDispatchLog.unshift({
          slipCode: slipCode,
          studentName: v.fullName,
          dojoPhone: DOJO_PHONE,
          timestamp: nowStamp
        });
        selectedSlipId = slipCode;
        persistSlipsAndLog();
        renderPage3SavedSlips();
      }

      function readFormValues() {
        var photoChecked = document.getElementById('regPhotoNoteCheck').checked;
        var photoNote = document.getElementById('regPhotoNoteText').value.trim();
        var photoStatus = photoChecked
          ? 'Confirmed' + (photoNote ? ' (' + photoNote + ')' : '')
          : (photoNote || 'Not confirmed');

        return {
          fullName: document.getElementById('regFullName').value.trim(),
          gender: document.getElementById('regGender').value.trim(),
          photoNote: photoStatus,
          dob: document.getElementById('regDob').value.trim(),
          gradeSchool: document.getElementById('regGradeSchool').value.trim(),
          cnic: document.getElementById('regCnic').value.trim(),
          guardianName: document.getElementById('regGuardianName').value.trim(),
          relationship: document.getElementById('regRelationship').value.trim(),
          emergencyStudentName: document.getElementById('regEmergencyStudentName').value.trim(),
          address: document.getElementById('regAddress').value.trim(),
          phone1: document.getElementById('regPhone1').value.trim(),
          phone2: document.getElementById('regPhone2').value.trim(),
          phone3: document.getElementById('regPhone3').value.trim(),
          agreed: document.getElementById('regAgreeBox').checked,
          date: document.getElementById('regDate').value.trim()
        };
      }

      function validateFormValues(v) {
        if (!v.fullName) return 'Please enter Full Name.';
        if (!v.gender) return 'Please select Gender.';
        if (!v.dob) return 'Please enter Date of Birth.';
        if (!v.gradeSchool) return 'Please enter Current Academic Grade / School.';
        if (!v.cnic) return 'Please enter B-Form / CNIC Number.';
        if (!v.guardianName) return 'Please enter Parent / Guardian Name.';
        if (!v.relationship) return 'Please enter Relationship.';
        if (!v.emergencyStudentName) return 'Please enter Student Name.';
        if (!v.address) return 'Please enter Address.';
        if (!v.phone1) return 'Please enter Phone 1.';
        if (!v.date) return 'Please enter Date.';
        if (!v.agreed) return 'Please check the box agreeing to the Terms & Conditions and Oath.';
        return '';
      }

      function buildFormattedSlipText(v, slipCode, savedStamp) {
        return [
          'AFZAL HUSSAIN JAFRI KARATE CENTER — REGISTRATION SLIP (' + slipCode + ')',
          'Under Supervision Of PKF & JKA | Ashir Sagheer | Timings: 6 TO 8 PM',
          'Dojo Phone: ' + DOJO_PHONE + ' | Saved: ' + savedStamp,
          'Address: Shahbaz Sharif Sports Complex Near Rawalpindi Cricket Stadium Double Road Rawalpindi',
          '------------------------------------------------------------',
          'Full Name: ' + v.fullName,
          'Gender: ' + v.gender,
          'Date of Birth: ' + v.dob,
          'Academic Grade / School: ' + v.gradeSchool,
          'B-Form / CNIC Number: ' + v.cnic,
          'Parent / Guardian Name: ' + v.guardianName,
          'Relationship: ' + v.relationship,
          'Student Name: ' + v.emergencyStudentName,
          'Address: ' + v.address,
          'Phone 1: ' + v.phone1,
          'Phone 2: ' + (v.phone2 || '-'),
          'Phone 3: ' + (v.phone3 || '-'),
          'Passport-Size Photo Note: ' + v.photoNote,
          'Terms & Oath Agreed: ' + (v.agreed ? 'Yes' : 'No'),
          'Date: ' + v.date
        ].join('\n');
      }

      function renderSlip(v, slipCode, savedStamp, formattedText) {
        var rows = [
          { label: 'Dojo Phone', value: DOJO_PHONE },
          { label: 'Saved Date / Time', value: savedStamp },
          { label: 'Full Name', value: v.fullName },
          { label: 'Gender', value: v.gender },
          { label: 'Date of Birth', value: v.dob },
          { label: 'Academic Grade / School', value: v.gradeSchool },
          { label: 'B-Form / CNIC Number', value: v.cnic },
          { label: 'Parent / Guardian Name', value: v.guardianName },
          { label: 'Relationship', value: v.relationship },
          { label: 'Student Name', value: v.emergencyStudentName },
          { label: 'Address', value: v.address },
          { label: 'Phone 1', value: v.phone1 },
          { label: 'Phone 2', value: v.phone2 || '—' },
          { label: 'Phone 3', value: v.phone3 || '—' },
          { label: 'Passport-Size Photo Note', value: v.photoNote },
          { label: 'Terms & Oath Agreed', value: v.agreed ? 'Yes' : 'No' },
          { label: 'Date', value: v.date }
        ];

        latestSummaryText = formattedText;

        if (generatedSlipId) {
          generatedSlipId.textContent = 'SLIP ID: ' + slipCode + ' • ' + DOJO_PHONE;
        }
        if (generatedSlipGrid) {
          generatedSlipGrid.innerHTML = rows
            .map(function (r) {
              return (
                '<div class="rounded-xl bg-[#050814]/90 border border-[#258cff]/30 p-3">' +
                '<p class="text-[10px] font-bold uppercase tracking-wider text-sky-300">' +
                escapeHtml(r.label) +
                '</p>' +
                '<p class="font-semibold text-white mt-0.5 break-words">' +
                escapeHtml(r.value) +
                '</p>' +
                '</div>'
              );
            })
            .join('');
        }
        if (summaryCard) {
          summaryCard.classList.remove('hidden');
          summaryCard.scrollIntoView({ behavior: 'smooth', block: 'nearest' });
        }
      }

      if (form) {
        form.addEventListener('submit', function (e) {
          e.preventDefault();
          var v = readFormValues();
          var err = validateFormValues(v);
          if (err) {
            showFormStatus(err, true);
            return;
          }
          var slipCode = 'AHJKC-' + String(Date.now()).slice(-6);
          var savedStamp = new Date().toLocaleString([], {
            year: 'numeric',
            month: 'short',
            day: '2-digit',
            hour: '2-digit',
            minute: '2-digit',
            second: '2-digit'
          });
          var formattedText = buildFormattedSlipText(v, slipCode, savedStamp);

          renderSlip(v, slipCode, savedStamp, formattedText);
          saveSlipToPage3Archive(v, slipCode, formattedText, savedStamp);
          showFormStatus(
            'Slip ' + slipCode + ' generated, logged in test dispatch for ' + DOJO_PHONE + ', and saved to Page 3.',
            false
          );
        });
      }

      if (copySummaryBtn) {
        copySummaryBtn.addEventListener('click', function () {
          var v = readFormValues();
          var err = validateFormValues(v);
          if (err && !latestSummaryText) {
            showFormStatus(err, true);
            return;
          }
          if (!latestSummaryText) {
            var slipCode = 'AHJKC-' + String(Date.now()).slice(-6);
            var savedStamp = new Date().toLocaleString([], {
              year: 'numeric',
              month: 'short',
              day: '2-digit',
              hour: '2-digit',
              minute: '2-digit',
              second: '2-digit'
            });
            var formattedText = buildFormattedSlipText(v, slipCode, savedStamp);
            renderSlip(v, slipCode, savedStamp, formattedText);
          }
          copyTextToClipboard(latestSummaryText, function (ok) {
            showFormStatus(
              ok ? 'Registration summary copied to clipboard.' : 'Unable to copy automatically in this browser.',
              !ok
            );
          });
        });
      }

      if (printFormBtn) {
        printFormBtn.addEventListener('click', function () {
          window.print();
        });
      }

      if (clearEntriesBtn && form) {
        clearEntriesBtn.addEventListener('click', function () {
          form.reset();
          latestSummaryText = '';
          if (summaryCard) summaryCard.classList.add('hidden');
          if (generatedSlipGrid) generatedSlipGrid.innerHTML = '';
          showFormStatus('Visitor entries cleared.', false);
        });
      }

      // =====================================================================
      // SHARED PASSKEY GATE FOR PAGE 2 & PAGE 3 (PASSKEY: 13579 — NO HINT)
      // =====================================================================
      var sharedPasskeyForm = document.getElementById('sharedPasskeyForm');
      var sharedPasskeyInput = document.getElementById('sharedPasskeyInput');
      var sharedGateFeedback = document.getElementById('sharedGateFeedback');
      var page2DiaryEntriesContainer = document.getElementById('page2DiaryEntriesContainer');
      var page2DiaryStatus = document.getElementById('page2DiaryStatus');
      var addPage2DiaryEntryBtn = document.getElementById('addPage2DiaryEntryBtn');
      var savePage2DiaryBtn = document.getElementById('savePage2DiaryBtn');
      var resetPage2DiarySampleBtn = document.getElementById('resetPage2DiarySampleBtn');

      var DEFAULT_DIARY_ENTRIES = [
        {
          name: 'Hamza Tariq',
          rank: 'Brown Belt',
          contact: '0300-5123456',
          address: 'Satellite Town, Rawalpindi'
        },
        {
          name: 'Zainab Mahmood',
          rank: 'Green Belt',
          contact: '0321-5987654',
          address: 'Chaklala Scheme III, Rawalpindi'
        },
        {
          name: 'Usman Farooq',
          rank: 'Blue Belt',
          contact: '0333-5441122',
          address: 'Double Road, Rawalpindi'
        },
        {
          name: 'Ayesha Siddiqui',
          rank: 'White Belt',
          contact: '0312-5678901',
          address: 'Rawalpindi Cricket Stadium Road, Rawalpindi'
        }
      ];

      function cloneDefaultDiaryEntries() {
        return DEFAULT_DIARY_ENTRIES.map(function (entry) {
          return {
            name: entry.name,
            rank: entry.rank,
            contact: entry.contact,
            address: entry.address
          };
        });
      }

      var page2DiaryEntries = cloneDefaultDiaryEntries();

      function persistPage2Diary() {
        try {
          window.localStorage.setItem(PLAYERS_DIARY_STORAGE_KEY, JSON.stringify(page2DiaryEntries));
        } catch (saveErr) {
          // Ignore storage restrictions
        }
      }

      function restorePage2Diary() {
        try {
          var raw = window.localStorage.getItem(PLAYERS_DIARY_STORAGE_KEY);
          if (raw !== null) {
            var parsed = JSON.parse(raw);
            if (Array.isArray(parsed)) {
              page2DiaryEntries = parsed.map(function (item) {
                return {
                  name: item && typeof item.name === 'string' ? item.name : '',
                  rank: item && typeof item.rank === 'string' ? item.rank : '',
                  contact: item && typeof item.contact === 'string' ? item.contact : '',
                  address: item && typeof item.address === 'string' ? item.address : ''
                };
              });
            }
          }
        } catch (loadErr) {
          page2DiaryEntries = cloneDefaultDiaryEntries();
        }
      }

      function showDiaryStatus(msg, isError) {
        if (!page2DiaryStatus) return;
        page2DiaryStatus.textContent = msg;
        page2DiaryStatus.classList.remove('hidden');
        page2DiaryStatus.className = isError
          ? 'rounded-xl border border-rose-400/60 bg-rose-950/75 text-rose-200 px-4 py-2.5 text-xs sm:text-sm font-medium'
          : 'rounded-xl border border-emerald-400/60 bg-emerald-950/75 text-emerald-200 px-4 py-2.5 text-xs sm:text-sm font-medium';
      }

      function renderPage2Diary() {
        if (!page2DiaryEntriesContainer) return;

        if (!page2DiaryEntries.length) {
          page2DiaryEntriesContainer.innerHTML =
            '<div class="rounded-2xl bg-[#050814]/90 border border-[#258cff]/30 p-6 text-center text-xs sm:text-sm text-slate-400">' +
            'No diary entries recorded yet. Click "Add Diary Entry" to write a new entry or "Reset Sample Entries" to restore sample entries.' +
            '</div>';
          return;
        }

        page2DiaryEntriesContainer.innerHTML = page2DiaryEntries
          .map(function (entry, idx) {
            return (
              '<article data-diary-index="' +
              idx +
              '" class="rounded-2xl bg-[#050814]/92 border-l-4 border-[#ffd24c] border border-[#258cff]/35 p-5 sm:p-6 space-y-3.5">' +
              '<div class="flex flex-wrap items-center justify-between gap-2 pb-2.5 border-b border-[#258cff]/25">' +
              '<h2 class="font-display text-sm sm:text-base font-bold uppercase tracking-wider text-[#ffd24c]">' +
              'Diary Entry #' +
              (idx + 1) +
              '</h2>' +
              '<button type="button" data-remove-diary="' +
              idx +
              '" class="remove-page2-diary-btn rounded-lg border border-rose-400/60 bg-rose-950/50 hover:bg-rose-900/75 text-rose-200 font-display text-[11px] font-bold uppercase tracking-wider px-3 py-1.5 transition cursor-pointer">' +
              'Remove Entry' +
              '</button>' +
              '</div>' +
              '<div class="space-y-3 text-xs sm:text-sm">' +
              '<div class="flex flex-col sm:flex-row sm:items-center gap-1.5 sm:gap-4">' +
              '<label class="sm:w-28 shrink-0 font-display font-bold uppercase tracking-wider text-sky-300">Name:</label>' +
              '<input type="text" data-diary-field="name" value="' +
              escapeHtml(entry.name) +
              '" placeholder="Enter player name" class="page2-diary-input visitor-field flex-1 rounded-xl px-3.5 py-2 text-xs sm:text-sm" />' +
              '</div>' +
              '<div class="flex flex-col sm:flex-row sm:items-center gap-1.5 sm:gap-4">' +
              '<label class="sm:w-28 shrink-0 font-display font-bold uppercase tracking-wider text-[#ffd24c]">Rank:</label>' +
              '<input type="text" data-diary-field="rank" value="' +
              escapeHtml(entry.rank) +
              '" placeholder="Enter rank / belt" class="page2-diary-input visitor-field flex-1 rounded-xl px-3.5 py-2 text-xs sm:text-sm" />' +
              '</div>' +
              '<div class="flex flex-col sm:flex-row sm:items-center gap-1.5 sm:gap-4">' +
              '<label class="sm:w-28 shrink-0 font-display font-bold uppercase tracking-wider text-sky-300">Contact:</label>' +
              '<input type="text" data-diary-field="contact" value="' +
              escapeHtml(entry.contact) +
              '" placeholder="Enter contact number" class="page2-diary-input visitor-field flex-1 rounded-xl px-3.5 py-2 text-xs sm:text-sm" />' +
              '</div>' +
              '<div class="flex flex-col sm:flex-row sm:items-center gap-1.5 sm:gap-4">' +
              '<label class="sm:w-28 shrink-0 font-display font-bold uppercase tracking-wider text-[#ffd24c]">Address:</label>' +
              '<input type="text" data-diary-field="address" value="' +
              escapeHtml(entry.address) +
              '" placeholder="Enter address" class="page2-diary-input visitor-field flex-1 rounded-xl px-3.5 py-2 text-xs sm:text-sm" />' +
              '</div>' +
              '</div>' +
              '</article>'
            );
          })
          .join('');

        page2DiaryEntriesContainer.querySelectorAll('.page2-diary-input').forEach(function (inputEl) {
          inputEl.addEventListener('input', function () {
            var card = inputEl.closest('[data-diary-index]');
            if (!card) return;
            var entryIdx = Number(card.getAttribute('data-diary-index'));
            var fieldKey = inputEl.getAttribute('data-diary-field');
            if (page2DiaryEntries[entryIdx] && fieldKey) {
              page2DiaryEntries[entryIdx][fieldKey] = inputEl.value;
              persistPage2Diary();
            }
          });
        });

        page2DiaryEntriesContainer.querySelectorAll('.remove-page2-diary-btn').forEach(function (btn) {
          btn.addEventListener('click', function () {
            if (!isProtectedUnlocked) return;
            var remIdx = Number(btn.getAttribute('data-remove-diary'));
            if (!Number.isNaN(remIdx) && remIdx >= 0 && remIdx < page2DiaryEntries.length) {
              var removedLabel = page2DiaryEntries[remIdx].name || 'Diary Entry #' + (remIdx + 1);
              page2DiaryEntries.splice(remIdx, 1);
              persistPage2Diary();
              renderPage2Diary();
              showDiaryStatus('Removed ' + removedLabel + ' from the Page 2 Players Diary.', false);
            }
          });
        });
      }

      restorePage2Diary();
      renderPage2Diary();

      function showGateError(msg) {
        if (!sharedGateFeedback) return;
        sharedGateFeedback.textContent = msg;
        sharedGateFeedback.classList.remove('hidden');
        sharedGateFeedback.className =
          'rounded-xl border border-rose-400/60 bg-rose-950/75 text-rose-200 px-4 py-3 text-xs sm:text-sm font-medium';
      }

      if (sharedPasskeyForm) {
        sharedPasskeyForm.addEventListener('submit', function (e) {
          e.preventDefault();
          var entered = sharedPasskeyInput ? sharedPasskeyInput.value.trim() : '';
          if (entered === REQUIRED_PASSKEY) {
            isProtectedUnlocked = true;
            if (sharedPasskeyInput) sharedPasskeyInput.value = '';
            if (sharedGateFeedback) sharedGateFeedback.classList.add('hidden');
            renderPage2Diary();
            renderPage3SavedSlips();
            syncPageVisibility();
          } else {
            isProtectedUnlocked = false;
            syncPageVisibility();
            showGateError('Invalid passkey. Protected page remains locked.');
          }
        });
      }

      if (addPage2DiaryEntryBtn) {
        addPage2DiaryEntryBtn.addEventListener('click', function () {
          if (!isProtectedUnlocked) return;
          page2DiaryEntries.push({
            name: '',
            rank: '',
            contact: '',
            address: ''
          });
          persistPage2Diary();
          renderPage2Diary();
          showDiaryStatus('Added a new diary entry (Name:, Rank:, Contact:, Address:).', false);
        });
      }

      if (savePage2DiaryBtn) {
        savePage2DiaryBtn.addEventListener('click', function () {
          if (!isProtectedUnlocked) return;
          persistPage2Diary();
          renderPage2Diary();
          showDiaryStatus('Page 2 Players Diary saved to browser storage.', false);
        });
      }

      if (resetPage2DiarySampleBtn) {
        resetPage2DiarySampleBtn.addEventListener('click', function () {
          if (!isProtectedUnlocked) return;
          page2DiaryEntries = cloneDefaultDiaryEntries();
          persistPage2Diary();
          renderPage2Diary();
          showDiaryStatus('Page 2 Players Diary restored to sample entries.', false);
        });
      }

      document.querySelectorAll('.lock-protected-pages-btn').forEach(function (btn) {
        btn.addEventListener('click', function () {
          persistPage2Diary();
          isProtectedUnlocked = false;
          if (sharedPasskeyInput) sharedPasskeyInput.value = '';
          syncPageVisibility();
          showGateError('Protected pages are now locked.');
        });
      });

      if (copySelectedSlipBtn) {
        copySelectedSlipBtn.addEventListener('click', function () {
          if (!isProtectedUnlocked) return;
          var rec = getSelectedSlipRecord();
          if (!rec) {
            showPage3SlipStatus('No saved slip available to copy.', true);
            return;
          }
          copyTextToClipboard(rec.summaryText, function (ok) {
            showPage3SlipStatus(
              ok ? 'Copied slip ' + rec.slipCode + ' to clipboard.' : 'Unable to copy automatically in this browser.',
              !ok
            );
          });
        });
      }

      if (printSelectedSlipBtn) {
        printSelectedSlipBtn.addEventListener('click', function () {
          if (!isProtectedUnlocked) return;
          var rec = getSelectedSlipRecord();
          if (!rec) {
            showPage3SlipStatus('No saved slip selected to print.', true);
            return;
          }
          window.print();
        });
      }

      if (deleteSelectedSlipBtn) {
        deleteSelectedSlipBtn.addEventListener('click', function () {
          if (!isProtectedUnlocked) return;
          var rec = getSelectedSlipRecord();
          if (!rec) {
            showPage3SlipStatus('No saved slip selected to delete.', true);
            return;
          }
          var removedCode = rec.slipCode;
          savedSlipsArchive = savedSlipsArchive.filter(function (item) {
            return item.slipCode !== removedCode;
          });
          selectedSlipId = savedSlipsArchive.length > 0 ? savedSlipsArchive[0].slipCode : '';
          latestSummaryText = savedSlipsArchive.length > 0 ? savedSlipsArchive[0].summaryText : '';
          persistSlipsAndLog();
          renderPage3SavedSlips();
          showPage3SlipStatus('Deleted saved slip ' + removedCode + '.', false);
        });
      }

      if (clearSavedSlipsLogBtn) {
        clearSavedSlipsLogBtn.addEventListener('click', function () {
          if (!isProtectedUnlocked) return;
          savedSlipsArchive = [];
          testDispatchLog = [];
          selectedSlipId = '';
          latestSummaryText = '';
          persistSlipsAndLog();
          renderPage3SavedSlips();
          showPage3SlipStatus('Cleared all saved registration slips from browser storage.', false);
        });
      }

      restoreSlipsAndLog();
      renderPage3SavedSlips();
      syncPageVisibility();
    })();
  </script>
</body>
</html>
```
