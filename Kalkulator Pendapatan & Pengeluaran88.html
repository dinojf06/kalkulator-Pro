<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Kalkulator Pendapatan & Pengeluaran</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <style>
    body {
      font-family: 'Inter', sans-serif;
      background-color: #f1f5f9;
      -webkit-tap-highlight-color: transparent;
    }
    .tab-panel { display: none; }
    .tab-panel.active { display: block; animation: tabFadeIn 0.18s ease-out; }
    @keyframes tabFadeIn {
      from { opacity: 0; transform: translateY(4px); }
      to { opacity: 1; transform: translateY(0); }
    }
    .nav-btn.active {
      background-color: #eef2ff;
      color: #4f46e5;
    }
    .nav-btn.active .nav-label {
      color: #4f46e5;
      font-weight: 700;
    }
    .header-gradient {
      background: linear-gradient(135deg, #2563eb 0%, #6d28d9 100%);
    }
    .card-profit-gradient {
      background: linear-gradient(135deg, #2563eb 0%, #4f46e5 100%);
    }
    /* Hide scrollbar for clean mobile look */
    ::-webkit-scrollbar { width: 4px; height: 4px; }
    ::-webkit-scrollbar-thumb { background: #cbd5e1; border-radius: 9999px; }

    /* Dark Mode Overrides */
    body.dark { background-color: #020617; color: #f1f5f9; }
    body.dark #mainApp { background-color: #020617; }
    body.dark .bg-white { background-color: #0f172a !important; }
    body.dark .bg-slate-50 { background-color: #1e293b !important; }
    body.dark .bg-slate-100 { background-color: #1e293b !important; }
    body.dark .border-slate-100,
    body.dark .border-slate-200 { border-color: #334155 !important; }
    body.dark .text-slate-900,
    body.dark .text-slate-800 { color: #f8fafc !important; }
    body.dark .text-slate-700,
    body.dark .text-slate-600 { color: #cbd5e1 !important; }
    body.dark .text-slate-500,
    body.dark .text-slate-400 { color: #94a3b8 !important; }
    body.dark input,
    body.dark select { background-color: #1e293b !important; color: #f8fafc !important; border-color: #334155 !important; }
    body.dark nav { background-color: #0f172a !important; border-color: #1e293b !important; }
    body.dark .nav-btn.active { background-color: #1e293b !important; color: #818cf8 !important; }
    body.dark .nav-btn.active .nav-label { color: #818cf8 !important; }
  </style>
</head>
<body class="text-slate-800 antialiased selection:bg-indigo-100">

  <!-- ===================== LAYAR LOGIN ===================== -->
  <div id="loginScreen" class="fixed inset-0 z-50 flex items-center justify-center p-5" style="background-color:#0B1026;">
    <div class="w-full max-w-sm bg-white rounded-3xl shadow-2xl p-7 space-y-6">
      <!-- Logo -->
      <div class="flex flex-col items-center text-center space-y-3">
        <div class="w-16 h-16 rounded-2xl bg-indigo-500 flex items-center justify-center shadow-lg shadow-indigo-500/30">
          <svg class="w-8 h-8 text-white" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <rect x="3" y="4" width="18" height="16" rx="3" stroke="currentColor"/>
            <path d="M7 14l3-3 3 3 4-5" stroke-linecap="round" stroke-linejoin="round"/>
          </svg>
        </div>
        <div>
          <h1 class="text-2xl font-extrabold text-slate-900 leading-tight">Kalkulator Pendapatan<br>&amp; Pengeluaran</h1>
          <p class="text-xs text-slate-500 mt-1.5 font-medium">Silakan masuk untuk mengakses buku kas Anda</p>
        </div>
      </div>

      <!-- Form Login -->
      <form onsubmit="prosesLogin(event)" class="space-y-4">
        <div class="space-y-1.5">
          <label for="loginUser" class="block text-xs font-bold text-slate-700">Username</label>
          <input
            type="text"
            id="loginUser"
            autocomplete="username"
            placeholder="Masukkan username"
            class="w-full px-4 py-3 rounded-xl border border-slate-200 bg-slate-50 text-sm font-medium focus:outline-none focus:ring-2 focus:ring-indigo-500 focus:bg-white transition"
          />
        </div>
        <div class="space-y-1.5">
          <label for="loginPass" class="block text-xs font-bold text-slate-700">Password</label>
          <div class="relative">
            <input
              type="password"
              id="loginPass"
              autocomplete="current-password"
              placeholder="Masukkan password"
              class="w-full px-4 py-3 pr-16 rounded-xl border border-slate-200 bg-slate-50 text-sm font-medium focus:outline-none focus:ring-2 focus:ring-indigo-500 focus:bg-white transition"
            />
            <button
              type="button"
              id="btnTogglePass"
              onclick="toggleLihatPassword()"
              aria-label="Tampilkan atau sembunyikan password"
              class="absolute right-3 top-1/2 -translate-y-1/2 text-slate-400 hover:text-indigo-600 p-1.5 transition"
            >
              <!-- Ikon Mata Terbuka (Password Tersembunyi) -->
              <svg id="iconEyeOpen" class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M2.458 12C3.732 7.943 7.523 5 12 5c4.478 0 8.268 2.943 9.542 7-1.274 4.057-5.064 7-9.542 7-4.477 0-8.268-2.943-9.542-7z" />
                <circle cx="12" cy="12" r="3" />
              </svg>
              <!-- Ikon Mata Dicoret (Password Terlihat) -->
              <svg id="iconEyeClosed" class="w-5 h-5 hidden" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M13.875 18.825A10.05 10.05 0 0112 19c-4.478 0-8.268-2.943-9.543-7a9.97 9.97 0 011.563-3.029m5.858.908a3 3 0 114.243 4.243M9.878 9.878l4.242 4.242M9.88 9.88l-3.29-3.29m7.532 7.532l3.29 3.29M3 3l18 18" />
              </svg>
            </button>
          </div>
        </div>

        <p id="loginError" class="hidden text-xs font-semibold text-rose-600 text-center bg-rose-50 border border-rose-100 rounded-xl py-2 px-3"></p>

        <button
          type="submit"
          id="btnLoginSubmit"
          class="w-full py-3.5 rounded-xl bg-indigo-600 hover:bg-indigo-700 active:scale-[0.99] text-white font-bold text-sm shadow-lg shadow-indigo-600/25 transition disabled:opacity-60 disabled:cursor-not-allowed"
        >
          Masuk Aplikasi
        </button>
      </form>

      <div class="text-center">
        <button type="button" onclick="infoLupaPassword()" class="text-xs font-bold text-indigo-600 hover:underline">
          Lupa Password?
        </button>
      </div>

      <!-- Watermark Login -->
      <div class="pt-3 border-t border-slate-100 text-center">
        <p class="text-[10px] font-medium text-slate-400 tracking-wide">&copy; <span class="js-year"></span> Dino Junianda Fikri</p>
      </div>
    </div>
  </div>

  <!-- ===================== APLIKASI UTAMA ===================== -->
  <div id="mainApp" class="hidden min-h-screen flex flex-col max-w-lg mx-auto bg-slate-100 relative pb-24">

    <!-- HEADER GRADASI -->
    <header class="header-gradient text-white px-4 pt-5 pb-5 rounded-b-[28px] shadow-md sticky top-0 z-30">
      <div class="flex items-start justify-between gap-2">
        <div class="min-w-0">
          <div class="flex items-center gap-2">
            <h1 class="text-lg font-extrabold tracking-tight leading-snug">Kalkulator Pendapatan &amp; Pengeluaran</h1>
            <span id="headerSyncDot" title="Status sinkronisasi" class="w-2.5 h-2.5 rounded-full bg-slate-300/70 shrink-0 transition-colors"></span>
          </div>
          <p id="headerTanggalTeks" class="text-xs text-indigo-100 font-medium mt-0.5">-</p>
        </div>
        <div class="flex items-center gap-1.5 shrink-0">
          <button
            type="button"
            id="btnDarkMode"
            onclick="toggleDarkMode()"
            title="Ganti tema gelap/terang"
            class="px-2.5 py-1.5 rounded-full bg-white/20 hover:bg-white/30 text-white text-xs font-bold backdrop-blur-sm transition"
          >
            🌙
          </button>
          <button
            type="button"
            onclick="logoutAplikasi()"
            class="shrink-0 px-3.5 py-1.5 rounded-full bg-white/20 hover:bg-white/30 text-white text-xs font-bold backdrop-blur-sm transition"
          >
            Keluar
          </button>
        </div>
      </div>

      <!-- Pemilih Tanggal Aktif -->
      <div class="mt-3.5 relative">
        <input
          type="date"
          id="activeDatePicker"
          onchange="ubahTanggalAktif(this.value)"
          class="w-full px-4 py-2.5 rounded-2xl bg-white/15 border border-white/25 text-white text-sm font-bold focus:outline-none focus:ring-2 focus:ring-white/60 [color-scheme:dark]"
        />
      </div>

      <!-- Lencana Peringatan Mode Input Mundur -->
      <div id="badgeModeMundur" class="hidden mt-2.5 flex items-center justify-between gap-2 px-3 py-1.5 rounded-xl bg-amber-400/25 border border-amber-200/50 text-amber-50 text-[11px] font-bold backdrop-blur-sm">
        <span>⚠️ Mode Input Mundur (bukan hari ini)</span>
        <button type="button" onclick="ubahTanggalAktif(getTodayStr())" class="px-2 py-0.5 rounded-lg bg-white/25 hover:bg-white/35 text-white text-[10px] font-extrabold transition shrink-0">
          Hari Ini
        </button>
      </div>
    </header>

    <!-- KONTEN UTAMA -->
    <main class="flex-1 px-4 pt-4 space-y-4">

      <!-- ============ TAB 1: BERANDA ============ -->
      <section id="tab-beranda" class="tab-panel active space-y-4">
        <!-- Kartu Keuntungan / Selisih -->
        <div class="card-profit-gradient text-white rounded-3xl p-5 shadow-lg shadow-indigo-500/20 space-y-3">
          <div class="flex items-center justify-between">
            <span class="text-[11px] font-bold tracking-wider uppercase text-indigo-100">KEUNTUNGAN / SELISIH</span>
            <span id="badgePersenProfit" class="px-2.5 py-0.5 rounded-full bg-white/20 text-xs font-extrabold">0%</span>
          </div>
          <p id="valProfit" class="text-3xl font-extrabold tracking-tight">Rp 0</p>
          <div class="space-y-1.5 pt-1">
            <div class="flex items-center justify-between text-xs font-medium text-indigo-100">
              <span>Target Keuntungan</span>
              <span id="lblTargetProfit" class="font-bold text-white">Rp 0</span>
            </div>
            <div class="w-full h-2 rounded-full bg-white/25 overflow-hidden">
              <div id="barProfit" class="h-full bg-white rounded-full transition-all duration-300" style="width:0%"></div>
            </div>
          </div>
        </div>

        <!-- 2 Kartu Ringkasan: Pendapatan & Pengeluaran -->
        <div class="grid grid-cols-2 gap-3">
          <div class="bg-white rounded-3xl p-4 shadow-sm border border-slate-100 space-y-2">
            <p class="text-[10px] font-extrabold tracking-wider uppercase text-emerald-600">TOTAL PENDAPATAN</p>
            <p id="valTotalMasuk" class="text-xl font-extrabold text-slate-900">Rp 0</p>
            <div class="flex items-center justify-between text-[11px] text-slate-500 font-medium pt-1">
              <span>Target</span>
              <span id="persenMasuk" class="font-bold text-slate-700">0%</span>
            </div>
            <div class="w-full h-1.5 rounded-full bg-slate-100 overflow-hidden">
              <div id="barMasuk" class="h-full bg-emerald-500 rounded-full transition-all duration-300" style="width:0%"></div>
            </div>
          </div>

          <div class="bg-white rounded-3xl p-4 shadow-sm border border-slate-100 space-y-2">
            <p class="text-[10px] font-extrabold tracking-wider uppercase text-rose-600">TOTAL PENGELUARAN</p>
            <p id="valTotalKeluar" class="text-xl font-extrabold text-slate-900">Rp 0</p>
            <div class="flex items-center justify-between text-[11px] text-slate-500 font-medium pt-1">
              <span>Batas</span>
              <span id="persenKeluar" class="font-bold text-slate-700">0%</span>
            </div>
            <div class="w-full h-1.5 rounded-full bg-slate-100 overflow-hidden">
              <div id="barKeluar" class="h-full bg-rose-500 rounded-full transition-all duration-300" style="width:0%"></div>
            </div>
          </div>
        </div>

        <!-- Tombol Aksi Cepat -->
        <div class="grid grid-cols-2 gap-3">
          <button
            type="button"
            onclick="salinLaporanWA()"
            class="py-3.5 px-4 rounded-2xl bg-emerald-600 hover:bg-emerald-700 text-white text-sm font-bold shadow-sm active:scale-[0.99] transition"
          >
            Salin Laporan WA
          </button>
          <button
            type="button"
            onclick="resetHariIni()"
            class="py-3.5 px-4 rounded-2xl bg-rose-50 hover:bg-rose-100 border border-rose-200 text-rose-600 text-sm font-bold active:scale-[0.99] transition"
          >
            Bersihkan Form
          </button>
        </div>

        <!-- Riwayat Transaksi Hari Ini -->
        <div class="bg-white rounded-3xl shadow-sm border border-slate-100 p-5 space-y-3">
          <div class="flex items-center justify-between">
            <h2 class="text-xs font-extrabold tracking-wider uppercase text-slate-800">RIWAYAT TRANSAKSI HARI INI</h2>
            <span id="berandaCountTransaksi" class="px-2.5 py-0.5 rounded-full bg-slate-100 text-[11px] font-bold text-slate-600">0 item</span>
          </div>
          <div id="berandaListTransaksi" class="space-y-2">
            <p class="text-xs text-slate-400 text-center py-6">Belum ada transaksi hari ini.</p>
          </div>
        </div>
      </section>

      <!-- ============ TAB 2: MASUK ============ -->
      <section id="tab-masuk" class="tab-panel space-y-4">
        <div class="bg-white rounded-3xl shadow-sm border border-slate-100 p-5 space-y-4">
          <div class="flex items-center justify-between">
            <h2 class="text-base font-extrabold text-slate-900">Input Pendapatan</h2>
            <span id="badgeTotalMasukLive" class="px-3 py-1 rounded-full bg-emerald-50 text-emerald-700 text-xs font-extrabold">Rp 0</span>
          </div>

          <div id="containerKategoriMasuk" class="space-y-3"></div>

          <!-- Tambah Kategori Baru -->
          <div class="flex items-center gap-2 pt-1">
            <input
              type="text"
              id="inputKategoriBaru"
              placeholder="Tambah kategori baru..."
              onkeydown="if(event.key==='Enter'){event.preventDefault();tambahKategoriPendapatan();}"
              class="flex-1 px-3.5 py-2.5 rounded-xl border border-slate-200 bg-slate-50 text-xs font-medium focus:outline-none focus:ring-2 focus:ring-indigo-500"
            />
            <button
              type="button"
              onclick="tambahKategoriPendapatan()"
              class="px-4 py-2.5 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-xs font-bold shrink-0 transition"
            >
              + Tambah
            </button>
          </div>

          <button
            type="button"
            onclick="simpanPendapatan()"
            class="w-full py-3.5 rounded-2xl bg-emerald-600 hover:bg-emerald-700 text-white text-sm font-bold shadow-sm active:scale-[0.99] transition"
          >
            Hitung &amp; Simpan
          </button>
        </div>

        <!-- Daftar Pemasukan (Edit / Hapus) -->
        <div class="bg-white rounded-3xl shadow-sm border border-slate-100 p-5 space-y-3">
          <div class="flex items-center justify-between">
            <h3 class="text-xs font-extrabold tracking-wider uppercase text-slate-800">DAFTAR PEMASUKAN</h3>
            <span id="badgeDaftarMasuk" class="px-2.5 py-0.5 rounded-full bg-emerald-50 text-emerald-700 text-xs font-extrabold">Rp 0</span>
          </div>
          <div id="listDaftarPemasukan" class="space-y-2">
            <p class="text-xs text-slate-400 text-center py-6">Belum ada pemasukan hari ini.</p>
          </div>
        </div>
      </section>

      <!-- ============ TAB 3: KELUAR ============ -->
      <section id="tab-keluar" class="tab-panel space-y-4">
        <div class="bg-white rounded-3xl shadow-sm border border-slate-100 p-5 space-y-4">
          <div class="flex items-center justify-between">
            <h2 class="text-base font-extrabold text-slate-900">Tambah Pengeluaran</h2>
            <span id="badgeCountKeluar" class="text-xs font-bold text-slate-500">0 item</span>
          </div>

          <form onsubmit="tambahPengeluaran(event)" class="space-y-3">
            <input
              type="text"
              inputmode="numeric"
              id="inputKeluarNominal"
              oninput="formatInputRibuan(this)"
              placeholder="Nominal (Rp)"
              class="w-full px-4 py-3 rounded-xl border border-slate-200 bg-slate-50 text-sm font-bold focus:outline-none focus:ring-2 focus:ring-rose-500"
            />
            <input
              type="text"
              id="inputKeluarKet"
              placeholder="Keterangan (opsional)"
              class="w-full px-4 py-3 rounded-xl border border-slate-200 bg-slate-50 text-sm font-medium focus:outline-none focus:ring-2 focus:ring-rose-500"
            />
            <button
              type="submit"
              class="w-full py-3.5 rounded-2xl bg-rose-600 hover:bg-rose-700 text-white text-sm font-bold shadow-sm active:scale-[0.99] transition"
            >
              + Tambah Item dan Hitung
            </button>
          </form>
        </div>

        <div class="bg-white rounded-3xl shadow-sm border border-slate-100 p-5 space-y-3">
          <div class="flex items-center justify-between">
            <h3 class="text-xs font-extrabold tracking-wider uppercase text-slate-800">DAFTAR PENGELUARAN</h3>
            <span id="badgeTotalKeluar" class="px-2.5 py-0.5 rounded-full bg-rose-50 text-rose-600 text-xs font-extrabold">Rp 0</span>
          </div>
          <div id="listPengeluaran" class="space-y-2">
            <p class="text-xs text-slate-400 text-center py-6">Belum ada pengeluaran hari ini.</p>
          </div>
        </div>
      </section>

      <!-- ============ TAB 4: RIWAYAT ============ -->
      <section id="tab-riwayat" class="tab-panel space-y-4">
        <div class="bg-white rounded-3xl shadow-sm border border-slate-100 p-5 space-y-4">
          <h2 class="text-base font-extrabold text-slate-900">Filter Rentang Waktu</h2>

          <!-- Quick Filter -->
          <div class="grid grid-cols-3 gap-2">
            <button type="button" onclick="setRentangCepat(7)" class="py-2 rounded-xl bg-slate-100 hover:bg-indigo-100 text-slate-700 hover:text-indigo-700 text-xs font-bold transition">Mingguan</button>
            <button type="button" onclick="setRentangCepat(30)" class="py-2 rounded-xl bg-slate-100 hover:bg-indigo-100 text-slate-700 hover:text-indigo-700 text-xs font-bold transition">Bulanan</button>
            <button type="button" onclick="setRentangCepat(365)" class="py-2 rounded-xl bg-slate-100 hover:bg-indigo-100 text-slate-700 hover:text-indigo-700 text-xs font-bold transition">Tahunan</button>
          </div>

          <div class="grid grid-cols-2 gap-3">
            <div class="space-y-1">
              <label for="riwayatDari" class="text-[11px] font-bold text-slate-500">Dari Tanggal</label>
              <input type="date" id="riwayatDari" onchange="renderRiwayat()" class="w-full px-3 py-2 rounded-xl border border-slate-200 text-xs font-bold focus:outline-none focus:ring-2 focus:ring-indigo-500" />
            </div>
            <div class="space-y-1">
              <label for="riwayatSampai" class="text-[11px] font-bold text-slate-500">Sampai Tanggal</label>
              <input type="date" id="riwayatSampai" onchange="renderRiwayat()" class="w-full px-3 py-2 rounded-xl border border-slate-200 text-xs font-bold focus:outline-none focus:ring-2 focus:ring-indigo-500" />
            </div>
          </div>

          <!-- Ringkasan 3 Kolom -->
          <div class="grid grid-cols-3 gap-2 text-center">
            <div class="rounded-2xl bg-emerald-50 px-1.5 py-2.5 sm:p-3 min-w-0 overflow-hidden flex flex-col justify-center">
              <p class="text-[9px] font-extrabold text-emerald-700 uppercase tracking-tight leading-tight">PENDAPATAN</p>
              <p id="riwayatSumMasuk" class="text-[11px] sm:text-xs font-extrabold text-emerald-800 mt-1 break-words leading-tight">Rp 0</p>
            </div>
            <div class="rounded-2xl bg-rose-50 px-1.5 py-2.5 sm:p-3 min-w-0 overflow-hidden flex flex-col justify-center">
              <p class="text-[9px] font-extrabold text-rose-700 uppercase tracking-tight leading-tight">PENGELUARAN</p>
              <p id="riwayatSumKeluar" class="text-[11px] sm:text-xs font-extrabold text-rose-800 mt-1 break-words leading-tight">Rp 0</p>
            </div>
            <div class="rounded-2xl bg-indigo-50 px-1.5 py-2.5 sm:p-3 min-w-0 overflow-hidden flex flex-col justify-center">
              <p class="text-[9px] font-extrabold text-indigo-700 uppercase tracking-tight leading-tight">KEUNTUNGAN</p>
              <p id="riwayatSumProfit" class="text-[11px] sm:text-xs font-extrabold text-indigo-800 mt-1 break-words leading-tight">Rp 0</p>
            </div>
          </div>

          <p id="riwayatJumlahHari" class="text-center text-xs font-semibold text-slate-500">0 hari tercatat</p>

          <!-- Kolom Pencarian -->
          <input
            type="text"
            id="riwayatCari"
            oninput="renderRiwayat()"
            placeholder="Cari keterangan / kategori (cth: bensin, pulsa)..."
            class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 bg-slate-50 text-xs font-medium focus:outline-none focus:ring-2 focus:ring-indigo-500"
          />

          <!-- Tombol Export CSV & Kirim ke WA -->
          <div class="grid grid-cols-2 gap-3">
            <button type="button" onclick="exportCSV()" class="py-3 rounded-xl bg-slate-900 hover:bg-slate-800 text-white text-xs font-bold shadow-sm transition">
              Export CSV
            </button>
            <button type="button" onclick="kirimRiwayatWA()" class="py-3 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold shadow-sm transition">
              Kirim ke WA
            </button>
          </div>
        </div>

        <!-- Grafik Tren -->
        <div id="riwayatChartCard" class="bg-white rounded-3xl shadow-sm border border-slate-100 p-5 space-y-3 hidden">
          <div class="flex items-center justify-between">
            <h3 class="text-xs font-extrabold tracking-wider uppercase text-slate-800">GRAFIK TREN</h3>
            <div class="flex items-center gap-2 text-[10px] font-bold text-slate-500">
              <span class="flex items-center gap-1"><span class="w-2.5 h-2.5 rounded-sm bg-emerald-500 inline-block"></span>Masuk</span>
              <span class="flex items-center gap-1"><span class="w-2.5 h-2.5 rounded-sm bg-rose-500 inline-block"></span>Keluar</span>
            </div>
          </div>
          <div id="riwayatChartBars" class="flex items-end gap-2 h-32 pt-2 overflow-x-auto pb-1"></div>
        </div>

        <!-- Total per Kategori -->
        <div id="riwayatKategoriCard" class="bg-white rounded-3xl shadow-sm border border-slate-100 p-5 space-y-3 hidden">
          <h3 class="text-xs font-extrabold tracking-wider uppercase text-slate-800">TOTAL PER KATEGORI</h3>
          <div id="riwayatKategoriList" class="space-y-2"></div>
        </div>

        <!-- Daftar Harian -->
        <div id="listRiwayat" class="space-y-2.5">
          <p class="text-xs text-slate-400 text-center py-8">Tidak ada data pada rentang tanggal ini.</p>
        </div>
      </section>

      <!-- ============ TAB 5: ATUR ============ -->
      <section id="tab-atur" class="tab-panel space-y-4">
        <!-- Target Harian -->
        <div class="bg-white rounded-3xl shadow-sm border border-slate-100 p-5 space-y-3">
          <h2 class="text-sm font-extrabold text-slate-900">Target Harian</h2>
          <div class="space-y-2.5">
            <div>
              <label class="text-[11px] font-bold text-slate-500">Target Pendapatan (Rp)</label>
              <input type="text" inputmode="numeric" id="aturTargetMasuk" oninput="formatInputRibuan(this)" placeholder="0" class="w-full mt-1 px-3.5 py-2.5 rounded-xl border border-slate-200 bg-slate-50 text-sm font-bold focus:outline-none focus:ring-2 focus:ring-indigo-500" />
            </div>
            <div>
              <label class="text-[11px] font-bold text-slate-500">Batas Pengeluaran (Rp)</label>
              <input type="text" inputmode="numeric" id="aturBatasKeluar" oninput="formatInputRibuan(this)" placeholder="0" class="w-full mt-1 px-3.5 py-2.5 rounded-xl border border-slate-200 bg-slate-50 text-sm font-bold focus:outline-none focus:ring-2 focus:ring-indigo-500" />
            </div>
            <div>
              <label class="text-[11px] font-bold text-slate-500">Target Keuntungan (Rp)</label>
              <input type="text" inputmode="numeric" id="aturTargetProfit" oninput="formatInputRibuan(this)" placeholder="0" class="w-full mt-1 px-3.5 py-2.5 rounded-xl border border-slate-200 bg-slate-50 text-sm font-bold focus:outline-none focus:ring-2 focus:ring-indigo-500" />
            </div>
            <button type="button" onclick="simpanTarget()" class="w-full py-3 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-xs font-bold shadow-sm transition">
              Simpan Target
            </button>
          </div>
        </div>

        <!-- Sinkronisasi Online (Apps Script) -->
        <div class="bg-white rounded-3xl shadow-sm border border-slate-100 p-5 space-y-3">
          <h2 class="text-sm font-extrabold text-slate-900">Sinkronisasi Online (Apps Script)</h2>
          <input type="url" id="syncUrlInput" placeholder="https://script.google.com/macros/s/.../exec" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 bg-slate-50 text-xs font-medium focus:outline-none focus:ring-2 focus:ring-indigo-500" />
          <input type="password" id="syncTokenInput" placeholder="Sync Token Rahasia (sesuai Code.gs, opsional)" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 bg-slate-50 text-xs font-medium focus:outline-none focus:ring-2 focus:ring-indigo-500" />
          <label class="flex items-center gap-2 text-xs font-semibold text-slate-700 cursor-pointer">
            <input type="checkbox" id="syncAutoCheck" onchange="simpanPengaturanSync()" class="w-4 h-4 rounded accent-indigo-600" />
            Aktifkan Auto-Sync (jeda 3 detik setelah simpan)
          </label>
          <div class="grid grid-cols-3 gap-2">
            <button type="button" onclick="simpanPengaturanSync()" class="py-2.5 rounded-xl bg-slate-900 hover:bg-slate-800 text-white text-[11px] font-bold transition">Simpan URL</button>
            <button type="button" onclick="pushDataOnline(false)" class="py-2.5 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-[11px] font-bold transition">Kirim (Push)</button>
            <button type="button" onclick="pullDataOnline(false)" class="py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-[11px] font-bold transition">Tarik (Pull)</button>
          </div>
          <p id="syncStatusText" class="text-[11px] font-semibold text-slate-500">Status: Belum tersinkronisasi</p>
        </div>

        <!-- Backup & Restore JSON -->
        <div class="bg-white rounded-3xl shadow-sm border border-slate-100 p-5 space-y-3">
          <h2 class="text-sm font-extrabold text-slate-900">Backup &amp; Restore JSON</h2>
          <div class="grid grid-cols-2 gap-3">
            <button type="button" onclick="backupJSON()" class="py-3 rounded-xl bg-indigo-50 hover:bg-indigo-100 border border-indigo-200 text-indigo-700 text-xs font-bold transition">
              Backup JSON
            </button>
            <label class="py-3 rounded-xl bg-emerald-50 hover:bg-emerald-100 border border-emerald-200 text-emerald-700 text-xs font-bold text-center cursor-pointer transition">
              Restore JSON
              <input type="file" accept=".json,application/json" onchange="restoreJSON(event)" class="hidden" />
            </label>
          </div>
        </div>

        <!-- Reset Data Rentang Tanggal -->
        <div class="bg-white rounded-3xl shadow-sm border border-slate-100 p-5 space-y-3">
          <h2 class="text-sm font-extrabold text-rose-600">Reset Data Rentang Tanggal</h2>
          <div class="grid grid-cols-2 gap-2">
            <input type="date" id="resetDari" class="px-3 py-2 rounded-xl border border-slate-200 text-xs font-bold" />
            <input type="date" id="resetSampai" class="px-3 py-2 rounded-xl border border-slate-200 text-xs font-bold" />
          </div>
          <button type="button" onclick="mintaHapusRentang()" class="w-full py-3 rounded-xl bg-rose-600 hover:bg-rose-700 text-white text-xs font-bold shadow-sm transition">
            Hapus Data Rentang
          </button>
        </div>

        <!-- Keamanan Akun & Login -->
        <div class="bg-white rounded-3xl shadow-sm border border-slate-100 p-5 space-y-3">
          <h2 class="text-sm font-extrabold text-slate-900">Keamanan Akun &amp; Login (HP Ini)</h2>
          <div class="p-3 rounded-xl bg-amber-50 border border-amber-200 text-[11px] font-semibold text-amber-800">
            Akun ini khusus untuk HP ini (offline/lokal) dan tidak akan menimpa akun HP admin lain saat sinkronisasi.
          </div>
          <div>
            <label class="text-[11px] font-bold text-slate-500">Kunci Layar Otomatis (Idle Timeout)</label>
            <select id="aturIdleTimeout" onchange="simpanIdleTimeout()" class="w-full mt-1 px-3 py-2.5 rounded-xl border border-slate-200 bg-slate-50 text-xs font-bold focus:outline-none focus:ring-2 focus:ring-indigo-500">
              <option value="0">Nonaktif (tetap masuk saat pindah tab)</option>
              <option value="5">5 menit tidak aktif</option>
              <option value="15">15 menit tidak aktif</option>
              <option value="30">30 menit tidak aktif</option>
            </select>
          </div>
          <input type="text" id="aturNewUser" placeholder="Username baru HP ini (opsional)" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 bg-slate-50 text-xs font-medium" />
          <input type="password" id="aturOldPass" placeholder="Password HP ini saat ini (wajib)" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 bg-slate-50 text-xs font-medium" />
          <input type="password" id="aturNewPass" placeholder="Password baru HP ini (opsional)" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 bg-slate-50 text-xs font-medium" />
          <input type="password" id="aturBackupPass" placeholder="Password cadangan baru (opsional)" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 bg-slate-50 text-xs font-medium" />
          <button type="button" onclick="simpanPerubahanAkun()" class="w-full py-3 rounded-xl bg-slate-900 hover:bg-slate-800 text-white text-xs font-bold transition">
            Simpan Akun HP Ini
          </button>
        </div>

        <!-- Akun Bersama Online (Sync Google Sheets) -->
        <div class="bg-white rounded-3xl shadow-sm border border-slate-100 p-5 space-y-3">
          <h2 class="text-sm font-extrabold text-indigo-700">Password Bersama (Sync Online)</h2>
          <div class="p-3 rounded-xl bg-indigo-50 border border-indigo-200 text-[11px] font-semibold text-indigo-800">
            Bisa dipakai login di semua HP yang terhubung ke Apps Script. Gunakan password yang berbeda dari akun email/bank.
          </div>
          <input type="text" id="aturSharedUser" placeholder="Username bersama (cth: tim)" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 bg-slate-50 text-xs font-medium" />
          <input type="password" id="aturSharedPass" placeholder="Password bersama baru" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 bg-slate-50 text-xs font-medium" />
          <button type="button" onclick="simpanAkunBersama()" class="w-full py-3 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-xs font-bold transition">
            Simpan &amp; Sinkronkan Password Bersama
          </button>
        </div>

        <!-- Hapus / Reset Semua Data -->
        <div class="bg-white rounded-3xl shadow-sm border border-rose-100 p-5 space-y-3">
          <h2 class="text-sm font-extrabold text-rose-600">Hapus / Reset Semua Data</h2>
          <p class="text-xs text-slate-500">Menghapus seluruh catatan harian secara permanen di perangkat ini.</p>
          <button type="button" onclick="resetSemuaData()" class="w-full py-3 rounded-xl bg-rose-50 hover:bg-rose-100 border border-rose-200 text-rose-600 text-xs font-bold transition">
            Reset Semua Data
          </button>
        </div>
      </section>

      <!-- ============ TAB 6: HUTANG & PIUTANG ============ -->
      <section id="tab-hutang" class="tab-panel space-y-4">
        <!-- Ringkasan Sisa Hutang & Piutang -->
        <div class="grid grid-cols-2 gap-3">
          <div class="bg-white rounded-3xl p-4 shadow-sm border border-rose-100 space-y-1">
            <p class="text-[10px] font-extrabold tracking-wider uppercase text-rose-600">SISA HUTANG KITA</p>
            <p id="valTotalHutang" class="text-lg sm:text-xl font-extrabold text-slate-900">Rp 0</p>
            <p id="lblCountHutang" class="text-[11px] font-semibold text-slate-400">0 belum lunas</p>
          </div>
          <div class="bg-white rounded-3xl p-4 shadow-sm border border-emerald-100 space-y-1">
            <p class="text-[10px] font-extrabold tracking-wider uppercase text-emerald-600">SISA PIUTANG</p>
            <p id="valTotalPiutang" class="text-lg sm:text-xl font-extrabold text-slate-900">Rp 0</p>
            <p id="lblCountPiutang" class="text-[11px] font-semibold text-slate-400">0 belum lunas</p>
          </div>
        </div>

        <!-- Target Pembayaran Hutang -->
        <div class="bg-white rounded-3xl shadow-sm border border-indigo-100 p-5 space-y-3">
          <div class="flex items-center justify-between">
            <h2 class="text-sm font-extrabold text-slate-900">Target Pembayaran Hutang</h2>
            <span id="badgePersenTargetHutang" class="px-2.5 py-0.5 rounded-full bg-indigo-50 text-indigo-700 text-xs font-extrabold">0%</span>
          </div>
          <div class="space-y-1.5">
            <div class="flex items-center justify-between text-xs font-semibold text-slate-600">
              <span>Terbayar: <strong id="lblHutangTerbayar" class="text-slate-900">Rp 0</strong></span>
              <span>Target: <strong id="lblTargetHutang" class="text-indigo-700">Rp 0</strong></span>
            </div>
            <div class="w-full h-2.5 rounded-full bg-slate-100 overflow-hidden">
              <div id="barTargetHutang" class="h-full bg-indigo-600 rounded-full transition-all duration-300" style="width:0%"></div>
            </div>
          </div>
          <div class="flex items-center gap-2 pt-1">
            <input
              type="text"
              inputmode="numeric"
              id="inputTargetHutang"
              oninput="formatInputRibuan(this)"
              placeholder="Atur target bayar (Rp)"
              class="flex-1 px-3.5 py-2.5 rounded-xl border border-slate-200 bg-slate-50 text-xs font-bold focus:outline-none focus:ring-2 focus:ring-indigo-500"
            />
            <button
              type="button"
              onclick="simpanTargetHutang()"
              class="px-4 py-2.5 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-xs font-bold shrink-0 transition"
            >
              Simpan
            </button>
          </div>
        </div>

        <!-- Form Tambah Hutang / Piutang -->
        <div class="bg-white rounded-3xl shadow-sm border border-slate-100 p-5 space-y-3">
          <h2 class="text-sm font-extrabold text-slate-900">Catat Hutang / Piutang Baru</h2>
          <form onsubmit="tambahDebt(event)" class="space-y-3">
            <div class="grid grid-cols-2 gap-2">
              <label class="cursor-pointer">
                <input type="radio" name="debtType" value="hutang" checked class="peer hidden" />
                <div class="py-2 rounded-xl border border-slate-200 text-center text-xs font-bold text-slate-600 peer-checked:bg-rose-600 peer-checked:text-white peer-checked:border-rose-600 transition">
                  Hutang (Kita Pinjam)
                </div>
              </label>
              <label class="cursor-pointer">
                <input type="radio" name="debtType" value="piutang" class="peer hidden" />
                <div class="py-2 rounded-xl border border-slate-200 text-center text-xs font-bold text-slate-600 peer-checked:bg-emerald-600 peer-checked:text-white peer-checked:border-emerald-600 transition">
                  Piutang (Dipinjam)
                </div>
              </label>
            </div>
            <input type="text" id="debtNama" placeholder="Nama orang / supplier" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 bg-slate-50 text-xs font-medium focus:outline-none focus:ring-2 focus:ring-indigo-500" />
            <input type="text" inputmode="numeric" id="debtNominal" oninput="formatInputRibuan(this)" placeholder="Nominal (Rp)" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 bg-slate-50 text-sm font-bold focus:outline-none focus:ring-2 focus:ring-indigo-500" />
            <div class="grid grid-cols-2 gap-2">
              <div>
                <label class="text-[10px] font-bold text-slate-500">Jatuh Tempo (Opsional)</label>
                <input type="date" id="debtDueDate" class="w-full mt-1 px-3 py-2 rounded-xl border border-slate-200 bg-slate-50 text-xs font-bold" />
              </div>
              <div>
                <label class="text-[10px] font-bold text-slate-500">Catatan (Opsional)</label>
                <input type="text" id="debtNote" placeholder="Cth: Kulakan" class="w-full mt-1 px-3 py-2 rounded-xl border border-slate-200 bg-slate-50 text-xs font-medium" />
              </div>
            </div>
            <button type="submit" class="w-full py-3 rounded-xl bg-slate-900 hover:bg-slate-800 text-white text-xs font-bold shadow-sm transition">
              + Simpan Catatan
            </button>
          </form>
        </div>

        <!-- Daftar Hutang & Piutang -->
        <div class="bg-white rounded-3xl shadow-sm border border-slate-100 p-5 space-y-3">
          <div class="flex items-center justify-between">
            <h3 class="text-xs font-extrabold tracking-wider uppercase text-slate-800">DAFTAR CATATAN</h3>
            <select id="filterDebtStatus" onchange="renderHutang()" class="px-2.5 py-1 rounded-lg border border-slate-200 bg-slate-50 text-[11px] font-bold text-slate-700 focus:outline-none">
              <option value="all">Semua</option>
              <option value="hutang">Hutang Saja</option>
              <option value="piutang">Piutang Saja</option>
              <option value="belum">Belum Lunas</option>
              <option value="lunas">Sudah Lunas</option>
            </select>
          </div>
          <div id="listHutangPiutang" class="space-y-2.5">
            <p class="text-xs text-slate-400 text-center py-6">Belum ada catatan hutang atau piutang.</p>
          </div>
        </div>
      </section>

      <!-- Watermark Bawah Aplikasi -->
      <footer class="pt-4 pb-2 text-center">
        <p class="text-[10px] font-medium text-slate-400 tracking-wide">&copy; <span class="js-year"></span> Dino Junianda Fikri</p>
      </footer>
    </main>

    <!-- NAVIGASI BAWAH (6 TAB) -->
    <nav class="fixed bottom-0 left-1/2 -translate-x-1/2 w-full max-w-lg bg-white border-t border-slate-200 px-1.5 py-2 grid grid-cols-6 gap-0.5 z-40 shadow-[0_-4px_20px_rgba(15,23,42,0.06)]">
      <button type="button" data-tab="beranda" onclick="pindahTab('beranda')" class="nav-btn active flex flex-col items-center justify-center py-1.5 rounded-2xl transition">
        <span class="text-lg leading-none">🏠</span>
        <span class="nav-label text-[9px] font-semibold text-slate-500 mt-1">Beranda</span>
      </button>
      <button type="button" data-tab="masuk" onclick="pindahTab('masuk')" class="nav-btn flex flex-col items-center justify-center py-1.5 rounded-2xl transition">
        <span class="text-lg leading-none">💰</span>
        <span class="nav-label text-[9px] font-semibold text-slate-500 mt-1">Masuk</span>
      </button>
      <button type="button" data-tab="keluar" onclick="pindahTab('keluar')" class="nav-btn flex flex-col items-center justify-center py-1.5 rounded-2xl transition">
        <span class="text-lg leading-none">💸</span>
        <span class="nav-label text-[9px] font-semibold text-slate-500 mt-1">Keluar</span>
      </button>
      <button type="button" data-tab="hutang" onclick="pindahTab('hutang')" class="nav-btn flex flex-col items-center justify-center py-1.5 rounded-2xl transition">
        <span class="text-lg leading-none">📒</span>
        <span class="nav-label text-[8.5px] leading-tight text-center font-semibold text-slate-500 mt-1">Hutang &amp; Piutang</span>
      </button>
      <button type="button" data-tab="riwayat" onclick="pindahTab('riwayat')" class="nav-btn flex flex-col items-center justify-center py-1.5 rounded-2xl transition">
        <span class="text-lg leading-none">📊</span>
        <span class="nav-label text-[9px] font-semibold text-slate-500 mt-1">Riwayat</span>
      </button>
      <button type="button" data-tab="atur" onclick="pindahTab('atur')" class="nav-btn flex flex-col items-center justify-center py-1.5 rounded-2xl transition">
        <span class="text-lg leading-none">⚙️</span>
        <span class="nav-label text-[9px] font-semibold text-slate-500 mt-1">Atur</span>
      </button>
    </nav>
  </div>

  <!-- TOAST NOTIFICATION -->
  <div id="toastBox" class="fixed top-4 left-1/2 -translate-x-1/2 z-[100] hidden px-4 py-2.5 rounded-2xl text-xs font-bold text-white shadow-xl max-w-[90vw] text-center"></div>

  <!-- MODAL KONFIRMASI KUSTOM (Pengganti confirm) -->
  <div id="customConfirmModal" class="fixed inset-0 z-[110] hidden items-center justify-center bg-slate-900/60 backdrop-blur-xs p-5">
    <div class="w-full max-w-xs bg-white rounded-3xl p-5 shadow-2xl space-y-4">
      <p id="customConfirmMsg" class="text-sm font-bold text-slate-800 text-center leading-relaxed"></p>
      <div class="grid grid-cols-2 gap-2.5">
        <button type="button" onclick="tutupConfirm(false)" class="py-2.5 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs font-bold transition">Batal</button>
        <button type="button" onclick="tutupConfirm(true)" class="py-2.5 rounded-xl bg-rose-600 hover:bg-rose-700 text-white text-xs font-bold transition">Ya, Lanjutkan</button>
      </div>
    </div>
  </div>

  <!-- MODAL INPUT NOMINAL KUSTOM (Pengganti prompt) -->
  <div id="customPromptModal" class="fixed inset-0 z-[110] hidden items-center justify-center bg-slate-900/60 backdrop-blur-xs p-5">
    <form onsubmit="submitPrompt(event)" class="w-full max-w-xs bg-white rounded-3xl p-5 shadow-2xl space-y-4">
      <p id="customPromptTitle" class="text-sm font-extrabold text-slate-800 text-center"></p>
      <input type="text" inputmode="numeric" id="customPromptInput" oninput="formatInputRibuan(this)" placeholder="Masukkan nominal (Rp)" class="w-full px-4 py-3 rounded-xl border border-slate-200 bg-slate-50 text-sm font-bold text-center focus:outline-none focus:ring-2 focus:ring-emerald-500" />
      <div class="grid grid-cols-2 gap-2.5">
        <button type="button" onclick="tutupPrompt()" class="py-2.5 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs font-bold transition">Batal</button>
        <button type="submit" class="py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold transition">Tambah</button>
      </div>
    </form>
  </div>

  <!-- MODAL VERIFIKASI PASSWORD KUSTOM -->
  <div id="customPassModal" class="fixed inset-0 z-[9999] hidden items-center justify-center bg-slate-900/70 backdrop-blur-sm p-5">
    <form onsubmit="submitPasswordModal(event)" class="w-full max-w-xs bg-white rounded-3xl p-5 shadow-2xl space-y-4">
      <p id="customPassTitle" class="text-sm font-extrabold text-slate-800 text-center leading-relaxed"></p>
      <input type="password" id="customPassInput" autocomplete="current-password" placeholder="Masukkan password" class="w-full px-4 py-3 rounded-xl border border-slate-200 bg-slate-50 text-sm font-bold text-center focus:outline-none focus:ring-2 focus:ring-rose-500" />
      <p id="customPassError" class="hidden text-xs font-semibold text-rose-600 text-center bg-rose-50 border border-rose-100 rounded-xl py-2 px-3">Password salah.</p>
      <div class="grid grid-cols-2 gap-2.5">
        <button type="button" onclick="tutupPasswordModal()" class="py-2.5 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs font-bold transition">Batal</button>
        <button type="submit" class="py-2.5 rounded-xl bg-rose-600 hover:bg-rose-700 text-white text-xs font-bold transition">Konfirmasi</button>
      </div>
    </form>
  </div>

  <!-- MODAL KONFIRMASI BENTROK PENDAPATAN (Tambahkan / Timpa / Batal) -->
  <div id="conflictIncomeModal" class="fixed inset-0 z-[120] hidden items-center justify-center bg-slate-900/70 backdrop-blur-sm p-5">
    <div class="w-full max-w-xs bg-white rounded-3xl p-5 shadow-2xl space-y-4">
      <h3 class="text-sm font-extrabold text-slate-800 text-center">Data Tanggal Ini Sudah Diinput</h3>
      <p id="conflictIncomeMsg" class="text-xs font-medium text-slate-600 text-center leading-relaxed"></p>
      <div class="flex flex-col gap-2">
        <button type="button" onclick="pilihKonflikPendapatan('tambah')" class="w-full py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold transition">Tambahkan ke Nilai Lama</button>
        <button type="button" onclick="pilihKonflikPendapatan('timpa')" class="w-full py-2.5 rounded-xl bg-amber-500 hover:bg-amber-600 text-white text-xs font-bold transition">Timpa dengan Nilai Baru</button>
        <button type="button" onclick="pilihKonflikPendapatan('batal')" class="w-full py-2.5 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs font-bold transition">Batal</button>
      </div>
    </div>
  </div>

  <!-- MODAL CICIL / LUNASI HUTANG & PIUTANG -->
  <div id="payDebtModal" class="fixed inset-0 z-[120] hidden items-center justify-center bg-slate-900/70 backdrop-blur-sm p-5">
    <form onsubmit="submitBayarDebt(event)" class="w-full max-w-xs bg-white rounded-3xl p-5 shadow-2xl space-y-4">
      <h3 id="payDebtTitle" class="text-sm font-extrabold text-slate-800 text-center">Catat Pembayaran</h3>
      <p id="payDebtInfo" class="text-xs font-semibold text-slate-500 text-center"></p>
      <input type="text" inputmode="numeric" id="payDebtAmount" oninput="formatInputRibuan(this)" placeholder="Nominal pembayaran (Rp)" class="w-full px-4 py-3 rounded-xl border border-slate-200 bg-slate-50 text-sm font-bold text-center focus:outline-none focus:ring-2 focus:ring-indigo-500" />
      <label class="flex items-start gap-2.5 p-2.5 rounded-xl bg-slate-50 border border-slate-200 cursor-pointer">
        <input type="checkbox" id="payDebtRecordCash" class="w-4 h-4 mt-0.5 rounded accent-indigo-600 shrink-0" />
        <span id="payDebtCashLabel" class="text-[11px] font-semibold text-slate-700 leading-snug">Catat juga ke Kas Harian tanggal aktif</span>
      </label>
      <div class="grid grid-cols-2 gap-2.5">
        <button type="button" onclick="tutupModalBayarDebt()" class="py-2.5 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs font-bold transition">Batal</button>
        <button type="submit" class="py-2.5 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-xs font-bold transition">Simpan</button>
      </div>
    </form>
  </div>

  <script>
    // ================== KONSTANTA & STATE ==================
    const KEY_RECORDS = 'kas_records_v2';
    const KEY_CATS = 'kas_categories_v2';
    const KEY_TARGETS = 'kas_targets_v2';
    const KEY_SYNC = 'kas_sync_v2';
    const KEY_AUTH = 'kas_auth_v2';
    const KEY_SHARED_AUTH = 'kas_shared_auth_v2';
    const KEY_SESSION = 'kas_session_logged_in';
    const KEY_THEME = 'kas_theme_v2';
    const KEY_DEBTS = 'kas_debts_v2';
    const KEY_DEBT_TARGET = 'kas_debt_target_v2';

    const DEFAULT_CATEGORIES = ['Pulsa', 'Aksesoris', 'BBM Eceran', 'Minuman', 'Parfum', 'Lainnya'];

    let records = {};
    let categories = [...DEFAULT_CATEGORIES];
    let targets = { masuk: 0, keluar: 0, profit: 0, updatedAt: 0 };
    let debts = [];
    let debtTarget = 0;
    let debtTargetUpdatedAt = 0;
    let syncCfg = { url: '', token: '', auto: false, lastSync: '' };
    let auth = { user: 'admin', pass: '1234', backupPass: '', idleMinutes: 0, updatedAt: 0 };
    let sharedAuth = { user: '', pass: '', updatedAt: 0 };
    let activeDate = getTodayStr();
    let autoSyncTimer = null;
    let idleTimer = null;
    let isSyncing = false;
    let activePayDebtId = null;

    // ================== UTILITAS ==================
    function getTodayStr() {
      const now = new Date();
      const y = now.getFullYear();
      const m = String(now.getMonth() + 1).padStart(2, '0');
      const d = String(now.getDate()).padStart(2, '0');
      return `${y}-${m}-${d}`;
    }

    function formatTanggalIndo(dateStr) {
      if (!dateStr) return '-';
      const [y, m, d] = dateStr.split('-').map(Number);
      const dt = new Date(y, m - 1, d);
      return dt.toLocaleDateString('id-ID', { weekday: 'long', day: 'numeric', month: 'long', year: 'numeric' });
    }

    function formatAngkaTitik(num) {
      const n = Math.trunc(Number(num || 0));
      const sign = n < 0 ? '-' : '';
      return sign + String(Math.abs(n)).replace(/\B(?=(\d{3})+(?!\d))/g, '.');
    }

    function formatRp(num) {
      return 'Rp ' + formatAngkaTitik(num);
    }

    function parseAngka(val) {
      const digits = String(val || '').replace(/\D/g, '');
      return digits ? Number(digits) : 0;
    }

    function formatRibuan(val) {
      const num = parseAngka(val);
      return num > 0 ? formatAngkaTitik(num) : '';
    }

    function formatInputRibuan(el) {
      if (!el) return;
      el.value = formatRibuan(el.value);
    }

    function escapeHtml(str) {
      return String(str || '').replace(/[&<>"']/g, m => ({
        '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;'
      }[m]));
    }

    function haptic(ms = 15) {
      try { if (navigator.vibrate) navigator.vibrate(ms); } catch {}
    }

    function setHeaderSyncStatus(state) {
      const dot = document.getElementById('headerSyncDot');
      if (!dot) return;
      if (state === 'syncing') {
        dot.className = 'w-2.5 h-2.5 rounded-full bg-amber-300 animate-pulse shrink-0 transition-colors';
      } else if (state === 'ok') {
        dot.className = 'w-2.5 h-2.5 rounded-full bg-emerald-400 shrink-0 transition-colors';
      } else if (state === 'error') {
        dot.className = 'w-2.5 h-2.5 rounded-full bg-rose-400 shrink-0 transition-colors';
      } else {
        dot.className = 'w-2.5 h-2.5 rounded-full bg-slate-300/70 shrink-0 transition-colors';
      }
    }

    async function hashPassword(str) {
      const text = String(str || '');
      if (!text) return '';
      if (/^[a-f0-9]{64}$/i.test(text)) return text.toLowerCase();
      try {
        if (window.crypto && window.crypto.subtle) {
          const buf = new TextEncoder().encode(text);
          const digest = await window.crypto.subtle.digest('SHA-256', buf);
          return Array.from(new Uint8Array(digest)).map(b => b.toString(16).padStart(2, '0')).join('');
        }
      } catch {}
      return text;
    }

    function isHashHex(str) {
      return /^[a-f0-9]{64}$/i.test(String(str || ''));
    }

    async function verifyPassword(inputPlain, storedVal) {
      if (!storedVal) return false;
      if (isHashHex(storedVal)) {
        const hashed = await hashPassword(inputPlain);
        return hashed === storedVal.toLowerCase();
      }
      return inputPlain === storedVal;
    }

    let toastTimer = null;
    function showToast(msg, type = 'success') {
      const box = document.getElementById('toastBox');
      if (!box) return;
      box.textContent = msg;
      box.className = 'fixed top-4 left-1/2 -translate-x-1/2 z-[100] px-4 py-2.5 rounded-2xl text-xs font-bold text-white shadow-xl max-w-[90vw] text-center ' +
        (type === 'error' ? 'bg-rose-600' : type === 'info' ? 'bg-indigo-600' : 'bg-slate-900');
      box.classList.remove('hidden');
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => box.classList.add('hidden'), 2600);
    }

    // Modal Konfirmasi & Prompt Kustom (Anti-blokir iframe)
    let confirmCallback = null;
    function bukaConfirm(msg, onYes) {
      confirmCallback = onYes;
      document.getElementById('customConfirmMsg').textContent = msg;
      const modal = document.getElementById('customConfirmModal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }
    function tutupConfirm(yes) {
      const modal = document.getElementById('customConfirmModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
      const cb = confirmCallback;
      confirmCallback = null;
      if (yes && typeof cb === 'function') cb();
    }

    let promptCallback = null;
    function bukaPromptNominal(title, onSubmit) {
      promptCallback = onSubmit;
      document.getElementById('customPromptTitle').textContent = title;
      const inp = document.getElementById('customPromptInput');
      inp.value = '';
      const modal = document.getElementById('customPromptModal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
      setTimeout(() => inp.focus(), 50);
    }
    function tutupPrompt() {
      const modal = document.getElementById('customPromptModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
      promptCallback = null;
    }
    function submitPrompt(e) {
      e.preventDefault();
      const val = parseAngka(document.getElementById('customPromptInput').value);
      if (isNaN(val) || val <= 0) return showToast('Masukkan nominal angka yang valid.', 'error');
      const cb = promptCallback;
      tutupPrompt();
      if (typeof cb === 'function') cb(val);
    }

    let passCallback = null;
    function bukaPromptPassword(title, onSuccess) {
      passCallback = onSuccess;
      document.getElementById('customPassTitle').textContent = title;
      const inp = document.getElementById('customPassInput');
      inp.value = '';
      document.getElementById('customPassError').classList.add('hidden');
      const modal = document.getElementById('customPassModal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
      setTimeout(() => inp.focus(), 50);
    }
    function tutupPasswordModal() {
      const modal = document.getElementById('customPassModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
      passCallback = null;
    }
    async function submitPasswordModal(e) {
      e.preventDefault();
      const inputPass = document.getElementById('customPassInput').value;
      const isValid =
        (await verifyPassword(inputPass, auth.pass)) ||
        (auth.backupPass && (await verifyPassword(inputPass, auth.backupPass))) ||
        (sharedAuth.pass && (await verifyPassword(inputPass, sharedAuth.pass)));

      if (!isValid) {
        document.getElementById('customPassError').classList.remove('hidden');
        document.getElementById('customPassInput').select();
        return;
      }

      const cb = passCallback;
      tutupPasswordModal();
      if (typeof cb === 'function') cb();
    }

    // ================== PENYIMPANAN LOKAL ==================
    function muatSemuaData() {
      try { records = JSON.parse(localStorage.getItem(KEY_RECORDS)) || {}; } catch { records = {}; }
      try {
        const savedCats = JSON.parse(localStorage.getItem(KEY_CATS));
        if (Array.isArray(savedCats) && savedCats.length > 0) {
          categories = savedCats.map(c => c === 'Aksesori' ? 'Aksesoris' : c);
          if (!categories.includes('Pulsa')) categories.unshift('Pulsa');
        } else {
          categories = [...DEFAULT_CATEGORIES];
        }
      } catch { categories = [...DEFAULT_CATEGORIES]; }

      // Migrasi key Aksesori -> Aksesoris di records lama
      Object.values(records).forEach(day => {
        if (day && day.incomes && Object.prototype.hasOwnProperty.call(day.incomes, 'Aksesori')) {
          day.incomes['Aksesoris'] = (Number(day.incomes['Aksesoris'] || 0)) + Number(day.incomes['Aksesori'] || 0);
          delete day.incomes['Aksesori'];
        }
      });

      try { targets = Object.assign({ masuk: 0, keluar: 0, profit: 0, updatedAt: 0 }, JSON.parse(localStorage.getItem(KEY_TARGETS))); } catch {}
      try { debts = JSON.parse(localStorage.getItem(KEY_DEBTS)) || []; } catch { debts = []; }
      try {
        const dt = JSON.parse(localStorage.getItem(KEY_DEBT_TARGET));
        if (typeof dt === 'number') {
          debtTarget = dt;
          debtTargetUpdatedAt = 0;
        } else if (dt && typeof dt === 'object') {
          debtTarget = Number(dt.target || dt.value || 0);
          debtTargetUpdatedAt = Number(dt.updatedAt || 0);
        }
      } catch {}
      try { syncCfg = Object.assign({ url: '', token: '', auto: false, lastSync: '' }, JSON.parse(localStorage.getItem(KEY_SYNC))); } catch {}
      try { auth = Object.assign({ user: 'admin', pass: '1234', backupPass: '', idleMinutes: 0, updatedAt: 0 }, JSON.parse(localStorage.getItem(KEY_AUTH))); } catch {}
      try { sharedAuth = Object.assign({ user: '', pass: '', updatedAt: 0 }, JSON.parse(localStorage.getItem(KEY_SHARED_AUTH))); } catch {}
    }

    function simpanSemuaData(triggerSync = false) {
      try {
        localStorage.setItem(KEY_RECORDS, JSON.stringify(records));
        localStorage.setItem(KEY_CATS, JSON.stringify(categories));
        localStorage.setItem(KEY_TARGETS, JSON.stringify(targets));
        localStorage.setItem(KEY_DEBTS, JSON.stringify(debts));
        localStorage.setItem(KEY_DEBT_TARGET, JSON.stringify({ target: debtTarget, updatedAt: debtTargetUpdatedAt }));
        localStorage.setItem(KEY_SYNC, JSON.stringify(syncCfg));
        localStorage.setItem(KEY_AUTH, JSON.stringify(auth));
        localStorage.setItem(KEY_SHARED_AUTH, JSON.stringify(sharedAuth));
      } catch (e) {
        showToast('Memori browser penuh! Segera Backup JSON & bersihkan data lama.', 'error');
      }

      if (triggerSync && syncCfg.auto && syncCfg.url) {
        clearTimeout(autoSyncTimer);
        autoSyncTimer = setTimeout(() => pushDataOnline(true), 3000);
      }
    }

    function ensureDay(dateStr) {
      if (!records[dateStr]) {
        records[dateStr] = { incomes: {}, expenses: [], updatedAt: Date.now() };
      }
      if (!records[dateStr].incomes) records[dateStr].incomes = {};
      if (!Array.isArray(records[dateStr].expenses)) records[dateStr].expenses = [];
      return records[dateStr];
    }

    function getDayTotals(dateStr) {
      const day = records[dateStr];
      if (!day) return { masuk: 0, keluar: 0, profit: 0 };
      const masuk = Object.values(day.incomes || {}).reduce((a, b) => a + Number(b || 0), 0);
      const keluar = (day.expenses || []).filter(e => !e.deleted).reduce((a, b) => a + Number(b.nominal || 0), 0);
      return { masuk, keluar, profit: masuk - keluar };
    }

    // ================== LOGIN & IDLE TIMEOUT ==================
    function cekSesiLogin() {
      const isLoggedIn = sessionStorage.getItem(KEY_SESSION) === '1';
      document.getElementById('loginScreen').classList.toggle('hidden', isLoggedIn);
      document.getElementById('loginScreen').classList.toggle('flex', !isLoggedIn);
      document.getElementById('mainApp').classList.toggle('hidden', !isLoggedIn);
      if (isLoggedIn) resetIdleTimer();
    }

    function toggleLihatPassword() {
      const inp = document.getElementById('loginPass');
      const eyeOpen = document.getElementById('iconEyeOpen');
      const eyeClosed = document.getElementById('iconEyeClosed');
      if (inp.type === 'password') {
        inp.type = 'text';
        eyeOpen.classList.add('hidden');
        eyeClosed.classList.remove('hidden');
      } else {
        inp.type = 'password';
        eyeOpen.classList.remove('hidden');
        eyeClosed.classList.add('hidden');
      }
    }

    async function prosesLogin(e) {
      e.preventDefault();
      const u = document.getElementById('loginUser').value.trim();
      const p = document.getElementById('loginPass').value;
      const err = document.getElementById('loginError');

      // 1. Cek metode LOKAL (kredensial yang tersimpan di HP masing-masing)
      const validLocalUser = (u === auth.user);
      const validLocalPass = (await verifyPassword(p, auth.pass)) || (auth.backupPass && (await verifyPassword(p, auth.backupPass)));

      if (validLocalUser && validLocalPass) {
        err.classList.add('hidden');
        document.getElementById('loginPass').value = '';
        sessionStorage.setItem(KEY_SESSION, '1');
        cekSesiLogin();
        renderSemua();
        showToast(`Selamat datang, ${auth.user}! (Akun HP Ini)`);
        return;
      }

      // 2. Cek cache AKUN BERSAMA (agar tetap bisa dipakai offline setelah pernah tersinkronisasi)
      const validSharedLocal = sharedAuth.user && sharedAuth.pass && u === sharedAuth.user && (await verifyPassword(p, sharedAuth.pass));
      if (validSharedLocal) {
        err.classList.add('hidden');
        document.getElementById('loginPass').value = '';
        sessionStorage.setItem(KEY_SESSION, '1');
        cekSesiLogin();
        renderSemua();
        showToast(`Selamat datang, ${sharedAuth.user}! (Akun Bersama - Cache)`);
        return;
      }

      // 3. Cek metode ONLINE (tarik kredensial bersama terbaru dari Google Sheets jika URL tersedia)
      if (syncCfg && syncCfg.url) {
        const btnSubmit = document.getElementById('btnLoginSubmit');
        if (btnSubmit) {
          btnSubmit.disabled = true;
          btnSubmit.textContent = 'Memeriksa...';
        }
        err.textContent = 'Memeriksa akun bersama online...';
        err.classList.remove('hidden');
        try {
          const getUrl = syncCfg.token
            ? `${syncCfg.url}${syncCfg.url.includes('?') ? '&' : '?'}token=${encodeURIComponent(syncCfg.token)}`
            : syncCfg.url;
          const res = await fetch(getUrl, { method: 'GET' });
          const json = await res.json();
          const remote = json.data || json;
          if (remote && remote.sharedAuth && remote.sharedAuth.user && remote.sharedAuth.pass) {
            const remShared = remote.sharedAuth;
            if (u === remShared.user && (await verifyPassword(p, remShared.pass))) {
              sharedAuth = Object.assign({ user: '', pass: '', updatedAt: 0 }, remShared);
              simpanSemuaData(false);
              err.classList.add('hidden');
              document.getElementById('loginPass').value = '';
              sessionStorage.setItem(KEY_SESSION, '1');
              cekSesiLogin();
              renderSemua();
              showToast(`Selamat datang, ${sharedAuth.user}! (Akun Bersama Online)`);
              return;
            }
          }
        } catch (_) {
          // Jika offline atau gagal tarik online, lanjut tampilkan pesan error di bawah
        } finally {
          if (btnSubmit) {
            btnSubmit.disabled = false;
            btnSubmit.textContent = 'Masuk Aplikasi';
          }
        }
      }

      err.textContent = 'Username atau password salah.';
      err.classList.remove('hidden');
    }

    function logoutAplikasi() {
      sessionStorage.removeItem(KEY_SESSION);
      clearTimeout(idleTimer);
      cekSesiLogin();
      showToast('Layar dikunci.');
    }

    function infoLupaPassword() {
      showToast('Hubungi pemilik atau gunakan Password Cadangan jika sudah diatur.', 'info');
    }

    function applyTheme(isDark) {
      document.body.classList.toggle('dark', isDark);
      const btn = document.getElementById('btnDarkMode');
      if (btn) btn.textContent = isDark ? '☀️' : '🌙';
    }

    function toggleDarkMode() {
      const nextDark = !document.body.classList.contains('dark');
      applyTheme(nextDark);
      try { localStorage.setItem(KEY_THEME, nextDark ? 'dark' : 'light'); } catch {}
    }

    function resetIdleTimer() {
      clearTimeout(idleTimer);
      if (sessionStorage.getItem(KEY_SESSION) !== '1') return;
      const mins = Number(auth.idleMinutes || 0);
      if (mins > 0) {
        idleTimer = setTimeout(() => {
          logoutAplikasi();
          showToast(`Sesi dikunci otomatis (${mins} menit tidak aktif).`, 'info');
        }, mins * 60 * 1000);
      }
    }

    ['click', 'keydown', 'touchstart', 'scroll'].forEach(evt => {
      window.addEventListener(evt, resetIdleTimer, { passive: true });
    });

    // ================== NAVIGASI TAB & TANGGAL ==================
    function pindahTab(tabName) {
      document.querySelectorAll('.tab-panel').forEach(el => el.classList.remove('active'));
      document.getElementById(`tab-${tabName}`)?.classList.add('active');

      document.querySelectorAll('.nav-btn').forEach(btn => {
        btn.classList.toggle('active', btn.dataset.tab === tabName);
      });

      if (tabName === 'riwayat') renderRiwayat();
      if (tabName === 'hutang') renderHutang();
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    function ubahTanggalAktif(dateStr) {
      if (!dateStr) return;
      activeDate = dateStr;
      editingExpenseIdx = null;
      const submitBtn = document.querySelector('#tab-keluar form button[type="submit"]');
      if (submitBtn) submitBtn.textContent = '+ Tambah Item dan Hitung';
      renderSemua();
    }

    // ================== RENDER SEMUA ==================
    function renderSemua() {
      document.getElementById('headerTanggalTeks').textContent = formatTanggalIndo(activeDate);
      document.getElementById('activeDatePicker').value = activeDate;
      const badgeMundur = document.getElementById('badgeModeMundur');
      if (badgeMundur) {
        badgeMundur.classList.toggle('hidden', activeDate === getTodayStr());
      }
      renderBeranda();
      renderMasuk();
      renderKeluar();
      renderHutang();
      renderRiwayat();
      renderAtur();
    }

    // Tab Beranda
    function renderBeranda() {
      const { masuk, keluar, profit } = getDayTotals(activeDate);
      document.getElementById('valProfit').textContent = formatRp(profit);
      document.getElementById('valTotalMasuk').textContent = formatRp(masuk);
      document.getElementById('valTotalKeluar').textContent = formatRp(keluar);

      const pProfit = targets.profit > 0 ? Math.min(100, Math.max(0, Math.round((profit / targets.profit) * 100))) : 0;
      const pMasuk = targets.masuk > 0 ? Math.min(100, Math.max(0, Math.round((masuk / targets.masuk) * 100))) : 0;
      const pKeluar = targets.keluar > 0 ? Math.min(100, Math.max(0, Math.round((keluar / targets.keluar) * 100))) : 0;

      document.getElementById('badgePersenProfit').textContent = `${pProfit}%`;
      document.getElementById('lblTargetProfit').textContent = formatRp(targets.profit);
      document.getElementById('barProfit').style.width = `${pProfit}%`;

      document.getElementById('persenMasuk').textContent = `${pMasuk}%`;
      document.getElementById('barMasuk').style.width = `${pMasuk}%`;

      document.getElementById('persenKeluar').textContent = `${pKeluar}%`;
      document.getElementById('barKeluar').style.width = `${pKeluar}%`;

      // Riwayat transaksi hari ini
      const day = ensureDay(activeDate);
      const items = [];
      Object.entries(day.incomes || {}).forEach(([kat, val]) => {
        if (Number(val) > 0) items.push({ tipe: 'masuk', label: kat, nominal: Number(val), meta: '' });
      });
      (day.expenses || []).filter(e => !e.deleted).forEach(exp => {
        const meta = [exp.by, exp.at].filter(Boolean).join(' • ');
        items.push({ tipe: 'keluar', label: exp.ket || 'Pengeluaran', nominal: Number(exp.nominal || 0), meta });
      });

      document.getElementById('berandaCountTransaksi').textContent = `${items.length} item`;
      const listEl = document.getElementById('berandaListTransaksi');
      if (items.length === 0) {
        listEl.innerHTML = '<p class="text-xs text-slate-400 text-center py-6">Belum ada transaksi hari ini.</p>';
      } else {
        listEl.innerHTML = items.map(it => {
          const isMasuk = it.tipe === 'masuk';
          return `
            <div class="flex items-center justify-between gap-2 p-3 rounded-xl bg-slate-50 border border-slate-100">
              <div class="min-w-0 flex-1 flex items-center gap-2.5">
                <span class="w-8 h-8 rounded-xl flex items-center justify-center text-sm shrink-0 ${isMasuk ? 'bg-emerald-100 text-emerald-700' : 'bg-rose-100 text-rose-700'}">
                  ${isMasuk ? '💰' : '💸'}
                </span>
                <div class="min-w-0">
                  <p class="text-sm font-bold text-slate-800 truncate">${escapeHtml(it.label)}</p>
                  <p class="text-[11px] font-semibold ${isMasuk ? 'text-emerald-600' : 'text-rose-600'}">${isMasuk ? 'Pendapatan' : 'Pengeluaran'}${it.meta ? ` <span class="text-slate-400 font-normal">• ${escapeHtml(it.meta)}</span>` : ''}</p>
                </div>
              </div>
              <p class="text-sm font-extrabold shrink-0 ${isMasuk ? 'text-emerald-600' : 'text-rose-600'}">
                ${isMasuk ? '+' : '-'}${formatRp(it.nominal)}
              </p>
            </div>
          `;
        }).join('');
      }
    }

    // Tab Masuk
    function updateBadgeMasukLive() {
      const inputs = Array.from(document.querySelectorAll('.input-kat'));
      const total = inputs.reduce((a, inp) => a + parseAngka(inp.value), 0);
      const badge = document.getElementById('badgeTotalMasukLive');
      if (badge) badge.textContent = formatRp(total);
    }

    function tambahCepatKategori(idx) {
      const kat = categories[idx];
      if (!kat) return;
      const inputs = Array.from(document.querySelectorAll('.input-kat'));
      const target = inputs.find(inp => inp.dataset.kat === kat);
      if (!target) return;
      bukaPromptNominal(`Tambah nominal ke "${kat}" (Rp):`, tambah => {
        target.value = formatRibuan(parseAngka(target.value) + tambah);
        updateBadgeMasukLive();
        showToast(`+${formatRp(tambah)} ditambahkan ke "${kat}". Tekan Hitung & Simpan.`, 'info');
      });
    }

    function renderMasuk() {
      const day = ensureDay(activeDate);
      const container = document.getElementById('containerKategoriMasuk');
      container.innerHTML = categories.map((kat, idx) => {
        const val = Number(day.incomes[kat] || 0);
        return `
          <div class="flex items-center gap-2">
            <label class="flex-1 text-sm font-bold text-slate-800 truncate">${escapeHtml(kat)}</label>
            <input type="text" inputmode="numeric" data-kat="${escapeHtml(kat)}" value="${val > 0 ? formatRibuan(val) : ''}" placeholder="0" oninput="formatInputRibuan(this); updateBadgeMasukLive()" class="input-kat w-28 px-3 py-2.5 rounded-xl border border-slate-200 text-right text-sm font-bold text-slate-800 focus:outline-none focus:ring-2 focus:ring-emerald-500" />
            <button type="button" onclick="tambahCepatKategori(${idx})" title="Tambah cepat" class="w-8 h-8 rounded-lg bg-emerald-50 text-emerald-700 hover:bg-emerald-100 font-extrabold text-sm flex items-center justify-center shrink-0">+</button>
            <button type="button" onclick="hapusKategori(${idx})" title="Hapus kategori" class="text-slate-400 hover:text-rose-500 font-bold text-base px-1">×</button>
          </div>
        `;
      }).join('');
      updateBadgeMasukLive();
      renderDaftarPemasukan();
    }

    function renderDaftarPemasukan() {
      const day = ensureDay(activeDate);
      const entries = Object.entries(day.incomes || {}).filter(([, val]) => Number(val) > 0);
      const total = entries.reduce((a, [, val]) => a + Number(val || 0), 0);

      document.getElementById('badgeDaftarMasuk').textContent = formatRp(total);
      const container = document.getElementById('listDaftarPemasukan');
      if (entries.length === 0) {
        container.innerHTML = '<p class="text-xs text-slate-400 text-center py-6">Belum ada pemasukan hari ini.</p>';
        return;
      }

      container.innerHTML = entries.map(([kat, val]) => `
        <div class="flex items-center justify-between gap-2 p-3 rounded-xl bg-slate-50 border border-slate-100">
          <div class="min-w-0 flex-1">
            <p class="text-sm font-bold text-slate-800 truncate">${escapeHtml(kat)}</p>
            <p class="text-xs font-extrabold text-emerald-600">${formatRp(val)}</p>
          </div>
          <div class="flex items-center gap-1.5 shrink-0">
            <button type="button" data-kat="${escapeHtml(kat)}" onclick="editPemasukan(this.dataset.kat)" class="px-2.5 py-1 rounded-lg bg-amber-100 text-amber-700 text-xs font-bold hover:bg-amber-200 transition">Edit</button>
            <button type="button" data-kat="${escapeHtml(kat)}" onclick="hapusPemasukan(this.dataset.kat)" class="px-2.5 py-1 rounded-lg bg-rose-100 text-rose-700 text-xs font-bold hover:bg-rose-200 transition">Hapus</button>
          </div>
        </div>
      `).join('');
    }

    function editPemasukan(kat) {
      const inputs = Array.from(document.querySelectorAll('.input-kat'));
      const target = inputs.find(inp => inp.dataset.kat === kat);
      if (target) {
        target.scrollIntoView({ behavior: 'smooth', block: 'center' });
        target.focus();
        target.select();
        showToast(`Ubah nominal "${kat}" lalu tekan Hitung & Simpan.`, 'info');
      }
    }

    function hapusPemasukan(kat) {
      bukaConfirm(`Hapus pemasukan "${kat}" hari ini (set ke Rp 0)?`, () => {
        const day = ensureDay(activeDate);
        delete day.incomes[kat];
        day.updatedAt = Date.now();
        simpanSemuaData(true);
        renderSemua();
        showToast(`Pemasukan "${kat}" dihapus.`);
      });
    }

    function tambahKategoriPendapatan() {
      const inp = document.getElementById('inputKategoriBaru');
      const nama = inp.value.trim();
      if (!nama) return showToast('Masukkan nama kategori baru.', 'error');
      if (categories.some(c => c.toLowerCase() === nama.toLowerCase())) {
        return showToast('Kategori sudah ada.', 'error');
      }
      categories.push(nama);
      inp.value = '';
      simpanSemuaData(true);
      renderMasuk();
      showToast(`Kategori "${nama}" ditambahkan.`);
    }

    function hapusKategori(idx) {
      const kat = categories[idx];
      if (!kat) return;
      bukaConfirm(`Hapus kategori "${kat}" dari daftar input?`, () => {
        categories.splice(idx, 1);
        simpanSemuaData(true);
        renderMasuk();
        showToast(`Kategori "${kat}" dihapus.`);
      });
    }

    function simpanPendapatan() {
      const day = ensureDay(activeDate);
      const pendingUpdates = [];
      const conflicts = [];

      document.querySelectorAll('.input-kat').forEach(inp => {
        const kat = inp.dataset.kat;
        const val = parseAngka(inp.value);
        if (val > 0) {
          const oldVal = Number(day.incomes[kat] || 0);
          pendingUpdates.push({ kat, val, oldVal });
          if (oldVal > 0 && oldVal !== val) {
            conflicts.push(`${kat} (${formatRp(oldVal)} → ${formatRp(val)})`);
          }
        }
      });

      if (pendingUpdates.length === 0) {
        showToast('Isi minimal satu nominal pendapatan untuk disimpan.', 'info');
        return;
      }

      if (conflicts.length > 0) {
        pendingIncomeUpdates = pendingUpdates;
        document.getElementById('conflictIncomeMsg').textContent =
          `Data tanggal ${formatTanggalIndo(activeDate)} sudah pernah diinput untuk kategori: ${conflicts.join(', ')}. Pilih tindakan:`;
        const modal = document.getElementById('conflictIncomeModal');
        modal.classList.remove('hidden');
        modal.classList.add('flex');
        return;
      }

      terapkanSimpanPendapatan(pendingUpdates, 'timpa');
    }

    let pendingIncomeUpdates = null;
    function pilihKonflikPendapatan(mode) {
      const modal = document.getElementById('conflictIncomeModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
      const updates = pendingIncomeUpdates;
      pendingIncomeUpdates = null;
      if (mode === 'batal' || !updates) return;
      terapkanSimpanPendapatan(updates, mode);
    }

    function terapkanSimpanPendapatan(updates, mode) {
      const day = ensureDay(activeDate);
      updates.forEach(({ kat, val, oldVal }) => {
        if (mode === 'tambah' && oldVal > 0 && oldVal !== val) {
          day.incomes[kat] = oldVal + val;
        } else {
          day.incomes[kat] = val;
        }
      });
      day.updatedAt = Date.now();
      simpanSemuaData(true);
      renderSemua();
      haptic();
      showToast(mode === 'tambah' ? 'Pendapatan berhasil ditambahkan!' : 'Pendapatan berhasil disimpan!');
    }

    // Tab Keluar
    function renderKeluar() {
      const day = ensureDay(activeDate);
      const allList = day.expenses || [];
      const activeList = allList.map((item, idx) => ({ item, idx })).filter(x => !x.item.deleted);
      const total = activeList.reduce((a, b) => a + Number(b.item.nominal || 0), 0);

      document.getElementById('badgeCountKeluar').textContent = `${activeList.length} item`;
      document.getElementById('badgeTotalKeluar').textContent = formatRp(total);

      const container = document.getElementById('listPengeluaran');
      if (activeList.length === 0) {
        container.innerHTML = '<p class="text-xs text-slate-400 text-center py-6">Belum ada pengeluaran hari ini.</p>';
        return;
      }

      container.innerHTML = activeList.map(({ item, idx }) => {
        const meta = [item.by, item.at].filter(Boolean).join(' • ');
        return `
          <div class="flex items-center justify-between gap-2 p-3 rounded-xl bg-slate-50 border border-slate-100">
            <div class="min-w-0 flex-1">
              <p class="text-sm font-bold text-slate-800 truncate">${escapeHtml(item.ket || 'Pengeluaran')}</p>
              <div class="flex items-center gap-2 mt-0.5">
                <p class="text-xs font-extrabold text-rose-600">${formatRp(item.nominal)}</p>
                ${meta ? `<span class="text-[10px] font-semibold text-slate-400">• ${escapeHtml(meta)}</span>` : ''}
              </div>
            </div>
            <div class="flex items-center gap-1.5 shrink-0">
              <button type="button" onclick="editPengeluaran(${idx})" class="px-2.5 py-1 rounded-lg bg-amber-100 text-amber-700 text-xs font-bold hover:bg-amber-200 transition">Edit</button>
              <button type="button" onclick="hapusPengeluaran(${idx})" class="px-2.5 py-1 rounded-lg bg-rose-100 text-rose-700 text-xs font-bold hover:bg-rose-200 transition">Hapus</button>
            </div>
          </div>
        `;
      }).join('');
    }

    let editingExpenseIdx = null;

    function editPengeluaran(idx) {
      const day = ensureDay(activeDate);
      const item = day.expenses[idx];
      if (!item || item.deleted) return;
      editingExpenseIdx = idx;
      const nomInput = document.getElementById('inputKeluarNominal');
      const ketInput = document.getElementById('inputKeluarKet');
      nomInput.value = formatRibuan(item.nominal);
      ketInput.value = item.ket || '';
      const submitBtn = document.querySelector('#tab-keluar form button[type="submit"]');
      if (submitBtn) submitBtn.textContent = 'Simpan Perubahan Pengeluaran';
      nomInput.scrollIntoView({ behavior: 'smooth', block: 'center' });
      nomInput.focus();
      nomInput.select();
      showToast('Ubah nominal/keterangan lalu tekan Simpan Perubahan.', 'info');
    }

    function tambahPengeluaran(e) {
      if (e) e.preventDefault();
      const nomInput = document.getElementById('inputKeluarNominal');
      const ketInput = document.getElementById('inputKeluarKet');
      const nom = parseAngka(nomInput.value);
      const ket = ketInput.value.trim() || 'Pengeluaran';
      if (isNaN(nom) || nom <= 0) return showToast('Masukkan nominal yang valid.', 'error');

      const day = ensureDay(activeDate);
      const nowTime = new Date().toLocaleTimeString('id-ID', { hour: '2-digit', minute: '2-digit' });
      const submitBtn = document.querySelector('#tab-keluar form button[type="submit"]');

      if (editingExpenseIdx !== null && day.expenses[editingExpenseIdx]) {
        const existing = day.expenses[editingExpenseIdx];
        existing.nominal = nom;
        existing.ket = ket;
        existing.by = auth.user || 'admin';
        existing.at = nowTime;
        existing.updatedAt = Date.now();
        editingExpenseIdx = null;
        if (submitBtn) submitBtn.textContent = '+ Tambah Item dan Hitung';
        showToast('Pengeluaran berhasil diperbarui.');
      } else {
        day.expenses.push({
          id: `${Date.now()}-${Math.random().toString(36).slice(2, 6)}`,
          nominal: nom,
          ket,
          by: auth.user || 'admin',
          at: nowTime,
          updatedAt: Date.now(),
          deleted: false
        });
        showToast('Pengeluaran ditambahkan.');
      }

      day.updatedAt = Date.now();
      nomInput.value = '';
      ketInput.value = '';

      simpanSemuaData(true);
      renderSemua();
      haptic();
    }

    function hapusPengeluaran(idx) {
      const day = ensureDay(activeDate);
      const item = day.expenses[idx];
      if (!item) return;
      if (editingExpenseIdx === idx) {
        editingExpenseIdx = null;
        const submitBtn = document.querySelector('#tab-keluar form button[type="submit"]');
        if (submitBtn) submitBtn.textContent = '+ Tambah Item dan Hitung';
      }
      item.deleted = true;
      item.updatedAt = Date.now();
      day.updatedAt = Date.now();
      simpanSemuaData(true);
      renderSemua();
      haptic();
      showToast('Item pengeluaran dihapus.');
    }

    // Tab Hutang & Piutang
    function renderHutang() {
      const listEl = document.getElementById('listHutangPiutang');
      if (!listEl) return;

      const activeDebts = debts.filter(d => !d.deleted);
      let totalHutangSisa = 0, countHutangBelum = 0, totalHutangTerbayar = 0;
      let totalPiutangSisa = 0, countPiutangBelum = 0;

      activeDebts.forEach(d => {
        const sisa = Math.max(0, Number(d.amount || 0) - Number(d.paid || 0));
        if (d.type === 'hutang') {
          totalHutangSisa += sisa;
          totalHutangTerbayar += Number(d.paid || 0);
          if (sisa > 0) countHutangBelum++;
        } else {
          totalPiutangSisa += sisa;
          if (sisa > 0) countPiutangBelum++;
        }
      });

      document.getElementById('valTotalHutang').textContent = formatRp(totalHutangSisa);
      document.getElementById('lblCountHutang').textContent = `${countHutangBelum} belum lunas`;
      document.getElementById('valTotalPiutang').textContent = formatRp(totalPiutangSisa);
      document.getElementById('lblCountPiutang').textContent = `${countPiutangBelum} belum lunas`;

      const pTarget = debtTarget > 0 ? Math.min(100, Math.round((totalHutangTerbayar / debtTarget) * 100)) : 0;
      document.getElementById('lblHutangTerbayar').textContent = formatRp(totalHutangTerbayar);
      document.getElementById('lblTargetHutang').textContent = formatRp(debtTarget);
      document.getElementById('badgePersenTargetHutang').textContent = `${pTarget}%`;
      document.getElementById('barTargetHutang').style.width = `${pTarget}%`;

      const targetInp = document.getElementById('inputTargetHutang');
      if (targetInp && document.activeElement !== targetInp) {
        targetInp.value = debtTarget > 0 ? formatRibuan(debtTarget) : '';
      }

      const filter = document.getElementById('filterDebtStatus')?.value || 'all';
      const filtered = activeDebts.filter(d => {
        const sisa = Math.max(0, Number(d.amount || 0) - Number(d.paid || 0));
        if (filter === 'hutang') return d.type === 'hutang';
        if (filter === 'piutang') return d.type === 'piutang';
        if (filter === 'belum') return sisa > 0;
        if (filter === 'lunas') return sisa === 0;
        return true;
      }).sort((a, b) => Number(b.updatedAt || 0) - Number(a.updatedAt || 0));

      if (filtered.length === 0) {
        listEl.innerHTML = '<p class="text-xs text-slate-400 text-center py-6">Belum ada catatan pada filter ini.</p>';
        return;
      }

      const todayStr = getTodayStr();
      listEl.innerHTML = filtered.map(d => {
        const isHutang = d.type === 'hutang';
        const sisa = Math.max(0, Number(d.amount || 0) - Number(d.paid || 0));
        const lunas = sisa === 0;
        let dueBadge = '';
        if (!lunas && d.dueDate) {
          if (d.dueDate < todayStr) {
            dueBadge = '<span class="px-1.5 py-0.5 rounded bg-rose-600 text-white text-[9px] font-extrabold">LEWAT TEMPO</span>';
          } else if (d.dueDate === todayStr) {
            dueBadge = '<span class="px-1.5 py-0.5 rounded bg-amber-500 text-white text-[9px] font-extrabold">HARI INI</span>';
          }
        }
        return `
          <div class="p-3.5 rounded-2xl bg-slate-50 border border-slate-100 space-y-2">
            <div class="flex items-start justify-between gap-2">
              <div class="min-w-0 flex-1">
                <div class="flex items-center gap-1.5 flex-wrap">
                  <span class="px-2 py-0.5 rounded-full text-[9px] font-extrabold uppercase ${isHutang ? 'bg-rose-100 text-rose-700' : 'bg-emerald-100 text-emerald-700'}">${isHutang ? 'Hutang' : 'Piutang'}</span>
                  <span class="px-2 py-0.5 rounded-full text-[9px] font-extrabold uppercase ${lunas ? 'bg-indigo-100 text-indigo-700' : 'bg-amber-100 text-amber-700'}">${lunas ? 'Lunas' : 'Belum Lunas'}</span>
                  ${dueBadge}
                </div>
                <p class="text-sm font-extrabold text-slate-900 mt-1 truncate">${escapeHtml(d.person)}</p>
                ${d.note ? `<p class="text-[11px] text-slate-500 truncate">${escapeHtml(d.note)}</p>` : ''}
                ${d.dueDate ? `<p class="text-[10px] font-bold text-slate-400 mt-0.5">Jatuh tempo: ${d.dueDate}</p>` : ''}
              </div>
              <div class="text-right shrink-0">
                <p class="text-[10px] font-bold text-slate-400">Sisa</p>
                <p class="text-sm font-extrabold ${lunas ? 'text-indigo-700' : (isHutang ? 'text-rose-600' : 'text-emerald-600')}">${formatRp(sisa)}</p>
                <p class="text-[10px] text-slate-400">dari ${formatRp(d.amount)}</p>
              </div>
            </div>
            <div class="flex items-center justify-end gap-1.5 pt-1 border-t border-slate-200/60">
              ${!lunas ? `<button type="button" onclick="bukaModalBayarDebt('${escapeHtml(d.id)}')" class="px-3 py-1 rounded-lg bg-indigo-600 hover:bg-indigo-700 text-white text-[11px] font-bold transition">${isHutang ? 'Cicil / Bayar' : 'Terima Bayar'}</button>` : ''}
              <button type="button" onclick="hapusDebt('${escapeHtml(d.id)}')" class="px-2.5 py-1 rounded-lg bg-rose-100 hover:bg-rose-200 text-rose-700 text-[11px] font-bold transition">Hapus</button>
            </div>
          </div>
        `;
      }).join('');
    }

    function simpanTargetHutang() {
      debtTarget = parseAngka(document.getElementById('inputTargetHutang').value);
      debtTargetUpdatedAt = Date.now();
      simpanSemuaData(true);
      renderHutang();
      haptic();
      showToast('Target pembayaran hutang disimpan.');
    }

    function tambahDebt(e) {
      e.preventDefault();
      const type = document.querySelector('input[name="debtType"]:checked')?.value || 'hutang';
      const person = document.getElementById('debtNama').value.trim();
      const amount = parseAngka(document.getElementById('debtNominal').value);
      const dueDate = document.getElementById('debtDueDate').value;
      const note = document.getElementById('debtNote').value.trim();

      if (!person) return showToast('Masukkan nama orang atau supplier.', 'error');
      if (amount <= 0) return showToast('Masukkan nominal yang valid.', 'error');

      debts.push({
        id: `d-${Date.now()}-${Math.random().toString(36).slice(2, 6)}`,
        type,
        person,
        amount,
        paid: 0,
        dueDate,
        note,
        createdAt: activeDate,
        updatedAt: Date.now(),
        deleted: false,
        payments: []
      });

      document.getElementById('debtNama').value = '';
      document.getElementById('debtNominal').value = '';
      document.getElementById('debtDueDate').value = '';
      document.getElementById('debtNote').value = '';

      simpanSemuaData(true);
      renderHutang();
      haptic();
      showToast(`${type === 'hutang' ? 'Hutang' : 'Piutang'} berhasil dicatat (tidak mengubah laba hari ini).`);
    }

    function hapusDebt(id) {
      const target = debts.find(d => d.id === id);
      if (!target) return;
      bukaConfirm(`Hapus catatan ${target.type} "${target.person}"?`, () => {
        target.deleted = true;
        target.updatedAt = Date.now();
        simpanSemuaData(true);
        renderHutang();
        haptic();
        showToast('Catatan dihapus.');
      });
    }

    function bukaModalBayarDebt(id) {
      const target = debts.find(d => d.id === id && !d.deleted);
      if (!target) return;
      activePayDebtId = id;
      const sisa = Math.max(0, Number(target.amount || 0) - Number(target.paid || 0));
      const isHutang = target.type === 'hutang';
      document.getElementById('payDebtTitle').textContent = isHutang ? 'Bayar / Cicil Hutang' : 'Terima Pelunasan Piutang';
      document.getElementById('payDebtInfo').textContent = `${target.person} • Sisa: ${formatRp(sisa)}`;
      document.getElementById('payDebtAmount').value = formatRibuan(sisa);
      document.getElementById('payDebtRecordCash').checked = true;
      document.getElementById('payDebtCashLabel').textContent = isHutang
        ? `Catat juga ke Pengeluaran Kas (${activeDate})`
        : `Catat juga ke Pendapatan Kas - Pelunasan Piutang (${activeDate})`;

      const modal = document.getElementById('payDebtModal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
      setTimeout(() => document.getElementById('payDebtAmount').focus(), 50);
    }

    function tutupModalBayarDebt() {
      const modal = document.getElementById('payDebtModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
      activePayDebtId = null;
    }

    function submitBayarDebt(e) {
      e.preventDefault();
      const target = debts.find(d => d.id === activePayDebtId && !d.deleted);
      if (!target) return tutupModalBayarDebt();

      const sisa = Math.max(0, Number(target.amount || 0) - Number(target.paid || 0));
      const bayar = parseAngka(document.getElementById('payDebtAmount').value);
      const syncKas = document.getElementById('payDebtRecordCash').checked;

      if (bayar <= 0) return showToast('Masukkan nominal pembayaran yang valid.', 'error');
      const finalBayar = Math.min(bayar, sisa);

      target.paid = Number(target.paid || 0) + finalBayar;
      target.updatedAt = Date.now();
      if (!Array.isArray(target.payments)) target.payments = [];
      target.payments.push({
        id: `p-${Date.now()}`,
        amount: finalBayar,
        at: activeDate,
        by: auth.user || 'admin',
        syncKas
      });

      if (syncKas) {
        const day = ensureDay(activeDate);
        if (target.type === 'hutang') {
          day.expenses.push({
            id: `debtpay-${Date.now()}-${Math.random().toString(36).slice(2, 5)}`,
            nominal: finalBayar,
            ket: `Bayar Hutang: ${target.person}`,
            by: auth.user || 'admin',
            at: new Date().toLocaleTimeString('id-ID', { hour: '2-digit', minute: '2-digit' }),
            updatedAt: Date.now(),
            deleted: false
          });
        } else {
          const kat = 'Pelunasan Piutang';
          if (!categories.includes(kat)) categories.push(kat);
          day.incomes[kat] = Number(day.incomes[kat] || 0) + finalBayar;
        }
        day.updatedAt = Date.now();
      }

      tutupModalBayarDebt();
      simpanSemuaData(true);
      renderSemua();
      haptic();
      showToast(syncKas ? 'Pembayaran disimpan & masuk ke Kas Harian!' : 'Pembayaran berhasil dicatat!');
    }

    // Tab Riwayat
    function setRentangCepat(hari) {
      const end = new Date();
      const start = new Date();
      start.setDate(end.getDate() - hari + 1);
      const fmt = d => `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, '0')}-${String(d.getDate()).padStart(2, '0')}`;
      document.getElementById('riwayatDari').value = fmt(start);
      document.getElementById('riwayatSampai').value = fmt(end);
      renderRiwayat();
    }

    function getFilteredDates(dari, sampai) {
      return Object.keys(records)
        .filter(d => (!dari || d >= dari) && (!sampai || d <= sampai))
        .filter(d => {
          const t = getDayTotals(d);
          return t.masuk > 0 || t.keluar > 0;
        })
        .sort((a, b) => b.localeCompare(a));
    }

    function renderRiwayat() {
      const dari = document.getElementById('riwayatDari').value;
      const sampai = document.getElementById('riwayatSampai').value;
      const q = (document.getElementById('riwayatCari')?.value || '').trim().toLowerCase();
      let dates = getFilteredDates(dari, sampai);

      if (q) {
        dates = dates.filter(d => {
          const day = records[d];
          if (!day) return false;
          const matchKat = Object.entries(day.incomes || {}).some(([k, v]) => Number(v) > 0 && k.toLowerCase().includes(q));
          const matchExp = (day.expenses || []).some(e => !e.deleted && (e.ket || '').toLowerCase().includes(q));
          return matchKat || matchExp || d.includes(q);
        });
      }

      let sumM = 0, sumK = 0;
      const katTotals = {};
      const chartData = [];

      const html = dates.map(d => {
        const t = getDayTotals(d);
        sumM += t.masuk;
        sumK += t.keluar;
        chartData.push({ date: d, masuk: t.masuk, keluar: t.keluar });
        const day = records[d];
        Object.entries(day?.incomes || {}).forEach(([k, v]) => {
          if (Number(v) > 0) katTotals[k] = (katTotals[k] || 0) + Number(v);
        });
        return `
          <div onclick="ubahTanggalAktif('${d}'); pindahTab('beranda')" class="bg-white rounded-2xl p-4 shadow-sm border border-slate-100 flex items-center justify-between cursor-pointer hover:border-indigo-300 transition">
            <div>
              <p class="text-sm font-bold text-slate-800">${d}</p>
              <p class="text-[11px] text-slate-500 mt-0.5">Masuk ${formatRp(t.masuk)} • Keluar ${formatRp(t.keluar)}</p>
            </div>
            <div class="text-right">
              <p class="text-sm font-extrabold ${t.profit >= 0 ? 'text-indigo-700' : 'text-rose-600'}">${formatRp(t.profit)}</p>
            </div>
          </div>
        `;
      }).join('');

      document.getElementById('riwayatSumMasuk').textContent = formatRp(sumM);
      document.getElementById('riwayatSumKeluar').textContent = formatRp(sumK);
      document.getElementById('riwayatSumProfit').textContent = formatRp(sumM - sumK);
      document.getElementById('riwayatJumlahHari').textContent = `${dates.length} hari tercatat`;
      document.getElementById('listRiwayat').innerHTML = dates.length > 0
        ? html
        : '<p class="text-xs text-slate-400 text-center py-8">Tidak ada data pada rentang tanggal ini.</p>';

      // Grafik Tren
      const chartCard = document.getElementById('riwayatChartCard');
      const chartBars = document.getElementById('riwayatChartBars');
      if (chartData.length > 0) {
        chartCard.classList.remove('hidden');
        const ordered = [...chartData].reverse().slice(-14);
        const maxVal = Math.max(1, ...ordered.map(x => Math.max(x.masuk, x.keluar)));
        chartBars.innerHTML = ordered.map(x => {
          const hM = Math.max(4, Math.round((x.masuk / maxVal) * 88));
          const hK = Math.max(4, Math.round((x.keluar / maxVal) * 88));
          const lbl = x.date.slice(5);
          return `
            <div class="flex flex-col items-center gap-1 shrink-0 min-w-[34px]">
              <div class="flex items-end gap-0.5 h-24">
                <div title="Masuk ${formatRp(x.masuk)}" class="w-3 bg-emerald-500 rounded-t-sm" style="height:${hM}px"></div>
                <div title="Keluar ${formatRp(x.keluar)}" class="w-3 bg-rose-500 rounded-t-sm" style="height:${hK}px"></div>
              </div>
              <span class="text-[9px] font-bold text-slate-500">${lbl}</span>
            </div>
          `;
        }).join('');
      } else {
        chartCard.classList.add('hidden');
      }

      // Total per Kategori
      const katCard = document.getElementById('riwayatKategoriCard');
      const katList = document.getElementById('riwayatKategoriList');
      const katEntries = Object.entries(katTotals).sort((a, b) => b[1] - a[1]);
      if (katEntries.length > 0) {
        katCard.classList.remove('hidden');
        katList.innerHTML = katEntries.map(([k, v]) => `
          <div class="flex items-center justify-between text-xs p-2.5 rounded-xl bg-slate-50 border border-slate-100">
            <span class="font-bold text-slate-700">${escapeHtml(k)}</span>
            <span class="font-extrabold text-emerald-700">${formatRp(v)}</span>
          </div>
        `).join('');
      } else {
        katCard.classList.add('hidden');
      }
    }

    function exportCSV() {
      const dari = document.getElementById('riwayatDari').value;
      const sampai = document.getElementById('riwayatSampai').value;
      const dates = getFilteredDates(dari, sampai);
      if (dates.length === 0) return showToast('Tidak ada data untuk diexport.', 'error');

      const csvCell = v => `"${String(v ?? '').replace(/"/g, '""')}"`;
      const rows = [['Tanggal', 'Total Pendapatan', 'Total Pengeluaran', 'Keuntungan']];
      dates.forEach(d => {
        const t = getDayTotals(d);
        rows.push([d, t.masuk, t.keluar, t.profit]);
      });
      const csv = rows.map(r => r.map(csvCell).join(',')).join('\n');
      const blob = new Blob([csv], { type: 'text/csv;charset=utf-8;' });
      const a = document.createElement('a');
      a.href = URL.createObjectURL(blob);
      a.download = `rekap-kas-${dari}-sd-${sampai}.csv`;
      a.click();
      showToast('File CSV diunduh.');
    }

    function bukaWhatsAppDenganPesan(teks) {
      const url = 'https://wa.me/?text=' + encodeURIComponent(teks);
      salinTeks(teks, 'Teks disalin! Membuka WhatsApp (jika tab baru diblokir, tempel di WA).');
      try {
        const a = document.createElement('a');
        a.href = url;
        a.target = '_blank';
        a.rel = 'noopener noreferrer';
        document.body.appendChild(a);
        a.click();
        document.body.removeChild(a);
      } catch {
        window.open(url, '_blank', 'noopener,noreferrer');
      }
    }

    function kirimRiwayatWA() {
      const dari = document.getElementById('riwayatDari').value;
      const sampai = document.getElementById('riwayatSampai').value;
      const dates = getFilteredDates(dari, sampai);
      let sumM = 0, sumK = 0;
      dates.forEach(d => { const t = getDayTotals(d); sumM += t.masuk; sumK += t.keluar; });
      const teks = `*REKAP KAS (${dari} s/d ${sampai})*\nJumlah Hari: ${dates.length}\nTotal Pendapatan: ${formatRp(sumM)}\nTotal Pengeluaran: ${formatRp(sumK)}\nKeuntungan: ${formatRp(sumM - sumK)}`;
      bukaWhatsAppDenganPesan(teks);
    }

    // ================== SINKRONISASI ONLINE ==================
    async function pushDataOnline(silent = false) {
      if (!syncCfg.url) {
        if (!silent) showToast('Masukkan URL Apps Script terlebih dahulu.', 'error');
        return;
      }
      if (isSyncing) return;
      isSyncing = true;
      setHeaderSyncStatus('syncing');
      const statusEl = document.getElementById('syncStatusText');
      if (statusEl) statusEl.textContent = 'Status: Menyinkronkan & mengirim data...';
      try {
        // Pull-before-push untuk mencegah bentrok antar admin
        const getUrl = syncCfg.token
          ? `${syncCfg.url}${syncCfg.url.includes('?') ? '&' : '?'}token=${encodeURIComponent(syncCfg.token)}`
          : syncCfg.url;
        try {
          const resGet = await fetch(getUrl, { method: 'GET' });
          const jsonGet = await resGet.json();
          if (jsonGet && jsonGet.status === 'error') {
            throw new Error(jsonGet.message || 'Token ditolak server');
          }
          gabungkanData(jsonGet.data || jsonGet);
        } catch (errGet) {
          if (String(errGet.message || '').toLowerCase().includes('token')) throw errGet;
        }

        const payload = {
          token: syncCfg.token || '',
          records,
          categories,
          targets,
          sharedAuth,
          debts,
          debtTarget: { target: debtTarget, updatedAt: debtTargetUpdatedAt },
          updatedAt: Date.now()
        };
        const resPost = await fetch(syncCfg.url, {
          method: 'POST',
          headers: { 'Content-Type': 'text/plain;charset=utf-8' },
          body: JSON.stringify(payload)
        });
        if (!resPost.ok) {
          throw new Error('HTTP ' + resPost.status);
        }
        let jsonPost = null;
        try {
          jsonPost = await resPost.json();
        } catch {}
        if (jsonPost && jsonPost.status === 'error') {
          throw new Error(jsonPost.message || 'Gagal menyimpan di server');
        }

        syncCfg.lastSync = new Date().toLocaleString('id-ID');
        simpanSemuaData(false);
        renderSemua();
        setHeaderSyncStatus('ok');
        if (!silent) showToast('Kirim data (Push) berhasil!');
      } catch (err) {
        setHeaderSyncStatus('error');
        if (!silent) showToast('Gagal kirim data online: ' + (err.message || err), 'error');
      } finally {
        isSyncing = false;
        if (statusEl) {
          statusEl.textContent = syncCfg.lastSync
            ? `Status: Terakhir sinkron ${syncCfg.lastSync}`
            : 'Status: Belum tersinkronisasi';
        }
      }
    }

    async function pullDataOnline(silent = false) {
      if (!syncCfg.url) {
        if (!silent) showToast('Masukkan URL Apps Script terlebih dahulu.', 'error');
        return;
      }
      if (isSyncing) return;
      isSyncing = true;
      setHeaderSyncStatus('syncing');
      const statusEl = document.getElementById('syncStatusText');
      if (statusEl) statusEl.textContent = 'Status: Menarik data terbaru...';
      try {
        const getUrl = syncCfg.token
          ? `${syncCfg.url}${syncCfg.url.includes('?') ? '&' : '?'}token=${encodeURIComponent(syncCfg.token)}`
          : syncCfg.url;
        const res = await fetch(getUrl, { method: 'GET' });
        const json = await res.json();
        if (json && json.status === 'error') {
          throw new Error(json.message || 'Token ditolak server');
        }
        gabungkanData(json.data || json);
        syncCfg.lastSync = new Date().toLocaleString('id-ID');
        simpanSemuaData(false);
        renderSemua();
        setHeaderSyncStatus('ok');
        if (!silent) showToast('Tarik data (Pull) berhasil!');
      } catch (err) {
        setHeaderSyncStatus('error');
        if (!silent) showToast('Gagal menarik data online: ' + (err.message || ''), 'error');
      } finally {
        isSyncing = false;
        if (statusEl) {
          statusEl.textContent = syncCfg.lastSync
            ? `Status: Terakhir sinkron ${syncCfg.lastSync}`
            : 'Status: Belum tersinkronisasi';
        }
      }
    }

    function gabungkanData(remote) {
      if (!remote || typeof remote !== 'object') return;
      if (Array.isArray(remote.categories) && remote.categories.length > 0) {
        const mergedCats = [...categories];
        remote.categories.forEach(c => {
          const clean = c === 'Aksesori' ? 'Aksesoris' : c;
          if (!mergedCats.includes(clean)) mergedCats.push(clean);
        });
        categories = mergedCats;
      }
      if (remote.targets && typeof remote.targets === 'object') {
        const remTargetTime = Number(remote.targets.updatedAt || 0);
        const locTargetTime = Number(targets.updatedAt || 0);
        const remHasVal = Number(remote.targets.masuk || 0) > 0 || Number(remote.targets.keluar || 0) > 0 || Number(remote.targets.profit || 0) > 0;
        const locHasVal = Number(targets.masuk || 0) > 0 || Number(targets.keluar || 0) > 0 || Number(targets.profit || 0) > 0;
        if (remTargetTime > locTargetTime || (locTargetTime === 0 && !locHasVal && remHasVal)) {
          targets = Object.assign({ masuk: 0, keluar: 0, profit: 0, updatedAt: 0 }, remote.targets);
        }
      }
      if (remote.debtTarget && typeof remote.debtTarget === 'object') {
        const remDtTime = Number(remote.debtTarget.updatedAt || 0);
        if (remDtTime > debtTargetUpdatedAt) {
          debtTarget = Number(remote.debtTarget.target || remote.debtTarget.value || 0);
          debtTargetUpdatedAt = remDtTime;
        }
      }
      if (Array.isArray(remote.debts)) {
        const dMap = new Map();
        debts.forEach(d => dMap.set(d.id, d));
        remote.debts.forEach(remD => {
          if (!remD || !remD.id) return;
          if (!dMap.has(remD.id)) {
            dMap.set(remD.id, remD);
          } else {
            const locD = dMap.get(remD.id);
            const remDel = !!remD.deleted;
            const locDel = !!locD.deleted;
            if ((remDel && !locDel) || (Number(remD.updatedAt || 0) > Number(locD.updatedAt || 0))) {
              dMap.set(remD.id, remD);
            }
          }
        });
        debts = Array.from(dMap.values());
      }
      if (remote.sharedAuth && typeof remote.sharedAuth === 'object') {
        const remSharedTime = Number(remote.sharedAuth.updatedAt || 0);
        const locSharedTime = Number(sharedAuth.updatedAt || 0);
        if (remSharedTime > locSharedTime && remote.sharedAuth.user && remote.sharedAuth.pass) {
          sharedAuth = Object.assign({ user: '', pass: '', updatedAt: 0 }, remote.sharedAuth);
        }
      }
      if (remote.records && typeof remote.records === 'object') {
        Object.keys(remote.records).forEach(dateStr => {
          const remDay = remote.records[dateStr];
          if (!remDay) return;
          if (!records[dateStr]) {
            records[dateStr] = remDay;
            return;
          }
          const locDay = records[dateStr];
          // Gabung pendapatan
          const mergedIncomes = Object.assign({}, locDay.incomes || {});
          if ((remDay.updatedAt || 0) >= (locDay.updatedAt || 0)) {
            Object.assign(mergedIncomes, remDay.incomes || {});
          }
          locDay.incomes = mergedIncomes;
          // Gabung pengeluaran dengan ID unik & tombstone deleted
          const expMap = new Map();
          (remDay.expenses || []).forEach(e => {
            const id = e.id || `${e.ket}-${e.nominal}`;
            expMap.set(id, e);
          });
          (locDay.expenses || []).forEach(e => {
            const id = e.id || `${e.ket}-${e.nominal}`;
            if (!expMap.has(id)) {
              expMap.set(id, e);
            } else {
              const remE = expMap.get(id);
              const locDel = !!e.deleted;
              const remDel = !!remE.deleted;
              if ((locDel && !remDel) || ((e.updatedAt || 0) > (remE.updatedAt || 0))) {
                expMap.set(id, e);
              }
            }
          });
          locDay.expenses = Array.from(expMap.values());
          locDay.updatedAt = Math.max(locDay.updatedAt || 0, remDay.updatedAt || 0);
        });
      }
    }

    // ================== SALIN & LAPORAN WA ==================
    function salinTeks(teks, pesanSukses) {
      try {
        const ta = document.createElement('textarea');
        ta.value = teks;
        ta.style.position = 'fixed';
        ta.style.left = '-9999px';
        document.body.appendChild(ta);
        ta.select();
        document.execCommand('copy');
        document.body.removeChild(ta);
        showToast(pesanSukses || 'Teks berhasil disalin.');
      } catch {
        showToast('Gagal menyalin teks.', 'error');
      }
    }

    function salinLaporanWA() {
      const day = ensureDay(activeDate);
      const { masuk, keluar, profit } = getDayTotals(activeDate);
      const detailMasuk = Object.entries(day.incomes || {})
        .filter(([, v]) => Number(v) > 0)
        .map(([k, v]) => `- ${k}: ${formatRp(v)}`)
        .join('\n') || '- Belum ada pendapatan';
      const detailKeluar = (day.expenses || [])
        .filter(e => !e.deleted)
        .map(e => `- ${e.ket || 'Pengeluaran'}: ${formatRp(e.nominal)}`)
        .join('\n') || '- Belum ada pengeluaran';

      const teks = `*LAPORAN KAS HARIAN*\nTanggal: ${formatTanggalIndo(activeDate)}\n\n*PENDAPATAN*\n${detailMasuk}\nTotal Masuk: ${formatRp(masuk)}\n\n*PENGELUARAN*\n${detailKeluar}\nTotal Keluar: ${formatRp(keluar)}\n\n*KEUNTUNGAN: ${formatRp(profit)}*`;
      bukaWhatsAppDenganPesan(teks);
    }

    function resetHariIni() {
      bukaConfirm('Bersihkan semua kolom input di tampilan tab Masuk & Keluar? (Data yang sudah tersimpan di Riwayat TIDAK akan terhapus)', () => {
        document.querySelectorAll('.input-kat').forEach(inp => { inp.value = ''; });
        updateBadgeMasukLive();

        const nomInput = document.getElementById('inputKeluarNominal');
        const ketInput = document.getElementById('inputKeluarKet');
        if (nomInput) nomInput.value = '';
        if (ketInput) ketInput.value = '';
        editingExpenseIdx = null;
        const submitBtn = document.querySelector('#tab-keluar form button[type="submit"]');
        if (submitBtn) submitBtn.textContent = '+ Tambah Item dan Hitung';

        showToast('Kolom input dibersihkan. Riwayat tetap aman.');
      });
    }

    // ================== TAB ATUR ==================
    function renderAtur() {
      const mEl = document.getElementById('aturTargetMasuk');
      const kEl = document.getElementById('aturBatasKeluar');
      const pEl = document.getElementById('aturTargetProfit');
      if (mEl) mEl.value = targets.masuk > 0 ? formatRibuan(targets.masuk) : '';
      if (kEl) kEl.value = targets.keluar > 0 ? formatRibuan(targets.keluar) : '';
      if (pEl) pEl.value = targets.profit > 0 ? formatRibuan(targets.profit) : '';

      const urlEl = document.getElementById('syncUrlInput');
      const tokenEl = document.getElementById('syncTokenInput');
      const autoEl = document.getElementById('syncAutoCheck');
      const statusEl = document.getElementById('syncStatusText');
      if (urlEl) urlEl.value = syncCfg.url || '';
      if (tokenEl) tokenEl.value = syncCfg.token || '';
      if (autoEl) autoEl.checked = !!syncCfg.auto;
      if (statusEl) {
        statusEl.textContent = syncCfg.lastSync
          ? `Status: Terakhir sinkron ${syncCfg.lastSync}`
          : 'Status: Belum tersinkronisasi';
      }

      const rDari = document.getElementById('resetDari');
      const rSampai = document.getElementById('resetSampai');
      if (rDari && !rDari.value) rDari.value = activeDate;
      if (rSampai && !rSampai.value) rSampai.value = activeDate;

      const idleEl = document.getElementById('aturIdleTimeout');
      if (idleEl) idleEl.value = String(auth.idleMinutes || 0);

      const suEl = document.getElementById('aturSharedUser');
      if (suEl && document.activeElement !== suEl && sharedAuth.user) {
        suEl.value = sharedAuth.user;
      }
    }

    function simpanTarget() {
      targets.masuk = parseAngka(document.getElementById('aturTargetMasuk').value);
      targets.keluar = parseAngka(document.getElementById('aturBatasKeluar').value);
      targets.profit = parseAngka(document.getElementById('aturTargetProfit').value);
      targets.updatedAt = Date.now();
      simpanSemuaData(true);
      renderBeranda();
      haptic();
      showToast('Target harian disimpan.');
    }

    function simpanPengaturanSync() {
      syncCfg.url = document.getElementById('syncUrlInput').value.trim();
      syncCfg.token = (document.getElementById('syncTokenInput')?.value || '').trim();
      syncCfg.auto = document.getElementById('syncAutoCheck').checked;
      simpanSemuaData(false);
      showToast('Pengaturan sinkronisasi disimpan.');
    }

    function backupJSON() {
      const data = {
        records,
        categories,
        targets,
        debts,
        debtTarget: { target: debtTarget, updatedAt: debtTargetUpdatedAt },
        exportedAt: new Date().toISOString()
      };
      const blob = new Blob([JSON.stringify(data, null, 2)], { type: 'application/json' });
      const a = document.createElement('a');
      a.href = URL.createObjectURL(blob);
      a.download = `backup-kas-${getTodayStr()}.json`;
      a.click();
      showToast('Backup JSON diunduh.');
    }

    function restoreJSON(event) {
      const file = event.target.files?.[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = e => {
        try {
          const parsed = JSON.parse(e.target.result);
          if (parsed.records) records = parsed.records;
          if (Array.isArray(parsed.categories) && parsed.categories.length > 0) categories = parsed.categories;
          if (parsed.targets) targets = Object.assign({ masuk: 0, keluar: 0, profit: 0, updatedAt: Date.now() }, parsed.targets);
          if (Array.isArray(parsed.debts)) debts = parsed.debts;
          if (parsed.debtTarget && typeof parsed.debtTarget === 'object') {
            debtTarget = Number(parsed.debtTarget.target || parsed.debtTarget.value || 0);
            debtTargetUpdatedAt = Number(parsed.debtTarget.updatedAt || Date.now());
          }
          simpanSemuaData(true);
          renderSemua();
          showToast('Restore JSON berhasil!');
        } catch {
          showToast('File JSON tidak valid.', 'error');
        }
      };
      reader.readAsText(file);
      event.target.value = '';
    }

    function mintaHapusRentang() {
      const d1 = document.getElementById('resetDari').value;
      const d2 = document.getElementById('resetSampai').value;
      if (!d1 || !d2) return showToast('Pilih tanggal awal dan akhir.', 'error');
      if (d1 > d2) return showToast('Tanggal awal tidak boleh lebih besar dari tanggal akhir.', 'error');
      bukaPromptPassword(`Masukkan password untuk menghapus data dari ${d1} s/d ${d2}:`, () => {
        const now = Date.now();
        Object.keys(records).forEach(d => {
          if (d >= d1 && d <= d2) {
            const oldExp = (records[d] && Array.isArray(records[d].expenses)) ? records[d].expenses : [];
            records[d] = {
              incomes: {},
              expenses: oldExp.map(e => Object.assign({}, e, { deleted: true, updatedAt: now })),
              updatedAt: now
            };
          }
        });
        simpanSemuaData(true);
        renderSemua();
        showToast('Data rentang tanggal berhasil dihapus.');
      });
    }

    function simpanIdleTimeout() {
      auth.idleMinutes = Number(document.getElementById('aturIdleTimeout').value || 0);
      auth.updatedAt = Date.now();
      simpanSemuaData(false);
      resetIdleTimer();
      showToast('Pengaturan kunci layar otomatis disimpan.');
    }

    async function simpanPerubahanAkun() {
      const oldP = document.getElementById('aturOldPass').value;
      const newU = document.getElementById('aturNewUser').value.trim();
      const newP = document.getElementById('aturNewPass').value;
      const newB = document.getElementById('aturBackupPass').value;
      const validOldPass = (await verifyPassword(oldP, auth.pass)) || (auth.backupPass && (await verifyPassword(oldP, auth.backupPass)));
      if (!validOldPass) return showToast('Password HP ini saat ini salah.', 'error');
      if (newU) auth.user = newU;
      if (newP) auth.pass = await hashPassword(newP);
      if (newB) auth.backupPass = await hashPassword(newB);
      auth.updatedAt = Date.now();
      document.getElementById('aturOldPass').value = '';
      document.getElementById('aturNewUser').value = '';
      document.getElementById('aturNewPass').value = '';
      document.getElementById('aturBackupPass').value = '';
      simpanSemuaData(false);
      showToast('Akun lokal HP ini berhasil disimpan (SHA-256).');
    }

    async function simpanAkunBersama() {
      const u = document.getElementById('aturSharedUser').value.trim();
      const p = document.getElementById('aturSharedPass').value;
      if (!u || !p) return showToast('Isi username dan password bersama.', 'error');
      const hashedP = await hashPassword(p);
      sharedAuth = { user: u, pass: hashedP, updatedAt: Date.now() };
      document.getElementById('aturSharedPass').value = '';
      simpanSemuaData(true);
      if (syncCfg.url && syncCfg.auto) {
        showToast('Password bersama disimpan (SHA-256) & disinkronkan otomatis.');
      } else if (syncCfg.url) {
        showToast('Disimpan lokal (SHA-256). Tekan "Kirim (Push)" agar HP lain ikut berubah.', 'info');
      } else {
        showToast('Password bersama disimpan lokal (URL Apps Script belum diisi).', 'info');
      }
    }

    function resetSemuaData() {
      bukaPromptPassword('Masukkan password untuk menghapus SEMUA data transaksi secara permanen:', () => {
        const now = Date.now();
        Object.keys(records).forEach(d => {
          const oldExp = (records[d] && Array.isArray(records[d].expenses)) ? records[d].expenses : [];
          records[d] = {
            incomes: {},
            expenses: oldExp.map(e => Object.assign({}, e, { deleted: true, updatedAt: now })),
            updatedAt: now
          };
        });
        simpanSemuaData(true);
        renderSemua();
        showToast('Semua data telah dihapus.');
      });
    }

    // ================== INISIALISASI ==================
    window.addEventListener('DOMContentLoaded', () => {
      document.querySelectorAll('.js-year').forEach(el => el.textContent = new Date().getFullYear());
      applyTheme(localStorage.getItem(KEY_THEME) === 'dark');
      muatSemuaData();
      setRentangCepat(30);
      cekSesiLogin();
      renderSemua();
    });
  </script>
</body>
</html>