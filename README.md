<!DOCTYPE html>
<html lang="id" style="--hero-overlay: 0.68; --hero-fit: cover;">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>GMIBM Jemaat Efrata Modisi — Wilayah Dumagin</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap" rel="stylesheet">
  <script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
  <style>
    :root {
      --gmibm-blue: #0284c7;
      --gmibm-blue-dark: #075985;
      --gmibm-yellow: #facc15;
      --gmibm-brown: #9a3412;
      --gmibm-black: #111827;
      --gmibm-gray: #f3f4f6;
      --gmibm-border: #d1d5db;
      --hero-overlay: 0.62;
      --hero-fit: cover;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; }
    html { scroll-behavior: smooth; }
    body {
      font-family: "Inter", system-ui, -apple-system, "Segoe UI", Roboto, Arial, sans-serif;
      color: var(--gmibm-black);
      background: var(--gmibm-gray);
      line-height: 1.55;
      overflow-x: hidden;
    }

    /* Header Sticky */
    .topbar {
      background: var(--gmibm-blue-dark);
      color: #fff;
      border-bottom: 4px solid var(--gmibm-yellow);
      position: sticky;
      top: 0;
      z-index: 40;
      box-shadow: 0 4px 14px rgba(17, 24, 39, 0.16);
    }
    .topbar-inner {
      max-width: 1440px;
      margin: 0 auto;
      padding: 10px 20px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 14px;
      flex-wrap: wrap;
    }
    .brand { display: flex; align-items: center; gap: 12px; }
    .brand-logo-box {
      width: 48px; height: 48px; border-radius: 50%;
      border: 2px solid var(--gmibm-yellow);
      background: #fff; overflow: hidden; flex-shrink: 0;
      display: flex; align-items: center; justify-content: center;
    }
    .brand-logo-box img { width: 100%; height: 100%; object-fit: cover; }
    .brand-title { font-weight: 900; font-size: 1rem; letter-spacing: 0.02em; }
    .brand-sub { font-size: 0.78rem; color: #e0f2fe; }
    .nav-links { display: flex; align-items: center; gap: 8px; flex-wrap: wrap; }

    /* Buttons */
    .btn {
      border: none; border-radius: 9px; padding: 9px 14px; font-weight: 700;
      font-size: 0.86rem; cursor: pointer; display: inline-flex; align-items: center;
      gap: 6px; text-decoration: none; transition: transform 0.12s ease, opacity 0.15s ease;
    }
    .btn:hover { transform: translateY(-1px); opacity: 0.96; }
    .btn-yellow { background: var(--gmibm-yellow); color: var(--gmibm-black); }
    .btn-brown { background: var(--gmibm-brown); color: #fff; }
    .btn-green { background: #15803d; color: #fff; }
    .btn-red { background: #b91c1c; color: #fff; }
    .btn-outline { background: transparent; color: #fff; border: 1px solid rgba(255,255,255,0.45); }
    .btn-light { background: #fff; color: var(--gmibm-black); border: 1px solid var(--gmibm-border); }
    .btn-sm { padding: 5px 10px; font-size: 0.78rem; }

    #public-view img {
      pointer-events: none;
      user-select: none;
      -webkit-user-drag: none;
    }

    .container { max-width: 1440px; margin: 0 auto; padding: 20px; }

    /* Hero 16:9 */
    .hero-wrap {
      position: relative; width: 100%; aspect-ratio: 16 / 9; min-height: 340px; max-height: 620px;
      border-radius: 16px; overflow: hidden; border: 3px solid var(--gmibm-blue-dark);
      box-shadow: 0 14px 30px rgba(17, 24, 39, 0.18);
      background:
        radial-gradient(circle at 80% 20%, rgba(250, 204, 21, 0.24), transparent 45%),
        linear-gradient(135deg, #075985 0%, #0284c7 52%, #111827 100%);
    }
    .hero-img { width: 100%; height: 100%; object-fit: var(--hero-fit); object-position: center; display: block; }
    .hero-overlay {
      position: absolute; inset: 0;
      background: linear-gradient(180deg, rgba(17,24,39,0.22) 0%, rgba(17,24,39,var(--hero-overlay)) 62%, rgba(17,24,39,0.92) 100%);
      display: flex; flex-direction: column; justify-content: flex-end; padding: 32px; color: #fff;
    }
    .badge-pill {
      display: inline-block; background: var(--gmibm-brown); color: #fef08a;
      font-weight: 800; font-size: 0.78rem; padding: 5px 13px; border-radius: 999px;
      border: 1px solid var(--gmibm-yellow); margin-bottom: 10px; width: fit-content;
    }
    .hero h1 { font-size: clamp(1.55rem, 3.4vw, 2.85rem); font-weight: 900; line-height: 1.12; }
    .hero-marquee-wrap { width: 100%; overflow: hidden; white-space: nowrap; position: relative; margin: 6px 0 2px; }
    .hero-marquee-text { display: inline-block; padding-left: 100%; animation: gmibmMarquee 16s linear infinite; }
    .hero-marquee-wrap:hover .hero-marquee-text { animation-play-state: paused; }
    @keyframes gmibmMarquee {
      0% { transform: translateX(0); }
      100% { transform: translateX(-100%); }
    }
    .hero-moto { font-size: clamp(0.95rem, 1.5vw, 1.18rem); color: #fef08a; font-weight: 700; }
    .hero-semboyan { font-size: 0.9rem; color: #e5e7eb; margin-top: 4px; }
    .hero-actions { margin-top: 16px; display: flex; gap: 10px; flex-wrap: wrap; }

    /* Stats & Cards */
    .stats-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 14px; margin-top: 20px; }
    .card {
      background: #fff; border-radius: 12px; border: 1px solid var(--gmibm-border);
      padding: 18px; box-shadow: 0 2px 10px rgba(17, 24, 39, 0.05);
    }
    .stat-val { font-size: 1.85rem; font-weight: 900; color: var(--gmibm-blue-dark); }
    .stat-lbl { font-size: 0.85rem; color: #4b5563; font-weight: 700; }

    .section-grid { display: grid; grid-template-columns: repeat(12, 1fr); gap: 18px; margin-top: 20px; }
    .col-7 { grid-column: span 7; }
    .col-5 { grid-column: span 5; }
    .col-12 { grid-column: span 12; }
    @media (max-width: 960px) { .col-7, .col-5 { grid-column: span 12; } }

    h2.sec-title {
      font-size: 1.15rem; font-weight: 800; color: var(--gmibm-blue-dark);
      border-left: 5px solid var(--gmibm-yellow); padding-left: 10px; margin-bottom: 12px;
    }
    h3.sub-title {
      font-size: 0.98rem; font-weight: 800; color: var(--gmibm-blue-dark);
      margin: 16px 0 10px;
    }
    .pastor-box { display: flex; gap: 18px; align-items: center; flex-wrap: wrap; }
    .pastor-photo-wrap {
      width: 126px; height: 158px; border-radius: 12px; overflow: hidden;
      border: 3px solid var(--gmibm-brown); background: #e0f2fe; flex-shrink: 0;
    }
    .pastor-photo-wrap img { width: 100%; height: 100%; object-fit: cover; object-position: center top; display: block; }

    .bpmj-list { list-style: none; display: grid; gap: 8px; }
    .bpmj-list li {
      padding: 9px 12px; background: #f9fafb; border-left: 4px solid var(--gmibm-blue);
      border-radius: 6px; font-size: 0.92rem;
    }

    .kolom-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(270px, 1fr)); gap: 16px; }
    .kolom-card {
      background: #f9fafb; border: 1px solid var(--gmibm-border); border-top: 4px solid var(--gmibm-blue);
      border-radius: 12px; padding: 14px;
    }
    .kolom-card h3 { font-size: 1rem; color: var(--gmibm-blue-dark); margin-bottom: 10px; }
    .pair-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
    .member-card { background: #fff; border: 1px solid var(--gmibm-border); border-radius: 10px; padding: 10px; text-align: center; }
    .member-photo {
      width: 100%; aspect-ratio: 3 / 4; object-fit: cover; object-position: center top;
      border-radius: 8px; border: 2px solid var(--gmibm-blue); background: #e0f2fe; display: block; margin-bottom: 8px;
    }
    .member-role { font-size: 0.72rem; font-weight: 800; color: var(--gmibm-brown); text-transform: uppercase; }
    .member-name { font-size: 0.86rem; font-weight: 800; color: var(--gmibm-black); margin-top: 2px; }

    .staff-bottom { margin-top: 16px; display: grid; grid-template-columns: repeat(auto-fit, minmax(230px, 1fr)); gap: 14px; }
    .staff-card {
      padding: 12px 14px; border-radius: 10px; background: #fffbeb;
      border: 1px solid #fcd34d; border-left: 5px solid var(--gmibm-brown);
      display: flex; align-items: center; gap: 12px;
    }
    .staff-photo {
      width: 64px; height: 82px; border-radius: 8px; object-fit: cover; object-position: center top;
      border: 2px solid var(--gmibm-brown); background: #e0f2fe; flex-shrink: 0;
    }

    .jadwal-list { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 12px; margin-top: 10px; }
    .jadwal-item { background: #f0f9ff; border: 1px solid #bae6fd; border-radius: 10px; padding: 12px; }

    .status-badge { display: inline-block; padding: 3px 9px; border-radius: 999px; font-size: 0.76rem; font-weight: 700; }
    .st-wait { background: #fef08a; color: #854d0e; }
    .st-ok { background: #dcfce7; color: #166534; }
    .st-cloud { background: #dbeafe; color: #1e40af; }
    .st-local { background: #fef3c7; color: #92400e; }

    /* Edit & Photo Upload Controls */
    .edit-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 12px; }
    .edit-box {
      background: #f9fafb; border: 1px solid var(--gmibm-border);
      border-radius: 10px; padding: 12px; display: grid; gap: 8px;
    }
    .edit-box label { font-size: 0.78rem; font-weight: 800; color: var(--gmibm-blue-dark); }
    .photo-edit-row { display: flex; gap: 10px; align-items: center; }
    .photo-thumb {
      width: 48px; height: 64px; border-radius: 8px;
      object-fit: cover; object-position: center top;
      border: 2px solid var(--gmibm-blue); background: #e0f2fe; flex-shrink: 0;
    }
    .photo-edit-fields { display: grid; gap: 6px; width: 100%; }

    /* Password Field */
    .pw-wrap { position: relative; display: flex; align-items: center; width: 100%; margin-top: 8px; }
    .pw-wrap input { width: 100%; padding-right: 78px; }
    .pw-toggle {
      position: absolute; right: 6px;
      border: 1px solid var(--gmibm-border); background: #f3f4f6; color: var(--gmibm-black);
      border-radius: 6px; padding: 4px 8px; font-size: 0.76rem; font-weight: 700; cursor: pointer;
    }
    .pw-error { color: #b91c1c; font-size: 0.82rem; font-weight: 700; margin-top: 6px; }

    .hidden { display: none !important; }
    .dash-shell { display: grid; grid-template-columns: 272px 1fr; gap: 18px; margin-top: 10px; }
    @media (max-width: 960px) { .dash-shell { grid-template-columns: 1fr; } }
    .sidebar {
      background: var(--gmibm-blue-dark); color: #fff; border-radius: 14px;
      padding: 16px; border-top: 5px solid var(--gmibm-yellow); height: fit-content;
    }
    .sidebar-brand {
      display: flex; align-items: center; gap: 10px; padding-bottom: 12px;
      border-bottom: 1px solid rgba(255,255,255,0.2); margin-bottom: 12px;
    }
    .sidebar-brand img {
      width: 44px; height: 44px; border-radius: 50%; object-fit: cover;
      border: 2px solid var(--gmibm-yellow); background: #fff;
    }
    .menu-btn {
      width: 100%; text-align: left; background: transparent; color: #e0f2fe;
      border: none; padding: 10px 12px; border-radius: 8px; font-weight: 700;
      font-size: 0.9rem; cursor: pointer; margin-bottom: 4px;
    }
    .menu-btn.active, .menu-btn:hover { background: var(--gmibm-yellow); color: var(--gmibm-black); }
    .op-card {
      margin-top: 14px; padding: 10px; border-radius: 10px;
      background: rgba(17,24,39,0.45); display: flex; align-items: center; gap: 10px; font-size: 0.82rem;
    }
    .op-card img { width: 40px; height: 40px; border-radius: 50%; object-fit: cover; border: 2px solid var(--gmibm-yellow); background: #fff; }

    table { width: 100%; border-collapse: collapse; font-size: 0.88rem; }
    th, td { border: 1px solid var(--gmibm-border); padding: 8px 10px; text-align: left; }
    th { background: var(--gmibm-blue-dark); color: #fff; }
    .table-scroll { overflow-x: auto; }
    .toolbar { display: flex; gap: 8px; flex-wrap: wrap; margin-bottom: 12px; align-items: center; }
    input, select, textarea {
      padding: 8px 10px; border: 1px solid var(--gmibm-border); border-radius: 8px; font-size: 0.88rem; background: #fff;
    }
    .role-banner {
      background: #e0f2fe; border-left: 5px solid var(--gmibm-blue); padding: 10px 14px;
      border-radius: 8px; margin-bottom: 14px; font-size: 0.88rem; display: flex;
      justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 8px;
    }
    .toast-bar {
      position: fixed; right: 20px; bottom: 20px; z-index: 80;
      background: var(--gmibm-black); color: #fef08a; border-left: 5px solid var(--gmibm-yellow);
      padding: 12px 16px; border-radius: 10px; font-weight: 700; font-size: 0.86rem;
      box-shadow: 0 10px 24px rgba(0,0,0,0.28);
    }

    .modal-bg {
      position: fixed; inset: 0; background: rgba(17,24,39,0.68);
      display: flex; align-items: center; justify-content: center; z-index: 60; padding: 16px;
    }
    .modal-card {
      background: #fff; width: 100%; max-width: 460px; border-radius: 14px;
      padding: 24px; border-top: 6px solid var(--gmibm-yellow);
    }
    .role-picker { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; margin-bottom: 12px; }
    .role-choice {
      border: 2px solid var(--gmibm-border); background: #f9fafb; color: var(--gmibm-black);
      border-radius: 10px; padding: 10px; text-align: left; cursor: pointer; font-weight: 700; font-size: 0.85rem;
    }
    .role-choice.active { border-color: var(--gmibm-blue-dark); background: #e0f2fe; color: var(--gmibm-blue-dark); }
    .role-choice small { display: block; font-weight: 500; color: #4b5563; font-size: 0.74rem; margin-top: 2px; }

    footer {
      margin-top: 28px; background: var(--gmibm-black); color: #e5e7eb;
      padding: 20px; text-align: center; font-size: 0.86rem; border-top: 4px solid var(--gmibm-brown);
    }
    @media print {
      .topbar, .sidebar, .toolbar, .no-print, .btn, .role-banner, .toast-bar, .modal-bg { display: none !important; }
      .dash-shell { display: block; }
      body { background: #fff; }
      .card { border: none; box-shadow: none; padding: 0; }
    }
  </style>
</head>
<body>
  <header class="topbar">
    <div class="topbar-inner">
      <div class="brand">
        <div class="brand-logo-box"><img id="pub-logo" src="" alt="Logo GMIBM"></div>
        <div>
          <div class="brand-title">GMIBM JEMAAT EFRATA MODISI</div>
          <div class="brand-sub">Wilayah Dumagin • Kab. Bolaang Mongondow Selatan</div>
        </div>
      </div>
      <nav class="nav-links">
        <button type="button" class="btn btn-outline" onclick="showPublic()">Halaman Publik</button>
        <button type="button" class="btn btn-yellow hidden" id="btn-back-admin" onclick="showAdmin()">Kembali ke Dashboard</button>
        <button type="button" class="btn btn-yellow" id="btn-open-login" onclick="openLogin()">Login Pengurus</button>
        <button type="button" class="btn btn-brown hidden" id="btn-logout" onclick="logoutAdmin()">Keluar</button>
      </nav>
    </div>
  </header>

  <!-- HALAMAN PUBLIK -->
  <main id="public-view" class="container">
    <section class="hero-wrap hero">
      <img id="pub-hero" class="hero-img" src="" alt="Gedung Gereja GMIBM Efrata Modisi">
      <div class="hero-overlay">
        <span class="badge-pill">WILAYAH DUMAGIN • BOLSEL</span>
        <h1>GMIBM Jemaat Efrata Modisi</h1>
        <div class="hero-marquee-wrap">
          <div class="hero-marquee-text hero-moto" id="pub-moto">
            "Bersatu dalam Kasih, Melayani dengan Integritas, Bertumbuh dalam Iman"
          </div>
        </div>
        <div class="hero-semboyan" id="pub-semboyan">Semboyan: Terang Kristus bagi Desa Modisi dan Sekitarnya</div>
        <div class="hero-actions">
          <a href="#sec-jadwal" class="btn btn-yellow">Jadwal Ibadah</a>
          <a href="#sec-struktur" class="btn btn-light">Struktur Pelayanan</a>
        </div>
      </div>
    </section>

    <section class="stats-grid" id="pub-stats"></section>

    <section class="section-grid">
      <div class="card col-7">
        <h2 class="sec-title">Pendeta Jemaat</h2>
        <div class="pastor-box">
          <div class="pastor-photo-wrap"><img id="pub-pastor-photo" src="" alt="Foto Pendeta Jemaat"></div>
          <div>
            <div style="font-size:1.12rem;font-weight:900;color:var(--gmibm-blue-dark);" id="pub-pastor-name">Pdt. Nama Pendeta, S.Th</div>
            <div style="font-size:0.88rem;color:#4b5563;margin-top:4px;">Ketua Badan Pekerja Majelis Jemaat (BPMJ)</div>
            <p style="font-size:0.9rem;margin-top:8px;color:#374151;" id="pub-pastor-note">
              Mendampingi pembinaan rohani, sakramen, dan pelayanan pastoral seluruh kolom.
            </p>
          </div>
        </div>
      </div>

      <div class="card col-5">
        <h2 class="sec-title">Pengurus BPMJ</h2>
        <ul class="bpmj-list" id="pub-bpmj"></ul>
      </div>

      <div class="card col-12" id="sec-struktur">
        <h2 class="sec-title">Pelayanan Kolom 1–6 &amp; Koordinator Kategorial</h2>
        <div class="kolom-grid" id="pub-kolom"></div>
        <h3 class="sub-title">Koordinator Kategorial (PKB, WKI, Pemuda, Remaja, &amp; ASM)</h3>
        <div class="staff-bottom" id="pub-staff"></div>
      </div>

      <div class="card col-12" id="sec-jadwal">
        <h2 class="sec-title">Jadwal Ibadah &amp; Kegiatan</h2>
        <div class="jadwal-list" id="pub-jadwal"></div>
      </div>
    </section>
  </main>

  <!-- DASHBOARD PENGURUS -->
  <main id="admin-view" class="container hidden">
    <div class="dash-shell">
      <aside class="sidebar">
        <div class="sidebar-brand">
          <img id="side-logo" src="" alt="Logo">
          <div>
            <div style="font-weight:900;font-size:0.92rem;">Panel Pengurus</div>
            <div style="font-size:0.75rem;color:#bae6fd;">Efrata Modisi</div>
          </div>
        </div>
        <button type="button" class="menu-btn active" data-tab="ringkasan" onclick="switchTab('ringkasan', this)">Ringkasan</button>
        <button type="button" class="menu-btn" data-tab="jadwal" onclick="switchTab('jadwal', this)">Jadwal &amp; Warta</button>
        <button type="button" class="menu-btn" data-tab="struktur" onclick="switchTab('struktur', this)">Struktur &amp; Kolom</button>
        <button type="button" class="menu-btn" data-tab="keuangan" onclick="switchTab('keuangan', this)">Keuangan / Kas</button>
        <button type="button" class="menu-btn" data-tab="koneksi" onclick="switchTab('koneksi', this)">Koneksi / Akun</button>
        <div class="op-card">
          <img id="side-op-photo" src="" alt="Operator">
          <div>
            <div id="side-role-name" style="font-weight:800;color:#fef08a;">Pengurus</div>
            <div id="side-sync-badge" style="font-size:0.74rem;color:#e0f2fe;">Memeriksa koneksi...</div>
          </div>
        </div>
      </aside>

      <section>
        <div class="role-banner">
          <div>
            <strong id="banner-role">Peran: Pengurus</strong> —
            <span id="banner-info">Sinkronisasi Supabase aktif dengan fallback lokal.</span>
          </div>
          <div class="no-print" style="display:flex;gap:8px;flex-wrap:wrap;">
            <button type="button" class="btn btn-light btn-sm" onclick="syncFromCloud(true)">Sinkronkan Cloud</button>
            <button type="button" class="btn btn-light btn-sm" onclick="window.print()">Cetak</button>
            <button type="button" class="btn btn-red btn-sm" onclick="resetDemoData()">Reset Lokal</button>
          </div>
        </div>

        <div id="tab-ringkasan" class="card">
          <h2 class="sec-title">Ringkasan Data Jemaat</h2>
          <div class="stats-grid" id="adm-stats"></div>
        </div>

        <div id="tab-jadwal" class="card hidden">
          <h2 class="sec-title">Kelola Jadwal Ibadah</h2>
          <div class="toolbar">
            <input type="text" id="inp-j-hari" placeholder="Hari / Tanggal">
            <input type="text" id="inp-j-waktu" placeholder="Jam (cth: 09.00 WITA)">
            <input type="text" id="inp-j-jenis" placeholder="Jenis Ibadah">
            <input type="text" id="inp-j-lokasi" placeholder="Lokasi / Kolom">
            <button type="button" class="btn btn-green btn-sm" onclick="addJadwal()">Tambah</button>
          </div>
          <div class="table-scroll">
            <table>
              <thead><tr><th>Hari</th><th>Waktu</th><th>Jenis</th><th>Lokasi</th><th>Status</th><th>Aksi</th></tr></thead>
              <tbody id="tbl-jadwal"></tbody>
            </table>
          </div>
        </div>

        <div id="tab-struktur" class="card hidden">
          <h2 class="sec-title">Pengaturan Profil &amp; Pendeta</h2>
          <div class="toolbar">
            <input type="text" id="inp-pastor" placeholder="Nama Pendeta" style="min-width:220px;">
            <input type="text" id="inp-moto" placeholder="Moto Jemaat" style="min-width:280px;">
            <button type="button" class="btn btn-green btn-sm" onclick="saveProfil()">Simpan Profil</button>
          </div>

          <h3 class="sub-title">Edit Kolom 1–6 (Penatua &amp; Diaken + Foto)</h3>
          <div class="edit-grid" id="edit-kolom-list"></div>

          <h3 class="sub-title">Edit Koordinator Kategorial (PKB, WKI, Pemuda, Remaja, ASM + Foto)</h3>
          <div class="edit-grid" id="edit-staff-list"></div>

          <div style="margin-top:14px;">
            <button type="button" class="btn btn-green" onclick="saveStruktur()">Simpan Kolom &amp; Koordinator</button>
          </div>
        </div>

        <div id="tab-keuangan" class="card hidden">
          <h2 class="sec-title">Kas Jemaat</h2>
          <div class="toolbar">
            <input type="text" id="inp-k-uraian" placeholder="Uraian">
            <select id="inp-k-tipe">
              <option value="masuk">Pemasukan</option>
              <option value="keluar">Pengeluaran</option>
            </select>
            <input type="number" id="inp-k-nominal" placeholder="Nominal (Rp)">
            <button type="button" class="btn btn-green btn-sm" onclick="addKas()">Catat</button>
          </div>
          <div class="table-scroll">
            <table>
              <thead><tr><th>Uraian</th><th>Tipe</th><th>Nominal</th><th>Aksi</th></tr></thead>
              <tbody id="tbl-kas"></tbody>
            </table>
          </div>
        </div>

        <div id="tab-koneksi" class="card hidden">
          <h2 class="sec-title">Koneksi Supabase &amp; Kata Sandi Pengurus</h2>
          <div class="toolbar">
            <input type="text" id="inp-sb-url" placeholder="Project URL" style="min-width:280px;">
            <input type="text" id="inp-sb-key" placeholder="Publishable / Anon Key" style="min-width:280px;">
            <button type="button" class="btn btn-green btn-sm" onclick="saveSupabaseConfig()">Simpan &amp; Tes</button>
          </div>
          <p id="sb-status-detail" style="font-size:0.88rem;color:#374151;margin-bottom:16px;"></p>

          <h3 class="sub-title">Ubah Password Login Peran</h3>
          <div class="edit-grid" id="edit-pw-list"></div>
          <div style="margin-top:12px;">
            <button type="button" class="btn btn-yellow btn-sm" onclick="savePasswords()">Simpan Password</button>
          </div>
        </div>
      </section>
    </div>
  </main>

  <!-- MODAL LOGIN -->
  <div id="login-modal" class="modal-bg hidden">
    <div class="modal-card">
      <h2 class="sec-title">Login Pengurus Jemaat</h2>
      <div class="role-picker" id="role-picker">
        <button type="button" class="role-choice active" data-role="Ketua BPMJ" onclick="pickRole(this)">
          Ketua BPMJ <small>Akses penuh &amp; verifikasi</small>
        </button>
        <button type="button" class="role-choice" data-role="Sekretaris" onclick="pickRole(this)">
          Sekretaris <small>Jadwal, warta &amp; struktur</small>
        </button>
        <button type="button" class="role-choice" data-role="Bendahara" onclick="pickRole(this)">
          Bendahara <small>Kas &amp; laporan keuangan</small>
        </button>
        <button type="button" class="role-choice" data-role="Operator" onclick="pickRole(this)">
          Operator <small>Input jadwal &amp; media</small>
        </button>
      </div>
      <div class="pw-wrap">
        <input type="password" id="login-password" placeholder="Masukkan password pengurus" onkeydown="if(event.key==='Enter') confirmLogin()">
        <button type="button" class="pw-toggle" id="pw-toggle-btn" onclick="togglePwVisibility()">Lihat</button>
      </div>
      <div id="login-error" class="pw-error hidden"></div>
      <div style="display:flex;gap:8px;justify-content:flex-end;margin-top:14px;">
        <button type="button" class="btn btn-light" onclick="closeLogin()">Batal</button>
        <button type="button" class="btn btn-yellow" onclick="confirmLogin()">Masuk</button>
      </div>
    </div>
  </div>

  <div id="toast" class="toast-bar hidden"></div>

  <footer>
    GMIBM Jemaat Efrata Modisi • Wilayah Dumagin • Kab. Bolaang Mongondow Selatan
  </footer>

  <script>
    const STORAGE_KEY = "gmibm_efrata_modisi_v4";
    const SB_CFG_KEY = "gmibm_efrata_sb_cfg_v1";
    const PW_KEY = "gmibm_efrata_pw_v1";
    const DEFAULT_SB_URL = "https://xafqnducjdkjmgezznrm.supabase.co";
    const DEFAULT_SB_KEY = "sb_publishable_mPNV5EY_NwL5Q_Keuu-ihQ_3AQ8kkwM";

    const DEFAULT_PASSWORDS = {
      "Ketua BPMJ": "ketua2026",
      "Sekretaris": "sekre2026",
      "Bendahara": "benda2026",
      "Operator": "op2026"
    };

    function escapeHtml(value) {
      return String(value === null || value === undefined ? "" : value)
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;")
        .replace(/'/g, "&#39;");
    }

    function svgDataUri(bg1, bg2, label, sub) {
      const svg = '<svg xmlns="http://www.w3.org/2000/svg" width="800" height="450" viewBox="0 0 800 450">' +
        '<defs><linearGradient id="g" x1="0" y1="0" x2="1" y2="1">' +
        '<stop offset="0%" stop-color="' + bg1 + '"/><stop offset="100%" stop-color="' + bg2 + '"/>' +
        '</linearGradient></defs>' +
        '<rect width="800" height="450" fill="url(#g)"/>' +
        '<circle cx="670" cy="95" r="120" fill="#facc15" fill-opacity="0.16"/>' +
        '<text x="48" y="230" fill="#fff" font-family="Inter,Arial,sans-serif" font-size="40" font-weight="800">' + label + '</text>' +
        '<text x="48" y="275" fill="#fef08a" font-family="Inter,Arial,sans-serif" font-size="22" font-weight="600">' + sub + '</text>' +
        '</svg>';
      return "data:image/svg+xml;charset=UTF-8," + encodeURIComponent(svg);
    }

    function portraitDataUri(initials, accent) {
      const col = accent || "#075985";
      const svg = '<svg xmlns="http://www.w3.org/2000/svg" width="300" height="400" viewBox="0 0 300 400">' +
        '<rect width="300" height="400" fill="#e0f2fe"/>' +
        '<circle cx="150" cy="145" r="64" fill="' + col + '" fill-opacity="0.22"/>' +
        '<path d="M55 370 C55 275, 245 275, 245 370 Z" fill="' + col + '" fill-opacity="0.32"/>' +
        '<text x="150" y="162" text-anchor="middle" fill="' + col + '" font-family="Inter,Arial,sans-serif" font-size="52" font-weight="800">' + initials + '</text>' +
        '</svg>';
      return "data:image/svg+xml;charset=UTF-8," + encodeURIComponent(svg);
    }

    const DEFAULT_DATA = {
      logo: portraitDataUri("GM", "#075985"),
      hero: svgDataUri("#075985", "#111827", "GMIBM EFRATA MODISI", "Wilayah Dumagin • Bolaang Mongondow Selatan"),
      pastor: {
        name: "Pdt. Nama Pendeta, S.Th",
        note: "Mendampingi pembinaan rohani, sakramen, dan pelayanan pastoral seluruh kolom.",
        photo: portraitDataUri("PDT", "#9a3412")
      },
      moto: '"Bersatu dalam Kasih, Melayani dengan Integritas, Bertumbuh dalam Iman"',
      semboyan: "Semboyan: Terang Kristus bagi Desa Modisi dan Sekitarnya",
      stats: [
        { label: "Kepala Keluarga", value: "128" },
        { label: "Anggota Jemaat", value: "462" },
        { label: "Kolom Pelayanan", value: "6" },
        { label: "Pelayan Khusus", value: "24" }
      ],
      bpmj: [
        "Ketua: Pdt. Nama Pendeta, S.Th",
        "Wakil Ketua: Pnt. Nama Wakil Ketua",
        "Sekretaris: Dkn. Nama Sekretaris",
        "Bendahara: Pnt. Nama Bendahara"
      ],
      kolom: [
        { nama: "Kolom 1", penatua: "Pnt. Kolom 1", penatuaFoto: portraitDataUri("P1", "#075985"), diaken: "Dkn. Kolom 1", diakenFoto: portraitDataUri("D1", "#9a3412") },
        { nama: "Kolom 2", penatua: "Pnt. Kolom 2", penatuaFoto: portraitDataUri("P2", "#075985"), diaken: "Dkn. Kolom 2", diakenFoto: portraitDataUri("D2", "#9a3412") },
        { nama: "Kolom 3", penatua: "Pnt. Kolom 3", penatuaFoto: portraitDataUri("P3", "#075985"), diaken: "Dkn. Kolom 3", diakenFoto: portraitDataUri("D3", "#9a3412") },
        { nama: "Kolom 4", penatua: "Pnt. Kolom 4", penatuaFoto: portraitDataUri("P4", "#075985"), diaken: "Dkn. Kolom 4", diakenFoto: portraitDataUri("D4", "#9a3412") },
        { nama: "Kolom 5", penatua: "Pnt. Kolom 5", penatuaFoto: portraitDataUri("P5", "#075985"), diaken: "Dkn. Kolom 5", diakenFoto: portraitDataUri("D5", "#9a3412") },
        { nama: "Kolom 6", penatua: "Pnt. Kolom 6", penatuaFoto: portraitDataUri("P6", "#075985"), diaken: "Dkn. Kolom 6", diakenFoto: portraitDataUri("D6", "#9a3412") }
      ],
      staff: [
        { jabatan: "Koordinator PKB", nama: "Bpk. Nama Koordinator PKB", photo: portraitDataUri("PKB", "#075985") },
        { jabatan: "Koordinator WKI", nama: "Ibu Nama Koordinator WKI", photo: portraitDataUri("WKI", "#9a3412") },
        { jabatan: "Koordinator Pemuda", nama: "Sdr. Nama Koordinator Pemuda", photo: portraitDataUri("PMD", "#0284c7") },
        { jabatan: "Koordinator Remaja", nama: "Sdr. Nama Koordinator Remaja", photo: portraitDataUri("RMJ", "#0f766e") },
        { jabatan: "Koordinator ASM", nama: "Ibu Nama Koordinator ASM", photo: portraitDataUri("ASM", "#b45309") }
      ],
      jadwal: [
        { id: null, hari: "Minggu", waktu: "09.00 WITA", jenis: "Ibadah Raya Minggu", lokasi: "Gedung Gereja", status: "Terbit" },
        { id: null, hari: "Rabu", waktu: "19.00 WITA", jenis: "Ibadah Kolom", lokasi: "Kolom 1–6", status: "Terbit" },
        { id: null, hari: "Jumat", waktu: "17.00 WITA", jenis: "Ibadah Pemuda / Remaja", lokasi: "Konsistori", status: "Menunggu" }
      ],
      kas: [
        { id: null, uraian: "Persembahan Syukur Minggu", tipe: "masuk", nominal: 2450000 },
        { id: null, uraian: "Pemeliharaan Sound System", tipe: "keluar", nominal: 650000 }
      ]
    };

    function cloneDefaultData() {
      return JSON.parse(JSON.stringify(DEFAULT_DATA));
    }

    let state = loadLocalState();
    let sbConfig = loadSbConfig();
    let passwords = loadPasswords();
    let sbClient = null;
    let cloudConnected = false;
    let selectedRole = "Ketua BPMJ";
    let activeRole = null;

    function attachImageFallbacks() {
      document.querySelectorAll("img").forEach(function (img) {
        img.onerror = function () {
          this.onerror = null;
          if (this.id === "pub-hero") this.src = DEFAULT_DATA.hero;
          else if (this.id === "pub-logo" || this.id === "side-logo") this.src = DEFAULT_DATA.logo;
          else this.src = portraitDataUri("GM", "#075985");
        };
      });
    }

    function loadLocalState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (!raw) return cloneDefaultData();
        const parsed = JSON.parse(raw);
        const base = cloneDefaultData();
        return Object.assign(base, parsed, {
          pastor: Object.assign({}, base.pastor, parsed.pastor || {}),
          kolom: Array.isArray(parsed.kolom) && parsed.kolom.length === 6 ? parsed.kolom : base.kolom,
          staff: Array.isArray(parsed.staff) && parsed.staff.length === 5 ? parsed.staff : base.staff,
          jadwal: Array.isArray(parsed.jadwal) ? parsed.jadwal : base.jadwal,
          kas: Array.isArray(parsed.kas) ? parsed.kas : base.kas
        });
      } catch (e) {
        return cloneDefaultData();
      }
    }

    function saveLocalState() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
      } catch (e) {
        showToast("Penyimpanan browser penuh. Gunakan foto lebih kecil.");
      }
    }

    function loadSbConfig() {
      try {
        const raw = JSON.parse(localStorage.getItem(SB_CFG_KEY) || "null");
        const url = ((raw && raw.url) || DEFAULT_SB_URL).replace(/\/rest\/v1\/?$/, "").replace(/\/+$/, "");
        const key = ((raw && raw.key) || DEFAULT_SB_KEY).trim();
        return { url: url, key: key };
      } catch (e) {
        return { url: DEFAULT_SB_URL, key: DEFAULT_SB_KEY };
      }
    }

    function loadPasswords() {
      try {
        const raw = JSON.parse(localStorage.getItem(PW_KEY) || "null");
        return raw ? Object.assign({}, DEFAULT_PASSWORDS, raw) : Object.assign({}, DEFAULT_PASSWORDS);
      } catch (e) {
        return Object.assign({}, DEFAULT_PASSWORDS);
      }
    }

    function initSupabase() {
      try {
        if (!window.supabase || !sbConfig.url || !sbConfig.key) {
          sbClient = null;
          return;
        }
        sbClient = window.supabase.createClient(sbConfig.url, sbConfig.key);
      } catch (e) {
        sbClient = null;
      }
    }

    function updateSyncStatus(text, isCloud) {
      cloudConnected = Boolean(isCloud);
      const badge = document.getElementById("side-sync-badge");
      const detail = document.getElementById("sb-status-detail");
      if (badge) badge.textContent = text;
      if (detail) {
        detail.innerHTML = '<span class="status-badge ' + (cloudConnected ? "st-cloud" : "st-local") + '">' +
          (cloudConnected ? "Terhubung Supabase" : "Mode Lokal / Fallback") + '</span> ' + escapeHtml(text);
      }
    }

    async function syncFromCloud(notify) {
      initSupabase();
      if (!sbClient) {
        updateSyncStatus("Mode lokal aktif (Supabase belum terhubung)", false);
        safeRenderPublic();
        safeRenderAdmin();
        return;
      }
      try {
        const results = await Promise.all([
          sbClient.from("jemaat_profil").select("*").eq("id", "efrata-modisi").maybeSingle(),
          sbClient.from("jadwal_ibadah").select("*").order("created_at", { ascending: true }),
          sbClient.from("kas_jemaat").select("*").order("created_at", { ascending: true })
        ]);
        const profRes = results[0];
        const jadRes = results[1];
        const kasRes = results[2];
        if (profRes.error || jadRes.error || kasRes.error) {
          throw new Error((profRes.error || jadRes.error || kasRes.error).message);
        }
        if (profRes.data) {
          state.pastor.name = profRes.data.pendeta_nama || state.pastor.name;
          state.pastor.note = profRes.data.pendeta_catatan || state.pastor.note;
          state.moto = profRes.data.moto || state.moto;
          state.semboyan = profRes.data.semboyan || state.semboyan;
        }
        if (Array.isArray(jadRes.data) && jadRes.data.length) state.jadwal = jadRes.data;
        if (Array.isArray(kasRes.data) && kasRes.data.length) state.kas = kasRes.data;
        saveLocalState();
        updateSyncStatus("Tersinkronisasi dengan Supabase", true);
        if (notify) showToast("Data berhasil disinkronkan dari Supabase.");
      } catch (err) {
        updateSyncStatus("Fallback lokal: " + (err && err.message ? err.message : err), false);
        if (notify) showToast("Gagal sync cloud: " + (err && err.message ? err.message : err));
      }
      safeRenderPublic();
      safeRenderAdmin();
    }

    function showToast(msg) {
      const el = document.getElementById("toast");
      if (!el) return;
      el.textContent = msg;
      el.classList.remove("hidden");
      clearTimeout(showToast._t);
      showToast._t = setTimeout(function () { el.classList.add("hidden"); }, 2800);
    }

    function compressImageFile(file, maxWidth, quality) {
      const mw = maxWidth || 600;
      const q = quality || 0.78;
      return new Promise(function (resolve, reject) {
        const reader = new FileReader();
        reader.onload = function () {
          const img = new Image();
          img.onload = function () {
            const scale = Math.min(1, mw / img.width);
            const canvas = document.createElement("canvas");
            canvas.width = Math.max(1, Math.round(img.width * scale));
            canvas.height = Math.max(1, Math.round(img.height * scale));
            const ctx = canvas.getContext("2d");
            ctx.drawImage(img, 0, 0, canvas.width, canvas.height);
            resolve(canvas.toDataURL("image/jpeg", q));
          };
          img.onerror = reject;
          img.src = reader.result;
        };
        reader.onerror = reject;
        reader.readAsDataURL(file);
      });
    }

    async function handleImageUpload(input, targetType, index, field) {
      const file = input.files && input.files[0];
      if (!file) return;
      try {
        const dataUrl = await compressImageFile(file);
        if (targetType === "kolom") state.kolom[index][field] = dataUrl;
        else if (targetType === "staff") state.staff[index][field] = dataUrl;
        saveLocalState();
        safeRenderPublic();
        safeRenderAdmin();
        showToast("Foto diperbarui & dikompres otomatis.");
      } catch (e) {
        showToast("Gagal memproses file foto.");
      }
    }

    function renderPublic() {
      document.getElementById("pub-logo").src = state.logo;
      document.getElementById("side-logo").src = state.logo;
      document.getElementById("side-op-photo").src = state.pastor.photo;
      document.getElementById("pub-hero").src = state.hero;
      document.getElementById("pub-moto").textContent = state.moto;
      document.getElementById("pub-semboyan").textContent = state.semboyan;
      document.getElementById("pub-pastor-name").textContent = state.pastor.name;
      document.getElementById("pub-pastor-note").textContent = state.pastor.note;
      document.getElementById("pub-pastor-photo").src = state.pastor.photo;

      document.getElementById("pub-stats").innerHTML = state.stats.map(function (s) {
        return '<div class="card"><div class="stat-val">' + escapeHtml(s.value) + '</div><div class="stat-lbl">' + escapeHtml(s.label) + '</div></div>';
      }).join("");

      document.getElementById("pub-bpmj").innerHTML = state.bpmj.map(function (b) {
        return '<li>' + escapeHtml(b) + '</li>';
      }).join("");

      document.getElementById("pub-kolom").innerHTML = state.kolom.map(function (k, i) {
        return '<div class="kolom-card">' +
          '<h3>' + escapeHtml(k.nama) + '</h3>' +
          '<div class="pair-grid">' +
            '<div class="member-card">' +
              '<img class="member-photo" src="' + escapeHtml(k.penatuaFoto || portraitDataUri("P" + (i + 1))) + '" alt="' + escapeHtml(k.penatua) + '">' +
              '<div class="member-role">Penatua</div>' +
              '<div class="member-name">' + escapeHtml(k.penatua) + '</div>' +
            '</div>' +
            '<div class="member-card">' +
              '<img class="member-photo" src="' + escapeHtml(k.diakenFoto || portraitDataUri("D" + (i + 1), "#9a3412")) + '" alt="' + escapeHtml(k.diaken) + '">' +
              '<div class="member-role">Diaken</div>' +
              '<div class="member-name">' + escapeHtml(k.diaken) + '</div>' +
            '</div>' +
          '</div>' +
        '</div>';
      }).join("");

      document.getElementById("pub-staff").innerHTML = state.staff.map(function (st) {
        return '<div class="staff-card">' +
          '<img class="staff-photo" src="' + escapeHtml(st.photo || portraitDataUri("KO", "#0284c7")) + '" alt="' + escapeHtml(st.nama) + '">' +
          '<div>' +
            '<div style="font-size:0.75rem;font-weight:800;color:var(--gmibm-brown);text-transform:uppercase;">' + escapeHtml(st.jabatan) + '</div>' +
            '<div style="font-weight:800;">' + escapeHtml(st.nama) + '</div>' +
          '</div>' +
        '</div>';
      }).join("");

      document.getElementById("pub-jadwal").innerHTML = state.jadwal.map(function (j) {
        return '<div class="jadwal-item">' +
          '<div style="font-weight:900;color:var(--gmibm-blue-dark);">' + escapeHtml(j.hari) + ' • ' + escapeHtml(j.waktu) + '</div>' +
          '<div style="font-weight:700;margin-top:4px;">' + escapeHtml(j.jenis) + '</div>' +
          '<div style="font-size:0.84rem;color:#4b5563;">' + escapeHtml(j.lokasi) + '</div>' +
        '</div>';
      }).join("");

      attachImageFallbacks();
    }

    function safeRenderPublic() {
      try {
        renderPublic();
      } catch (err) {
        console.error("Render publik gagal:", err);
      }
    }

    function renderAdmin() {
      const saldo = state.kas.reduce(function (acc, item) {
        return acc + (item.tipe === "masuk" ? Number(item.nominal) : -Number(item.nominal));
      }, 0);
      document.getElementById("adm-stats").innerHTML =
        '<div class="card"><div class="stat-val">' + state.jadwal.length + '</div><div class="stat-lbl">Jadwal Tercatat</div></div>' +
        '<div class="card"><div class="stat-val">' + state.kolom.length + '</div><div class="stat-lbl">Kolom Aktif</div></div>' +
        '<div class="card"><div class="stat-val">Rp ' + saldo.toLocaleString("id-ID") + '</div><div class="stat-lbl">Saldo Kas</div></div>' +
        '<div class="card"><div class="stat-val">' + (cloudConnected ? "CLOUD" : "LOKAL") + '</div><div class="stat-lbl">Mode Penyimpanan</div></div>';

      document.getElementById("tbl-jadwal").innerHTML = state.jadwal.map(function (j, i) {
        return '<tr>' +
          '<td>' + escapeHtml(j.hari) + '</td><td>' + escapeHtml(j.waktu) + '</td><td>' + escapeHtml(j.jenis) + '</td><td>' + escapeHtml(j.lokasi) + '</td>' +
          '<td><span class="status-badge ' + (j.status === "Terbit" ? "st-ok" : "st-wait") + '">' + escapeHtml(j.status) + '</span></td>' +
          '<td>' +
            '<button type="button" class="btn btn-light btn-sm" onclick="toggleJadwalStatus(' + i + ')">Ubah Status</button> ' +
            '<button type="button" class="btn btn-red btn-sm" onclick="delJadwal(' + i + ')">Hapus</button>' +
          '</td>' +
        '</tr>';
      }).join("");

      document.getElementById("inp-pastor").value = state.pastor.name;
      document.getElementById("inp-moto").value = state.moto;

      document.getElementById("edit-kolom-list").innerHTML = state.kolom.map(function (k, i) {
        return '<div class="edit-box">' +
          '<label>' + escapeHtml(k.nama) + ' — Penatua</label>' +
          '<div class="photo-edit-row">' +
            '<img class="photo-thumb" src="' + escapeHtml(k.penatuaFoto || portraitDataUri("P" + (i + 1))) + '" alt="Penatua ' + (i + 1) + '">' +
            '<div class="photo-edit-fields">' +
              '<input type="text" id="k-pnt-' + i + '" value="' + escapeHtml(k.penatua) + '" placeholder="Nama Penatua">' +
              '<input type="file" accept="image/*" onchange="handleImageUpload(this, 'kolom', ' + i + ', 'penatuaFoto')">' +
            '</div>' +
          '</div>' +
          '<label style="margin-top:4px;">' + escapeHtml(k.nama) + ' — Diaken</label>' +
          '<div class="photo-edit-row">' +
            '<img class="photo-thumb" src="' + escapeHtml(k.diakenFoto || portraitDataUri("D" + (i + 1), "#9a3412")) + '" alt="Diaken ' + (i + 1) + '">' +
            '<div class="photo-edit-fields">' +
              '<input type="text" id="k-dkn-' + i + '" value="' + escapeHtml(k.diaken) + '" placeholder="Nama Diaken">' +
              '<input type="file" accept="image/*" onchange="handleImageUpload(this, 'kolom', ' + i + ', 'diakenFoto')">' +
            '</div>' +
          '</div>' +
        '</div>';
      }).join("");

      document.getElementById("edit-staff-list").innerHTML = state.staff.map(function (st, i) {
        return '<div class="edit-box">' +
          '<label>' + escapeHtml(st.jabatan) + '</label>' +
          '<div class="photo-edit-row">' +
            '<img class="photo-thumb" src="' + escapeHtml(st.photo || portraitDataUri("KO")) + '" alt="' + escapeHtml(st.jabatan) + '">' +
            '<div class="photo-edit-fields">' +
              '<input type="text" id="st-jab-' + i + '" value="' + escapeHtml(st.jabatan) + '" placeholder="Jabatan">' +
              '<input type="text" id="st-nam-' + i + '" value="' + escapeHtml(st.nama) + '" placeholder="Nama Koordinator">' +
              '<input type="file" accept="image/*" onchange="handleImageUpload(this, 'staff', ' + i + ', 'photo')">' +
            '</div>' +
          '</div>' +
        '</div>';
      }).join("");

      document.getElementById("tbl-kas").innerHTML = state.kas.map(function (k, i) {
        return '<tr>' +
          '<td>' + escapeHtml(k.uraian) + '</td>' +
          '<td>' + (k.tipe === "masuk" ? "Pemasukan" : "Pengeluaran") + '</td>' +
          '<td>Rp ' + Number(k.nominal).toLocaleString("id-ID") + '</td>' +
          '<td><button type="button" class="btn btn-red btn-sm" onclick="delKas(' + i + ')">Hapus</button></td>' +
        '</tr>';
      }).join("");

      document.getElementById("inp-sb-url").value = sbConfig.url;
      document.getElementById("inp-sb-key").value = sbConfig.key;

      document.getElementById("edit-pw-list").innerHTML = Object.keys(DEFAULT_PASSWORDS).map(function (role) {
        const keyId = "pw-role-" + role.replace(/\s+/g, "-");
        return '<div class="edit-box">' +
          '<label>' + escapeHtml(role) + '</label>' +
          '<input type="text" id="' + keyId + '" value="' + escapeHtml(passwords[role] || DEFAULT_PASSWORDS[role]) + '" placeholder="Password baru">' +
        '</div>';
      }).join("");

      attachImageFallbacks();
    }

    function safeRenderAdmin() {
      try {
        renderAdmin();
      } catch (err) {
        console.error("Render admin gagal:", err);
      }
    }

    function openLogin() {
      document.getElementById("login-password").value = "";
      document.getElementById("login-error").classList.add("hidden");
      document.getElementById("login-modal").classList.remove("hidden");
    }
    function closeLogin() { document.getElementById("login-modal").classList.add("hidden"); }
    function pickRole(btn) {
      document.querySelectorAll(".role-choice").forEach(function (el) { el.classList.remove("active"); });
      btn.classList.add("active");
      selectedRole = btn.dataset.role;
      document.getElementById("login-error").classList.add("hidden");
    }

    function togglePwVisibility() {
      const inp = document.getElementById("login-password");
      const btn = document.getElementById("pw-toggle-btn");
      const isPw = inp.type === "password";
      inp.type = isPw ? "text" : "password";
      btn.textContent = isPw ? "Tutup" : "Lihat";
    }

    function confirmLogin() {
      const inputPw = document.getElementById("login-password").value;
      const errEl = document.getElementById("login-error");
      const expectedPw = passwords[selectedRole] || DEFAULT_PASSWORDS[selectedRole];
      if (!inputPw || inputPw !== expectedPw) {
        errEl.textContent = "Password salah untuk " + selectedRole + ".";
        errEl.classList.remove("hidden");
        return;
      }
      errEl.classList.add("hidden");
      activeRole = selectedRole;
      closeLogin();
      document.getElementById("btn-open-login").classList.add("hidden");
      document.getElementById("btn-logout").classList.remove("hidden");
      document.getElementById("btn-back-admin").classList.remove("hidden");
      document.getElementById("side-role-name").textContent = activeRole;
      document.getElementById("banner-role").textContent = "Peran: " + activeRole;
      showAdmin();
      showToast("Masuk sebagai " + activeRole);
    }

    function logoutAdmin() {
      activeRole = null;
      document.getElementById("btn-open-login").classList.remove("hidden");
      document.getElementById("btn-logout").classList.add("hidden");
      document.getElementById("btn-back-admin").classList.add("hidden");
      showPublic();
      showToast("Keluar dari panel pengurus");
    }

    function showPublic() {
      document.getElementById("public-view").classList.remove("hidden");
      document.getElementById("admin-view").classList.add("hidden");
      safeRenderPublic();
    }

    function showAdmin() {
      if (!activeRole) return openLogin();
      document.getElementById("public-view").classList.add("hidden");
      document.getElementById("admin-view").classList.remove("hidden");
      safeRenderAdmin();
    }

    function switchTab(tab, btn) {
      document.querySelectorAll(".menu-btn").forEach(function (b) { b.classList.remove("active"); });
      btn.classList.add("active");
      ["ringkasan", "jadwal", "struktur", "keuangan", "koneksi"].forEach(function (id) {
        document.getElementById("tab-" + id).classList.toggle("hidden", id !== tab);
      });
      safeRenderAdmin();
    }

    async function addJadwal() {
      const hari = document.getElementById("inp-j-hari").value.trim();
      const waktu = document.getElementById("inp-j-waktu").value.trim() || "09.00 WITA";
      const jenis = document.getElementById("inp-j-jenis").value.trim();
      const lokasi = document.getElementById("inp-j-lokasi").value.trim() || "Gedung Gereja";
      if (!hari || !jenis) return showToast("Isi hari dan jenis ibadah.");
      const item = { hari: hari, waktu: waktu, jenis: jenis, lokasi: lokasi, status: "Menunggu" };
      if (sbClient) {
        const res = await sbClient.from("jadwal_ibadah").insert(item).select().single();
        if (res.error) return showToast("Gagal simpan ke Supabase: " + res.error.message);
        item.id = res.data.id;
      }
      state.jadwal.push(item);
      saveLocalState(); safeRenderAdmin(); safeRenderPublic(); showToast("Jadwal ditambahkan.");
    }

    async function toggleJadwalStatus(i) {
      const next = state.jadwal[i].status === "Terbit" ? "Menunggu" : "Terbit";
      if (sbClient && state.jadwal[i].id) {
        const res = await sbClient.from("jadwal_ibadah").update({ status: next }).eq("id", state.jadwal[i].id);
        if (res.error) return showToast("Gagal ubah status: " + res.error.message);
      }
      state.jadwal[i].status = next;
      saveLocalState(); safeRenderAdmin(); safeRenderPublic();
    }

    async function delJadwal(i) {
      if (sbClient && state.jadwal[i].id) {
        const res = await sbClient.from("jadwal_ibadah").delete().eq("id", state.jadwal[i].id);
        if (res.error) return showToast("Gagal hapus: " + res.error.message);
      }
      state.jadwal.splice(i, 1);
      saveLocalState(); safeRenderAdmin(); safeRenderPublic();
    }

    async function saveProfil() {
      const p = document.getElementById("inp-pastor").value.trim();
      const m = document.getElementById("inp-moto").value.trim();
      if (p) state.pastor.name = p;
      if (m) state.moto = m;
      if (sbClient) {
        const res = await sbClient.from("jemaat_profil").upsert({
          id: "efrata-modisi",
          pendeta_nama: state.pastor.name,
          pendeta_catatan: state.pastor.note,
          moto: state.moto,
          semboyan: state.semboyan,
          updated_at: new Date().toISOString()
        });
        if (res.error) return showToast("Gagal simpan profil: " + res.error.message);
      }
      saveLocalState(); safeRenderPublic(); showToast("Profil disimpan.");
    }

    function saveStruktur() {
      state.kolom.forEach(function (k, i) {
        const pntEl = document.getElementById("k-pnt-" + i);
        const dknEl = document.getElementById("k-dkn-" + i);
        const pnt = pntEl ? pntEl.value.trim() : "";
        const dkn = dknEl ? dknEl.value.trim() : "";
        if (pnt) k.penatua = pnt;
        if (dkn) k.diaken = dkn;
      });
      state.staff.forEach(function (st, i) {
        const jabEl = document.getElementById("st-jab-" + i);
        const namEl = document.getElementById("st-nam-" + i);
        const jab = jabEl ? jabEl.value.trim() : "";
        const nam = namEl ? namEl.value.trim() : "";
        if (jab) st.jabatan = jab;
        if (nam) st.nama = nam;
      });
      saveLocalState();
      safeRenderPublic();
      safeRenderAdmin();
      showToast("Data Kolom 1–6 & Koordinator disimpan.");
    }

    function savePasswords() {
      Object.keys(DEFAULT_PASSWORDS).forEach(function (role) {
        const el = document.getElementById("pw-role-" + role.replace(/\s+/g, "-"));
        const val = el ? el.value.trim() : "";
        if (val) passwords[role] = val;
      });
      localStorage.setItem(PW_KEY, JSON.stringify(passwords));
      showToast("Password pengurus diperbarui.");
    }

    async function addKas() {
      const uraian = document.getElementById("inp-k-uraian").value.trim();
      const tipe = document.getElementById("inp-k-tipe").value;
      const nominal = Number(document.getElementById("inp-k-nominal").value);
      if (!uraian || !nominal) return showToast("Isi uraian dan nominal.");
      const item = { uraian: uraian, tipe: tipe, nominal: nominal };
      if (sbClient) {
        const res = await sbClient.from("kas_jemaat").insert(item).select().single();
        if (res.error) return showToast("Gagal catat kas: " + res.error.message);
        item.id = res.data.id;
      }
      state.kas.push(item);
      saveLocalState(); safeRenderAdmin(); showToast("Kas dicatat.");
    }

    async function delKas(i) {
      if (sbClient && state.kas[i].id) {
        const res = await sbClient.from("kas_jemaat").delete().eq("id", state.kas[i].id);
        if (res.error) return showToast("Gagal hapus kas: " + res.error.message);
      }
      state.kas.splice(i, 1);
      saveLocalState(); safeRenderAdmin();
    }

    function saveSupabaseConfig() {
      const url = document.getElementById("inp-sb-url").value.trim().replace(/\/rest\/v1\/?$/, "").replace(/\/+$/, "");
      const key = document.getElementById("inp-sb-key").value.trim();
      sbConfig = { url: url, key: key };
      localStorage.setItem(SB_CFG_KEY, JSON.stringify(sbConfig));
      syncFromCloud(true);
    }

    function resetDemoData() {
      localStorage.removeItem(STORAGE_KEY);
      state = cloneDefaultData();
      safeRenderPublic();
      safeRenderAdmin();
      showToast("Data lokal dikembalikan ke awal.");
    }

    document.addEventListener("DOMContentLoaded", function () {
      safeRenderPublic();
      syncFromCloud(false);
    });
  </script>
</body>
</html>
