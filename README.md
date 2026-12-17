# DeployMinds
DeployMind is an AI-powered DevOps assistant that helps development teams identify deployment risks, learn from previous incidents, analyze potential failures, and recommend preventive actions before releasing applications. Its goal is to make software deployments safer, smarter, and more reliable through AI-driven insights and historical.
[DeployMind Risk & AI Agent Workbench (1).html](https://github.com/user-attachments/files/36503943/DeployMind.Risk.AI.Agent.Workbench.1.html)
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>DeployMind — Deployment Risk & AI Agent Workbench</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.min.js"></script>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap');

    :root {
      --bg-app: #f8fafc;
      --bg-surface: #ffffff;
      --bg-subtle: #f1f5f9;
      --text-primary: #0f172a;
      --text-secondary: #475569;
      --text-muted: #64748b;
      --border-subtle: #e2e8f0;
      --border-strong: #cbd5e1;
      --accent: #2563eb;
      --accent-soft: #eff6ff;
      --accent-text: #1d4ed8;
      --shadow-card: 0 1px 2px rgba(15, 23, 42, 0.04), 0 1px 3px rgba(15, 23, 42, 0.03);
    }

    html.dark {
      --bg-app: #090d16;
      --bg-surface: #111827;
      --bg-subtle: #1e293b;
      --text-primary: #f8fafc;
      --text-secondary: #cbd5e1;
      --text-muted: #94a3b8;
      --border-subtle: #1f2937;
      --border-strong: #334155;
      --accent: #3b82f6;
      --accent-soft: rgba(59, 130, 246, 0.16);
      --accent-text: #93c5fd;
      --shadow-card: 0 1px 2px rgba(0, 0, 0, 0.35);
    }

    body {
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
      background-color: var(--bg-app);
      color: var(--text-primary);
      transition: background-color 0.2s ease, color 0.2s ease;
    }

    .dm-surface {
      background-color: var(--bg-surface);
      border-color: var(--border-subtle);
      box-shadow: var(--shadow-card);
    }

    .dm-subtle {
      background-color: var(--bg-subtle);
      border-color: var(--border-subtle);
    }

    .dm-input {
      background-color: var(--bg-surface);
      color: var(--text-primary);
      border-color: var(--border-strong);
    }

    .dm-input::placeholder {
      color: var(--text-muted);
    }

    .dm-input:focus {
      outline: none;
      border-color: var(--accent);
      box-shadow: 0 0 0 3px var(--accent-soft);
    }

    .nav-item.active {
      background-color: var(--accent-soft);
      color: var(--accent-text);
      font-weight: 600;
    }

    /* Walking duck animation for the floating AI helper */
    @keyframes duckWalk {
      0%, 100% {
        transform: translateY(0px) rotate(0deg);
      }
      20% {
        transform: translateY(-3px) rotate(-6deg);
      }
      45% {
        transform: translateY(0.5px) rotate(4deg);
      }
      70% {
        transform: translateY(-3px) rotate(-4deg);
      }
      88% {
        transform: translateY(0px) rotate(3deg);
      }
    }

    @keyframes duckStrideForward {
      0%, 100% {
        transform: translateX(0px);
      }
      50% {
        transform: translateX(-28px);
      }
    }

    .duck-walker {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      animation: duckWalk 0.9s ease-in-out infinite;
      transform-origin: center bottom;
    }

    .duck-forward-track {
      display: inline-flex;
      align-items: center;
      animation: duckStrideForward 4.2s ease-in-out infinite;
    }

    .ai-float-wrap:hover .duck-walker {
      animation-duration: 0.55s;
    }

    .ai-hover-comment {
      opacity: 0;
      transform: translateX(8px) scale(0.96);
      pointer-events: none;
      transition: opacity 0.18s ease, transform 0.18s ease;
    }

    .ai-float-wrap:hover .ai-hover-comment,
    .ai-float-wrap:focus-within .ai-hover-comment {
      opacity: 1;
      transform: translateX(0) scale(1);
    }

    /* Custom subtle scrollbars */
    ::-webkit-scrollbar { width: 6px; height: 6px; }
    ::-webkit-scrollbar-track { background: transparent; }
    ::-webkit-scrollbar-thumb { background: rgba(148, 163, 184, 0.45); border-radius: 9999px; }
    ::-webkit-scrollbar-thumb:hover { background: rgba(100, 116, 139, 0.7); }
  </style>
</head>
<body class="antialiased selection:bg-blue-500/20">

  <!-- ================= LOGIN / OTP GATE SCREEN ================= -->
  <div id="authScreen" class="min-h-screen flex items-center justify-center p-4 sm:p-6">
    <div class="w-full max-w-md dm-surface border rounded-2xl p-6 sm:p-8 space-y-6">
      <div class="flex items-start justify-between gap-3">
        <div class="flex items-center gap-3">
          <div class="w-10 h-10 rounded-xl bg-blue-600 text-white flex items-center justify-center font-bold text-lg shadow-sm">
            D
          </div>
          <div>
            <div class="flex items-center gap-2">
              <h1 class="text-xl font-bold tracking-tight">DeployMind</h1>
              <span class="text-[11px] font-medium px-2 py-0.5 rounded-full bg-blue-500/10 text-blue-600 dark:text-blue-300 border border-blue-500/20">
                Sign In
              </span>
            </div>
            <p class="text-xs text-[var(--text-muted)]">Verify via Gmail or Phone OTP to open the workspace</p>
          </div>
        </div>

        <button
          id="authThemeToggleBtn"
          type="button"
          onclick="toggleTheme()"
          class="px-2.5 py-1.5 rounded-lg border border-indigo-400/40 bg-indigo-500/15 text-indigo-700 dark:text-indigo-200 hover:bg-indigo-500/25 text-xs font-semibold transition flex items-center gap-1.5 shrink-0"
          title="Toggle Dark / Light Mode"
        >
          <span id="authThemeIcon">🌙</span>
          <span id="authThemeLabel">Dark</span>
        </button>
      </div>

      <!-- Step 1: Gmail or Phone Number -->
      <div id="authStepIdentifier" class="space-y-4">
        <div class="grid grid-cols-2 gap-2 p-1 rounded-xl dm-subtle border">
          <button
            id="methodPhoneBtn"
            type="button"
            onclick="setAuthMethod('phone')"
            class="py-2 px-3 rounded-lg text-xs font-semibold transition bg-blue-600 text-white shadow-xs"
          >
            Phone Number
          </button>
          <button
            id="methodGmailBtn"
            type="button"
            onclick="setAuthMethod('gmail')"
            class="py-2 px-3 rounded-lg text-xs font-semibold transition text-[var(--text-secondary)] hover:text-[var(--text-primary)]"
          >
            Gmail
          </button>
        </div>

        <div id="phoneInputGroup" class="space-y-1.5">
          <label for="authPhone" class="block text-xs font-medium text-[var(--text-secondary)]">Phone Number</label>
          <input
            id="authPhone"
            type="tel"
            placeholder="+91 98765 43210"
            class="w-full px-3.5 py-2.5 rounded-xl border dm-input text-sm"
          />
          <p class="text-[11px] text-[var(--text-muted)]">Enter your mobile number to receive a 6-digit verification OTP.</p>
        </div>

        <div id="gmailInputGroup" class="space-y-1.5 hidden">
          <label for="authGmail" class="block text-xs font-medium text-[var(--text-secondary)]">Gmail Address</label>
          <input
            id="authGmail"
            type="email"
            placeholder="engineer@gmail.com"
            class="w-full px-3.5 py-2.5 rounded-xl border dm-input text-sm"
          />
          <p class="text-[11px] text-[var(--text-muted)]">Enter your @gmail.com address to receive a 6-digit verification OTP.</p>
        </div>

        <div id="authErrorBox" class="hidden text-xs font-medium px-3.5 py-2.5 rounded-xl bg-rose-500/10 text-rose-600 dark:text-rose-300 border border-rose-500/25"></div>

        <button
          id="sendOtpBtn"
          type="button"
          onclick="sendOtpCode()"
          class="w-full py-2.5 px-4 rounded-xl bg-blue-600 hover:bg-blue-700 text-white text-sm font-semibold transition shadow-xs"
        >
          Send OTP
        </button>
      </div>

      <!-- Step 2: Verify 6-digit OTP -->
      <div id="authStepOtp" class="space-y-4 hidden">
        <div class="p-3.5 rounded-xl bg-emerald-500/10 border border-emerald-500/25 space-y-1">
          <div class="text-xs font-semibold text-emerald-700 dark:text-emerald-300">
            OTP Sent to <span id="otpTargetDisplay" class="underline"></span>
          </div>
          <p class="text-[11px] text-[var(--text-secondary)]">
            Browser preview OTP code: <strong id="demoOtpCodeBadge" class="font-mono text-sm tracking-widest px-2 py-0.5 rounded bg-black/5 dark:bg-white/10"></strong>
            <span class="block mt-0.5 text-[var(--text-muted)]">(Static browser mode generates the OTP locally; connect an SMS/Email gateway for live delivery.)</span>
          </p>
        </div>

        <div class="space-y-1.5">
          <label for="authOtpInput" class="block text-xs font-medium text-[var(--text-secondary)]">Enter 6-Digit OTP</label>
          <input
            id="authOtpInput"
            type="text"
            inputmode="numeric"
            maxlength="6"
            placeholder="123456"
            onkeydown="if(event.key==='Enter') verifyOtpAndLogin()"
            class="w-full px-3.5 py-2.5 rounded-xl border dm-input text-base font-mono tracking-[0.35em] text-center"
          />
        </div>

        <div id="otpErrorBox" class="hidden text-xs font-medium px-3.5 py-2.5 rounded-xl bg-rose-500/10 text-rose-600 dark:text-rose-300 border border-rose-500/25"></div>

        <div class="flex items-center gap-2.5">
          <button
            type="button"
            onclick="resetOtpFlow()"
            class="px-3.5 py-2.5 rounded-xl border dm-subtle text-xs font-semibold text-[var(--text-secondary)] hover:text-[var(--text-primary)] transition"
          >
            Change
          </button>
          <button
            type="button"
            onclick="verifyOtpAndLogin()"
            class="flex-1 py-2.5 px-4 rounded-xl bg-blue-600 hover:bg-blue-700 text-white text-sm font-semibold transition shadow-xs"
          >
            Verify &amp; Open DeployMind
          </button>
        </div>

        <div class="text-center">
          <button
            type="button"
            onclick="sendOtpCode()"
            class="text-xs font-medium text-blue-600 dark:text-blue-400 hover:underline"
          >
            Resend OTP
          </button>
        </div>
      </div>
    </div>
  </div>

  <!-- ================= MAIN APPLICATION SHELL ================= -->
  <div id="appShell" class="min-h-screen flex flex-col lg:flex-row hidden">

    <!-- Left Sidebar -->
    <aside class="w-full lg:w-64 lg:shrink-0 dm-surface border-b lg:border-b-0 lg:border-r flex flex-col justify-between">
      <div>
        <!-- Brand Header -->
        <div class="px-5 py-4 border-b border-[var(--border-subtle)] flex items-center justify-between">
          <div class="flex items-center gap-2.5">
            <div class="w-8 h-8 rounded-lg bg-blue-600 text-white flex items-center justify-center font-bold text-sm">
              D
            </div>
            <div>
              <span class="font-bold text-base tracking-tight block leading-none">DeployMind</span>
              <span class="text-[11px] text-[var(--text-muted)]">Risk &amp; AI Agent</span>
            </div>
          </div>
          <span class="text-[11px] font-medium px-2 py-0.5 rounded-md dm-subtle border text-[var(--text-secondary)]">
            v1.2
          </span>
        </div>

        <!-- Left Sidebar Profile Card (with Human Icon) -->
        <div class="mx-3 mt-3 p-3 rounded-xl dm-subtle border flex items-center gap-3">
          <div class="w-10 h-10 rounded-full bg-violet-600/15 border border-violet-500/30 text-violet-700 dark:text-violet-300 flex items-center justify-center shrink-0" aria-hidden="true">
            <svg class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
              <path d="M20 21a8 8 0 0 0-16 0"></path>
              <circle cx="12" cy="7" r="4"></circle>
            </svg>
          </div>
          <div class="min-w-0 flex-1">
            <div class="flex items-center gap-1.5">
              <span id="sidebarProfileName" class="text-xs font-semibold truncate">Release Engineer</span>
              <span class="w-2 h-2 rounded-full bg-emerald-500 shrink-0" title="Active Session"></span>
            </div>
            <p id="sidebarProfileContact" class="text-[11px] text-[var(--text-muted)] truncate">Not signed in</p>
            <span id="sidebarProfileMethod" class="inline-block mt-1 text-[10px] font-semibold px-1.5 py-0.5 rounded bg-violet-500/15 text-violet-700 dark:text-violet-300">
              OTP Verified
            </span>
          </div>
        </div>

        <!-- Navigation -->
        <nav class="p-3 flex lg:flex-col gap-1 overflow-x-auto" aria-label="Primary Navigation">
          <button data-tab="dashboard" onclick="switchTab('dashboard')" class="nav-item active flex items-center gap-2.5 px-3 py-2 rounded-lg text-sm text-[var(--text-secondary)] hover:bg-[var(--bg-subtle)] transition whitespace-nowrap">
            <span>📊</span>
            <span>Dashboard</span>
          </button>
          <button data-tab="analysis" onclick="switchTab('analysis')" class="nav-item flex items-center gap-2.5 px-3 py-2 rounded-lg text-sm text-[var(--text-secondary)] hover:bg-[var(--bg-subtle)] transition whitespace-nowrap">
            <span>🔍</span>
            <span>Deployment Analysis</span>
          </button>
          <button data-tab="agent" onclick="switchTab('agent')" class="nav-item flex items-center gap-2.5 px-3 py-2 rounded-lg text-sm text-[var(--text-secondary)] hover:bg-[var(--bg-subtle)] transition whitespace-nowrap">
            <span>🤖</span>
            <span>AI Agent</span>
          </button>
          <button data-tab="memory" onclick="switchTab('memory')" class="nav-item flex items-center gap-2.5 px-3 py-2 rounded-lg text-sm text-[var(--text-secondary)] hover:bg-[var(--bg-subtle)] transition whitespace-nowrap">
            <span>🧠</span>
            <span>Failure Memory</span>
          </button>
          <button data-tab="simulator" onclick="switchTab('simulator')" class="nav-item flex items-center gap-2.5 px-3 py-2 rounded-lg text-sm text-[var(--text-secondary)] hover:bg-[var(--bg-subtle)] transition whitespace-nowrap">
            <span>🎛️</span>
            <span>What-if Simulator</span>
          </button>
          <button data-tab="recommendations" onclick="switchTab('recommendations')" class="nav-item flex items-center gap-2.5 px-3 py-2 rounded-lg text-sm text-[var(--text-secondary)] hover:bg-[var(--bg-subtle)] transition whitespace-nowrap">
            <span>✨</span>
            <span>AI Recommendations</span>
          </button>
          <button data-tab="inspector" onclick="switchTab('inspector')" class="nav-item flex items-center gap-2.5 px-3 py-2 rounded-lg text-sm text-[var(--text-secondary)] hover:bg-[var(--bg-subtle)] transition whitespace-nowrap">
            <span>🗄️</span>
            <span>API &amp; SQLite Inspector</span>
          </button>
        </nav>
      </div>

      <!-- Sidebar Footer: Mode & Backend Status -->
      <div class="hidden lg:block p-4 border-t border-[var(--border-subtle)] space-y-2.5">
        <div class="flex items-center justify-between text-xs">
          <span class="text-[var(--text-muted)]">Data Mode</span>
          <span id="sidebarModeBadge" class="font-semibold px-2 py-0.5 rounded-full bg-amber-500/15 text-amber-700 dark:text-amber-300">
            Sample Data
          </span>
        </div>
        <div class="flex items-center justify-between text-xs">
          <span class="text-[var(--text-muted)]">Backend API</span>
          <span id="sidebarApiStatus" class="font-medium text-[var(--text-secondary)]">Disconnected</span>
        </div>
        <button onclick="resetDemoData()" class="w-full mt-1 py-1.5 px-3 rounded-lg border dm-subtle text-xs font-medium text-[var(--text-secondary)] hover:text-[var(--text-primary)] transition">
          Reset Sample Data
        </button>
      </div>
    </aside>

    <!-- Main Content Area -->
    <div class="flex-1 flex flex-col min-w-0">

      <!-- Top Utility Bar -->
      <header class="dm-surface border-b px-4 sm:px-6 py-3 flex flex-wrap items-center justify-between gap-3">
        <div class="flex flex-wrap items-center gap-2.5">
          <span id="modeBannerPill" class="inline-flex items-center gap-1.5 text-xs font-medium px-2.5 py-1 rounded-full bg-amber-500/15 text-amber-800 dark:text-amber-300 border border-amber-500/25">
            <span class="w-1.5 h-1.5 rounded-full bg-amber-500"></span>
            Simulated Sample Data Mode (localStorage)
          </span>
          <span class="text-xs text-[var(--text-muted)] hidden sm:inline" id="apiBaseUrlLabel">http://127.0.0.1:8000/api</span>
        </div>

        <div class="flex flex-wrap items-center gap-2">
          <!-- Distinct Colored Box: Signed in -->
          <div class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg bg-emerald-500/15 text-emerald-800 dark:text-emerald-200 border border-emerald-500/35 text-xs font-semibold shadow-2xs">
            <span class="w-2 h-2 rounded-full bg-emerald-500"></span>
            <span>Signed in:</span>
            <span id="headerUserBadge" class="max-w-[150px] sm:max-w-[210px] truncate font-bold">user</span>
          </div>

          <button id="testBackendBtn" onclick="testBackendConnection()" class="px-3 py-1.5 rounded-lg bg-blue-600 hover:bg-blue-700 text-white text-xs font-medium transition">
            Test FastAPI
          </button>
          <button id="useSampleModeBtn" onclick="enableSampleMode()" class="px-3 py-1.5 rounded-lg border dm-subtle text-xs font-medium text-[var(--text-secondary)] hover:text-[var(--text-primary)] transition">
            Use Sample Data Mode
          </button>

          <!-- Distinct Colored Box: Dark / Light Mode -->
          <button
            id="themeToggleBtn"
            onclick="toggleTheme()"
            class="px-3 py-1.5 rounded-lg border border-indigo-400/40 bg-indigo-500/15 hover:bg-indigo-500/25 text-indigo-800 dark:text-indigo-200 text-xs font-semibold transition flex items-center gap-1.5 shadow-2xs"
            title="Switch between Dark and Light mode"
          >
            <span id="themeIcon">🌙</span>
            <span id="themeLabel">Dark Mode</span>
          </button>

          <!-- Distinct Colored Box: Logout -->
          <button
            onclick="logoutUser()"
            class="px-3 py-1.5 rounded-lg border border-rose-500/40 bg-rose-500/15 hover:bg-rose-500/25 text-rose-800 dark:text-rose-200 text-xs font-semibold transition shadow-2xs"
            title="Sign out of DeployMind"
          >
            Logout
          </button>
        </div>
      </header>

      <!-- Data Transparency Notice -->
      <div class="px-4 sm:px-6 pt-4">
        <div class="p-3.5 rounded-xl dm-subtle border text-xs text-[var(--text-secondary)] leading-relaxed">
          <strong class="text-[var(--text-primary)]">Sample Data &amp; Mode Transparency:</strong>
          All initial deployments, failure memory incidents, and rule-based calculations use pre-populated <em>sample/simulated data</em> stored in <code class="px-1 py-0.5 rounded bg-black/5 dark:bg-white/10">localStorage</code> unless you connect a running local Python FastAPI + SQLite backend. No fake backend success messages are shown if a server call fails.
        </div>
      </div>

      <!-- Pages Container -->
      <main class="flex-1 p-4 sm:p-6 space-y-6 max-w-7xl w-full mx-auto">

        <!-- ================= 1. DASHBOARD PAGE ================= -->
        <section id="page-dashboard" class="page-section space-y-6">
          <!-- Cute & Compact Welcome Card -->
          <div class="dm-surface border rounded-xl p-4 sm:p-5 flex flex-col sm:flex-row sm:items-center sm:justify-between gap-4 bg-gradient-to-r from-blue-500/10 via-indigo-500/5 to-transparent">
            <div class="flex items-start sm:items-center gap-3.5">
              <div class="w-11 h-11 rounded-2xl bg-blue-600/15 border border-blue-500/25 text-blue-600 dark:text-blue-300 flex items-center justify-center text-xl shrink-0">
                👋
              </div>
              <div>
                <div class="flex flex-wrap items-center gap-2">
                  <h2 class="text-base font-semibold">Welcome to DeployMind</h2>
                  <span class="text-[11px] font-medium px-2 py-0.5 rounded-full bg-blue-600/10 text-blue-700 dark:text-blue-300">
                    Pre-Release Guard
                  </span>
                </div>
                <p class="text-xs sm:text-sm text-[var(--text-secondary)] mt-0.5">
                  Spot risky releases early, inspect root causes, and test changes safely before shipping.
                </p>
              </div>
            </div>
            <div class="flex items-center gap-2 shrink-0">
              <button onclick="switchTab('analysis')" class="px-3.5 py-2 rounded-lg bg-blue-600 hover:bg-blue-700 text-white text-xs font-medium transition">
                Analyze a Deployment
              </button>
              <button onclick="switchTab('simulator')" class="px-3.5 py-2 rounded-lg border dm-subtle text-xs font-medium text-[var(--text-secondary)] hover:text-[var(--text-primary)] transition">
                Try What-if Simulator
              </button>
            </div>
          </div>

          <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-2">
            <div>
              <h1 class="text-2xl font-bold tracking-tight">Deployment Risk Overview</h1>
              <p class="text-sm text-[var(--text-muted)]">Sample deployment history with transparent risk scoring and status tracking.</p>
            </div>
            <button onclick="switchTab('analysis')" class="self-start sm:self-auto px-4 py-2 rounded-lg bg-blue-600 hover:bg-blue-700 text-white text-sm font-medium transition">
              + New Deployment Analysis
            </button>
          </div>

          <!-- KPI Cards -->
          <div class="grid grid-cols-1 sm:grid-cols-2 xl:grid-cols-4 gap-4">
            <div class="dm-surface border rounded-xl p-5">
              <div class="text-xs font-medium text-[var(--text-muted)] uppercase tracking-wider">Total Deployments</div>
              <div id="kpiTotal" class="mt-2 text-3xl font-bold">0</div>
              <div class="mt-1 text-xs text-[var(--text-secondary)]">Recorded runs in current store</div>
            </div>
            <div class="dm-surface border rounded-xl p-5">
              <div class="text-xs font-medium text-[var(--text-muted)] uppercase tracking-wider">Successful</div>
              <div id="kpiSuccess" class="mt-2 text-3xl font-bold text-emerald-600 dark:text-emerald-400">0</div>
              <div class="mt-1 text-xs text-[var(--text-secondary)]">Low-risk / passed releases</div>
            </div>
            <div class="dm-surface border rounded-xl p-5">
              <div class="text-xs font-medium text-[var(--text-muted)] uppercase tracking-wider">Failed / Warning</div>
              <div id="kpiFailed" class="mt-2 text-3xl font-bold text-rose-600 dark:text-rose-400">0</div>
              <div class="mt-1 text-xs text-[var(--text-secondary)]">Elevated risk or incidents</div>
            </div>
            <div class="dm-surface border rounded-xl p-5">
              <div class="text-xs font-medium text-[var(--text-muted)] uppercase tracking-wider">Avg Risk Score</div>
              <div id="kpiAvgRisk" class="mt-2 text-3xl font-bold text-amber-600 dark:text-amber-400">0</div>
              <div class="mt-1 text-xs text-[var(--text-secondary)]">Scale 0 (safe) – 100 (critical)</div>
            </div>
          </div>

          <!-- Charts Row -->
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
            <div class="dm-surface border rounded-xl p-5">
              <div class="flex items-center justify-between mb-3">
                <h2 class="text-base font-semibold">Risk Trend Across Deployments</h2>
                <span class="text-xs text-[var(--text-muted)]">0–100 Risk Score</span>
              </div>
              <div class="h-64">
                <canvas id="riskTrendChart"></canvas>
              </div>
            </div>
            <div class="dm-surface border rounded-xl p-5">
              <div class="flex items-center justify-between mb-3">
                <h2 class="text-base font-semibold">Deployment Outcomes</h2>
                <span class="text-xs text-[var(--text-muted)]">Success vs Warning / Failed</span>
              </div>
              <div class="h-64">
                <canvas id="outcomeChart"></canvas>
              </div>
            </div>
          </div>

          <!-- Recent Deployments Table -->
          <div class="dm-surface border rounded-xl overflow-hidden">
            <div class="px-5 py-4 border-b border-[var(--border-subtle)] flex items-center justify-between">
              <h2 class="text-base font-semibold">Recent Deployments</h2>
              <span id="recentCountLabel" class="text-xs text-[var(--text-muted)]"></span>
            </div>
            <div class="overflow-x-auto">
              <table class="w-full text-left border-collapse text-sm">
                <thead>
                  <tr class="border-b border-[var(--border-subtle)] text-xs uppercase tracking-wider text-[var(--text-muted)] dm-subtle">
                    <th class="py-3 px-4 font-semibold">Service</th>
                    <th class="py-3 px-4 font-semibold">Environment</th>
                    <th class="py-3 px-4 font-semibold">Version</th>
                    <th class="py-3 px-4 font-semibold">Risk Score</th>
                    <th class="py-3 px-4 font-semibold">Status</th>
                    <th class="py-3 px-4 font-semibold">Timestamp</th>
                  </tr>
                </thead>
                <tbody id="recentDeploymentsBody" class="divide-y divide-[var(--border-subtle)]"></tbody>
              </table>
            </div>
          </div>
        </section>

        <!-- ================= 2. DEPLOYMENT ANALYSIS PAGE ================= -->
        <section id="page-analysis" class="page-section hidden space-y-6">
          <div>
            <h1 class="text-2xl font-bold tracking-tight">Deployment Analysis</h1>
            <p class="text-sm text-[var(--text-muted)]">Upload real log files (<code class="text-xs">.log</code>, <code class="text-xs">.txt</code>, <code class="text-xs">.json</code>) or load a sample scenario to compute a transparent 0–100 risk score, root cause analysis, and recommended solutions.</p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
            <!-- Left Form Column -->
            <form id="analysisForm" onsubmit="handleAnalyzeSubmit(event)" class="lg:col-span-7 dm-surface border rounded-xl p-5 space-y-4">
              <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
                <div>
                  <label class="block text-xs font-medium text-[var(--text-secondary)] mb-1">Service Name</label>
                  <input id="serviceNameInput" type="text" required placeholder="checkout-api" class="w-full px-3 py-2 rounded-lg border dm-input text-sm" />
                </div>
                <div>
                  <label class="block text-xs font-medium text-[var(--text-secondary)] mb-1">Environment</label>
                  <select id="environmentInput" class="w-full px-3 py-2 rounded-lg border dm-input text-sm">
                    <option value="Production">Production</option>
                    <option value="Staging">Staging</option>
                    <option value="QA">QA</option>
                    <option value="Development">Development</option>
                  </select>
                </div>
                <div>
                  <label class="block text-xs font-medium text-[var(--text-secondary)] mb-1">Version</label>
                  <input id="versionInput" type="text" required placeholder="v2.4.0" class="w-full px-3 py-2 rounded-lg border dm-input text-sm" />
                </div>
              </div>

              <!-- Log File Upload Dropzone -->
              <div>
                <label class="block text-xs font-medium text-[var(--text-secondary)] mb-1">Upload Deployment Log File (.log, .txt, .json)</label>
                <div id="dropZone" onclick="document.getElementById('logFileInput').click()" class="border-2 border-dashed border-[var(--border-strong)] hover:border-blue-500 rounded-xl p-4 text-center cursor-pointer transition dm-subtle">
                  <input id="logFileInput" type="file" accept=".log,.txt,.json,text/plain,application/json" class="hidden" onchange="handleLogFileSelected(event)" />
                  <p class="text-sm font-medium">Click to choose a log file or drag &amp; drop here</p>
                  <p id="uploadedFileName" class="text-xs text-[var(--text-muted)] mt-1">No file uploaded yet • Supports .log, .txt, .json</p>
                </div>
              </div>

              <!-- Log Content Textarea -->
              <div>
                <div class="flex items-center justify-between mb-1">
                  <label class="block text-xs font-medium text-[var(--text-secondary)]">Deployment Log Content (reads uploaded file or accepts pasted logs)</label>
                  <span id="logLineCount" class="text-xs text-[var(--text-muted)]">0 lines</span>
                </div>
                <textarea id="logContentInput" rows="6" oninput="updateLogLineCount()" placeholder="[INFO] Starting deployment...&#10;[ERROR] Connection timeout to primary DB..." class="w-full px-3 py-2 rounded-lg border dm-input font-mono text-xs leading-relaxed"></textarea>
              </div>

              <!-- Proposed Code Changes -->
              <div>
                <label class="block text-xs font-medium text-[var(--text-secondary)] mb-1">Proposed Code Changes / Diff (optional)</label>
                <textarea id="codeChangesInput" rows="4" placeholder="e.g., ALTER TABLE orders DROP COLUMN legacy_status;&#10;or updated retry/timeout config..." class="w-full px-3 py-2 rounded-lg border dm-input font-mono text-xs leading-relaxed"></textarea>
              </div>

              <!-- Action Buttons -->
              <div class="flex flex-wrap items-center gap-2.5 pt-2">
                <button type="submit" class="px-4 py-2 rounded-lg bg-blue-600 hover:bg-blue-700 text-white text-sm font-medium transition">
                  Analyze Deployment
                </button>
                <button type="button" onclick="loadSampleScenario('high')" class="px-3 py-2 rounded-lg border border-rose-500/30 bg-rose-500/10 text-rose-700 dark:text-rose-300 text-xs font-medium hover:bg-rose-500/20 transition">
                  Load High-Risk Sample
                </button>
                <button type="button" onclick="loadSampleScenario('low')" class="px-3 py-2 rounded-lg border border-emerald-500/30 bg-emerald-500/10 text-emerald-700 dark:text-emerald-300 text-xs font-medium hover:bg-emerald-500/20 transition">
                  Load Low-Risk Sample
                </button>
                <button type="button" onclick="clearAnalysisForm()" class="px-3 py-2 rounded-lg border dm-subtle text-xs font-medium text-[var(--text-secondary)] hover:text-[var(--text-primary)] transition">
                  Clear
                </button>
              </div>
            </form>

            <!-- Right Analysis Output Column -->
            <div class="lg:col-span-5 dm-surface border rounded-xl p-5 flex flex-col justify-between space-y-5">
              <div id="analysisEmptyState" class="py-12 text-center space-y-2">
                <div class="text-3xl">🩺</div>
                <h3 class="text-sm font-semibold">No Analysis Run Yet</h3>
                <p class="text-xs text-[var(--text-muted)] max-w-xs mx-auto">Submit the form with log content/file or load a High-Risk / Low-Risk sample scenario to inspect the risk breakdown.</p>
              </div>

              <div id="analysisResultCard" class="hidden space-y-5">
                <div class="flex items-start justify-between gap-4 pb-4 border-b border-[var(--border-subtle)]">
                  <div>
                    <span id="resultSourceBadge" class="inline-block text-[11px] font-medium px-2 py-0.5 rounded-full dm-subtle border text-[var(--text-secondary)] mb-1.5"></span>
                    <h3 id="resultTitle" class="text-lg font-bold"></h3>
                    <p id="resultMeta" class="text-xs text-[var(--text-muted)]"></p>
                  </div>
                  <div class="text-right">
                    <div id="resultRiskScore" class="text-3xl font-extrabold"></div>
                    <div id="resultRiskLevel" class="text-xs font-semibold uppercase tracking-wide"></div>
                  </div>
                </div>

                <div>
                  <h4 class="text-xs font-semibold uppercase tracking-wider text-[var(--text-muted)] mb-2">Root Cause Analysis</h4>
                  <ul id="resultRootCauses" class="space-y-1.5 text-sm list-disc list-inside text-[var(--text-secondary)]"></ul>
                </div>

                <div>
                  <h4 class="text-xs font-semibold uppercase tracking-wider text-[var(--text-muted)] mb-2">Recommended Solutions</h4>
                  <ul id="resultSolutions" class="space-y-1.5 text-sm list-disc list-inside text-[var(--text-secondary)]"></ul>
                </div>

                <div class="pt-3 border-t border-[var(--border-subtle)] flex items-center justify-between text-xs text-[var(--text-muted)]">
                  <span id="resultStatusLabel"></span>
                  <span id="resultSavedHint">Saved to history</span>
                </div>
              </div>
            </div>
          </div>
        </section>

        <!-- ================= 3. AI AGENT PAGE ================= -->
        <section id="page-agent" class="page-section hidden space-y-6">
          <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-3">
            <div>
              <h1 class="text-2xl font-bold tracking-tight">DeployMind AI Agent</h1>
              <p class="text-sm text-[var(--text-muted)]">Multi-step autonomous release triage agent: observes logs &amp; diffs, recalls past Failure Memory, synthesizes risk &amp; root causes, and executes safe mitigation actions.</p>
            </div>
            <div class="flex items-center gap-2">
              <button type="button" onclick="loadAgentScenario('incident')" class="px-3 py-1.5 rounded-lg border border-rose-500/30 bg-rose-500/10 text-rose-700 dark:text-rose-300 text-xs font-medium hover:bg-rose-500/20 transition">
                Load Incident Triage Scenario
              </button>
              <button type="button" onclick="loadAgentScenario('safe')" class="px-3 py-1.5 rounded-lg border border-emerald-500/30 bg-emerald-500/10 text-emerald-700 dark:text-emerald-300 text-xs font-medium hover:bg-emerald-500/20 transition">
                Load Safe Rollout Scenario
              </button>
            </div>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
            <!-- Agent Goal & Context Input -->
            <div class="lg:col-span-5 dm-surface border rounded-xl p-5 space-y-4">
              <div class="flex items-center justify-between">
                <h2 class="text-base font-semibold">Agent Mission &amp; Context</h2>
                <span id="agentEngineBadge" class="text-[11px] font-medium px-2 py-0.5 rounded-full bg-blue-500/10 text-blue-700 dark:text-blue-300">
                  Rule-Based Fallback Ready
                </span>
              </div>

              <div>
                <label class="block text-xs font-medium text-[var(--text-secondary)] mb-1">Agent Objective</label>
                <input id="agentGoalInput" type="text" value="Triage deployment risk, match past incidents, and propose concrete pre-release mitigations." class="w-full px-3 py-2 rounded-lg border dm-input text-sm" />
              </div>

              <div class="grid grid-cols-2 gap-3">
                <div>
                  <label class="block text-xs font-medium text-[var(--text-secondary)] mb-1">Service</label>
                  <input id="agentServiceInput" type="text" value="payment-gateway" class="w-full px-3 py-2 rounded-lg border dm-input text-sm" />
                </div>
                <div>
                  <label class="block text-xs font-medium text-[var(--text-secondary)] mb-1">Environment</label>
                  <select id="agentEnvInput" class="w-full px-3 py-2 rounded-lg border dm-input text-sm">
                    <option value="Production">Production</option>
                    <option value="Staging">Staging</option>
                    <option value="QA">QA</option>
                  </select>
                </div>
              </div>

              <div>
                <label class="block text-xs font-medium text-[var(--text-secondary)] mb-1">Gemini API Key (Optional — uses smart rule engine if blank)</label>
                <input id="agentApiKeyInput" type="password" placeholder="AIza... (optional for live Gemini reasoning)" class="w-full px-3 py-2 rounded-lg border dm-input text-xs font-mono" />
              </div>

              <div>
                <label class="block text-xs font-medium text-[var(--text-secondary)] mb-1">Observed Logs</label>
                <textarea id="agentLogsInput" rows="5" class="w-full px-3 py-2 rounded-lg border dm-input font-mono text-xs leading-relaxed">[ERROR] Connection pool exhausted waiting for Postgres primary
[WARN] Upstream webhook latency p99 spiked to 4200ms
[ERROR] 401 Unauthorized on OAuth token refresh</textarea>
              </div>

              <div>
                <label class="block text-xs font-medium text-[var(--text-secondary)] mb-1">Proposed Diff / Config Change</label>
                <textarea id="agentDiffInput" rows="3" class="w-full px-3 py-2 rounded-lg border dm-input font-mono text-xs leading-relaxed">ALTER TABLE payments DROP COLUMN legacy_settlement_ref;
MAX_POOL_CONNECTIONS=12</textarea>
              </div>

              <button id="runAgentBtn" type="button" onclick="runAiAgent()" class="w-full py-2.5 px-4 rounded-lg bg-blue-600 hover:bg-blue-700 text-white text-sm font-semibold transition">
                Run AI Agent
              </button>
            </div>

            <!-- Agent Reasoning Trace & Executable Actions -->
            <div class="lg:col-span-7 space-y-5">
              <div class="dm-surface border rounded-xl p-5 space-y-4">
                <div class="flex flex-wrap items-center justify-between gap-2 pb-3 border-b border-[var(--border-subtle)]">
                  <div>
                    <h2 class="text-base font-semibold">Agent Execution Trace</h2>
                    <p id="agentRunSummary" class="text-xs text-[var(--text-muted)]">Click "Run AI Agent" to execute Observe → Recall Memory → Decide &amp; Plan → Act.</p>
                  </div>
                  <div class="text-right">
                    <span class="text-[11px] uppercase tracking-wider text-[var(--text-muted)] block">Assessed Risk</span>
                    <span id="agentRiskScoreDisplay" class="text-2xl font-extrabold text-[var(--text-primary)]">--</span>
                  </div>
                </div>

                <div id="agentStepsList" class="space-y-3">
                  <div class="p-3.5 rounded-lg dm-subtle border text-xs text-[var(--text-muted)]">
                    <strong>1. Observe:</strong> Waiting for logs &amp; diff input...
                  </div>
                  <div class="p-3.5 rounded-lg dm-subtle border text-xs text-[var(--text-muted)]">
                    <strong>2. Recall Memory:</strong> Will cross-check against stored Failure Memory incidents.
                  </div>
                  <div class="p-3.5 rounded-lg dm-subtle border text-xs text-[var(--text-muted)]">
                    <strong>3. Decide &amp; Plan:</strong> Will synthesize root causes, risk score, and ordered action items.
                  </div>
                  <div class="p-3.5 rounded-lg dm-subtle border text-xs text-[var(--text-muted)]">
                    <strong>4. Act:</strong> Ready to apply recommendations or record incidents with one click.
                  </div>
                </div>
              </div>

              <!-- Agent Recommended Actions -->
              <div class="dm-surface border rounded-xl p-5 space-y-3">
                <div class="flex items-center justify-between">
                  <h3 class="text-sm font-semibold">Agent Action Plan</h3>
                  <span id="agentActionFeedback" class="text-xs font-medium text-emerald-600 dark:text-emerald-400"></span>
                </div>
                <div id="agentActionsContainer" class="space-y-2.5 text-sm text-[var(--text-secondary)]">
                  <p class="text-xs text-[var(--text-muted)]">Run the AI Agent to generate actionable recommendations and quick-apply buttons.</p>
                </div>
              </div>
            </div>
          </div>
        </section>

        <!-- ================= 4. FAILURE MEMORY PAGE ================= -->
        <section id="page-memory" class="page-section hidden space-y-6">
          <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-3">
            <div>
              <h1 class="text-2xl font-bold tracking-tight">Failure Memory</h1>
              <p class="text-sm text-[var(--text-muted)]">Searchable repository of past deployment failures, root causes, and verified fixes.</p>
            </div>
            <div class="w-full sm:w-72">
              <input id="memorySearchInput" type="text" oninput="renderFailureMemory()" placeholder="Search service, symptom, or fix..." class="w-full px-3 py-2 rounded-lg border dm-input text-sm" />
            </div>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
            <!-- Add Incident Form -->
            <form id="memoryForm" onsubmit="handleAddIncident(event)" class="lg:col-span-4 dm-surface border rounded-xl p-5 space-y-3.5 self-start">
              <h2 class="text-base font-semibold">Record Past Incident</h2>
              <div>
                <label class="block text-xs font-medium text-[var(--text-secondary)] mb-1">Service</label>
                <input id="incService" type="text" required placeholder="auth-service" class="w-full px-3 py-2 rounded-lg border dm-input text-sm" />
              </div>
              <div>
                <label class="block text-xs font-medium text-[var(--text-secondary)] mb-1">Error / Symptom Title</label>
                <input id="incTitle" type="text" required placeholder="Redis cache eviction storm during peak login" class="w-full px-3 py-2 rounded-lg border dm-input text-sm" />
              </div>
              <div>
                <label class="block text-xs font-medium text-[var(--text-secondary)] mb-1">Root Cause</label>
                <textarea id="incRootCause" rows="2" required placeholder="Missing TTL on session keys caused memory pressure." class="w-full px-3 py-2 rounded-lg border dm-input text-xs"></textarea>
              </div>
              <div>
                <label class="block text-xs font-medium text-[var(--text-secondary)] mb-1">Verified Fix</label>
                <textarea id="incFix" rows="2" required placeholder="Configured maxmemory-policy allkeys-lru and 24h TTL." class="w-full px-3 py-2 rounded-lg border dm-input text-xs"></textarea>
              </div>
              <div>
                <label class="block text-xs font-medium text-[var(--text-secondary)] mb-1">Tags (comma-separated)</label>
                <input id="incTags" type="text" placeholder="redis, cache, timeout" class="w-full px-3 py-2 rounded-lg border dm-input text-sm" />
              </div>
              <button type="submit" class="w-full py-2 px-4 rounded-lg bg-blue-600 hover:bg-blue-700 text-white text-sm font-medium transition">
                Save to Failure Memory
              </button>
            </form>

            <!-- Incidents List -->
            <div id="incidentsList" class="lg:col-span-8 space-y-4"></div>
          </div>
        </section>

        <!-- ================= 5. WHAT-IF SIMULATOR PAGE ================= -->
        <section id="page-simulator" class="page-section hidden space-y-6">
          <div>
            <h1 class="text-2xl font-bold tracking-tight">What-if Deployment Simulator</h1>
            <p class="text-sm text-[var(--text-muted)]">Adjust release parameters interactively to estimate deployment risk before rolling out.</p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
            <div class="lg:col-span-7 dm-surface border rounded-xl p-5 space-y-5">
              <div>
                <div class="flex justify-between text-sm font-medium mb-1">
                  <span>Code Change Size (LOC modified)</span>
                  <span id="simLocVal" class="font-mono text-blue-600 dark:text-blue-400">350 LOC</span>
                </div>
                <input id="simLoc" type="range" min="10" max="2500" step="10" value="350" oninput="updateSimulator()" class="w-full accent-blue-600" />
              </div>

              <div>
                <div class="flex justify-between text-sm font-medium mb-1">
                  <span>Test Coverage (%)</span>
                  <span id="simCoverageVal" class="font-mono text-blue-600 dark:text-blue-400">72%</span>
                </div>
                <input id="simCoverage" type="range" min="0" max="100" step="1" value="72" oninput="updateSimulator()" class="w-full accent-blue-600" />
              </div>

              <div>
                <div class="flex justify-between text-sm font-medium mb-1">
                  <span>Traffic Spike Factor</span>
                  <span id="simTrafficVal" class="font-mono text-blue-600 dark:text-blue-400">1.4x</span>
                </div>
                <input id="simTraffic" type="range" min="0.5" max="5.0" step="0.1" value="1.4" oninput="updateSimulator()" class="w-full accent-blue-600" />
              </div>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-2">
                <label class="flex items-center gap-2.5 p-3 rounded-lg border dm-subtle cursor-pointer text-sm">
                  <input id="simDbMigration" type="checkbox" onchange="updateSimulator()" class="w-4 h-4 accent-blue-600 rounded" />
                  <span>Includes Database Migration</span>
                </label>
                <label class="flex items-center gap-2.5 p-3 rounded-lg border dm-subtle cursor-pointer text-sm">
                  <input id="simFeatureFlag" type="checkbox" checked onchange="updateSimulator()" class="w-4 h-4 accent-blue-600 rounded" />
                  <span>Protected by Feature Flag</span>
                </label>
              </div>

              <div>
                <label class="block text-xs font-medium text-[var(--text-secondary)] mb-1">Rollback Readiness</label>
                <select id="simRollback" onchange="updateSimulator()" class="w-full px-3 py-2 rounded-lg border dm-input text-sm">
                  <option value="automated">Automated Canary / Instant Rollback (&lt; 1 min)</option>
                  <option value="manual" selected>Manual Pipeline Rollback (5–15 min)</option>
                  <option value="none">No Rollback / Destructive Change</option>
                </select>
              </div>
            </div>

            <div class="lg:col-span-5 dm-surface border rounded-xl p-5 flex flex-col justify-between space-y-4">
              <div>
                <span class="text-xs font-medium uppercase tracking-wider text-[var(--text-muted)]">Simulated Risk Score</span>
                <div class="flex items-baseline gap-3 mt-2">
                  <span id="simScoreDisplay" class="text-5xl font-extrabold"></span>
                  <span id="simTierBadge" class="text-xs font-semibold px-2.5 py-1 rounded-full"></span>
                </div>
                <p id="simSummaryText" class="text-sm text-[var(--text-secondary)] mt-3 leading-relaxed"></p>
              </div>

              <div class="p-3.5 rounded-lg dm-subtle border space-y-1.5">
                <div class="text-xs font-semibold uppercase tracking-wider text-[var(--text-muted)]">Key Risk Drivers</div>
                <ul id="simDriversList" class="text-xs space-y-1 text-[var(--text-secondary)] list-disc list-inside"></ul>
              </div>
            </div>
          </div>
        </section>

        <!-- ================= 6. AI RECOMMENDATIONS PAGE ================= -->
        <section id="page-recommendations" class="page-section hidden space-y-6">
          <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-3">
            <div>
              <h1 class="text-2xl font-bold tracking-tight">AI Recommendations</h1>
              <p class="text-sm text-[var(--text-muted)]">Actionable engineering recommendations with clear status tracking. Designed to pair with an Azure AI Foundry / LLM service in your FastAPI backend.</p>
            </div>
            <div class="flex items-center gap-2">
              <select id="recFilterSelect" onchange="renderRecommendations()" class="px-3 py-1.5 rounded-lg border dm-input text-xs font-medium">
                <option value="all">All Statuses</option>
                <option value="Open">Open</option>
                <option value="In Progress">In Progress</option>
                <option value="Completed">Completed</option>
              </select>
            </div>
          </div>

          <div id="recommendationsGrid" class="grid grid-cols-1 md:grid-cols-2 gap-4"></div>
        </section>

        <!-- ================= 7. API & SQLITE INSPECTOR PAGE ================= -->
        <section id="page-inspector" class="page-section hidden space-y-6">
          <div>
            <h1 class="text-2xl font-bold tracking-tight">API &amp; SQLite Inspector</h1>
            <p class="text-sm text-[var(--text-muted)]">Inspect the active data mode, configure your local FastAPI backend URL, test live endpoints, and view raw <code class="text-xs">localStorage</code> records.</p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
            <div class="lg:col-span-5 dm-surface border rounded-xl p-5 space-y-4">
              <h2 class="text-base font-semibold">Backend Connection Settings</h2>
              <div>
                <label class="block text-xs font-medium text-[var(--text-secondary)] mb-1">FastAPI Base URL</label>
                <input id="apiUrlInput" type="text" value="http://127.0.0.1:8000/api" class="w-full px-3 py-2 rounded-lg border dm-input font-mono text-xs" />
              </div>
              <div class="flex flex-wrap gap-2">
                <button onclick="saveAndTestApiUrl()" class="px-3.5 py-2 rounded-lg bg-blue-600 hover:bg-blue-700 text-white text-xs font-medium transition">
                  Save &amp; Test Connection
                </button>
                <button onclick="enableSampleMode()" class="px-3.5 py-2 rounded-lg border dm-subtle text-xs font-medium text-[var(--text-secondary)] hover:text-[var(--text-primary)] transition">
                  Force Sample Data Mode
                </button>
              </div>
              <div id="inspectorConnectionOutput" class="p-3 rounded-lg dm-subtle border font-mono text-xs text-[var(--text-secondary)] whitespace-pre-wrap">
Status: Using Simulated Sample Data Mode (localStorage). No backend connection attempted yet.
              </div>
            </div>

            <div class="lg:col-span-7 dm-surface border rounded-xl p-5 space-y-3">
              <div class="flex items-center justify-between">
                <h2 class="text-base font-semibold">localStorage State Snapshot</h2>
                <button onclick="refreshStorageSnapshot()" class="px-2.5 py-1 rounded-md border dm-subtle text-xs font-medium text-[var(--text-secondary)] hover:text-[var(--text-primary)]">
                  Refresh
                </button>
              </div>
              <pre id="storageSnapshotPre" class="p-3.5 rounded-lg dm-subtle border font-mono text-xs overflow-auto max-h-96 text-[var(--text-secondary)]"></pre>
            </div>
          </div>
        </section>

      </main>
    </div>
  </div>

  <!-- ================= FLOATING WALKING DUCK AI ASSISTANT ================= -->
  <div id="aiFloatWidget" class="ai-float-wrap fixed bottom-5 right-5 z-50 flex flex-col items-end gap-2.5 hidden">
    <!-- Chat Drawer -->
    <div id="aiGuideDrawer" class="hidden w-80 sm:w-96 dm-surface border rounded-2xl shadow-xl overflow-hidden">
      <div class="px-4 py-3 bg-blue-600 text-white flex items-center justify-between">
        <div class="flex items-center gap-2.5">
          <span class="w-8 h-8 rounded-full bg-white/15 flex items-center justify-center text-base">🦆</span>
          <div>
            <div class="text-sm font-semibold leading-tight">DeployMind Duck Guide</div>
            <div class="text-[11px] text-blue-100">Friendly guide • Uploads, pages &amp; quick help</div>
          </div>
        </div>
        <button onclick="toggleAiGuideDrawer(false)" class="w-7 h-7 rounded-full hover:bg-white/15 flex items-center justify-center text-sm font-bold" aria-label="Close AI Guide">
          ✕
        </button>
      </div>

      <!-- Quick Helper Chips -->
      <div class="px-3 pt-2.5 pb-1.5 flex flex-wrap gap-1.5 border-b border-[var(--border-subtle)] dm-subtle">
        <button type="button" onclick="askAiGuide('Where do I upload logs and deployment details?')" class="text-[11px] px-2.5 py-1 rounded-full border dm-surface hover:border-blue-500 transition">
          Where to upload?
        </button>
        <button type="button" onclick="askAiGuide('Explain this entire website simply')" class="text-[11px] px-2.5 py-1 rounded-full border dm-surface hover:border-blue-500 transition">
          Explain website
        </button>
        <button type="button" onclick="askAiGuide('How do I test high risk vs low risk?')" class="text-[11px] px-2.5 py-1 rounded-full border dm-surface hover:border-blue-500 transition">
          Test risk samples
        </button>
        <button type="button" onclick="askAiGuide('Hi! How are you today?')" class="text-[11px] px-2.5 py-1 rounded-full border dm-surface hover:border-blue-500 transition">
          Say hi
        </button>
      </div>

      <!-- Messages -->
      <div id="aiGuideMessages" class="p-3.5 space-y-2.5 max-h-72 overflow-y-auto text-xs leading-relaxed"></div>

      <!-- Input -->
      <form onsubmit="handleAiGuideSubmit(event)" class="p-2.5 border-t border-[var(--border-subtle)] flex items-center gap-2">
        <input
          id="aiGuideInput"
          type="text"
          placeholder="Ask where to upload, how a page works, or say hi..."
          class="flex-1 px-3 py-2 rounded-xl border dm-input text-xs"
        />
        <button type="submit" class="px-3 py-2 rounded-xl bg-blue-600 hover:bg-blue-700 text-white text-xs font-semibold transition">
          Send
        </button>
      </form>
    </div>

    <!-- Hover Comment + Walking Duck Circular Button -->
    <div class="flex items-center gap-2.5">
      <div class="ai-hover-comment px-3.5 py-1.5 rounded-full dm-surface border border-blue-500/30 text-xs font-semibold text-[var(--text-primary)] shadow-md whitespace-nowrap">
        May I help you?
      </div>

      <div class="duck-forward-track">
        <button
          id="aiFloatBtn"
          type="button"
          onclick="toggleAiGuideDrawer()"
          aria-label="Open DeployMind Duck Assistant — May I help you?"
          class="p-1 bg-transparent border-0 shadow-none flex items-center justify-center cursor-pointer transition hover:scale-105 active:scale-95 focus:outline-none"
        >
          <span class="duck-walker" aria-hidden="true">
            <!-- Cute Walking Duck SVG -->
            <svg class="w-11 h-11 drop-shadow-md" viewBox="0 0 36 36" fill="none" xmlns="http://www.w3.org/2000/svg">
              <!-- Body -->
              <ellipse cx="16.5" cy="21" rx="8.5" ry="6.2" fill="#FACC15" stroke="#854D0E" stroke-width="1.6"/>
              <!-- Wing -->
              <path d="M12.5 20.5C15 19 18.5 19.3 20.2 21.3C18.2 22.8 14.8 22.7 12.5 20.5Z" fill="#EAB308" stroke="#854D0E" stroke-width="1.2"/>
              <!-- Neck & Head -->
              <circle cx="23.5" cy="13.5" r="5" fill="#FACC15" stroke="#854D0E" stroke-width="1.6"/>
              <!-- Eye -->
              <circle cx="25.2" cy="12.5" r="1.25" fill="#0F172A"/>
              <!-- Beak -->
              <path d="M28.2 13.8L33 14.7L28.2 16.2Z" fill="#F97316" stroke="#854D0E" stroke-width="1.3" stroke-linejoin="round"/>
              <!-- Walking Feet -->
              <path d="M13.5 26.8L12 30.5M12 30.5H15" stroke="#EA580C" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"/>
              <path d="M19.5 26.8L21.5 30.5M21.5 30.5H24.5" stroke="#EA580C" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"/>
            </svg>
          </span>
        </button>
      </div>
    </div>
  </div>

  <script>
    // =========================================================================
    // 1. STORAGE KEYS & INITIAL SAMPLE DATA
    // =========================================================================
    const STORAGE_KEYS = {
      DEPLOYMENTS: 'deploymind_deployments_v1',
      INCIDENTS: 'deploymind_incidents_v1',
      RECOMMENDATIONS: 'deploymind_recommendations_v1',
      MODE: 'deploymind_mode_v1',
      API_URL: 'deploymind_api_url_v1',
      THEME: 'deploymind_theme_v1',
      SESSION: 'deploymind_session_v1'
    };

    const DEFAULT_API_URL = 'http://127.0.0.1:8000/api';

    const SAMPLE_DEPLOYMENTS = [
      {
        id: 'dep-101',
        service: 'auth-service',
        environment: 'Production',
        version: 'v1.8.2',
        riskScore: 18,
        status: 'Success',
        timestamp: '2026-05-10 09:15 UTC',
        summary: 'Token refresh TTL adjustment; all health checks passed.'
      },
      {
        id: 'dep-102',
        service: 'billing-api',
        environment: 'Production',
        version: 'v3.0.0-rc1',
        riskScore: 84,
        status: 'Failed',
        timestamp: '2026-05-11 14:40 UTC',
        summary: 'DB connection pool exhaustion and 504 timeouts during invoice sync.'
      },
      {
        id: 'dep-103',
        service: 'search-indexer',
        environment: 'Staging',
        version: 'v2.1.0',
        riskScore: 46,
        status: 'Warning',
        timestamp: '2026-05-12 11:05 UTC',
        summary: 'Elevated re-index latency on large shards; within staging SLO.'
      },
      {
        id: 'dep-104',
        service: 'notification-worker',
        environment: 'Production',
        version: 'v1.4.9',
        riskScore: 22,
        status: 'Success',
        timestamp: '2026-05-13 17:20 UTC',
        summary: 'Clean rollout with retry backoff improvements.'
      }
    ];

    const SAMPLE_INCIDENTS = [
      {
        id: 'inc-1',
        service: 'billing-api',
        title: 'Postgres Connection Pool Exhaustion Under Retry Storm',
        rootCause: 'Aggressive client retry loops without jitter opened simultaneous connections when upstream latency rose.',
        fix: 'Added exponential backoff with jitter, capped max pool size per pod, and enabled PgBouncer transaction pooling.',
        tags: ['postgres', 'timeout', 'pool', '504']
      },
      {
        id: 'inc-2',
        service: 'auth-service',
        title: 'JWT Verification Failure After Clock Skew',
        rootCause: 'Container host clock drifted by 90 seconds while strict nbf/exp validation rejected valid tokens.',
        fix: 'Configured NTP sync on nodes and allowed a 15s clock skew tolerance in token verifier.',
        tags: ['auth', '401', 'jwt', 'clock']
      },
      {
        id: 'inc-3',
        service: 'orders-db',
        title: 'Table Lock Contention During Synchronous Schema Alter',
        rootCause: 'Running a blocking column drop/alter on a high-write table queued downstream queries.',
        fix: 'Switched to expand-and-contract migrations with lock timeouts and off-peak maintenance windows.',
        tags: ['migration', 'sql', 'lock', 'drop']
      }
    ];

    const SAMPLE_RECOMMENDATIONS = [
      {
        id: 'rec-1',
        title: 'Enforce Connection Pool Limits & Circuit Breakers on Upstream Calls',
        service: 'billing-api',
        priority: 'High',
        status: 'Open',
        rationale: 'Prevents cascading 504 timeouts and thread/connection exhaustion when downstream dependencies slow down.'
      },
      {
        id: 'rec-2',
        title: 'Adopt Expand-and-Contract Pattern for Schema Changes',
        service: 'orders-db',
        priority: 'High',
        status: 'In Progress',
        rationale: 'Avoids table locks and breaking reads/writes during rolling deployments.'
      },
      {
        id: 'rec-3',
        title: 'Require Canary Rollout + Automated Error-Budget Gate in Prod',
        service: 'auth-service',
        priority: 'Medium',
        status: 'Completed',
        rationale: 'Catches elevated 401/5xx rates on 5% traffic before full fleet promotion.'
      },
      {
        id: 'rec-4',
        title: 'Attach Structured Log Excerpt & Diff Summary to Release Checks',
        service: 'platform-ci',
        priority: 'Low',
        status: 'Open',
        rationale: 'Improves signal quality when evaluating pre-deployment risk scores.'
      }
    ];

    // =========================================================================
    // 2. AUTHENTICATION (GMAIL OR PHONE + OTP) & THEME STATE
    // =========================================================================
    let authMethod = 'phone';
    let pendingOtpCode = '';
    let pendingOtpTarget = '';

    function getSession() {
      try {
        const raw = localStorage.getItem(STORAGE_KEYS.SESSION);
        return raw ? JSON.parse(raw) : null;
      } catch (e) {
        return null;
      }
    }

    function setAuthMethod(method) {
      authMethod = method;
      const phoneBtn = document.getElementById('methodPhoneBtn');
      const gmailBtn = document.getElementById('methodGmailBtn');
      const phoneGroup = document.getElementById('phoneInputGroup');
      const gmailGroup = document.getElementById('gmailInputGroup');
      const errBox = document.getElementById('authErrorBox');
      errBox.classList.add('hidden');

      if (method === 'phone') {
        phoneBtn.className = 'py-2 px-3 rounded-lg text-xs font-semibold transition bg-blue-600 text-white shadow-xs';
        gmailBtn.className = 'py-2 px-3 rounded-lg text-xs font-semibold transition text-[var(--text-secondary)] hover:text-[var(--text-primary)]';
        phoneGroup.classList.remove('hidden');
        gmailGroup.classList.add('hidden');
      } else {
        gmailBtn.className = 'py-2 px-3 rounded-lg text-xs font-semibold transition bg-blue-600 text-white shadow-xs';
        phoneBtn.className = 'py-2 px-3 rounded-lg text-xs font-semibold transition text-[var(--text-secondary)] hover:text-[var(--text-primary)]';
        gmailGroup.classList.remove('hidden');
        phoneGroup.classList.add('hidden');
      }
    }

    function sendOtpCode() {
      const errBox = document.getElementById('authErrorBox');
      errBox.classList.add('hidden');

      let identifier = '';
      if (authMethod === 'phone') {
        const rawPhone = document.getElementById('authPhone').value.trim();
        const digitsOnly = rawPhone.replace(/\D/g, '');
        if (digitsOnly.length < 7) {
          errBox.textContent = 'Please enter a valid phone number (at least 7 digits).';
          errBox.classList.remove('hidden');
          return;
        }
        identifier = rawPhone;
      } else {
        const email = document.getElementById('authGmail').value.trim().toLowerCase();
        const validGmail = /^[^\s@]+@gmail\.com$/i.test(email);
        if (!validGmail) {
          errBox.textContent = 'Please enter a valid Gmail address ending with @gmail.com.';
          errBox.classList.remove('hidden');
          return;
        }
        identifier = email;
      }

      pendingOtpTarget = identifier;
      pendingOtpCode = String(Math.floor(100000 + Math.random() * 900000));

      document.getElementById('otpTargetDisplay').textContent = pendingOtpTarget;
      document.getElementById('demoOtpCodeBadge').textContent = pendingOtpCode;
      document.getElementById('authOtpInput').value = '';
      document.getElementById('otpErrorBox').classList.add('hidden');

      document.getElementById('authStepIdentifier').classList.add('hidden');
      document.getElementById('authStepOtp').classList.remove('hidden');
      document.getElementById('authOtpInput').focus();
    }

    function resetOtpFlow() {
      pendingOtpCode = '';
      document.getElementById('authStepOtp').classList.add('hidden');
      document.getElementById('authStepIdentifier').classList.remove('hidden');
      document.getElementById('otpErrorBox').classList.add('hidden');
    }

    function verifyOtpAndLogin() {
      const enteredOtp = document.getElementById('authOtpInput').value.trim();
      const otpErr = document.getElementById('otpErrorBox');
      otpErr.classList.add('hidden');

      if (!pendingOtpCode) {
        otpErr.textContent = 'OTP expired. Please request a new OTP.';
        otpErr.classList.remove('hidden');
        return;
      }

      if (enteredOtp !== pendingOtpCode) {
        otpErr.textContent = 'Invalid OTP code. Please check the 6-digit code and try again.';
        otpErr.classList.remove('hidden');
        return;
      }

      const derivedName = authMethod === 'gmail'
        ? pendingOtpTarget.split('@')[0].replace(/[._-]+/g, ' ').replace(/\b\w/g, c => c.toUpperCase())
        : 'Mobile Engineer';

      const sessionData = {
        method: authMethod,
        contact: pendingOtpTarget,
        name: derivedName || 'DeployMind User',
        loggedInAt: new Date().toISOString()
      };

      localStorage.setItem(STORAGE_KEYS.SESSION, JSON.stringify(sessionData));
      applyAuthGateState();
    }

    function logoutUser() {
      localStorage.removeItem(STORAGE_KEYS.SESSION);
      pendingOtpCode = '';
      pendingOtpTarget = '';
      document.getElementById('authPhone').value = '';
      document.getElementById('authGmail').value = '';
      document.getElementById('authOtpInput').value = '';
      document.getElementById('authErrorBox').classList.add('hidden');
      document.getElementById('otpErrorBox').classList.add('hidden');
      document.getElementById('authStepOtp').classList.add('hidden');
      document.getElementById('authStepIdentifier').classList.remove('hidden');
      toggleAiGuideDrawer(false);
      applyAuthGateState();
    }

    function applyAuthGateState() {
      const session = getSession();
      const authScreen = document.getElementById('authScreen');
      const appShell = document.getElementById('appShell');
      const floatWidget = document.getElementById('aiFloatWidget');

      if (session && session.contact) {
        authScreen.classList.add('hidden');
        appShell.classList.remove('hidden');
        floatWidget.classList.remove('hidden');

        document.getElementById('headerUserBadge').textContent = session.contact;
        document.getElementById('sidebarProfileName').textContent = session.name || 'Release Engineer';
        document.getElementById('sidebarProfileContact').textContent = session.contact;
        document.getElementById('sidebarProfileMethod').textContent =
          session.method === 'gmail' ? 'Verified via Gmail OTP' : 'Verified via Phone OTP';

        renderDashboard();
        renderFailureMemory();
        updateSimulator();
        renderRecommendations();
        refreshStorageSnapshot();
      } else {
        authScreen.classList.remove('hidden');
        appShell.classList.add('hidden');
        floatWidget.classList.add('hidden');
      }
    }

    function getTheme() {
      const saved = localStorage.getItem(STORAGE_KEYS.THEME);
      if (saved === 'dark' || saved === 'light') return saved;
      return window.matchMedia && window.matchMedia('(prefers-color-scheme: dark)').matches ? 'dark' : 'light';
    }

    function applyTheme(theme) {
      const isDark = theme === 'dark';
      document.documentElement.classList.toggle('dark', isDark);
      localStorage.setItem(STORAGE_KEYS.THEME, theme);

      const icon = document.getElementById('themeIcon');
      const label = document.getElementById('themeLabel');
      if (icon) icon.textContent = isDark ? '☀️' : '🌙';
      if (label) label.textContent = isDark ? 'Light Mode' : 'Dark Mode';

      const authIcon = document.getElementById('authThemeIcon');
      const authLabel = document.getElementById('authThemeLabel');
      if (authIcon) authIcon.textContent = isDark ? '☀️' : '🌙';
      if (authLabel) authLabel.textContent = isDark ? 'Light' : 'Dark';

      if (getSession()) {
        renderDashboard();
      }
    }

    function toggleTheme() {
      const next = document.documentElement.classList.contains('dark') ? 'light' : 'dark';
      applyTheme(next);
    }

    // =========================================================================
    // 3. DATA STORE HELPERS (localStorage)
    // =========================================================================
    function readList(key, fallback) {
      try {
        const raw = localStorage.getItem(key);
        if (!raw) {
          localStorage.setItem(key, JSON.stringify(fallback));
          return structuredClone(fallback);
        }
        return JSON.parse(raw);
      } catch (err) {
        console.error('Storage read error:', err);
        return structuredClone(fallback);
      }
    }

    function writeList(key, value) {
      try {
        localStorage.setItem(key, JSON.stringify(value));
      } catch (err) {
        console.error('Storage write error:', err);
      }
    }

    function getDeployments() { return readList(STORAGE_KEYS.DEPLOYMENTS, SAMPLE_DEPLOYMENTS); }
    function saveDeployments(list) { writeList(STORAGE_KEYS.DEPLOYMENTS, list); }

    function getIncidents() { return readList(STORAGE_KEYS.INCIDENTS, SAMPLE_INCIDENTS); }
    function saveIncidents(list) { writeList(STORAGE_KEYS.INCIDENTS, list); }

    function getRecommendations() { return readList(STORAGE_KEYS.RECOMMENDATIONS, SAMPLE_RECOMMENDATIONS); }
    function saveRecommendations(list) { writeList(STORAGE_KEYS.RECOMMENDATIONS, list); }

    function getMode() { return localStorage.getItem(STORAGE_KEYS.MODE) || 'sample'; }
    function setMode(mode) {
      localStorage.setItem(STORAGE_KEYS.MODE, mode);
      updateModeUI();
    }

    function getApiUrl() { return localStorage.getItem(STORAGE_KEYS.API_URL) || DEFAULT_API_URL; }

    function resetDemoData() {
      saveDeployments(SAMPLE_DEPLOYMENTS);
      saveIncidents(SAMPLE_INCIDENTS);
      saveRecommendations(SAMPLE_RECOMMENDATIONS);
      renderDashboard();
      renderFailureMemory();
      renderRecommendations();
      refreshStorageSnapshot();
    }

    // =========================================================================
    // 4. NAVIGATION & MODE UI
    // =========================================================================
    function switchTab(tabName) {
      document.querySelectorAll('.page-section').forEach(sec => sec.classList.add('hidden'));
      const target = document.getElementById(`page-${tabName}`);
      if (target) target.classList.remove('hidden');

      document.querySelectorAll('.nav-item').forEach(btn => {
        btn.classList.toggle('active', btn.dataset.tab === tabName);
      });

      if (tabName === 'dashboard') renderDashboard();
      if (tabName === 'memory') renderFailureMemory();
      if (tabName === 'simulator') updateSimulator();
      if (tabName === 'recommendations') renderRecommendations();
      if (tabName === 'inspector') refreshStorageSnapshot();
    }

    function updateModeUI() {
      const mode = getMode();
      const apiUrl = getApiUrl();
      const pill = document.getElementById('modeBannerPill');
      const sideBadge = document.getElementById('sidebarModeBadge');
      const sideApi = document.getElementById('sidebarApiStatus');
      document.getElementById('apiBaseUrlLabel').textContent = apiUrl;
      document.getElementById('apiUrlInput').value = apiUrl;

      if (mode === 'backend') {
        pill.className = 'inline-flex items-center gap-1.5 text-xs font-medium px-2.5 py-1 rounded-full bg-emerald-500/15 text-emerald-800 dark:text-emerald-300 border border-emerald-500/25';
        pill.innerHTML = '<span class="w-1.5 h-1.5 rounded-full bg-emerald-500"></span>Connected Backend Mode (FastAPI + SQLite)';
        sideBadge.className = 'font-semibold px-2 py-0.5 rounded-full bg-emerald-500/15 text-emerald-700 dark:text-emerald-300';
        sideBadge.textContent = 'Backend API';
        sideApi.textContent = 'Connected';
      } else {
        pill.className = 'inline-flex items-center gap-1.5 text-xs font-medium px-2.5 py-1 rounded-full bg-amber-500/15 text-amber-800 dark:text-amber-300 border border-amber-500/25';
        pill.innerHTML = '<span class="w-1.5 h-1.5 rounded-full bg-amber-500"></span>Simulated Sample Data Mode (localStorage)';
        sideBadge.className = 'font-semibold px-2 py-0.5 rounded-full bg-amber-500/15 text-amber-700 dark:text-amber-300';
        sideBadge.textContent = 'Sample Data';
        sideApi.textContent = 'Disconnected';
      }
    }

    function enableSampleMode() {
      setMode('sample');
      document.getElementById('inspectorConnectionOutput').textContent =
        'Switched to Simulated Sample Data Mode (localStorage). Using pre-populated sample records and rule-based risk scoring.';
      refreshStorageSnapshot();
    }

    async function testBackendConnection(customUrl) {
      const url = (customUrl || getApiUrl()).replace(/\/+$/, '');
      const out = document.getElementById('inspectorConnectionOutput');
      out.textContent = `Testing connection to ${url}/health ...`;

      try {
        const controller = new AbortController();
        const timer = setTimeout(() => controller.abort(), 3000);
        const res = await fetch(`${url}/health`, { signal: controller.signal });
        clearTimeout(timer);

        if (!res.ok) {
          throw new Error(`HTTP ${res.status}`);
        }
        const data = await res.json().catch(() => ({}));
        localStorage.setItem(STORAGE_KEYS.API_URL, url);
        setMode('backend');
        out.textContent = `Connected to ${url}/health (HTTP ${res.status}).\nResponse: ${JSON.stringify(data, null, 2)}`;
      } catch (err) {
        setMode('sample');
        out.textContent =
          `Could not reach FastAPI backend at ${url} (${err.message}).\n` +
          `No fake success reported. Remaining in Simulated Sample Data Mode (localStorage).`;
      }
      refreshStorageSnapshot();
    }

    function saveAndTestApiUrl() {
      const val = document.getElementById('apiUrlInput').value.trim() || DEFAULT_API_URL;
      testBackendConnection(val);
    }

    // =========================================================================
    // 5. DASHBOARD & CHARTS
    // =========================================================================
    let riskChartInstance = null;
    let outcomeChartInstance = null;

    function renderDashboard() {
      const deployments = getDeployments();
      const total = deployments.length;
      const successCount = deployments.filter(d => d.status === 'Success').length;
      const failedCount = deployments.filter(d => d.status === 'Failed' || d.status === 'Warning').length;
      const avgRisk = total ? Math.round(deployments.reduce((acc, d) => acc + Number(d.riskScore || 0), 0) / total) : 0;

      document.getElementById('kpiTotal').textContent = total;
      document.getElementById('kpiSuccess').textContent = successCount;
      document.getElementById('kpiFailed').textContent = failedCount;
      document.getElementById('kpiAvgRisk').textContent = avgRisk;
      document.getElementById('recentCountLabel').textContent = `${total} total entries`;

      const tbody = document.getElementById('recentDeploymentsBody');
      tbody.innerHTML = deployments.slice().reverse().map(d => {
        const badgeStyle =
          d.status === 'Success'
            ? 'bg-emerald-500/15 text-emerald-700 dark:text-emerald-300'
            : d.status === 'Warning'
            ? 'bg-amber-500/15 text-amber-700 dark:text-amber-300'
            : 'bg-rose-500/15 text-rose-700 dark:text-rose-300';

        const riskColor =
          d.riskScore >= 70
            ? 'text-rose-600 dark:text-rose-400 font-bold'
            : d.riskScore >= 40
            ? 'text-amber-600 dark:text-amber-400 font-semibold'
            : 'text-emerald-600 dark:text-emerald-400 font-semibold';

        return `
          <tr class="hover:bg-[var(--bg-subtle)]/60 transition">
            <td class="py-3 px-4 font-medium">${escapeHtml(d.service)}</td>
            <td class="py-3 px-4 text-[var(--text-secondary)]">${escapeHtml(d.environment)}</td>
            <td class="py-3 px-4 font-mono text-xs text-[var(--text-secondary)]">${escapeHtml(d.version)}</td>
            <td class="py-3 px-4 ${riskColor}">${d.riskScore} / 100</td>
            <td class="py-3 px-4">
              <span class="text-xs font-medium px-2.5 py-0.5 rounded-full ${badgeStyle}">${escapeHtml(d.status)}</span>
            </td>
            <td class="py-3 px-4 text-xs text-[var(--text-muted)]">${escapeHtml(d.timestamp)}</td>
          </tr>
        `;
      }).join('');

      renderCharts(deployments, successCount, failedCount);
    }

    function renderCharts(deployments, successCount, failedCount) {
      const isDark = document.documentElement.classList.contains('dark');
      const tickColor = isDark ? '#94a3b8' : '#475569';
      const gridColor = isDark ? 'rgba(148, 163, 184, 0.12)' : 'rgba(15, 23, 42, 0.08)';

      const labels = deployments.map(d => `${d.service} (${d.version})`);
      const scores = deployments.map(d => d.riskScore);

      const riskCtx = document.getElementById('riskTrendChart').getContext('2d');
      if (riskChartInstance) riskChartInstance.destroy();
      riskChartInstance = new Chart(riskCtx, {
        type: 'line',
        data: {
          labels,
          datasets: [{
            label: 'Risk Score',
            data: scores,
            borderColor: '#2563eb',
            backgroundColor: 'rgba(37, 99, 235, 0.15)',
            borderWidth: 2,
            tension: 0.3,
            fill: true,
            pointRadius: 4,
            pointBackgroundColor: '#2563eb'
          }]
        },
        options: {
          responsive: true,
          maintainAspectRatio: false,
          scales: {
            y: { min: 0, max: 100, ticks: { color: tickColor }, grid: { color: gridColor } },
            x: { ticks: { color: tickColor, maxRotation: 25, autoSkip: false }, grid: { display: false } }
          },
          plugins: { legend: { labels: { color: tickColor } } }
        }
      });

      const outCtx = document.getElementById('outcomeChart').getContext('2d');
      if (outcomeChartInstance) outcomeChartInstance.destroy();
      outcomeChartInstance = new Chart(outCtx, {
        type: 'doughnut',
        data: {
          labels: ['Success', 'Warning / Failed'],
          datasets: [{
            data: [successCount, failedCount],
            backgroundColor: ['#10b981', '#f43f5e'],
            borderWidth: 0
          }]
        },
        options: {
          responsive: true,
          maintainAspectRatio: false,
          plugins: { legend: { position: 'bottom', labels: { color: tickColor, padding: 16 } } }
        }
      });
    }

    // =========================================================================
    // 6. DEPLOYMENT ANALYSIS & RULE-BASED RISK ENGINE
    // =========================================================================
    function updateLogLineCount() {
      const text = document.getElementById('logContentInput').value;
      const lines = text.trim() ? text.split(/\r?\n/).length : 0;
      document.getElementById('logLineCount').textContent = `${lines} ${lines === 1 ? 'line' : 'lines'}`;
    }

    function handleLogFileSelected(event) {
      const file = event.target.files[0];
      if (!file) return;
      readUploadedLogFile(file);
    }

    function readUploadedLogFile(file) {
      const reader = new FileReader();
      reader.onload = () => {
        document.getElementById('logContentInput').value = String(reader.result || '');
        document.getElementById('uploadedFileName').textContent = `Loaded: ${file.name} (${Math.round(file.size / 1024)} KB)`;
        updateLogLineCount();
      };
      reader.onerror = () => {
        document.getElementById('uploadedFileName').textContent = `Failed to read ${file.name}`;
      };
      reader.readAsText(file);
    }

    const dropZone = document.getElementById('dropZone');
    ['dragenter', 'dragover'].forEach(evt => {
      dropZone.addEventListener(evt, e => {
        e.preventDefault();
        dropZone.classList.add('border-blue-500');
      });
    });
    ['dragleave', 'drop'].forEach(evt => {
      dropZone.addEventListener(evt, e => {
        e.preventDefault();
        dropZone.classList.remove('border-blue-500');
      });
    });
    dropZone.addEventListener('drop', e => {
      const file = e.dataTransfer.files[0];
      if (file) readUploadedLogFile(file);
    });

    function loadSampleScenario(kind) {
      if (kind === 'high') {
        document.getElementById('serviceNameInput').value = 'billing-api';
        document.getElementById('environmentInput').value = 'Production';
        document.getElementById('versionInput').value = 'v3.0.0-rc1';
        document.getElementById('logContentInput').value = [
          '[ERROR] DB connection pool timeout after 30s',
          '[WARN] Upstream payment gateway HTTP 504 Gateway Timeout',
          '[ERROR] 401 Unauthorized on token refresh'
        ].join('\n');
        document.getElementById('codeChangesInput').value = 'ALTER TABLE invoices DROP COLUMN legacy_tax_code;\n// JWT invalid signature check updated';
        document.getElementById('uploadedFileName').textContent = 'Sample loaded: high-risk-billing.log';
      } else {
        document.getElementById('serviceNameInput').value = 'notification-service';
        document.getElementById('environmentInput').value = 'Staging';
        document.getElementById('versionInput').value = 'v1.4.2';
        document.getElementById('logContentInput').value = [
          '[INFO] Starting deployment v1.4.2',
          '[INFO] Health check passed in 120ms',
          '[INFO] Rollout completed cleanly'
        ].join('\n');
        document.getElementById('codeChangesInput').value = '// Added retry jitter constant for email template formatter';
        document.getElementById('uploadedFileName').textContent = 'Sample loaded: low-risk-notify.log';
      }
      updateLogLineCount();
    }

    function clearAnalysisForm() {
      document.getElementById('analysisForm').reset();
      document.getElementById('uploadedFileName').textContent = 'No file uploaded yet • Supports .log, .txt, .json';
      document.getElementById('logLineCount').textContent = '0 lines';
    }

    function evaluateRiskRules({ service, environment, version, logs, diff }) {
      const combined = `${logs}\n${diff}`.toLowerCase();
      let score = environment === 'Production' ? 20 : environment === 'Staging' ? 10 : 5;
      const rootCauses = [];
      const solutions = [];

      const errorMatches = (logs.match(/\b(error|fatal|exception|panic|fail|failed)\b/gi) || []).length;
      if (errorMatches > 0) {
        const pts = Math.min(25, errorMatches * 6);
        score += pts;
        rootCauses.push(`Detected ${errorMatches} error/failure keyword occurrence(s) in deployment logs (+${pts} pts).`);
        solutions.push('Inspect stack traces around error lines and block promotion until critical errors are resolved.');
      }

      if (/timeout|timed out|504|502|connection pool|pool exhausted/i.test(combined)) {
        score += 20;
        rootCauses.push('Connection pool saturation or upstream/gateway timeout indicators present (+20 pts).');
        solutions.push('Increase pool sizing cautiously, add request timeouts with jitter, and verify upstream health.');
      }

      if (/401|403|unauthorized|forbidden|invalid token|signature/i.test(combined)) {
        score += 15;
        rootCauses.push('Authentication or authorization token/permission warnings detected (+15 pts).');
        solutions.push('Validate auth secrets, signing keys, and clock skew before switching traffic.');
      }

      if (/\b(drop table|drop column|alter table|truncate|delete from|migration)\b/i.test(combined)) {
        score += 18;
        rootCauses.push('Database schema or data-mutating statement detected in proposed changes (+18 pts).');
        solutions.push('Verify backward compatibility, take a snapshot/backup, and use expand-and-contract migrations.');
      }

      if (score <= 20 && rootCauses.length === 0) {
        rootCauses.push('No high-risk error signatures, timeouts, auth failures, or destructive migrations detected.');
        solutions.push('Proceed with standard rollout while monitoring latency and error rates post-deploy.');
      }

      score = Math.max(0, Math.min(100, score));
      const level = score >= 70 ? 'High Risk' : score >= 40 ? 'Medium Risk' : 'Low Risk';
      const status = score >= 70 ? 'Failed' : score >= 40 ? 'Warning' : 'Success';

      return {
        score,
        level,
        status,
        engine: 'rule-based-fallback',
        rootCauses,
        solutions,
        service,
        environment,
        version
      };
    }

    async function handleAnalyzeSubmit(event) {
      event.preventDefault();
      const service = document.getElementById('serviceNameInput').value.trim();
      const environment = document.getElementById('environmentInput').value;
      const version = document.getElementById('versionInput').value.trim();
      const logs = document.getElementById('logContentInput').value;
      const diff = document.getElementById('codeChangesInput').value;

      let evaluation = evaluateRiskRules({ service, environment, version, logs, diff });
      let sourceLabel = 'Calculated via Rule-Based Engine (Sample/Local Mode)';

      if (getMode() === 'backend') {
        const baseUrl = getApiUrl().replace(/\/+$/, '');
        try {
          const res = await fetch(`${baseUrl}/deployments/analyze`, {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({ service, environment, version, logs, diff })
          });
          if (res.ok) {
            const apiData = await res.json();
            if (typeof apiData.riskScore === 'number') {
              evaluation = { ...evaluation, ...apiData };
              sourceLabel = `Evaluated by FastAPI Backend (${baseUrl})`;
            }
          }
        } catch (err) {
          sourceLabel = 'Backend unreachable — fell back to Rule-Based Engine';
        }
      }

      const newRecord = {
        id: `dep-${Date.now()}`,
        service,
        environment,
        version,
        riskScore: evaluation.score,
        status: evaluation.status,
        timestamp: new Date().toISOString().replace('T', ' ').slice(0, 16) + ' UTC',
        summary: evaluation.rootCauses[0] || 'Deployment analysis completed.'
      };

      const updated = [...getDeployments(), newRecord];
      saveDeployments(updated);
      renderDashboard();
      refreshStorageSnapshot();

      document.getElementById('analysisEmptyState').classList.add('hidden');
      const card = document.getElementById('analysisResultCard');
      card.classList.remove('hidden');

      const scoreEl = document.getElementById('resultRiskScore');
      const levelEl = document.getElementById('resultRiskLevel');
      scoreEl.textContent = `${evaluation.score}`;
      levelEl.textContent = evaluation.level;

      const scoreTone =
        evaluation.score >= 70
          ? 'text-rose-600 dark:text-rose-400'
          : evaluation.score >= 40
          ? 'text-amber-600 dark:text-amber-400'
          : 'text-emerald-600 dark:text-emerald-400';

      scoreEl.className = `text-3xl font-extrabold ${scoreTone}`;
      levelEl.className = `text-xs font-semibold uppercase tracking-wide ${scoreTone}`;

      document.getElementById('resultSourceBadge').textContent = sourceLabel;
      document.getElementById('resultTitle').textContent = `${service} (${version})`;
      document.getElementById('resultMeta').textContent = `${environment} • ${newRecord.timestamp}`;
      document.getElementById('resultStatusLabel').textContent = `Outcome Status: ${evaluation.status}`;

      document.getElementById('resultRootCauses').innerHTML =
        evaluation.rootCauses.map(item => `<li>${escapeHtml(item)}</li>`).join('');
      document.getElementById('resultSolutions').innerHTML =
        evaluation.solutions.map(item => `<li>${escapeHtml(item)}</li>`).join('');
    }

    // =========================================================================
    // 7. AI AGENT WORKFLOW (OBSERVE -> RECALL MEMORY -> DECIDE & PLAN -> ACT)
    // =========================================================================
    let lastAgentRun = null;

    function loadAgentScenario(kind) {
      if (kind === 'incident') {
        document.getElementById('agentServiceInput').value = 'payment-gateway';
        document.getElementById('agentEnvInput').value = 'Production';
        document.getElementById('agentGoalInput').value = 'Triage payment gateway risk, match past incidents, and propose concrete pre-release mitigations.';
        document.getElementById('agentLogsInput').value = [
          '[ERROR] Connection pool exhausted waiting for Postgres primary',
          '[WARN] Upstream webhook latency p99 spiked to 4200ms',
          '[ERROR] 401 Unauthorized on OAuth token refresh'
        ].join('\n');
        document.getElementById('agentDiffInput').value = 'ALTER TABLE payments DROP COLUMN legacy_settlement_ref;\nMAX_POOL_CONNECTIONS=12';
      } else {
        document.getElementById('agentServiceInput').value = 'notification-worker';
        document.getElementById('agentEnvInput').value = 'Staging';
        document.getElementById('agentGoalInput').value = 'Verify low-risk rollout readiness and confirm safe release steps.';
        document.getElementById('agentLogsInput').value = [
          '[INFO] Canary pod healthy (0 errors in 500 requests)',
          '[INFO] p95 latency 68ms within budget'
        ].join('\n');
        document.getElementById('agentDiffInput').value = '// Tuned batch size for digest emails from 50 to 40';
      }
    }

    function findMatchingIncidents(logs, diff, service) {
      const text = `${logs} ${diff} ${service}`.toLowerCase();
      const keywords = text.match(/[a-z0-9_-]{4,}/g) || [];
      const uniqueTokens = [...new Set(keywords)];
      return getIncidents()
        .map(inc => {
          const hay = `${inc.service} ${inc.title} ${inc.rootCause} ${inc.fix} ${(inc.tags || []).join(' ')}`.toLowerCase();
          const hits = uniqueTokens.filter(tok => hay.includes(tok));
          return { incident: inc, score: hits.length, matchedTokens: hits.slice(0, 4) };
        })
        .filter(item => item.score > 0)
        .sort((a, b) => b.score - a.score)
        .slice(0, 2);
    }

    async function callGeminiAgentIfConfigured(apiKey, payload) {
      if (!apiKey) return null;
      const prompt = [
        'You are DeployMind, a concise DevOps release risk AI agent.',
        'Return strict JSON with keys: riskScore (0-100 integer), observeSummary (string), memorySummary (string), decidePlan (string), actions (array of {title, service, priority, rationale}).',
        `Objective: ${payload.goal}`,
        `Service: ${payload.service} | Env: ${payload.environment}`,
        `Matched Past Incidents: ${JSON.stringify(payload.matchedIncidents)}`,
        `Logs:\n${payload.logs}`,
        `Diff:\n${payload.diff}`
      ].join('\n\n');

      const res = await fetch(
        `https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash-preview:generateContent?key=${encodeURIComponent(apiKey)}`,
        {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({
            contents: [{ parts: [{ text: prompt }] }],
            generationConfig: { responseMimeType: 'application/json' }
          })
        }
      );
      if (!res.ok) throw new Error(`Gemini HTTP ${res.status}`);
      const data = await res.json();
      const rawText = data?.candidates?.[0]?.content?.parts?.[0]?.text || '';
      return JSON.parse(rawText);
    }

    async function runAiAgent() {
      const btn = document.getElementById('runAgentBtn');
      const goal = document.getElementById('agentGoalInput').value.trim();
      const service = document.getElementById('agentServiceInput').value.trim() || 'unknown-service';
      const environment = document.getElementById('agentEnvInput').value;
      const apiKey = document.getElementById('agentApiKeyInput').value.trim();
      const logs = document.getElementById('agentLogsInput').value;
      const diff = document.getElementById('agentDiffInput').value;

      btn.disabled = true;
      btn.textContent = 'Agent Running...';
      document.getElementById('agentActionFeedback').textContent = '';

      const ruleEval = evaluateRiskRules({ service, environment, version: 'agent-check', logs, diff });
      const matches = findMatchingIncidents(logs, diff, service);
      const memoryBoost = matches.length ? Math.min(12, matches.length * 6) : 0;
      let finalScore = Math.min(100, ruleEval.score + memoryBoost);

      let observeText = `Scanned ${logs.split(/\r?\n/).filter(Boolean).length} log lines and ${diff.split(/\r?\n/).filter(Boolean).length} diff lines for ${service} (${environment}).`;
      let memoryText = matches.length
        ? `Recalled ${matches.length} similar past incident(s): ${matches.map(m => `${m.incident.title} (past fix: ${m.incident.fix})`).join('; ')}.`
        : 'No closely matching past incidents found in Failure Memory; relying on live log/diff signals.';
      let decideText = `Risk scored at ${finalScore}/100 (${finalScore >= 70 ? 'High Risk' : finalScore >= 40 ? 'Medium Risk' : 'Low Risk'}). Primary findings: ${ruleEval.rootCauses.join(' ')}`;
      let actions = ruleEval.solutions.map((sol, idx) => ({
        title: sol,
        service,
        priority: finalScore >= 70 && idx === 0 ? 'High' : finalScore >= 40 ? 'Medium' : 'Low',
        rationale: `Generated by DeployMind AI Agent for ${service} (${environment}) based on objective: "${goal}".`
      }));
      let engineUsed = 'Rule-Based Agent Engine';

      if (apiKey) {
        try {
          const llmOut = await callGeminiAgentIfConfigured(apiKey, {
            goal, service, environment, logs, diff,
            matchedIncidents: matches.map(m => m.incident)
          });
          if (llmOut && typeof llmOut.riskScore === 'number') {
            finalScore = Math.max(0, Math.min(100, Math.round(llmOut.riskScore)));
            if (llmOut.observeSummary) observeText = llmOut.observeSummary;
            if (llmOut.memorySummary) memoryText = llmOut.memorySummary;
            if (llmOut.decidePlan) decideText = llmOut.decidePlan;
            if (Array.isArray(llmOut.actions) && llmOut.actions.length) actions = llmOut.actions;
            engineUsed = 'Gemini AI Agent (gemini-3-flash-preview)';
          }
        } catch (err) {
          decideText += ` (Gemini call fell back to local rule agent: ${err.message})`;
        }
      }

      document.getElementById('agentEngineBadge').textContent = engineUsed;
      document.getElementById('agentRiskScoreDisplay').textContent = `${finalScore}/100`;
      document.getElementById('agentRiskScoreDisplay').className =
        `text-2xl font-extrabold ${finalScore >= 70 ? 'text-rose-600 dark:text-rose-400' : finalScore >= 40 ? 'text-amber-600 dark:text-amber-400' : 'text-emerald-600 dark:text-emerald-400'}`;
      document.getElementById('agentRunSummary').textContent = `Completed via ${engineUsed} at ${new Date().toLocaleTimeString()}`;

      document.getElementById('agentStepsList').innerHTML = `
        <div class="p-3.5 rounded-lg dm-subtle border text-xs leading-relaxed">
          <strong class="text-[var(--text-primary)]">1. Observe:</strong> ${escapeHtml(observeText)}
        </div>
        <div class="p-3.5 rounded-lg dm-subtle border text-xs leading-relaxed">
          <strong class="text-[var(--text-primary)]">2. Recall Memory:</strong> ${escapeHtml(memoryText)}
        </div>
        <div class="p-3.5 rounded-lg dm-subtle border text-xs leading-relaxed">
          <strong class="text-[var(--text-primary)]">3. Decide &amp; Plan:</strong> ${escapeHtml(decideText)}
        </div>
        <div class="p-3.5 rounded-lg dm-subtle border text-xs leading-relaxed">
          <strong class="text-[var(--text-primary)]">4. Act:</strong> ${actions.length} mitigation action(s) ready below. You can push them directly to AI Recommendations or log this triage run to Failure Memory.
        </div>
      `;

      lastAgentRun = { service, environment, finalScore, decideText, actions };

      document.getElementById('agentActionsContainer').innerHTML = `
        ${actions.map((act, idx) => `
          <div class="p-3 rounded-lg border dm-subtle flex flex-col sm:flex-row sm:items-center sm:justify-between gap-2.5">
            <div class="space-y-0.5">
              <div class="text-xs font-semibold text-[var(--text-primary)]">${escapeHtml(act.title)}</div>
              <div class="text-[11px] text-[var(--text-muted)]">Priority: ${escapeHtml(act.priority || 'Medium')} • Service: ${escapeHtml(act.service || service)}</div>
            </div>
            <button type="button" onclick="applyAgentRecommendation(${idx})" class="self-start sm:self-center px-3 py-1.5 rounded-lg bg-blue-600 hover:bg-blue-700 text-white text-xs font-medium shrink-0 transition">
              + Add to Recommendations
            </button>
          </div>
        `).join('')}
        <div class="pt-1 flex justify-end">
          <button type="button" onclick="logAgentTriageToMemory()" class="px-3 py-1.5 rounded-lg border dm-subtle text-xs font-medium text-[var(--text-secondary)] hover:text-[var(--text-primary)] transition">
            Save Triage Note to Failure Memory
          </button>
        </div>
      `;

      btn.disabled = false;
      btn.textContent = 'Run AI Agent';
    }

    function applyAgentRecommendation(index) {
      if (!lastAgentRun || !lastAgentRun.actions[index]) return;
      const act = lastAgentRun.actions[index];
      const nextRecs = [
        {
          id: `rec-${Date.now()}`,
          title: act.title,
          service: act.service || lastAgentRun.service,
          priority: ['High', 'Medium', 'Low'].includes(act.priority) ? act.priority : 'Medium',
          status: 'Open',
          rationale: act.rationale || `Created by AI Agent during ${lastAgentRun.environment} triage.`
        },
        ...getRecommendations()
      ];
      saveRecommendations(nextRecs);
      renderRecommendations();
      refreshStorageSnapshot();
      document.getElementById('agentActionFeedback').textContent = 'Added to AI Recommendations!';
    }

    function logAgentTriageToMemory() {
      if (!lastAgentRun) return;
      const nextIncidents = [
        {
          id: `inc-${Date.now()}`,
          service: lastAgentRun.service,
          title: `AI Agent Triage (${lastAgentRun.environment}) — Risk ${lastAgentRun.finalScore}/100`,
          rootCause: lastAgentRun.decideText,
          fix: lastAgentRun.actions[0]?.title || 'Review recommended mitigation checklist before release.',
          tags: ['ai-agent', lastAgentRun.environment.toLowerCase(), 'triage']
        },
        ...getIncidents()
      ];
      saveIncidents(nextIncidents);
      renderFailureMemory();
      refreshStorageSnapshot();
      document.getElementById('agentActionFeedback').textContent = 'Saved triage note to Failure Memory!';
    }

    // =========================================================================
    // 8. FAILURE MEMORY
    // =========================================================================
    function handleAddIncident(event) {
      event.preventDefault();
      const service = document.getElementById('incService').value.trim();
      const title = document.getElementById('incTitle').value.trim();
      const rootCause = document.getElementById('incRootCause').value.trim();
      const fix = document.getElementById('incFix').value.trim();
      const tagsRaw = document.getElementById('incTags').value.trim();
      const tags = tagsRaw ? tagsRaw.split(',').map(t => t.trim()).filter(Boolean) : ['incident'];

      const updated = [
        { id: `inc-${Date.now()}`, service, title, rootCause, fix, tags },
        ...getIncidents()
      ];
      saveIncidents(updated);
      document.getElementById('memoryForm').reset();
      renderFailureMemory();
      refreshStorageSnapshot();
    }

    function renderFailureMemory() {
      const q = (document.getElementById('memorySearchInput').value || '').trim().toLowerCase();
      const list = getIncidents().filter(item => {
        if (!q) return true;
        return (
          item.service.toLowerCase().includes(q) ||
          item.title.toLowerCase().includes(q) ||
          item.rootCause.toLowerCase().includes(q) ||
          item.fix.toLowerCase().includes(q) ||
          (item.tags || []).some(tag => tag.toLowerCase().includes(q))
        );
      });

      const container = document.getElementById('incidentsList');
      if (!list.length) {
        container.innerHTML = `<div class="dm-surface border rounded-xl p-8 text-center text-sm text-[var(--text-muted)]">No matching incidents found in Failure Memory.</div>`;
        return;
      }

      container.innerHTML = list.map(inc => `
        <article class="dm-surface border rounded-xl p-5 space-y-3">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <span class="text-xs font-semibold px-2.5 py-0.5 rounded-full bg-blue-500/10 text-blue-700 dark:text-blue-300">${escapeHtml(inc.service)}</span>
            <div class="flex flex-wrap gap-1.5">
              ${(inc.tags || []).map(tag => `<span class="text-[11px] px-2 py-0.5 rounded dm-subtle border text-[var(--text-muted)]">#${escapeHtml(tag)}</span>`).join('')}
            </div>
          </div>
          <h3 class="text-base font-bold">${escapeHtml(inc.title)}</h3>
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 text-xs">
            <div class="p-3 rounded-lg dm-subtle border">
              <div class="font-semibold text-[var(--text-primary)] mb-1">Root Cause</div>
              <p class="text-[var(--text-secondary)] leading-relaxed">${escapeHtml(inc.rootCause)}</p>
            </div>
            <div class="p-3 rounded-lg dm-subtle border">
              <div class="font-semibold text-[var(--text-primary)] mb-1">Verified Fix</div>
              <p class="text-[var(--text-secondary)] leading-relaxed">${escapeHtml(inc.fix)}</p>
            </div>
          </div>
        </article>
      `).join('');
    }

    // =========================================================================
    // 9. WHAT-IF SIMULATOR
    // =========================================================================
    function updateSimulator() {
      const loc = Number(document.getElementById('simLoc').value);
      const coverage = Number(document.getElementById('simCoverage').value);
      const traffic = Number(document.getElementById('simTraffic').value);
      const dbMigration = document.getElementById('simDbMigration').checked;
      const featureFlag = document.getElementById('simFeatureFlag').checked;
      const rollback = document.getElementById('simRollback').value;

      document.getElementById('simLocVal').textContent = `${loc} LOC`;
      document.getElementById('simCoverageVal').textContent = `${coverage}%`;
      document.getElementById('simTrafficVal').textContent = `${traffic.toFixed(1)}x`;

      let score = 15;
      const drivers = [];

      const locPoints = Math.min(25, Math.round((loc / 2500) * 25));
      score += locPoints;
      if (loc > 800) drivers.push(`Large change set (${loc} LOC) increases regression surface.`);

      const covPenalty = Math.round(((100 - coverage) / 100) * 25);
      score += covPenalty;
      if (coverage < 65) drivers.push(`Test coverage is ${coverage}%, leaving untested paths.`);

      const trafficPoints = Math.max(0, Math.round((traffic - 1.0) * 8));
      score += trafficPoints;
      if (traffic >= 2.0) drivers.push(`High traffic multiplier (${traffic.toFixed(1)}x) amplifies load risk.`);

      if (dbMigration) {
        score += 15;
        drivers.push('Database migration adds schema/lock risk.');
      }

      if (featureFlag) {
        score -= 10;
        drivers.push('Feature flag enabled: allows progressive exposure and fast kill-switch.');
      } else {
        drivers.push('No feature flag: full immediate blast radius on release.');
      }

      if (rollback === 'automated') {
        score -= 8;
      } else if (rollback === 'none') {
        score += 18;
        drivers.push('No automated or clean rollback path configured.');
      }

      score = Math.max(0, Math.min(100, score));

      const scoreEl = document.getElementById('simScoreDisplay');
      const badgeEl = document.getElementById('simTierBadge');
      const summaryEl = document.getElementById('simSummaryText');

      scoreEl.textContent = score;
      if (score >= 70) {
        scoreEl.className = 'text-5xl font-extrabold text-rose-600 dark:text-rose-400';
        badgeEl.className = 'text-xs font-semibold px-2.5 py-1 rounded-full bg-rose-500/15 text-rose-700 dark:text-rose-300';
        badgeEl.textContent = 'High Risk';
        summaryEl.textContent = 'Consider splitting the release, increasing test coverage, guarding behind a feature flag, or preparing a safer rollback.';
      } else if (score >= 40) {
        scoreEl.className = 'text-5xl font-extrabold text-amber-600 dark:text-amber-400';
        badgeEl.className = 'text-xs font-semibold px-2.5 py-1 rounded-full bg-amber-500/15 text-amber-700 dark:text-amber-300';
        badgeEl.textContent = 'Moderate Risk';
        summaryEl.textContent = 'Moderate release risk. Use canary/phased rollout and watch key error and latency metrics closely.';
      } else {
        scoreEl.className = 'text-5xl font-extrabold text-emerald-600 dark:text-emerald-400';
        badgeEl.className = 'text-xs font-semibold px-2.5 py-1 rounded-full bg-emerald-500/15 text-emerald-700 dark:text-emerald-300';
        badgeEl.textContent = 'Low Risk';
        summaryEl.textContent = 'Parameters indicate a relatively safe deployment profile under current assumptions.';
      }

      document.getElementById('simDriversList').innerHTML =
        (drivers.length ? drivers : ['Balanced parameters across size, coverage, traffic, and rollback.'])
          .map(d => `<li>${escapeHtml(d)}</li>`).join('');
    }

    // =========================================================================
    // 10. AI RECOMMENDATIONS
    // =========================================================================
    function updateRecommendationStatus(id, newStatus) {
      const updated = getRecommendations().map(rec => rec.id === id ? { ...rec, status: newStatus } : rec);
      saveRecommendations(updated);
      renderRecommendations();
      refreshStorageSnapshot();
    }

    function renderRecommendations() {
      const filter = document.getElementById('recFilterSelect').value;
      const list = getRecommendations().filter(r => filter === 'all' || r.status === filter);
      const grid = document.getElementById('recommendationsGrid');

      grid.innerHTML = list.map(rec => {
        const prioClass =
          rec.priority === 'High'
            ? 'bg-rose-500/15 text-rose-700 dark:text-rose-300'
            : rec.priority === 'Medium'
            ? 'bg-amber-500/15 text-amber-700 dark:text-amber-300'
            : 'bg-slate-500/15 text-slate-700 dark:text-slate-300';

        return `
          <div class="dm-surface border rounded-xl p-5 flex flex-col justify-between space-y-4">
            <div class="space-y-2">
              <div class="flex items-center justify-between gap-2">
                <span class="text-xs font-mono text-[var(--text-muted)]">${escapeHtml(rec.service)}</span>
                <span class="text-xs font-semibold px-2.5 py-0.5 rounded-full ${prioClass}">${escapeHtml(rec.priority)} Priority</span>
              </div>
              <h3 class="text-base font-bold leading-snug">${escapeHtml(rec.title)}</h3>
              <p class="text-xs text-[var(--text-secondary)] leading-relaxed">${escapeHtml(rec.rationale)}</p>
            </div>

            <div class="pt-3 border-t border-[var(--border-subtle)] flex items-center justify-between gap-2">
              <span class="text-xs text-[var(--text-muted)]">Status</span>
              <select onchange="updateRecommendationStatus('${rec.id}', this.value)" class="px-2.5 py-1 rounded-lg border dm-input text-xs font-medium">
                <option value="Open" ${rec.status === 'Open' ? 'selected' : ''}>Open</option>
                <option value="In Progress" ${rec.status === 'In Progress' ? 'selected' : ''}>In Progress</option>
                <option value="Completed" ${rec.status === 'Completed' ? 'selected' : ''}>Completed</option>
              </select>
            </div>
          </div>
        `;
      }).join('');
    }

    // =========================================================================
    // 11. INSPECTOR & UTILITIES
    // =========================================================================
    function refreshStorageSnapshot() {
      const snapshot = {
        mode: getMode(),
        apiUrl: getApiUrl(),
        theme: getTheme(),
        session: getSession(),
        deploymentsCount: getDeployments().length,
        incidentsCount: getIncidents().length,
        recommendationsCount: getRecommendations().length,
        deployments: getDeployments(),
        incidents: getIncidents(),
        recommendations: getRecommendations()
      };
      document.getElementById('storageSnapshotPre').textContent = JSON.stringify(snapshot, null, 2);
    }

    function escapeHtml(str) {
      return String(str ?? '')
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;')
        .replace(/'/g, '&#39;');
    }

    // =========================================================================
    // 12. FLOATING WALKING DUCK AI GUIDE
    // =========================================================================
    let aiGuideInitialized = false;

    function toggleAiGuideDrawer(forceState) {
      const drawer = document.getElementById('aiGuideDrawer');
      const willOpen = typeof forceState === 'boolean' ? forceState : drawer.classList.contains('hidden');
      drawer.classList.toggle('hidden', !willOpen);

      if (willOpen && !aiGuideInitialized) {
        aiGuideInitialized = true;
        appendAiGuideMessage(
          'bot',
          'Quack! Hi there—I am your friendly DeployMind Duck guide. Ask me where to upload logs or details, how any page works, or say hello!'
        );
      }
      if (willOpen) {
        document.getElementById('aiGuideInput').focus();
      }
    }

    function appendAiGuideMessage(sender, text, targetTab = null) {
      const box = document.getElementById('aiGuideMessages');
      const wrap = document.createElement('div');
      const isUser = sender === 'user';

      wrap.className = `flex flex-col ${isUser ? 'items-end' : 'items-start'} gap-1`;
      const bubble = document.createElement('div');
      bubble.className = isUser
        ? 'max-w-[85%] px-3 py-2 rounded-2xl rounded-br-sm bg-blue-600 text-white'
        : 'max-w-[90%] px-3 py-2 rounded-2xl rounded-bl-sm dm-subtle border text-[var(--text-primary)]';
      bubble.textContent = text;
      wrap.appendChild(bubble);

      if (!isUser && targetTab) {
        const navBtn = document.createElement('button');
        navBtn.type = 'button';
        navBtn.className = 'text-[11px] font-semibold text-blue-600 dark:text-blue-400 hover:underline px-1';
        navBtn.textContent = `Take me to ${formatTabLabel(targetTab)} →`;
        navBtn.onclick = () => switchTab(targetTab);
        wrap.appendChild(navBtn);
      }

      box.appendChild(wrap);
      box.scrollTop = box.scrollHeight;
    }

    function formatTabLabel(tab) {
      const map = {
        dashboard: 'Dashboard',
        analysis: 'Deployment Analysis',
        agent: 'AI Agent',
        memory: 'Failure Memory',
        simulator: 'What-if Simulator',
        recommendations: 'AI Recommendations',
        inspector: 'API & SQLite Inspector'
      };
      return map[tab] || tab;
    }

    function generateFriendlyGuideReply(rawQuery) {
      const q = rawQuery.toLowerCase().trim();

      if (/\b(hi|hello|hey|good morning|good afternoon|good evening|how are you|sup)\b/.test(q)) {
        return {
          text: 'Hello! I am doing great and waddling along nicely. Need help finding where to upload logs, understanding a page, or testing a deployment?',
          tab: null
        };
      }

      if (/\b(thank|thanks|thx|awesome|nice|cool|cute|love)\b/.test(q)) {
        return {
          text: 'Aw, thank you! Happy to help anytime. Just tell me what you want to check next.',
          tab: null
        };
      }

      if (/\b(upload|file|log|where|detail|details|put|paste|diff|submit)\b/.test(q) && /\b(where|upload|detail|log|file|put|paste)\b/.test(q)) {
        return {
          text: 'To upload a .log, .txt, or .json file—or paste logs, code changes, service name, and version—go to Deployment Analysis. There is a drag-and-drop box right on that form!',
          tab: 'analysis'
        };
      }

      if (/\b(incident|past failure|memory|fix)\b/.test(q) && /\b(add|save|record|where|upload)\b/.test(q)) {
        return {
          text: 'To save a past deployment failure, root cause, and fix, open Failure Memory and fill out the "Record Past Incident" form on the left.',
          tab: 'memory'
        };
      }

      if (/\b(simulator|what-if|slider|test risk|high risk|low risk|sample)\b/.test(q)) {
        return {
          text: 'For quick risk samples, open Deployment Analysis and click "Load High-Risk Sample" or "Load Low-Risk Sample". To test sliders like LOC, coverage, and traffic, open What-if Simulator.',
          tab: 'simulator'
        };
      }

      if (/\b(agent|triage|ai agent)\b/.test(q)) {
        return {
          text: 'The AI Agent tab runs a 4-step check (Observe, Recall Memory, Decide & Plan, Act) on your logs and diff, then lets you send fixes straight to AI Recommendations.',
          tab: 'agent'
        };
      }

      if (/\b(explain|website|about|overview|what is this|how does this work|pages)\b/.test(q)) {
        return {
          text: 'DeployMind checks deployment risk before release. Dashboard shows KPIs & charts, Deployment Analysis scores logs/diffs, AI Agent triages issues, Failure Memory stores past fixes, What-if Simulator tests changes, and AI Recommendations tracks actions.',
          tab: 'dashboard'
        };
      }

      return {
        text: 'You can upload deployment logs in Deployment Analysis, test sliders in What-if Simulator, search past fixes in Failure Memory, or run the AI Agent. Tell me what you are looking for!',
        tab: 'analysis'
      };
    }

    function askAiGuide(questionText) {
      toggleAiGuideDrawer(true);
      appendAiGuideMessage('user', questionText);
      const reply = generateFriendlyGuideReply(questionText);
      setTimeout(() => appendAiGuideMessage('bot', reply.text, reply.tab), 140);
    }

    function handleAiGuideSubmit(event) {
      event.preventDefault();
      const input = document.getElementById('aiGuideInput');
      const text = input.value.trim();
      if (!text) return;
      input.value = '';
      appendAiGuideMessage('user', text);
      const reply = generateFriendlyGuideReply(text);
      setTimeout(() => appendAiGuideMessage('bot', reply.text, reply.tab), 140);
    }

    // =========================================================================
    // 13. INITIALIZATION
    // =========================================================================
    (function initApp() {
      applyTheme(getTheme());
      updateModeUI();
      applyAuthGateState();
    })();
  </script>
</body>
</html>
