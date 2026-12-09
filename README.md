# pemilossmpn2bandungan
[index.html](https://github.com/user-attachments/files/36099316/index.html)

<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>E-Pemilos OSIS - Sistem Pemungutan Suara Digital</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- jsPDF & AutoTable untuk menghasilkan file PDF asli -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf-autotable/3.8.2/jspdf.plugin.autotable.min.js"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap" rel="stylesheet">
    <style>
        body { font-family: 'Inter', sans-serif; }
        .fade-in { animation: fadeIn 0.25s ease-out; }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(6px); }
            to { opacity: 1; transform: translateY(0); }
        }
        @media print {
            body { background: #ffffff !important; color: #000000 !important; margin: 0 !important; padding: 0 !important; }
            .no-print { display: none !important; }
            #modal-pratinjau-cetak {
                position: static !important; background: #ffffff !important; padding: 0 !important;
                display: block !important; overflow: visible !important;
            }
            #wadah-modal-cetak {
                box-shadow: none !important; border: none !important; max-width: 100% !important;
                width: 100% !important; max-height: none !important; overflow: visible !important;
                margin: 0 !important; padding: 0 !important;
            }
            #konten-pratinjau-cetak { padding: 0 !important; overflow: visible !important; }
            @page { size: A4; margin: 12mm; }
        }
    </style>
</head>
<body class="bg-slate-100 text-slate-800 min-h-screen flex flex-col justify-between">

    <!-- HEADER UTAMA -->
    <header class="no-print bg-gradient-to-r from-blue-950 via-blue-900 to-indigo-900 text-white shadow-md">
        <div class="max-w-6xl mx-auto px-4 py-4 sm:px-6 flex flex-col sm:flex-row items-center justify-between gap-4">
            <div class="flex items-center gap-3.5 text-center sm:text-left">
                <div class="bg-white/10 p-2.5 rounded-2xl border border-white/20">
                    <svg class="w-8 h-8 text-amber-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2m-6 9l2 2 4-4"></path>
                    </svg>
                </div>
                <div>
                    <h1 id="header-sekolah" class="text-lg sm:text-xl font-extrabold tracking-tight uppercase">PEMILOS SMPN 2 BANDUNGAN</h1>
                    <p id="header-subjudul" class="text-xs sm:text-sm text-blue-200">Pemilihan Ketua &amp; Wakil Ketua OSIS Masa Bakti 2026/2027</p>
                </div>
            </div>

            <div class="flex items-center gap-3">
                <div id="cloud-status-badge" class="hidden sm:inline-flex items-center gap-1.5 bg-sky-500/20 border border-sky-400/40 text-sky-200 px-3 py-1.5 rounded-full text-[11px] font-semibold" title="Status Sinkronisasi Server">
                    <span id="cloud-status-dot" class="w-2 h-2 rounded-full bg-amber-400 animate-pulse"></span>
                    <span id="cloud-status-teks">Menghubungkan Server...</span>
                </div>
                <div id="header-status-badge" class="inline-flex items-center gap-2 bg-emerald-500/20 border border-emerald-400/40 text-emerald-200 px-3.5 py-1.5 rounded-full text-xs font-semibold">
                    <span class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span>
                    <span>Sedang Berlangsung</span>
                </div>
                <button type="button" onclick="bukaModalAdmin()" class="bg-white/10 hover:bg-white/20 border border-white/25 text-white text-xs font-semibold px-4 py-2.5 rounded-xl transition flex items-center gap-2 cursor-pointer">
                    <svg class="w-4 h-4 text-amber-300" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 15v2m-6 4h12a2 2 0 002-2v-6a2 2 0 00-2-2H6a2 2 0 00-2 2v6a2 2 0 002 2zm10-10V7a4 4 0 00-8 0v4h8z"></path>
                    </svg>
                    <span>Panel Admin</span>
                </button>
            </div>
        </div>
    </header>

    <!-- KONTEN UTAMA -->
    <main class="no-print flex-grow max-w-6xl w-full mx-auto px-4 py-8 sm:px-6">

        <!-- 1. HALAMAN DEPAN (BERSIH TANPA CONTOH TOKEN) -->
        <section id="view-login" class="fade-in max-w-md mx-auto">
            <div class="bg-white rounded-2xl shadow-md border border-slate-200 p-6 sm:p-8">
                <div class="text-center mb-6">
                    <div class="w-14 h-14 bg-blue-50 text-blue-700 rounded-2xl flex items-center justify-center mx-auto mb-3 border border-blue-100">
                        <svg class="w-7 h-7" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 7a2 2 0 012 2m4 0a6 6 0 01-7.743 5.743L11 17H9v2H7v2H4a1 1 0 01-1-1v-2.586a1 1 0 01.293-.707l5.964-5.964A6 6 0 1121 9z"></path>
                        </svg>
                    </div>
                    <h2 class="text-xl font-extrabold text-slate-900">Bilik Suara Digital</h2>
                    <p class="text-sm text-slate-500 mt-1">Masukkan kode token pada kartu pemilih Anda untuk memberikan suara.</p>
                </div>

                <div class="mb-5 bg-slate-50 border border-slate-200 rounded-xl p-3.5 text-center">
                    <p class="text-xs text-slate-500">
                        Status Pemungutan Suara:
                        <strong id="login-status-teks" class="text-emerald-600 uppercase ml-1">SEDANG BERLANGSUNG</strong>
                    </p>
                    <div id="wrap-btn-hasil-publik" class="hidden mt-3 pt-3 border-t border-slate-200">
                        <button type="button" onclick="tampilkanHasilPublik()" class="w-full bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold py-2.5 px-4 rounded-xl shadow-sm transition cursor-pointer">
                            Lihat Hasil Resmi Pemilos
                        </button>
                    </div>
                </div>

                <form id="form-token-pemilih" onsubmit="event.preventDefault(); verifikasiToken();" class="space-y-4">
                    <div>
                        <label for="input-token" class="block text-xs font-semibold uppercase tracking-wider text-slate-500 mb-1.5">Kode Token Pemilih</label>
                        <input type="text" id="input-token" autocomplete="off" spellcheck="false" placeholder="MASUKKAN TOKEN"
                            class="w-full px-4 py-3.5 text-center text-lg font-extrabold tracking-widest uppercase border-2 border-slate-300 rounded-xl focus:outline-none focus:border-blue-600 focus:ring-4 focus:ring-blue-600/10 transition">
                    </div>

                    <div id="box-error-login" class="hidden bg-red-50 border border-red-200 text-red-700 text-xs font-medium px-4 py-3 rounded-xl flex items-center gap-2">
                        <span id="teks-error-login"></span>
                    </div>

                    <button type="submit" id="btn-masuk-bilik"
                        class="w-full bg-blue-600 hover:bg-blue-700 active:scale-[0.99] text-white font-bold py-3.5 px-6 rounded-xl shadow-sm transition flex items-center justify-center gap-2 cursor-pointer">
                        <span>Masuk ke Bilik Suara</span>
                        <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 7l5 5m0 0l-5 5m5-5H6"></path>
                        </svg>
                    </button>
                </form>

                <!-- Tombol Setup Server Mandiri (Muncul jika di-hosting eksternal seperti Netlify tanpa config bawaan) -->
                <div id="wrap-setup-server-eksternal" class="hidden mt-5 pt-4 border-t border-slate-200 text-center">
                    <p class="text-[11px] text-amber-700 bg-amber-50 border border-amber-200 rounded-xl p-2.5 mb-2.5">
                        Mode Hosting Eksternal: Hubungkan konfigurasi server agar suara dari seluruh HP siswa tersinkronisasi otomatis.
                    </p>
                    <button type="button" onclick="bukaModalConfigServer()" class="text-xs font-bold text-blue-700 hover:underline cursor-pointer">
                        Hubungkan Server Cloud Sekarang &rarr;
                    </button>
                </div>
            </div>
        </section>

        <!-- 2. BILIK SUARA -->
        <section id="view-bilik" class="hidden fade-in space-y-6">
            <div class="bg-white rounded-2xl shadow-sm border border-slate-200 p-5 sm:p-6 flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                <div>
                    <h2 class="text-lg sm:text-xl font-extrabold text-slate-900">Bilik Suara Digital</h2>
                    <div class="flex items-center gap-2 mt-1">
                        <span class="text-xs text-slate-500">Kategori Pemilih:</span>
                        <span id="label-kategori-aktif" class="bg-blue-50 text-blue-800 border border-blue-200 text-xs font-bold px-3 py-1 rounded-lg">Siswa</span>
                    </div>
                </div>
                <button type="button" onclick="batalPilih()" class="bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs font-bold px-4 py-2.5 rounded-xl transition cursor-pointer">
                    Batal &amp; Keluar
                </button>
            </div>

            <div id="grid-kandidat-bilik" class="grid grid-cols-1 md:grid-cols-3 gap-6"></div>
        </section>

        <!-- 3. HALAMAN TERIMA KASIH -->
        <section id="view-thanks" class="hidden fade-in max-w-md mx-auto">
            <div class="bg-white rounded-2xl shadow-md border border-slate-200 p-8 text-center space-y-4">
                <div class="w-16 h-16 bg-emerald-50 text-emerald-600 rounded-full flex items-center justify-center mx-auto border border-emerald-200">
                    <svg class="w-9 h-9" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M5 13l4 4L19 7"></path>
                    </svg>
                </div>
                <h2 class="text-xl font-extrabold text-slate-900">Suara Anda Telah Tercatat!</h2>
                <p class="text-sm text-slate-600 leading-relaxed">
                    Terima kasih telah menggunakan hak pilih Anda dalam Pemilihan Ketua &amp; Wakil Ketua OSIS. Token Anda otomatis dinonaktifkan oleh server.
                </p>
                <div class="pt-3">
                    <button type="button" onclick="kembaliKeDepan()" class="w-full bg-blue-600 hover:bg-blue-700 text-white font-bold py-3 px-6 rounded-xl shadow-sm transition cursor-pointer">
                        Selesai &amp; Kembali ke Halaman Depan
                    </button>
                </div>
            </div>
        </section>

        <!-- 4. HASIL PUBLIK -->
        <section id="view-hasil-publik" class="hidden fade-in space-y-6">
            <div class="bg-white rounded-2xl shadow-sm border border-slate-200 p-5 sm:p-6 flex items-center justify-between">
                <div>
                    <h2 class="text-lg sm:text-xl font-extrabold text-slate-900">Hasil Resmi Rekapitulasi Suara</h2>
                    <p class="text-xs text-slate-500 mt-0.5">Perolehan suara sah yang telah masuk ke server pusat.</p>
                </div>
                <button type="button" onclick="kembaliKeDepan()" class="bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs font-bold px-4 py-2.5 rounded-xl transition cursor-pointer">
                    Kembali
                </button>
            </div>
            <div id="konten-hasil-publik" class="space-y-6"></div>
        </section>

        <!-- 5. PANEL ADMIN / PANITIA -->
        <section id="view-admin" class="hidden fade-in space-y-6">
            <div class="bg-white rounded-2xl shadow-sm border border-slate-200 p-5 sm:p-6 flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                <div>
                    <span class="bg-amber-100 text-amber-800 text-[10px] font-extrabold px-2.5 py-0.5 rounded uppercase">Dashboard Panitia</span>
                    <h2 class="text-lg sm:text-xl font-extrabold text-slate-900 mt-1">Panel Kontrol Pemilos OSIS</h2>
                </div>
                <button type="button" onclick="keluarAdmin()" class="bg-red-50 hover:bg-red-100 text-red-700 border border-red-200 text-xs font-bold px-4 py-2.5 rounded-xl transition cursor-pointer">
                    Keluar dari Admin
                </button>
            </div>

            <!-- Navigasi Tab Admin -->
            <div class="bg-white p-2 rounded-2xl shadow-sm border border-slate-200 flex flex-wrap gap-2">
                <button type="button" id="tab-btn-1" onclick="pilihTabAdmin(1)" class="flex-1 min-w-[180px] py-3 px-4 rounded-xl text-xs sm:text-sm font-bold transition flex items-center justify-center gap-2 bg-blue-600 text-white shadow-sm cursor-pointer">
                    <span>1. Paslon, Identitas &amp; Backup</span>
                </button>
                <button type="button" id="tab-btn-2" onclick="pilihTabAdmin(2)" class="flex-1 min-w-[180px] py-3 px-4 rounded-xl text-xs sm:text-sm font-bold transition flex items-center justify-center gap-2 text-slate-600 hover:bg-slate-100 cursor-pointer">
                    <span id="label-tab-token">2. Manajemen Token (285 Pemilih)</span>
                </button>
                <button type="button" id="tab-btn-3" onclick="pilihTabAdmin(3)" class="flex-1 min-w-[180px] py-3 px-4 rounded-xl text-xs sm:text-sm font-bold transition flex items-center justify-center gap-2 text-slate-600 hover:bg-slate-100 cursor-pointer">
                    <span>3. Hasil Rekap &amp; Ekspor Dokumen</span>
                </button>
            </div>

            <!-- TAB 1: EDIT PASLON, IDENTITAS, SANDI & BACKUP -->
            <div id="admin-tab-1" class="space-y-6">
                <div class="bg-white rounded-2xl shadow-sm border border-slate-200 p-6 space-y-5">
                    <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 border-b border-slate-100 pb-3">
                        <div>
                            <h3 class="text-base font-extrabold text-slate-900">Data 3 Pasangan Calon</h3>
                            <p class="text-xs text-slate-500">Perubahan foto dan profil langsung tersinkronisasi ke seluruh bilik suara.</p>
                        </div>
                        <button type="button" onclick="simpanSemuaPaslon()" class="bg-blue-600 hover:bg-blue-700 text-white text-xs font-bold px-5 py-2.5 rounded-xl shadow-sm transition cursor-pointer">
                            Simpan Data Paslon
                        </button>
                    </div>
                    <div id="form-edit-paslon-grid" class="grid grid-cols-1 md:grid-cols-3 gap-5"></div>
                </div>

                <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                    <!-- Identitas Sekolah & Kop -->
                    <div class="bg-white rounded-2xl shadow-sm border border-slate-200 p-6 space-y-4">
                        <h3 class="text-base font-extrabold text-slate-900 border-b border-slate-100 pb-3">Identitas Sekolah &amp; Kop Berita Acara</h3>
                        <div>
                            <label class="block text-xs font-semibold text-slate-600 mb-1">Nama Sekolah / Judul Utama</label>
                            <input type="text" id="set-sekolah" class="w-full px-3.5 py-2.5 border border-slate-300 rounded-xl text-sm font-semibold focus:border-blue-600 focus:outline-none">
                        </div>
                        <div>
                            <label class="block text-xs font-semibold text-slate-600 mb-1">Tahun Pelajaran / Masa Bakti</label>
                            <input type="text" id="set-tahun" placeholder="2026/2027" class="w-full px-3.5 py-2.5 border border-slate-300 rounded-xl text-sm font-semibold focus:border-blue-600 focus:outline-none">
                        </div>
                        <div>
                            <label class="block text-xs font-semibold text-slate-600 mb-1">Nama Pembina OSIS (Penandatangan)</label>
                            <input type="text" id="set-pembina" class="w-full px-3.5 py-2.5 border border-slate-300 rounded-xl text-sm focus:border-blue-600 focus:outline-none">
                        </div>
                        <div>
                            <label class="block text-xs font-semibold text-slate-600 mb-1">NIP Pembina OSIS</label>
                            <input type="text" id="set-nip" class="w-full px-3.5 py-2.5 border border-slate-300 rounded-xl text-sm focus:border-blue-600 focus:outline-none">
                        </div>
                        <div>
                            <label class="block text-xs font-semibold text-slate-600 mb-1">Nama Ketua Panitia Pemilos</label>
                            <input type="text" id="set-ketua-panitia" class="w-full px-3.5 py-2.5 border border-slate-300 rounded-xl text-sm focus:border-blue-600 focus:outline-none">
                        </div>
                        <button type="button" onclick="simpanIdentitas()" class="w-full bg-blue-600 hover:bg-blue-700 text-white text-xs font-bold py-3 rounded-xl shadow-sm transition cursor-pointer">
                            Simpan Identitas Sekolah
                        </button>
                    </div>

                    <!-- Ubah Sandi Admin -->
                    <div class="bg-white rounded-2xl shadow-sm border border-slate-200 p-6 space-y-4">
                        <h3 class="text-base font-extrabold text-slate-900 border-b border-slate-100 pb-3">Keamanan &amp; Ubah Kata Sandi Admin</h3>
                        <div>
                            <label class="block text-xs font-semibold text-slate-600 mb-1">Kata Sandi Lama</label>
                            <input type="password" id="pass-lama" placeholder="Masukkan sandi saat ini" class="w-full px-3.5 py-2.5 border border-slate-300 rounded-xl text-sm focus:border-blue-600 focus:outline-none">
                        </div>
                        <div>
                            <label class="block text-xs font-semibold text-slate-600 mb-1">Kata Sandi Baru</label>
                            <input type="password" id="pass-baru" placeholder="Minimal 4 karakter" class="w-full px-3.5 py-2.5 border border-slate-300 rounded-xl text-sm focus:border-blue-600 focus:outline-none">
                        </div>
                        <div>
                            <label class="block text-xs font-semibold text-slate-600 mb-1">Konfirmasi Kata Sandi Baru</label>
                            <input type="password" id="pass-konfirm" placeholder="Ulangi kata sandi baru" class="w-full px-3.5 py-2.5 border border-slate-300 rounded-xl text-sm focus:border-blue-600 focus:outline-none">
                        </div>
                        <p id="msg-ubah-sandi" class="hidden text-xs font-bold"></p>
                        <button type="button" onclick="ubahKataSandiAdmin()" class="w-full bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold py-3 rounded-xl shadow-sm transition cursor-pointer">
                            Perbarui Kata Sandi Admin
                        </button>
                    </div>
                </div>

                <!-- Panel Backup & Restore Data -->
                <div class="bg-white rounded-2xl shadow-sm border border-slate-200 p-6 flex flex-col lg:flex-row lg:items-center justify-between gap-4">
                    <div class="space-y-1">
                        <div class="flex items-center gap-2">
                            <span class="bg-indigo-100 text-indigo-800 text-[10px] font-extrabold px-2 py-0.5 rounded uppercase">Pindah Perangkat &amp; Cloud</span>
                            <h3 class="text-base font-extrabold text-slate-900">Backup, Restore &amp; Pengaturan Server Online</h3>
                        </div>
                        <p class="text-xs text-slate-500 max-w-2xl">
                            Unduh cadangan data ke file (.json), pulihkan data ke server online, atau atur kunci koneksi server untuk deployment mandiri di Netlify.
                        </p>
                    </div>
                    <div class="flex flex-wrap items-center gap-2.5 shrink-0">
                        <button type="button" onclick="bukaModalConfigServer()" class="bg-sky-600 hover:bg-sky-700 text-white text-xs font-bold px-4 py-2.5 rounded-xl shadow-sm transition flex items-center gap-1.5 cursor-pointer">
                            <span>Pengaturan Server Online</span>
                        </button>
                        <button type="button" onclick="eksporBackupJSON()" class="bg-indigo-600 hover:bg-indigo-700 text-white text-xs font-bold px-4 py-2.5 rounded-xl shadow-sm transition flex items-center gap-1.5 cursor-pointer">
                            <span>Unduh Backup (.json)</span>
                        </button>
                        <label class="bg-slate-800 hover:bg-slate-900 text-white text-xs font-bold px-4 py-2.5 rounded-xl shadow-sm transition flex items-center gap-1.5 cursor-pointer">
                            <span>Pulihkan (.json)</span>
                            <input type="file" id="input-restore-json" accept=".json,application/json" onchange="prosesRestoreJSON(event)" class="hidden">
                        </label>
                    </div>
                </div>
            </div>

            <!-- TAB 2: MANAJEMEN TOKEN -->
            <div id="admin-tab-2" class="hidden space-y-6">
                <!-- Pengaturan Kuota DPT Siswa & Guru/Karyawan -->
                <div class="bg-white rounded-2xl shadow-sm border border-slate-200 p-6 space-y-4">
                    <div class="flex flex-wrap items-center justify-between gap-2 border-b border-slate-100 pb-3">
                        <div>
                            <h3 class="text-base font-extrabold text-slate-900">Pengaturan Jumlah Token Pemilih (DPT)</h3>
                            <p class="text-xs text-slate-500">Sesuaikan jumlah kuota token Siswa serta Guru &amp; Karyawan secara dinamis.</p>
                        </div>
                        <div class="flex flex-wrap gap-2 text-xs font-bold">
                            <span id="badge-dpt-total" class="bg-slate-100 text-slate-800 px-3 py-1 rounded-lg">Total: 285 Pemilih</span>
                            <span id="badge-dpt-siswa" class="bg-blue-50 text-blue-800 px-3 py-1 rounded-lg">Siswa: 260</span>
                            <span id="badge-dpt-guru" class="bg-purple-50 text-purple-800 px-3 py-1 rounded-lg">Guru &amp; Karyawan: 25</span>
                        </div>
                    </div>
                    <div class="grid grid-cols-1 sm:grid-cols-3 gap-4 items-end">
                        <div>
                            <label class="block text-xs font-semibold text-slate-600 mb-1">Jumlah Token Siswa (Prefix SW-)</label>
                            <input type="number" id="input-jml-siswa" min="0" max="2000" value="260" class="w-full px-3.5 py-2.5 border border-slate-300 rounded-xl text-sm font-bold focus:border-blue-600 focus:outline-none">
                        </div>
                        <div>
                            <label class="block text-xs font-semibold text-slate-600 mb-1">Jumlah Guru &amp; Karyawan (Prefix GK-)</label>
                            <input type="number" id="input-jml-guru" min="0" max="500" value="25" class="w-full px-3.5 py-2.5 border border-slate-300 rounded-xl text-sm font-bold focus:border-blue-600 focus:outline-none">
                        </div>
                        <button type="button" onclick="konfirmasiGenerateUlangToken()" class="bg-blue-600 hover:bg-blue-700 text-white text-xs font-bold py-3 px-4 rounded-xl shadow-sm transition cursor-pointer">
                            Terapkan &amp; Generate Token Baru
                        </button>
                    </div>
                </div>

                <!-- Filter, Ekspor & Tabel Token -->
                <div class="bg-white rounded-2xl shadow-sm border border-slate-200 p-6 space-y-4">
                    <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-3 bg-slate-50 p-4 rounded-xl border border-slate-200">
                        <div class="flex flex-wrap items-center gap-2.5">
                            <select id="filter-kategori-token" onchange="renderTabelToken()" class="px-3 py-2 bg-white border border-slate-300 rounded-xl text-xs font-bold focus:border-blue-600 focus:outline-none">
                                <option value="SEMUA">Semua Token (285)</option>
                                <option value="SISWA">Khusus Siswa (260)</option>
                                <option value="GURU">Guru &amp; Karyawan (25)</option>
                            </select>
                            <input type="text" id="cari-kode-token" onkeyup="renderTabelToken()" placeholder="Cari kode token..." class="px-3 py-2 bg-white border border-slate-300 rounded-xl text-xs uppercase focus:border-blue-600 focus:outline-none">
                            <button type="button" onclick="bukaModalTambahToken()" class="bg-slate-800 hover:bg-slate-900 text-white text-xs font-bold px-3.5 py-2 rounded-xl transition cursor-pointer">
                                + Tambah Token
                            </button>
                        </div>
                        <div class="flex flex-wrap items-center gap-2">
                            <button type="button" onclick="bukaPratinjauCetakToken()" class="bg-slate-200 hover:bg-slate-300 text-slate-800 text-xs font-bold px-3 py-2 rounded-xl transition cursor-pointer">
                                Pratinjau Kartu
                            </button>
                            <button type="button" onclick="eksporTokenPDF()" class="bg-red-600 hover:bg-red-700 text-white text-xs font-bold px-3 py-2 rounded-xl transition cursor-pointer">
                                Unduh PDF
                            </button>
                            <button type="button" onclick="eksporTokenWord()" class="bg-blue-700 hover:bg-blue-800 text-white text-xs font-bold px-3 py-2 rounded-xl transition cursor-pointer">
                                Unduh Word (.doc)
                            </button>
                            <button type="button" onclick="eksporTokenExcel()" class="bg-emerald-700 hover:bg-emerald-800 text-white text-xs font-bold px-3 py-2 rounded-xl transition cursor-pointer">
                                Unduh Excel (.xls)
                            </button>
                        </div>
                    </div>

                    <p id="info-ringkasan-token" class="text-xs font-semibold text-slate-500">Memuat daftar token...</p>

                    <div class="max-h-96 overflow-y-auto border border-slate-200 rounded-xl">
                        <table class="w-full text-left border-collapse text-xs">
                            <thead class="bg-slate-100 sticky top-0 text-slate-700 uppercase font-bold">
                                <tr>
                                    <th class="py-3 px-4 border-b border-slate-200 w-14">No</th>
                                    <th class="py-3 px-4 border-b border-slate-200">Kode Token</th>
                                    <th class="py-3 px-4 border-b border-slate-200">Kategori Pemilih</th>
                                    <th class="py-3 px-4 border-b border-slate-200">Status</th>
                                    <th class="py-3 px-4 border-b border-slate-200 text-right">Aksi</th>
                                </tr>
                            </thead>
                            <tbody id="tbody-token" class="divide-y divide-slate-100"></tbody>
                        </table>
                    </div>
                </div>
            </div>

            <!-- TAB 3: HASIL REKAP & BERITA ACARA -->
            <div id="admin-tab-3" class="hidden space-y-6">
                <div class="bg-blue-50 border border-blue-200 rounded-2xl p-5 flex flex-col lg:flex-row lg:items-center justify-between gap-4">
                    <div>
                        <div class="text-xs font-bold text-slate-700">
                            Status Publikasi Hasil: <span id="admin-status-publikasi" class="text-red-600 uppercase ml-1">TERKUNCI (Pencoblosan Berlangsung)</span>
                        </div>
                        <p class="text-xs text-slate-500 mt-1">Buka hasil resmi untuk publik setelah seluruh proses pemungutan suara selesai.</p>
                    </div>
                    <div class="flex flex-wrap items-center gap-2">
                        <button type="button" id="btn-toggle-publikasi" onclick="toggleStatusPemilu()" class="bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold px-4 py-2.5 rounded-xl shadow-sm transition cursor-pointer">
                            Selesaikan &amp; Buka Hasil Publik
                        </button>
                        <button type="button" onclick="bukaPratinjauBeritaAcara()" class="bg-slate-800 hover:bg-slate-900 text-white text-xs font-bold px-3.5 py-2.5 rounded-xl transition cursor-pointer">
                            Pratinjau Berita Acara
                        </button>
                        <button type="button" onclick="eksporBeritaAcaraPDF()" class="bg-red-600 hover:bg-red-700 text-white text-xs font-bold px-3.5 py-2.5 rounded-xl transition cursor-pointer">
                            PDF
                        </button>
                        <button type="button" onclick="eksporBeritaAcaraWord()" class="bg-blue-700 hover:bg-blue-800 text-white text-xs font-bold px-3.5 py-2.5 rounded-xl transition cursor-pointer">
                            Word (.doc)
                        </button>
                        <button type="button" onclick="eksporBeritaAcaraExcel()" class="bg-emerald-700 hover:bg-emerald-800 text-white text-xs font-bold px-3.5 py-2.5 rounded-xl transition cursor-pointer">
                            Excel (.xls)
                        </button>
                    </div>
                </div>

                <div id="konten-hasil-admin" class="space-y-6"></div>

                <div class="bg-red-50 border border-red-200 rounded-2xl p-5 flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                    <div>
                        <h4 class="text-sm font-extrabold text-red-900">Reset Pemungutan Suara</h4>
                        <p class="text-xs text-red-700 mt-0.5">Mengembalikan seluruh perolehan suara menjadi 0 dan mereset status semua token menjadi belum dipakai.</p>
                    </div>
                    <button type="button" onclick="bukaModalKonfirmasi('Reset Seluruh Suara & Token', 'PERINGATAN: Semua perolehan suara akan menjadi 0 dan semua token direset menjadi belum dipakai. Lanjutkan?', eksekusiResetSemua)" class="bg-red-600 hover:bg-red-700 text-white text-xs font-bold px-4 py-2.5 rounded-xl shadow-sm transition shrink-0 cursor-pointer">
                        Reset Semua Suara
                    </button>
                </div>
            </div>
        </section>

    </main>

    <!-- FOOTER -->
    <footer class="no-print bg-white border-t border-slate-200 mt-10">
        <div class="max-w-6xl mx-auto px-4 py-4 sm:px-6 flex flex-col sm:flex-row items-center justify-between gap-2 text-xs text-slate-500">
            <span>Sistem Pemilihan Ketua &amp; Wakil Ketua OSIS (E-Pemilos)</span>
            <span>Jujur &bull; Adil &bull; Langsung &bull; Rahasia</span>
        </div>
    </footer>

    <!-- MODAL LOGIN ADMIN -->
    <div id="modal-login-admin" class="no-print hidden fixed inset-0 bg-slate-900/60 backdrop-blur-sm z-50 flex items-center justify-center p-4">
        <div class="bg-white rounded-2xl max-w-sm w-full p-6 shadow-xl fade-in">
            <h3 class="text-lg font-extrabold text-slate-900">Akses Panitia Kesiswaan</h3>
            <p class="text-xs text-slate-500 mt-1">Masukkan kata sandi panel admin untuk mengelola pemilihan.</p>
            <form onsubmit="event.preventDefault(); verifikasiAdmin();" class="mt-4 space-y-3">
                <input type="password" id="input-pass-admin" placeholder="Masukkan kata sandi" class="w-full px-4 py-3 border border-slate-300 rounded-xl text-sm focus:border-blue-600 focus:outline-none">
                <p id="error-login-admin" class="hidden text-xs font-semibold text-red-600">Kata sandi admin tidak sesuai!</p>
                <div class="flex justify-end gap-2 pt-2">
                    <button type="button" onclick="tutupModal('modal-login-admin')" class="bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs font-bold px-4 py-2.5 rounded-xl transition cursor-pointer">
                        Batal
                    </button>
                    <button type="submit" class="bg-blue-600 hover:bg-blue-700 text-white text-xs font-bold px-5 py-2.5 rounded-xl transition cursor-pointer">
                        Masuk
                    </button>
                </div>
            </form>
        </div>
    </div>

    <!-- MODAL TAMBAH TOKEN MANUAL -->
    <div id="modal-tambah-token" class="no-print hidden fixed inset-0 bg-slate-900/60 backdrop-blur-sm z-50 flex items-center justify-center p-4">
        <div class="bg-white rounded-2xl max-w-sm w-full p-6 shadow-xl fade-in space-y-4">
            <h3 class="text-lg font-extrabold text-slate-900">Tambah Token Pemilih Baru</h3>
            <div>
                <label class="block text-xs font-semibold text-slate-600 mb-1">Kategori Pemilih</label>
                <select id="select-kategori-baru" class="w-full px-3.5 py-2.5 border border-slate-300 rounded-xl text-sm font-semibold focus:border-blue-600 focus:outline-none">
                    <option value="SISWA">Siswa (Prefix SW-)</option>
                    <option value="GURU">Guru / Karyawan (Prefix GK-)</option>
                </select>
            </div>
            <div>
                <label class="block text-xs font-semibold text-slate-600 mb-1">Jumlah Token Tambahan (1 - 100)</label>
                <input type="number" id="jumlah-token-baru" min="1" max="100" value="1" class="w-full px-3.5 py-2.5 border border-slate-300 rounded-xl text-sm font-bold focus:border-blue-600 focus:outline-none">
            </div>
            <div class="flex justify-end gap-2 pt-2">
                <button type="button" onclick="tutupModal('modal-tambah-token')" class="bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs font-bold px-4 py-2.5 rounded-xl transition cursor-pointer">
                    Batal
                </button>
                <button type="button" onclick="eksekusiTambahToken()" class="bg-blue-600 hover:bg-blue-700 text-white text-xs font-bold px-5 py-2.5 rounded-xl transition cursor-pointer">
                    Tambahkan
                </button>
            </div>
        </div>
    </div>

    <!-- MODAL KONFIRMASI UMUM -->
    <div id="modal-konfirmasi" class="no-print hidden fixed inset-0 bg-slate-900/60 backdrop-blur-sm z-50 flex items-center justify-center p-4">
        <div class="bg-white rounded-2xl max-w-sm w-full p-6 shadow-xl fade-in space-y-4">
            <h3 id="modal-konf-judul" class="text-lg font-extrabold text-slate-900">Konfirmasi</h3>
            <p id="modal-konf-pesan" class="text-xs text-slate-600 leading-relaxed"></p>
            <div class="flex justify-end gap-2 pt-2">
                <button type="button" onclick="tutupModal('modal-konfirmasi')" class="bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs font-bold px-4 py-2.5 rounded-xl transition cursor-pointer">
                    Batal
                </button>
                <button type="button" id="modal-konf-ya" class="bg-blue-600 hover:bg-blue-700 text-white text-xs font-bold px-5 py-2.5 rounded-xl transition cursor-pointer">
                    Ya, Lanjutkan
                </button>
            </div>
        </div>
    </div>

    <!-- MODAL PRATINJAU CETAK DOKUMEN -->
    <div id="modal-pratinjau-cetak" class="hidden fixed inset-0 bg-slate-900/70 backdrop-blur-sm z-50 flex items-center justify-center p-4">
        <div id="wadah-modal-cetak" class="bg-white rounded-2xl max-w-4xl w-full max-h-[90vh] flex flex-col shadow-2xl overflow-hidden">
            <div class="no-print px-6 py-4 bg-slate-100 border-b border-slate-200 flex flex-wrap items-center justify-between gap-2">
                <h3 id="judul-modal-cetak" class="text-sm font-extrabold text-slate-900">Pratinjau Dokumen</h3>
                <div class="flex flex-wrap items-center gap-2">
                    <button type="button" onclick="unduhDariPratinjauPDF()" class="bg-red-600 hover:bg-red-700 text-white text-xs font-bold px-3 py-2 rounded-xl transition cursor-pointer">
                        Unduh PDF
                    </button>
                    <button type="button" onclick="unduhDariPratinjauWord()" class="bg-blue-700 hover:bg-blue-800 text-white text-xs font-bold px-3 py-2 rounded-xl transition cursor-pointer">
                        Unduh Word (.doc)
                    </button>
                    <button type="button" onclick="unduhDariPratinjauExcel()" class="bg-emerald-700 hover:bg-emerald-800 text-white text-xs font-bold px-3 py-2 rounded-xl transition cursor-pointer">
                        Unduh Excel (.xls)
                    </button>
                    <button type="button" onclick="tutupModal('modal-pratinjau-cetak')" class="bg-slate-300 hover:bg-slate-400 text-slate-800 text-xs font-bold px-3 py-2 rounded-xl transition cursor-pointer">
                        Tutup
                    </button>
                </div>
            </div>
            <div id="konten-pratinjau-cetak" class="p-6 overflow-y-auto bg-white text-slate-900"></div>
        </div>
    </div>

    <!-- MODAL KONFIGURASI SERVER CLOUD (UNTUK NETLIFY / HOSTING MANDIRI) -->
    <div id="modal-config-server" class="no-print hidden fixed inset-0 bg-slate-900/60 backdrop-blur-sm z-50 flex items-center justify-center p-4">
        <div class="bg-white rounded-2xl max-w-lg w-full p-6 shadow-xl fade-in">
            <div class="flex items-center justify-between border-b border-slate-100 pb-3">
                <h3 class="text-lg font-extrabold text-slate-900">Konfigurasi Server Database Online</h3>
                <span id="badge-status-koneksi-modal" class="text-[11px] font-bold px-2.5 py-1 rounded-full bg-slate-100 text-slate-700">Mengecek...</span>
            </div>
            <p class="text-xs text-slate-600 mt-3 leading-relaxed">
                Aplikasi ini otomatis terhubung saat dijalankan di pratinjau. Jika Anda mengunggah file ini ke <strong>Netlify</strong> agar diakses ratusan HP siswa serentak, tempelkan objek konfigurasi proyek Firebase gratis Anda di bawah ini:
            </p>
            <div class="mt-3">
                <label class="block text-xs font-bold text-slate-700 mb-1">Tempel Konfigurasi JSON (apiKey, authDomain, projectId, dll.):</label>
                <textarea id="input-firebase-config-json" rows="6" placeholder='{"apiKey": "AIzaSy...", "authDomain": "pemilos-smpn2.firebaseapp.com", "projectId": "pemilos-smpn2", "storageBucket": "...", "messagingSenderId": "...", "appId": "..."}'
                    class="w-full px-3 py-2 border border-slate-300 rounded-xl text-xs font-mono bg-slate-50 focus:border-blue-600 focus:outline-none"></textarea>
                <p id="error-config-server" class="hidden text-xs text-red-600 font-semibold mt-1.5"></p>
            </div>
            <div class="mt-5 flex justify-end gap-2.5">
                <button type="button" onclick="tutupModal('modal-config-server')" class="bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs font-bold px-4 py-2.5 rounded-xl transition cursor-pointer">
                    Tutup
                </button>
                <button type="button" onclick="simpanKonfigurasiServerManual()" class="bg-blue-600 hover:bg-blue-700 text-white text-xs font-bold px-5 py-2.5 rounded-xl transition cursor-pointer">
                    Simpan &amp; Hubungkan Server
                </button>
            </div>
        </div>
    </div>

    <!-- TOAST NOTIFIKASI -->
    <div id="toast-box" class="no-print hidden fixed bottom-5 right-5 bg-slate-900 text-white text-xs font-semibold px-4 py-3 rounded-xl shadow-lg z-50 fade-in">
        Berhasil!
    </div>

    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getAuth, signInAnonymously, signInWithCustomToken } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
        import {
            getFirestore, doc, getDoc, setDoc, updateDoc, onSnapshot,
            collection, runTransaction, writeBatch, getDocs
        } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

        const DEFAULT_PASLON = [
            {
                no: 1,
                nama: "Ahmad Fauzan & Budi Santoso",
                visi: "Mewujudkan OSIS yang kreatif, inovatif, religius, dan berprestasi.",
                misi: "1. Mengaktifkan seluruh kegiatan ekstrakurikuler.\n2. Mengadakan pentas seni dan pekan olahraga antar kelas.\n3. Menjalin komunikasi terbuka antara siswa dan sekolah.",
                foto: "data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='240' height='240' viewBox='0 0 240 240'><rect width='240' height='240' fill='%23dbeafe'/><circle cx='85' cy='95' r='30' fill='%231e3a8a'/><path d='M35 190c0-30 22-48 50-48s50 18 50 48H35z' fill='%231e3a8a'/><circle cx='158' cy='102' r='26' fill='%232563eb'/><path d='M115 190c0-26 19-42 43-42s43 16 43 42h-86z' fill='%232563eb'/></svg>"
            },
            {
                no: 2,
                nama: "Citra Lestari & Dewi Anggraini",
                visi: "Menjadikan sekolah unggul dalam karakter, peduli lingkungan, dan literasi.",
                misi: "1. Gerakan sekolah bersih dan bebas sampah plastik.\n2. Membentuk klub belajar dan bimbingan olimpiade siswa.\n3. Mengoptimalkan mading dan media sosial sekolah.",
                foto: "data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='240' height='240' viewBox='0 0 240 240'><rect width='240' height='240' fill='%23dcfce7'/><circle cx='85' cy='95' r='30' fill='%23166534'/><path d='M35 190c0-30 22-48 50-48s50 18 50 48H35z' fill='%23166534'/><circle cx='158' cy='102' r='26' fill='%2316a34a'/><path d='M115 190c0-26 19-42 43-42s43 16 43 42h-86z' fill='%2316a34a'/></svg>"
            },
            {
                no: 3,
                nama: "Eko Prasetyo & Fajar Nugroho",
                visi: "Membangun solidaritas siswa yang kuat, disiplin, dan berjiwa kepemimpinan.",
                misi: "1. Meningkatkan budaya disiplin dan ketertiban siswa.\n2. Menyelenggarakan pelatihan kepemimpinan dasar.\n3. Menggalang program bakti sosial rutin.",
                foto: "data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='240' height='240' viewBox='0 0 240 240'><rect width='240' height='240' fill='%23fef3c7'/><circle cx='85' cy='95' r='30' fill='%2392400e'/><path d='M35 190c0-30 22-48 50-48s50 18 50 48H35z' fill='%2392400e'/><circle cx='158' cy='102' r='26' fill='%23d97706'/><path d='M115 190c0-26 19-42 43-42s43 16 43 42h-86z' fill='%23d97706'/></svg>"
            }
        ];

        function generateTokensByCount(jmlSiswa, jmlGuru) {
            const list = [];
            const chars = "ABCDEFGHJKLMNPQRSTUVWXYZ23456789";
            const usedCodes = new Set();

            function makeUniqueCode(prefix) {
                let code = "";
                do {
                    let rand = "";
                    for (let i = 0; i < 4; i++) rand += chars.charAt(Math.floor(Math.random() * chars.length));
                    code = prefix + rand;
                } while (usedCodes.has(code));
                usedCodes.add(code);
                return code;
            }

            for (let i = 1; i <= jmlSiswa; i++) list.push({ kode: makeUniqueCode("SW-"), kategori: "SISWA", terpakai: false });
            for (let i = 1; i <= jmlGuru; i++) list.push({ kode: makeUniqueCode("GK-"), kategori: "GURU", terpakai: false });
            return list;
        }

        function generateInitialTokens() {
            return generateTokensByCount(260, 25);
        }

        // STATE APLIKASI (DISINKRONISASI REAL-TIME DENGAN CLOUD)
        let dataPaslon = JSON.parse(JSON.stringify(DEFAULT_PASLON));
        let dataToken = [];
        let dataSuara = { 1: 0, 2: 0, 3: 0 };
        let adminPass = "ADMINOSIS";
        let pemiluSelesai = false;
        let identitas = {
            sekolah: "PEMILOS SMPN 2 BANDUNGAN",
            tahun: "2026/2027",
            pembina: "Drs. H. Sutrisno, M.Pd.",
            nip: "19750412 200003 1 004",
            ketuaPanitia: "Rizky Pratama"
        };

        let pemilihSaatIni = null;
        let aksiKonfirmasiAktif = null;
        let modePratinjauAktif = "BERITA_ACARA";

        // VARIABEL KONEKSI CLOUD
        const appId = typeof __app_id !== 'undefined' ? __app_id : 'pemilos-smpn2bandungan';
        let db = null;
        let auth = null;
        let currentUser = null;
        let isCloudReady = false;
        let customExternalConfig = null;

        // Untuk deployment eksternal (seperti Netlify), tempel konfigurasi di bawah jika diinginkan:
        const NETLIFY_FIREBASE_CONFIG = null;

        function setCloudIndicator(status, text) {
            const badge = document.getElementById('cloud-status-badge');
            const dot = document.getElementById('cloud-status-dot');
            const label = document.getElementById('cloud-status-teks');
            const modalBadge = document.getElementById('badge-status-koneksi-modal');

            badge.classList.remove('hidden');
            label.innerText = text;
            if (modalBadge) modalBadge.innerText = text;

            if (status === 'ONLINE') {
                badge.className = "inline-flex items-center gap-1.5 bg-sky-500/20 border border-sky-400/40 text-sky-200 px-3 py-1.5 rounded-full text-[11px] font-semibold";
                dot.className = "w-2 h-2 rounded-full bg-sky-400 animate-pulse";
                if (modalBadge) modalBadge.className = "text-[11px] font-bold px-2.5 py-1 rounded-full bg-emerald-100 text-emerald-800";
            } else if (status === 'CONNECTING') {
                badge.className = "inline-flex items-center gap-1.5 bg-amber-500/20 border border-amber-400/40 text-amber-200 px-3 py-1.5 rounded-full text-[11px] font-semibold";
                dot.className = "w-2 h-2 rounded-full bg-amber-400 animate-pulse";
            } else {
                badge.className = "inline-flex items-center gap-1.5 bg-red-500/20 border border-red-400/40 text-red-200 px-3 py-1.5 rounded-full text-[11px] font-semibold";
                dot.className = "w-2 h-2 rounded-full bg-red-400";
                if (modalBadge) modalBadge.className = "text-[11px] font-bold px-2.5 py-1 rounded-full bg-red-100 text-red-800";
            }
        }

        function getActiveFirebaseConfig() {
            if (typeof __firebase_config !== 'undefined' && __firebase_config) {
                try {
                    return JSON.parse(__firebase_config);
                } catch (e) {}
            }
            if (NETLIFY_FIREBASE_CONFIG && NETLIFY_FIREBASE_CONFIG.apiKey) {
                return NETLIFY_FIREBASE_CONFIG;
            }
            if (customExternalConfig && customExternalConfig.apiKey) {
                return customExternalConfig;
            }
            return null;
        }

        function getConfigDocRef() {
            return doc(db, 'artifacts', appId, 'public', 'data', 'pemilos_config', 'main');
        }

        function getTokensCollectionRef() {
            return collection(db, 'artifacts', appId, 'public', 'data', 'pemilos_tokens');
        }

        function getTokenDocRef(kode) {
            return doc(db, 'artifacts', appId, 'public', 'data', 'pemilos_tokens', kode);
        }

        async function initApp() {
            perbaruiTampilanDepan();
            const firebaseConfig = getActiveFirebaseConfig();

            if (!firebaseConfig) {
                setCloudIndicator('OFFLINE', 'Server Belum Terhubung');
                document.getElementById('wrap-setup-server-eksternal').classList.remove('hidden');
                return;
            }

            document.getElementById('wrap-setup-server-eksternal').classList.add('hidden');
            setCloudIndicator('CONNECTING', 'Menghubungkan Server...');

            try {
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

                if (!currentUser) return;

                await pastikanDataAwalServer();
                mulaiListenerRealtime();
            } catch (err) {
                console.error("Gagal inisialisasi cloud:", err);
                setCloudIndicator('OFFLINE', 'Koneksi Server Gagal');
                tampilkanToast("Gagal terhubung ke server online. Periksa koneksi internet.");
            }
        }

        async function pastikanDataAwalServer() {
            if (!currentUser || !db) return;
            const cfgRef = getConfigDocRef();
            const snap = await getDoc(cfgRef);

            if (!snap.exists()) {
                // Inisialisasi pertama kali di server (260 Siswa + 25 Guru/Karyawan)
                await setDoc(cfgRef, {
                    identitas: identitas,
                    adminPass: adminPass,
                    pemiluSelesai: false,
                    dataPaslon: dataPaslon,
                    dataSuara: { 1: 0, 2: 0, 3: 0 }
                });

                const initialTokens = generateInitialTokens();
                await tulisBatchTokenKeServer(initialTokens);
            }
        }

        async function tulisBatchTokenKeServer(tokensArray) {
            if (!currentUser || !db) return;
            const chunkSize = 400;
            for (let i = 0; i < tokensArray.length; i += chunkSize) {
                const batch = writeBatch(db);
                const slice = tokensArray.slice(i, i + chunkSize);
                slice.forEach(t => {
                    batch.set(getTokenDocRef(t.kode), {
                        kode: t.kode,
                        kategori: t.kategori,
                        terpakai: Boolean(t.terpakai)
                    });
                });
                await batch.commit();
            }
        }

        async function hapusSemuaTokenDiServer() {
            if (!currentUser || !db) return;
            const snap = await getDocs(getTokensCollectionRef());
            const docs = snap.docs;
            const chunkSize = 400;
            for (let i = 0; i < docs.length; i += chunkSize) {
                const batch = writeBatch(db);
                docs.slice(i, i + chunkSize).forEach(d => batch.delete(d.ref));
                await batch.commit();
            }
        }

        function mulaiListenerRealtime() {
            if (!currentUser || !db) return;

            // 1. Listener Konfigurasi, Paslon, Identitas & Perolehan Suara
            onSnapshot(getConfigDocRef(), (docSnap) => {
                if (docSnap.exists()) {
                    const d = docSnap.data();
                    if (d.identitas) identitas = { ...identitas, ...d.identitas };
                    if (d.adminPass) adminPass = d.adminPass;
                    if (typeof d.pemiluSelesai === "boolean") pemiluSelesai = d.pemiluSelesai;
                    if (Array.isArray(d.dataPaslon)) dataPaslon = d.dataPaslon;
                    if (d.dataSuara) dataSuara = d.dataSuara;

                    isCloudReady = true;
                    setCloudIndicator('ONLINE', 'Online Real-Time');
                    perbaruiTampilanDepan();

                    if (!document.getElementById('view-admin').classList.contains('hidden')) {
                        updateStatusPublikasiUI();
                        renderStatistikDanGrafik('konten-hasil-admin');
                    }
                    if (!document.getElementById('view-hasil-publik').classList.contains('hidden')) {
                        renderStatistikDanGrafik('konten-hasil-publik');
                    }
                }
            }, (error) => {
                console.error("Listener config error:", error);
                setCloudIndicator('OFFLINE', 'Terputus dari Server');
            });

            // 2. Listener Daftar Token Pemilih Real-Time
            onSnapshot(getTokensCollectionRef(), (querySnap) => {
                const list = [];
                querySnap.forEach(docItem => {
                    const val = docItem.data();
                    list.push({
                        kode: val.kode || docItem.id,
                        kategori: val.kategori || "SISWA",
                        terpakai: Boolean(val.terpakai)
                    });
                });
                // Urutkan Siswa dulu lalu Guru/Karyawan, kemudian abjad kode
                list.sort((a, b) => {
                    if (a.kategori !== b.kategori) return a.kategori === "SISWA" ? -1 : 1;
                    return a.kode.localeCompare(b.kode);
                });
                dataToken = list;

                if (!document.getElementById('view-admin').classList.contains('hidden')) {
                    perbaruiLabelTabToken();
                    renderTabelToken();
                    renderStatistikDanGrafik('konten-hasil-admin');
                }
                if (!document.getElementById('view-hasil-publik').classList.contains('hidden')) {
                    renderStatistikDanGrafik('konten-hasil-publik');
                }
            }, (error) => {
                console.error("Listener token error:", error);
            });
        }

        function bukaModalConfigServer() {
            document.getElementById('error-config-server').classList.add('hidden');
            if (customExternalConfig) {
                document.getElementById('input-firebase-config-json').value = JSON.stringify(customExternalConfig, null, 2);
            }
            document.getElementById('modal-config-server').classList.remove('hidden');
        }

        async function simpanKonfigurasiServerManual() {
            const raw = document.getElementById('input-firebase-config-json').value.trim();
            const errEl = document.getElementById('error-config-server');
            errEl.classList.add('hidden');

            try {
                // Bersihkan jika user menyalin "const firebaseConfig = {...};"
                const cleaned = raw.replace(/^[^{]*/, '').replace(/[^}]*$/, '');
                const parsed = JSON.parse(cleaned);
                if (!parsed.apiKey || !parsed.projectId) {
                    throw new Error("Konfigurasi harus memuat apiKey dan projectId.");
                }
                customExternalConfig = parsed;
                tutupModal('modal-config-server');
                await initApp();
                tampilkanToast("Konfigurasi server online berhasil diterapkan!");
            } catch (e) {
                errEl.innerText = "Format JSON konfigurasi tidak valid. Pastikan berisi apiKey & projectId.";
                errEl.classList.remove('hidden');
            }
        }

        function tampilkanToast(pesan) {
            const box = document.getElementById('toast-box');
            box.innerText = pesan;
            box.classList.remove('hidden');
            setTimeout(() => box.classList.add('hidden'), 3200);
        }

        // =========================================================
        // HALAMAN DEPAN & VERIFIKASI TOKEN REAL-TIME
        // =========================================================
        function perbaruiTampilanDepan() {
            document.getElementById('header-sekolah').innerText = identitas.sekolah;
            document.getElementById('header-subjudul').innerText = `Pemilihan Ketua & Wakil Ketua OSIS Masa Bakti ${identitas.tahun}`;
            const headerBadge = document.getElementById('header-status-badge');
            const loginStatusTeks = document.getElementById('login-status-teks');
            const wrapHasilPublik = document.getElementById('wrap-btn-hasil-publik');
            const formPemilih = document.getElementById('form-token-pemilih');

            if (pemiluSelesai) {
                headerBadge.className = "inline-flex items-center gap-2 bg-amber-500/20 border border-amber-400/40 text-amber-200 px-3.5 py-1.5 rounded-full text-xs font-semibold";
                headerBadge.innerHTML = `<span class="w-2 h-2 rounded-full bg-amber-400"></span><span>Telah Selesai</span>`;
                loginStatusTeks.innerText = "TELAH SELESAI";
                loginStatusTeks.className = "text-red-600 uppercase ml-1";
                wrapHasilPublik.classList.remove('hidden');
                formPemilih.classList.add('opacity-50', 'pointer-events-none');
            } else {
                headerBadge.className = "inline-flex items-center gap-2 bg-emerald-500/20 border border-emerald-400/40 text-emerald-200 px-3.5 py-1.5 rounded-full text-xs font-semibold";
                headerBadge.innerHTML = `<span class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span><span>Sedang Berlangsung</span>`;
                loginStatusTeks.innerText = "SEDANG BERLANGSUNG";
                loginStatusTeks.className = "text-emerald-600 uppercase ml-1";
                wrapHasilPublik.classList.add('hidden');
                formPemilih.classList.remove('opacity-50', 'pointer-events-none');
            }
        }

        async function verifikasiToken() {
            const errBox = document.getElementById('box-error-login');
            const errText = document.getElementById('teks-error-login');
            const btnMasuk = document.getElementById('btn-masuk-bilik');

            if (!isCloudReady || !currentUser) {
                errText.innerText = "Server online belum terhubung. Tunggu sebentar atau hubungi panitia.";
                errBox.classList.remove('hidden');
                return;
            }

            if (pemiluSelesai) {
                errText.innerText = "Masa pencoblosan telah berakhir. Silakan lihat hasil resmi.";
                errBox.classList.remove('hidden');
                return;
            }

            const kode = document.getElementById('input-token').value.trim().toUpperCase();
            if (!kode) {
                errText.innerText = "Silakan masukkan kode token terlebih dahulu.";
                errBox.classList.remove('hidden');
                return;
            }

            btnMasuk.disabled = true;
            btnMasuk.classList.add('opacity-70');

            try {
                // Cek langsung ke server agar akurat 100% walau diakses serentak
                const tokenSnap = await getDoc(getTokenDocRef(kode));
                if (!tokenSnap.exists()) {
                    errText.innerText = "Kode token tidak terdaftar! Periksa kembali kartu pemilih Anda.";
                    errBox.classList.remove('hidden');
                    return;
                }

                const tokenData = tokenSnap.data();
                if (tokenData.terpakai) {
                    errText.innerText = "Token ini SUDAH DIGUNAKAN untuk memilih!";
                    errBox.classList.remove('hidden');
                    return;
                }

                errBox.classList.add('hidden');
                pemilihSaatIni = {
                    kode: tokenData.kode || kode,
                    kategori: tokenData.kategori || "SISWA",
                    terpakai: false
                };

                const labelKat = document.getElementById('label-kategori-aktif');
                if (pemilihSaatIni.kategori === "SISWA") {
                    labelKat.innerText = "Siswa";
                    labelKat.className = "bg-blue-50 text-blue-800 border border-blue-200 text-xs font-bold px-3 py-1 rounded-lg";
                } else {
                    labelKat.innerText = "Guru / Karyawan";
                    labelKat.className = "bg-purple-50 text-purple-800 border border-purple-200 text-xs font-bold px-3 py-1 rounded-lg";
                }

                renderBilikSuara();
                tampilkanView('view-bilik');
            } catch (e) {
                errText.innerText = "Gagal memeriksa token ke server. Periksa koneksi internet Anda.";
                errBox.classList.remove('hidden');
            } finally {
                btnMasuk.disabled = false;
                btnMasuk.classList.remove('opacity-70');
            }
        }

        function renderBilikSuara() {
            const grid = document.getElementById('grid-kandidat-bilik');
            grid.innerHTML = "";
            const warnaHeader = ["from-blue-700 to-blue-800", "from-emerald-600 to-teal-700", "from-amber-500 to-orange-600"];
            const warnaTombol = ["bg-blue-600 hover:bg-blue-700", "bg-emerald-600 hover:bg-emerald-700", "bg-amber-600 hover:bg-amber-700"];

            dataPaslon.forEach((p, idx) => {
                const misiHTML = p.misi.replace(/\n/g, '<br>');
                grid.innerHTML += `
                    <div class="bg-white rounded-2xl shadow-sm border-2 border-slate-200 hover:border-blue-500 transition-all duration-200 flex flex-col justify-between overflow-hidden">
                        <div>
                            <div class="bg-gradient-to-r ${warnaHeader[idx]} text-white py-3 px-5 flex items-center justify-between">
                                <span class="text-xs font-bold uppercase tracking-wider opacity-90">Pasangan Calon</span>
                                <span class="text-2xl font-black">0${p.no}</span>
                            </div>
                            <div class="p-6 text-center">
                                <img src="${p.foto}" alt="Foto Paslon 0${p.no}" class="w-32 h-32 mx-auto rounded-2xl object-cover border-4 border-slate-100 shadow-sm mb-4 bg-slate-50">
                                <h3 class="text-lg font-extrabold text-slate-900">${p.nama}</h3>
                                <p class="text-xs font-medium text-slate-500 mt-0.5">Calon Ketua &amp; Wakil Ketua OSIS</p>
                                <div class="mt-4 text-left bg-slate-50 rounded-xl p-4 border border-slate-100 space-y-3 text-xs text-slate-700">
                                    <div>
                                        <span class="font-bold text-slate-900 uppercase text-[10px] tracking-wider block mb-0.5">Visi:</span>
                                        <p class="leading-relaxed">${p.visi}</p>
                                    </div>
                                    <div>
                                        <span class="font-bold text-slate-900 uppercase text-[10px] tracking-wider block mb-0.5">Misi:</span>
                                        <p class="leading-relaxed">${misiHTML}</p>
                                    </div>
                                </div>
                            </div>
                        </div>
                        <div class="p-5 pt-0">
                            <button type="button" onclick="konfirmasiCoblos(${p.no})"
                                class="w-full ${warnaTombol[idx]} text-white font-extrabold py-3.5 px-4 rounded-xl shadow-sm transition flex items-center justify-center gap-2 cursor-pointer">
                                <span>COBLOS NOMOR 0${p.no}</span>
                            </button>
                        </div>
                    </div>
                `;
            });
        }

        function konfirmasiCoblos(noPaslon) {
            const paslon = dataPaslon.find(p => p.no === noPaslon);
            bukaModalKonfirmasi(
                "Konfirmasi Pilihan Suara",
                `Apakah Anda yakin memilih Paslon Nomor 0${noPaslon} (${paslon.nama})? Pilihan yang sudah dikirim ke server tidak dapat diubah kembali.`,
                async () => {
                    if (!pemilihSaatIni || !currentUser || !db) return;
                    const kodeAktif = pemilihSaatIni.kode;

                    try {
                        // Transaksi Atomik: Mengunci token & menambah suara secara bersamaan di server
                        await runTransaction(db, async (transaction) => {
                            const tRef = getTokenDocRef(kodeAktif);
                            const cRef = getConfigDocRef();

                            const tDoc = await transaction.get(tRef);
                            const cDoc = await transaction.get(cRef);

                            if (!tDoc.exists()) {
                                throw new Error("Token tidak ditemukan di server.");
                            }
                            if (tDoc.data().terpakai) {
                                throw new Error("Token ini baru saja digunakan di perangkat lain!");
                            }
                            if (cDoc.exists() && cDoc.data().pemiluSelesai) {
                                throw new Error("Masa pencoblosan baru saja ditutup oleh panitia.");
                            }

                            const currentSuara = (cDoc.exists() && cDoc.data().dataSuara) ? cDoc.data().dataSuara : { 1: 0, 2: 0, 3: 0 };
                            const updatedSuara = {
                                ...currentSuara,
                                [noPaslon]: (currentSuara[noPaslon] || 0) + 1
                            };

                            transaction.update(tRef, {
                                terpakai: true,
                                waktuPilih: new Date().toISOString()
                            });
                            transaction.update(cRef, {
                                dataSuara: updatedSuara
                            });
                        });

                        pemilihSaatIni = null;
                        document.getElementById('input-token').value = "";
                        tampilkanView('view-thanks');
                    } catch (err) {
                        tampilkanToast(err.message || "Gagal mengirim suara. Silakan coba lagi.");
                        batalPilih();
                    }
                }
            );
        }

        function batalPilih() {
            pemilihSaatIni = null;
            document.getElementById('input-token').value = "";
            tampilkanView('view-login');
        }

        function kembaliKeDepan() {
            perbaruiTampilanDepan();
            tampilkanView('view-login');
        }

        function tampilkanHasilPublik() {
            renderStatistikDanGrafik('konten-hasil-publik');
            tampilkanView('view-hasil-publik');
        }

        // =========================================================
        // PANEL ADMIN
        // =========================================================
        function bukaModalAdmin() {
            document.getElementById('input-pass-admin').value = "";
            document.getElementById('error-login-admin').classList.add('hidden');
            document.getElementById('modal-login-admin').classList.remove('hidden');
            setTimeout(() => document.getElementById('input-pass-admin').focus(), 100);
        }

        function verifikasiAdmin() {
            const val = document.getElementById('input-pass-admin').value;
            if (val === adminPass) {
                tutupModal('modal-login-admin');
                bukaDashboardAdmin();
            } else {
                document.getElementById('error-login-admin').classList.remove('hidden');
            }
        }

        function bukaDashboardAdmin() {
            renderFormEditPaslon();
            document.getElementById('set-sekolah').value = identitas.sekolah;
            document.getElementById('set-tahun').value = identitas.tahun || "2026/2027";
            document.getElementById('set-pembina').value = identitas.pembina;
            document.getElementById('set-nip').value = identitas.nip;
            document.getElementById('set-ketua-panitia').value = identitas.ketuaPanitia;
            document.getElementById('msg-ubah-sandi').classList.add('hidden');

            perbaruiLabelTabToken();
            renderTabelToken();
            updateStatusPublikasiUI();
            renderStatistikDanGrafik('konten-hasil-admin');

            pilihTabAdmin(1);
            tampilkanView('view-admin');
        }

        function keluarAdmin() {
            perbaruiTampilanDepan();
            tampilkanView('view-login');
        }

        function pilihTabAdmin(nomor) {
            [1, 2, 3].forEach(i => {
                const panel = document.getElementById(`admin-tab-${i}`);
                const btn = document.getElementById(`tab-btn-${i}`);
                if (i === nomor) {
                    panel.classList.remove('hidden');
                    btn.className = "flex-1 min-w-[180px] py-3 px-4 rounded-xl text-xs sm:text-sm font-bold transition flex items-center justify-center gap-2 bg-blue-600 text-white shadow-sm cursor-pointer";
                } else {
                    panel.classList.add('hidden');
                    btn.className = "flex-1 min-w-[180px] py-3 px-4 rounded-xl text-xs sm:text-sm font-bold transition flex items-center justify-center gap-2 text-slate-600 hover:bg-slate-100 cursor-pointer";
                }
            });
            if (nomor === 2) renderTabelToken();
            if (nomor === 3) renderStatistikDanGrafik('konten-hasil-admin');
        }

        function renderFormEditPaslon() {
            const grid = document.getElementById('form-edit-paslon-grid');
            grid.innerHTML = "";
            dataPaslon.forEach((p, idx) => {
                grid.innerHTML += `
                    <div class="bg-slate-50 border border-slate-200 rounded-2xl p-4 space-y-3">
                        <div class="flex items-center justify-between border-b border-slate-200 pb-2">
                            <span class="text-xs font-extrabold uppercase text-blue-800">Pasangan Calon 0${p.no}</span>
                        </div>
                        <div class="flex items-center gap-3 bg-white p-3 rounded-xl border border-slate-200">
                            <img src="${p.foto}" id="prev-foto-${idx}" alt="Preview 0${p.no}" class="w-16 h-16 rounded-xl object-cover border border-slate-200 shrink-0">
                            <div class="flex-1 min-w-0">
                                <label class="block text-[11px] font-bold text-slate-700 mb-1">Ganti Foto Paslon:</label>
                                <input type="file" accept="image/*" onchange="prosesUploadFoto(event, ${idx})"
                                    class="block w-full text-[11px] text-slate-500 file:mr-2 file:py-1.5 file:px-3 file:rounded-lg file:border-0 file:text-[11px] file:font-semibold file:bg-blue-50 file:text-blue-700 hover:file:bg-blue-100 cursor-pointer">
                            </div>
                        </div>
                        <div>
                            <label class="block text-xs font-semibold text-slate-600 mb-1">Nama Ketua &amp; Wakil</label>
                            <input type="text" id="edit-nama-${idx}" value="${p.nama}"
                                class="w-full px-3 py-2 bg-white border border-slate-300 rounded-xl text-xs sm:text-sm font-semibold focus:border-blue-600 focus:outline-none">
                        </div>
                        <div>
                            <label class="block text-xs font-semibold text-slate-600 mb-1">Visi</label>
                            <textarea id="edit-visi-${idx}" rows="2"
                                class="w-full px-3 py-2 bg-white border border-slate-300 rounded-xl text-xs focus:border-blue-600 focus:outline-none">${p.visi}</textarea>
                        </div>
                        <div>
                            <label class="block text-xs font-semibold text-slate-600 mb-1">Misi</label>
                            <textarea id="edit-misi-${idx}" rows="4"
                                class="w-full px-3 py-2 bg-white border border-slate-300 rounded-xl text-xs focus:border-blue-600 focus:outline-none">${p.misi}</textarea>
                        </div>
                    </div>
                `;
            });
        }

        function prosesUploadFoto(event, idx) {
            const file = event.target.files[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = function(e) {
                const img = new Image();
                img.onload = async function() {
                    const canvas = document.createElement('canvas');
                    const maxDim = 280;
                    let w = img.width, h = img.height;
                    if (w > h) { if (w > maxDim) { h = Math.round(h * (maxDim / w)); w = maxDim; } }
                    else { if (h > maxDim) { w = Math.round(w * (maxDim / h)); h = maxDim; } }
                    canvas.width = w; canvas.height = h;
                    canvas.getContext('2d').drawImage(img, 0, 0, w, h);
                    const compressedDataUrl = canvas.toDataURL('image/jpeg', 0.75);
                    dataPaslon[idx].foto = compressedDataUrl;
                    document.getElementById(`prev-foto-${idx}`).src = compressedDataUrl;

                    if (currentUser && db) {
                        await updateDoc(getConfigDocRef(), { dataPaslon: dataPaslon });
                    }
                    tampilkanToast(`Foto Paslon 0${dataPaslon[idx].no} berhasil disinkronkan ke server!`);
                };
                img.src = e.target.result;
            };
            reader.readAsDataURL(file);
        }

        async function simpanSemuaPaslon() {
            dataPaslon.forEach((p, idx) => {
                p.nama = document.getElementById(`edit-nama-${idx}`).value.trim() || p.nama;
                p.visi = document.getElementById(`edit-visi-${idx}`).value.trim() || p.visi;
                p.misi = document.getElementById(`edit-misi-${idx}`).value.trim() || p.misi;
            });
            if (currentUser && db) {
                await updateDoc(getConfigDocRef(), { dataPaslon: dataPaslon });
            }
            tampilkanToast("Data 3 pasangan calon berhasil disimpan ke server online!");
        }

        async function simpanIdentitas() {
            identitas.sekolah = document.getElementById('set-sekolah').value.trim() || identitas.sekolah;
            identitas.tahun = document.getElementById('set-tahun').value.trim() || identitas.tahun;
            identitas.pembina = document.getElementById('set-pembina').value.trim() || identitas.pembina;
            identitas.nip = document.getElementById('set-nip').value.trim() || identitas.nip;
            identitas.ketuaPanitia = document.getElementById('set-ketua-panitia').value.trim() || identitas.ketuaPanitia;
            if (currentUser && db) {
                await updateDoc(getConfigDocRef(), { identitas: identitas });
            }
            perbaruiTampilanDepan();
            tampilkanToast("Identitas sekolah & tahun masa bakti berhasil disimpan ke server!");
        }

        async function ubahKataSandiAdmin() {
            const lama = document.getElementById('pass-lama').value;
            const baru = document.getElementById('pass-baru').value;
            const konfirm = document.getElementById('pass-konfirm').value;
            const msgEl = document.getElementById('msg-ubah-sandi');
            msgEl.classList.remove('hidden', 'text-red-600', 'text-emerald-600');

            if (lama !== adminPass) {
                msgEl.innerText = "Kata sandi lama tidak sesuai!";
                msgEl.classList.add('text-red-600');
                return;
            }
            if (baru.length < 4) {
                msgEl.innerText = "Kata sandi baru minimal 4 karakter!";
                msgEl.classList.add('text-red-600');
                return;
            }
            if (baru !== konfirm) {
                msgEl.innerText = "Konfirmasi kata sandi baru tidak cocok!";
                msgEl.classList.add('text-red-600');
                return;
            }

            adminPass = baru;
            if (currentUser && db) {
                await updateDoc(getConfigDocRef(), { adminPass: adminPass });
            }
            document.getElementById('pass-lama').value = "";
            document.getElementById('pass-baru').value = "";
            document.getElementById('pass-konfirm').value = "";
            msgEl.innerText = "Kata sandi admin berhasil diperbarui di server!";
            msgEl.classList.add('text-emerald-600');
            tampilkanToast("Kata sandi admin baru berhasil disimpan!");
        }

        // =========================================================
        // MANAJEMEN TOKEN
        // =========================================================
        function perbaruiLabelTabToken() {
            const total = dataToken.length;
            const jmlSiswa = dataToken.filter(t => t.kategori === "SISWA").length;
            const jmlGuru = dataToken.filter(t => t.kategori === "GURU").length;

            document.getElementById('label-tab-token').innerText = `2. Manajemen Token (${total} Pemilih)`;
            document.getElementById('badge-dpt-total').innerText = `Total: ${total} Pemilih`;
            document.getElementById('badge-dpt-siswa').innerText = `Siswa: ${jmlSiswa}`;
            document.getElementById('badge-dpt-guru').innerText = `Guru & Karyawan: ${jmlGuru}`;

            document.getElementById('input-jml-siswa').value = jmlSiswa;
            document.getElementById('input-jml-guru').value = jmlGuru;

            const selectFilter = document.getElementById('filter-kategori-token');
            selectFilter.options[0].text = `Semua Token (${total})`;
            selectFilter.options[1].text = `Khusus Siswa (${jmlSiswa})`;
            selectFilter.options[2].text = `Guru & Karyawan (${jmlGuru})`;
        }

        function konfirmasiGenerateUlangToken() {
            const jmlSiswa = Math.max(0, Math.min(2000, parseInt(document.getElementById('input-jml-siswa').value, 10) || 0));
            const jmlGuru = Math.max(0, Math.min(500, parseInt(document.getElementById('input-jml-guru').value, 10) || 0));
            const totalBaru = jmlSiswa + jmlGuru;

            if (totalBaru === 0) {
                tampilkanToast("Jumlah minimal total token adalah 1 pemilih!");
                return;
            }

            bukaModalKonfirmasi(
                "Generate Ulang Daftar Token di Server",
                `Sistem akan membuat ulang ${totalBaru} token baru (${jmlSiswa} Siswa & ${jmlGuru} Guru/Karyawan) di server online. Daftar token lama akan digantikan dengan yang baru. Lanjutkan?`,
                async () => {
                    tampilkanToast("Memproses token baru ke server, mohon tunggu...");
                    const tokenBaru = generateTokensByCount(jmlSiswa, jmlGuru);
                    await hapusSemuaTokenDiServer();
                    await tulisBatchTokenKeServer(tokenBaru);
                    tampilkanToast(`Berhasil membuat ${totalBaru} token online (${jmlSiswa} Siswa & ${jmlGuru} Guru/Karyawan)!`);
                }
            );
        }

        function getFilteredTokens() {
            const filterKat = document.getElementById('filter-kategori-token').value;
            const keyword = document.getElementById('cari-kode-token').value.trim().toUpperCase();
            return dataToken.filter(t => {
                const matchKat = filterKat === "SEMUA" || t.kategori === filterKat;
                const matchKey = !keyword || t.kode.includes(keyword);
                return matchKat && matchKey;
            });
        }

        function renderTabelToken() {
            const tbody = document.getElementById('tbody-token');
            const infoEl = document.getElementById('info-ringkasan-token');
            const filtered = getFilteredTokens();

            const terpakaiCount = filtered.filter(t => t.terpakai).length;
            const tersediaCount = filtered.length - terpakaiCount;
            infoEl.innerText = `Menampilkan ${filtered.length} token (${tersediaCount} belum dipakai, ${terpakaiCount} sudah memilih)`;

            tbody.innerHTML = "";
            if (filtered.length === 0) {
                tbody.innerHTML = `<tr><td colspan="5" class="py-6 text-center text-xs text-slate-400">Tidak ada kode token yang cocok.</td></tr>`;
                return;
            }

            filtered.forEach((t, idx) => {
                const badgeKategori = t.kategori === "SISWA"
                    ? `<span class="inline-block bg-blue-100 text-blue-800 text-[11px] font-bold px-2.5 py-0.5 rounded-md">SISWA</span>`
                    : `<span class="inline-block bg-purple-100 text-purple-800 text-[11px] font-bold px-2.5 py-0.5 rounded-md">GURU / KARYAWAN</span>`;

                const statusHTML = t.terpakai
                    ? `<span class="inline-flex items-center gap-1 text-red-600 font-bold text-xs">Sudah Memilih</span>`
                    : `<span class="inline-flex items-center gap-1 text-emerald-600 font-bold text-xs">Belum Dipakai</span>`;

                tbody.innerHTML += `
                    <tr class="hover:bg-slate-50 transition">
                        <td class="py-2.5 px-4 text-slate-500">${idx + 1}</td>
                        <td class="py-2.5 px-4 font-mono font-extrabold text-slate-900">${t.kode}</td>
                        <td class="py-2.5 px-4">${badgeKategori}</td>
                        <td class="py-2.5 px-4">${statusHTML}</td>
                        <td class="py-2.5 px-4 text-right">
                            <button type="button" onclick="konfirmasiResetSatuToken('${t.kode}')"
                                class="bg-slate-100 hover:bg-slate-200 text-slate-700 text-[11px] font-bold px-2.5 py-1 rounded-lg transition cursor-pointer">
                                Reset
                            </button>
                        </td>
                    </tr>
                `;
            });
        }

        function konfirmasiResetSatuToken(kode) {
            bukaModalKonfirmasi("Reset Status Token", `Reset status token ${kode} di server agar dapat digunakan kembali?`, async () => {
                if (currentUser && db) {
                    await updateDoc(getTokenDocRef(kode), { terpakai: false });
                    tampilkanToast(`Status token ${kode} berhasil direset di server.`);
                }
            });
        }

        function bukaModalTambahToken() {
            document.getElementById('jumlah-token-baru').value = 1;
            document.getElementById('modal-tambah-token').classList.remove('hidden');
        }

        async function eksekusiTambahToken() {
            const kategori = document.getElementById('select-kategori-baru').value;
            const jumlah = Math.min(100, Math.max(1, parseInt(document.getElementById('jumlah-token-baru').value, 10) || 1));
            const prefix = kategori === "GURU" ? "GK-" : "SW-";
            const chars = "ABCDEFGHJKLMNPQRSTUVWXYZ23456789";
            const existingCodes = new Set(dataToken.map(t => t.kode));

            const tambahan = [];
            while (tambahan.length < jumlah) {
                let rand = "";
                for (let i = 0; i < 4; i++) rand += chars.charAt(Math.floor(Math.random() * chars.length));
                const kodeBaru = prefix + rand;
                if (!existingCodes.has(kodeBaru)) {
                    existingCodes.add(kodeBaru);
                    tambahan.push({ kode: kodeBaru, kategori: kategori, terpakai: false });
                }
            }
            tutupModal('modal-tambah-token');
            await tulisBatchTokenKeServer(tambahan);
            tampilkanToast(`${tambahan.length} token ${kategori} baru berhasil ditambahkan ke server!`);
        }

        // =========================================================
        // STATISTIK & GRAFIK
        // =========================================================
        function renderStatistikDanGrafik(targetId) {
            const container = document.getElementById(targetId);
            const totalDPT = dataToken.length;
            const suara1 = dataSuara[1] || 0, suara2 = dataSuara[2] || 0, suara3 = dataSuara[3] || 0;
            const totalSuara = suara1 + suara2 + suara3;
            const sudahMemilihToken = dataToken.filter(t => t.terpakai).length;
            const belumMemilih = Math.max(0, totalDPT - sudahMemilihToken);
            const partisipasi = totalDPT === 0 ? "0.0" : ((totalSuara / totalDPT) * 100).toFixed(1);
            const barColors = ["bg-blue-600", "bg-emerald-600", "bg-amber-500"];

            let html = `
                <div class="grid grid-cols-2 sm:grid-cols-4 gap-4">
                    <div class="bg-white p-4 rounded-2xl border border-slate-200 shadow-sm text-center">
                        <span class="text-xs font-semibold text-slate-500 block">Total DPT (Token)</span>
                        <span class="text-2xl sm:text-3xl font-black text-blue-900 mt-1 block">${totalDPT}</span>
                    </div>
                    <div class="bg-white p-4 rounded-2xl border border-slate-200 shadow-sm text-center">
                        <span class="text-xs font-semibold text-slate-500 block">Suara Masuk</span>
                        <span class="text-2xl sm:text-3xl font-black text-emerald-600 mt-1 block">${totalSuara}</span>
                    </div>
                    <div class="bg-white p-4 rounded-2xl border border-slate-200 shadow-sm text-center">
                        <span class="text-xs font-semibold text-slate-500 block">Belum Memilih</span>
                        <span class="text-2xl sm:text-3xl font-black text-slate-600 mt-1 block">${belumMemilih}</span>
                    </div>
                    <div class="bg-white p-4 rounded-2xl border border-slate-200 shadow-sm text-center">
                        <span class="text-xs font-semibold text-slate-500 block">Partisipasi</span>
                        <span class="text-2xl sm:text-3xl font-black text-indigo-700 mt-1 block">${partisipasi}%</span>
                    </div>
                </div>
                <div class="bg-white p-6 rounded-2xl border border-slate-200 shadow-sm space-y-5">
                    <h4 class="text-sm font-extrabold text-slate-900 uppercase tracking-wider">Perolehan Suara Masing-Masing Pasangan Calon</h4>
            `;

            dataPaslon.forEach((p, idx) => {
                const jml = dataSuara[p.no] || 0;
                const persen = totalSuara === 0 ? "0.0" : ((jml / totalSuara) * 100).toFixed(1);
                const lebarBar = totalSuara === 0 ? 0 : Math.max(4, parseFloat(persen));

                html += `
                    <div class="bg-slate-50 p-4 rounded-xl border border-slate-200 flex items-center gap-4">
                        <img src="${p.foto}" alt="Paslon 0${p.no}" class="w-14 h-14 rounded-xl object-cover border border-slate-200 shrink-0">
                        <div class="flex-1 min-w-0">
                            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-1 mb-2">
                                <span class="font-extrabold text-sm text-slate-900 truncate">0${p.no}. ${p.nama}</span>
                                <span class="text-xs sm:text-sm font-black text-slate-900 shrink-0">${jml} Suara (${persen}%)</span>
                            </div>
                            <div class="w-full bg-slate-200 rounded-full h-5 overflow-hidden">
                                <div class="${barColors[idx]} h-5 rounded-full text-white text-[11px] font-bold flex items-center pl-2.5 transition-all duration-500" style="width: ${lebarBar}%;">
                                    ${persen}%
                                </div>
                            </div>
                        </div>
                    </div>
                `;
            });
            html += `</div>`;
            container.innerHTML = html;
        }

        function updateStatusPublikasiUI() {
            const label = document.getElementById('admin-status-publikasi');
            const btn = document.getElementById('btn-toggle-publikasi');
            if (pemiluSelesai) {
                label.innerText = "TERBUKA UNTUK PUBLIK (Pencoblosan Selesai)";
                label.className = "text-emerald-600 uppercase ml-1";
                btn.innerText = "Buka Kembali Bilik Suara";
                btn.className = "bg-slate-600 hover:bg-slate-700 text-white text-xs font-bold px-4 py-2.5 rounded-xl shadow-sm transition cursor-pointer";
            } else {
                label.innerText = "TERKUNCI (Pencoblosan Berlangsung)";
                label.className = "text-red-600 uppercase ml-1";
                btn.innerText = "Selesaikan & Buka Hasil Publik";
                btn.className = "bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold px-4 py-2.5 rounded-xl shadow-sm transition cursor-pointer";
            }
        }

        async function toggleStatusPemilu() {
            pemiluSelesai = !pemiluSelesai;
            if (currentUser && db) {
                await updateDoc(getConfigDocRef(), { pemiluSelesai: pemiluSelesai });
            }
            updateStatusPublikasiUI();
            perbaruiTampilanDepan();
            tampilkanToast(pemiluSelesai ? "Hasil resmi kini dapat dilihat publik." : "Bilik suara dibuka kembali.");
        }

        async function eksekusiResetSemua() {
            tampilkanToast("Mereset seluruh data di server, mohon tunggu...");
            if (currentUser && db) {
                await updateDoc(getConfigDocRef(), {
                    dataSuara: { 1: 0, 2: 0, 3: 0 },
                    pemiluSelesai: false
                });

                const chunkSize = 400;
                for (let i = 0; i < dataToken.length; i += chunkSize) {
                    const batch = writeBatch(db);
                    dataToken.slice(i, i + chunkSize).forEach(t => {
                        batch.update(getTokenDocRef(t.kode), { terpakai: false });
                    });
                    await batch.commit();
                }
            }
            tampilkanToast("Seluruh suara & status token di server berhasil direset!");
        }

        // =========================================================
        // BACKUP & RESTORE DATA (.JSON) UNTUK PINDAH LAPTOP / SERVER
        // =========================================================
        function eksporBackupJSON() {
            const payload = {
                app: "E-PEMILOS-SMPN2BANDUNGAN-CLOUD",
                exportedAt: new Date().toISOString(),
                identitas: identitas,
                adminPass: adminPass,
                pemiluSelesai: pemiluSelesai,
                dataPaslon: dataPaslon,
                dataToken: dataToken,
                dataSuara: dataSuara
            };
            const jsonString = JSON.stringify(payload, null, 2);
            const blob = new Blob([jsonString], { type: 'application/json;charset=utf-8' });
            const tglFile = new Date().toISOString().slice(0, 10);
            downloadBlobFile(blob, `Backup-Pemilos-SMPN2Bandungan-${tglFile}.json`);
            tampilkanToast("File Backup (.json) berhasil diunduh!");
        }

        function prosesRestoreJSON(event) {
            const file = event.target.files[0];
            if (!file) return;

            const reader = new FileReader();
            reader.onload = function(e) {
                try {
                    const parsed = JSON.parse(e.target.result);
                    if (!parsed || !Array.isArray(parsed.dataPaslon) || !Array.isArray(parsed.dataToken) || !parsed.dataSuara) {
                        tampilkanToast("Format file backup tidak valid!");
                        event.target.value = "";
                        return;
                    }

                    bukaModalKonfirmasi(
                        "Pulihkan Data ke Server Online",
                        "Seluruh data di server saat ini (paslon, foto, daftar token, perolehan suara, dan identitas) akan diganti dengan data dari file backup tersebut. Lanjutkan?",
                        async () => {
                            tampilkanToast("Mengunggah data backup ke server online...");
                            if (currentUser && db) {
                                await setDoc(getConfigDocRef(), {
                                    identitas: parsed.identitas || identitas,
                                    adminPass: parsed.adminPass || adminPass,
                                    pemiluSelesai: Boolean(parsed.pemiluSelesai),
                                    dataPaslon: parsed.dataPaslon,
                                    dataSuara: parsed.dataSuara
                                });
                                await hapusSemuaTokenDiServer();
                                await tulisBatchTokenKeServer(parsed.dataToken);
                            }
                            tampilkanToast("Seluruh data berhasil dipulihkan ke server online!");
                        }
                    );
                } catch (err) {
                    tampilkanToast("Gagal membaca file backup (.json). Pastikan file tidak rusak.");
                }
                event.target.value = "";
            };
            reader.readAsText(file);
        }

        // =========================================================
        // HELPER DOWNLOAD FILE BLOB (PDF, WORD .DOC, EXCEL .XLS)
        // =========================================================
        function downloadBlobFile(blob, filename) {
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.style.display = 'none';
            a.href = url;
            a.download = filename;
            document.body.appendChild(a);
            a.click();
            setTimeout(() => {
                document.body.removeChild(a);
                URL.revokeObjectURL(url);
            }, 300);
        }

        // =========================================================
        // EKSPOR KARTU TOKEN (PDF, WORD, EXCEL)
        // =========================================================
        function eksporTokenPDF() {
            if (!window.jspdf) {
                tampilkanToast("Memuat generator PDF, silakan coba sebentar lagi.");
                return;
            }
            const { jsPDF } = window.jspdf;
            const doc = new jsPDF({ orientation: 'portrait', unit: 'mm', format: 'a4' });
            const listCetak = getFilteredTokens();

            const cols = 4;
            const rowsPerPage = 10;
            const cardsPerPage = cols * rowsPerPage;
            const marginX = 12;
            const startY = 26;
            const gapX = 3;
            const gapY = 3;
            const cardW = (210 - marginX * 2 - gapX * (cols - 1)) / cols;
            const cardH = 24.5;

            function drawHeader(pageNum, totalPages) {
                doc.setFont("helvetica", "bold");
                doc.setFontSize(11);
                doc.text(`KARTU TOKEN PEMILOS (${identitas.tahun}) - ${identitas.sekolah.toUpperCase()}`, 105, 13, { align: "center" });
                doc.setFont("helvetica", "normal");
                doc.setFontSize(8.5);
                doc.text(`Total Kartu: ${listCetak.length} | Halaman ${pageNum} dari ${totalPages}`, 105, 18.5, { align: "center" });
                doc.setLineWidth(0.4);
                doc.line(marginX, 21, 210 - marginX, 21);
            }

            const totalPages = Math.max(1, Math.ceil(listCetak.length / cardsPerPage));
            drawHeader(1, totalPages);

            listCetak.forEach((t, idx) => {
                if (idx > 0 && idx % cardsPerPage === 0) {
                    doc.addPage();
                    drawHeader(Math.floor(idx / cardsPerPage) + 1, totalPages);
                }
                const posInPage = idx % cardsPerPage;
                const col = posInPage % cols;
                const row = Math.floor(posInPage / cols);
                const x = marginX + col * (cardW + gapX);
                const y = startY + row * (cardH + gapY);

                doc.setDrawColor(80);
                doc.setLineDashPattern([1.5, 1.5], 0);
                doc.rect(x, y, cardW, cardH);
                doc.setLineDashPattern([], 0);

                doc.setFont("helvetica", "bold");
                doc.setFontSize(7.5);
                doc.text("E-PEMILOS OSIS", x + cardW / 2, y + 5, { align: "center" });

                doc.setFont("helvetica", "normal");
                doc.setFontSize(6.5);
                const katLabel = t.kategori === "SISWA" ? "PEMILIH: SISWA" : "GURU & KARYAWAN";
                doc.text(katLabel, x + cardW / 2, y + 9, { align: "center" });

                doc.setFont("courier", "bold");
                doc.setFontSize(12);
                doc.text(t.kode, x + cardW / 2, y + 16, { align: "center" });

                doc.setFont("helvetica", "normal");
                doc.setFontSize(6);
                doc.text("Gunakan 1x di Bilik Suara", x + cardW / 2, y + 21.5, { align: "center" });
            });

            doc.save(`Kartu-Token-Pemilos-${identitas.sekolah.replace(/\s+/g, '-')}.pdf`);
            tampilkanToast("File PDF Kartu Token berhasil diunduh!");
        }

        function eksporTokenWord() {
            const listCetak = getFilteredTokens();
            let rowsHTML = "";
            for (let i = 0; i < listCetak.length; i += 4) {
                rowsHTML += "<tr>";
                for (let j = 0; j < 4; j++) {
                    const item = listCetak[i + j];
                    if (item) {
                        const kat = item.kategori === "SISWA" ? "PEMILIH: SISWA" : "GURU & KARYAWAN";
                        rowsHTML += `
                            <td style="width:25%; border:1px dashed #333; padding:10px; text-align:center; font-family:Arial,sans-serif;">
                                <div style="font-size:10pt; font-weight:bold;">E-PEMILOS OSIS</div>
                                <div style="font-size:8.5pt; color:#444;">${kat}</div>
                                <div style="font-family:'Courier New',monospace; font-size:14pt; font-weight:bold; margin:6px 0; border-top:1px solid #999; border-bottom:1px solid #999; padding:4px 0;">${item.kode}</div>
                                <div style="font-size:8pt; color:#555;">Gunakan 1x di Bilik Suara</div>
                            </td>
                        `;
                    } else {
                        rowsHTML += `<td style="width:25%; border:none;"></td>`;
                    }
                }
                rowsHTML += "</tr>";
            }

            const wordDoc = `
                <html xmlns:o='urn:schemas-microsoft-com:office:office' xmlns:w='urn:schemas-microsoft-com:office:word' xmlns='http://www.w3.org/TR/REC-html40'>
                <head><meta charset="utf-8"><title>Kartu Token Pemilos</title></head>
                <body style="font-family:Arial,sans-serif;">
                    <h2 style="text-align:center; margin-bottom:4px;">KARTU TOKEN PEMILIHAN KETUA &amp; WAKIL KETUA OSIS</h2>
                    <h3 style="text-align:center; margin-top:0;">${identitas.sekolah} &bull; MASA BAKTI ${identitas.tahun}</h3>
                    <table style="width:100%; border-collapse:separate; border-spacing:6px;">${rowsHTML}</table>
                </body>
                </html>
            `;
            const blob = new Blob(['\ufeff', wordDoc], { type: 'application/msword;charset=utf-8' });
            downloadBlobFile(blob, `Kartu-Token-Pemilos-${identitas.sekolah.replace(/\s+/g, '-')}.doc`);
            tampilkanToast("File Microsoft Word (.doc) Kartu Token berhasil diunduh!");
        }

        function eksporTokenExcel() {
            const listCetak = getFilteredTokens();
            let tableRows = "";
            listCetak.forEach((t, idx) => {
                const kat = t.kategori === "SISWA" ? "Siswa" : "Guru & Karyawan";
                const status = t.terpakai ? "Sudah Memilih" : "Belum Dipakai";
                tableRows += `
                    <tr>
                        <td style="border:1px solid #000; text-align:center;">${idx + 1}</td>
                        <td style="border:1px solid #000; font-weight:bold; mso-number-format:'\\@';">${t.kode}</td>
                        <td style="border:1px solid #000;">${kat}</td>
                        <td style="border:1px solid #000;">${status}</td>
                    </tr>
                `;
            });

            const excelHTML = `
                <html xmlns:o="urn:schemas-microsoft-com:office:office" xmlns:x="urn:schemas-microsoft-com:office:excel" xmlns="http://www.w3.org/TR/REC-html40">
                <head><meta charset="UTF-8"></head>
                <body>
                    <table>
                        <tr><td colspan="4" style="font-weight:bold; font-size:14pt;">DAFTAR TOKEN PEMILOS (${identitas.tahun}) - ${identitas.sekolah}</td></tr>
                        <tr><td colspan="4"></td></tr>
                        <tr style="background-color:#dbeafe; font-weight:bold;">
                            <th style="border:1px solid #000;">No</th>
                            <th style="border:1px solid #000;">Kode Token</th>
                            <th style="border:1px solid #000;">Kategori Pemilih</th>
                            <th style="border:1px solid #000;">Status</th>
                        </tr>
                        ${tableRows}
                    </table>
                </body>
                </html>
            `;
            const blob = new Blob(['\ufeff', excelHTML], { type: 'application/vnd.ms-excel;charset=utf-8' });
            downloadBlobFile(blob, `Daftar-Token-Pemilos-${identitas.sekolah.replace(/\s+/g, '-')}.xls`);
            tampilkanToast("File Microsoft Excel (.xls) Daftar Token berhasil diunduh!");
        }

        // =========================================================
        // EKSPOR BERITA ACARA REKAPITULASI (PDF, WORD, EXCEL)
        // =========================================================
        function getRekapData() {
            const totalSuara = (dataSuara[1] || 0) + (dataSuara[2] || 0) + (dataSuara[3] || 0);
            const totalDPT = dataToken.length;
            const jmlSiswa = dataToken.filter(t => t.kategori === "SISWA").length;
            const jmlGuru = dataToken.filter(t => t.kategori === "GURU").length;
            const belumMemilih = Math.max(0, totalDPT - totalSuara);
            const tgl = new Date().toLocaleDateString('id-ID', { weekday: 'long', year: 'numeric', month: 'long', day: 'numeric' });

            let pemenang = null;
            let suaraTertinggi = -1;
            const rows = dataPaslon.map(p => {
                const jml = dataSuara[p.no] || 0;
                const persen = totalSuara === 0 ? "0.00" : ((jml / totalSuara) * 100).toFixed(2);
                if (jml > suaraTertinggi) {
                    suaraTertinggi = jml;
                    pemenang = p;
                }
                return { no: `0${p.no}`, nama: p.nama, suara: jml, persen: `${persen}%` };
            });

            return { totalSuara, totalDPT, jmlSiswa, jmlGuru, belumMemilih, tgl, rows, pemenang, suaraTertinggi };
        }

        function eksporBeritaAcaraPDF() {
            if (!window.jspdf) {
                tampilkanToast("Memuat generator PDF, silakan coba sebentar lagi.");
                return;
            }
            const { jsPDF } = window.jspdf;
            const doc = new jsPDF({ orientation: 'portrait', unit: 'mm', format: 'a4' });
            const d = getRekapData();

            // Kop Surat
            doc.setFont("helvetica", "bold");
            doc.setFontSize(11);
            doc.text("ORGANISASI SISWA INTRA SEKOLAH (OSIS)", 105, 18, { align: "center" });
            doc.setFontSize(15);
            doc.text(identitas.sekolah.toUpperCase(), 105, 25, { align: "center" });
            doc.setFontSize(10.5);
            doc.text(`BERITA ACARA REKAPITULASI SUARA PEMILOS MASA BAKTI ${identitas.tahun}`, 105, 32, { align: "center" });

            doc.setLineWidth(0.8);
            doc.line(20, 36, 190, 36);
            doc.setLineWidth(0.3);
            doc.line(20, 37.5, 190, 37.5);

            // Paragraf Pembuka
            doc.setFont("helvetica", "normal");
            doc.setFontSize(10.5);
            const pembuka = `Pada hari ini, ${d.tgl}, telah dilaksanakan pemungutan dan penghitungan suara Pemilihan Ketua dan Wakil Ketua OSIS Masa Bakti ${identitas.tahun} secara daring (E-Pemilos) dengan rincian hasil sebagai berikut:`;
            const splitPembuka = doc.splitTextToSize(pembuka, 170);
            doc.text(splitPembuka, 20, 46);

            // Daftar Statistik DPT
            doc.text(`• Jumlah Daftar Pemilih Tetap (DPT) : ${d.totalDPT} Pemilih (${d.jmlSiswa} Siswa & ${d.jmlGuru} Guru/Karyawan)`, 24, 60);
            doc.text(`• Jumlah Suara Sah Masuk : ${d.totalSuara} Suara`, 24, 66);
            doc.text(`• Jumlah Tidak Menggunakan Hak Pilih : ${d.belumMemilih} Pemilih`, 24, 72);

            // Tabel Perolehan Suara
            doc.autoTable({
                startY: 79,
                margin: { left: 20, right: 20 },
                head: [['No. Urut', 'Nama Pasangan Calon Ketua & Wakil Ketua OSIS', 'Perolehan Suara', 'Persentase']],
                body: d.rows.map(r => [r.no, r.nama, `${r.suara} Suara`, r.persen]),
                theme: 'grid',
                headStyles: { fillColor: [30, 58, 138], textColor: 255, fontStyle: 'bold', halign: 'center' },
                columnStyles: {
                    0: { halign: 'center', cellWidth: 22 },
                    1: { halign: 'left' },
                    2: { halign: 'center', cellWidth: 38, fontStyle: 'bold' },
                    3: { halign: 'center', cellWidth: 30 }
                },
                styles: { fontSize: 10, cellPadding: 3.5, lineColor: [0, 0, 0], lineWidth: 0.2 }
            });

            let finalY = doc.lastAutoTable.finalY + 10;

            if (d.totalSuara > 0 && d.pemenang) {
                const kesimpulan = `Berdasarkan hasil rekapitulasi suara sah di atas, pasangan calon dengan perolehan suara terbanyak adalah Paslon Nomor Urut 0${d.pemenang.no} (${d.pemenang.nama}) dengan total ${d.suaraTertinggi} suara.`;
                const splitKesimpulan = doc.splitTextToSize(kesimpulan, 170);
                doc.setFont("helvetica", "bold");
                doc.text(splitKesimpulan, 20, finalY);
                finalY += splitKesimpulan.length * 5.5 + 4;
            }

            doc.setFont("helvetica", "normal");
            doc.text("Demikian berita acara ini dibuat dengan sebenar-benarnya untuk dipergunakan sebagaimana mestinya.", 20, finalY);

            // Kolom Tanda Tangan
            const ttdY = finalY + 16;
            doc.text("Mengetahui,", 55, ttdY, { align: "center" });
            doc.setFont("helvetica", "bold");
            doc.text("Pembina OSIS / Urusan Kesiswaan", 55, ttdY + 5, { align: "center" });
            doc.text(identitas.pembina, 55, ttdY + 28, { align: "center" });
            doc.setFont("helvetica", "normal");
            doc.text(`NIP. ${identitas.nip}`, 55, ttdY + 33, { align: "center" });

            doc.text("Menyetujui,", 155, ttdY, { align: "center" });
            doc.setFont("helvetica", "bold");
            doc.text("Ketua Panitia Pemilos", 155, ttdY + 5, { align: "center" });
            doc.text(identitas.ketuaPanitia, 155, ttdY + 28, { align: "center" });

            doc.save(`Berita-Acara-Pemilos-${identitas.sekolah.replace(/\s+/g, '-')}.pdf`);
            tampilkanToast("File PDF Berita Acara berhasil diunduh!");
        }

        function buildBeritaAcaraHTMLBody() {
            const d = getRekapData();
            let barisPaslon = "";
            d.rows.forEach(r => {
                barisPaslon += `
                    <tr>
                        <td style="border:1px solid #000; padding:8px; text-align:center; font-weight:bold;">${r.no}</td>
                        <td style="border:1px solid #000; padding:8px;">${r.nama}</td>
                        <td style="border:1px solid #000; padding:8px; text-align:center; font-weight:bold;">${r.suara}</td>
                        <td style="border:1px solid #000; padding:8px; text-align:center;">${r.persen}</td>
                    </tr>
                `;
            });

            const kesimpulanHTML = (d.totalSuara > 0 && d.pemenang)
                ? `<p style="margin:14px 0; padding:10px; border:1px solid #000; background:#f8fafc;">Berdasarkan hasil rekapitulasi suara sah di atas, pasangan calon dengan perolehan suara terbanyak adalah <strong>Paslon Nomor Urut 0${d.pemenang.no} (${d.pemenang.nama})</strong> dengan perolehan <strong>${d.suaraTertinggi} suara</strong>.</p>`
                : ``;

            return `
                <div style="text-align:center; border-bottom:3px double #000; padding-bottom:10px; margin-bottom:20px;">
                    <div style="font-size:11pt; font-weight:bold;">ORGANISASI SISWA INTRA SEKOLAH (OSIS)</div>
                    <h2 style="margin:4px 0; font-size:16pt; text-transform:uppercase;">${identitas.sekolah}</h2>
                    <h3 style="margin:4px 0 0; font-size:12pt; text-transform:uppercase;">BERITA ACARA REKAPITULASI PERHITUNGAN SUARA<br>PEMILIHAN KETUA DAN WAKIL KETUA OSIS MASA BAKTI ${identitas.tahun}</h3>
                </div>
                <p style="line-height:1.6; text-align:justify; font-size:11pt;">
                    Pada hari ini, <strong>${d.tgl}</strong>, telah dilaksanakan pemungutan dan penghitungan suara Pemilihan Ketua dan Wakil Ketua OSIS Masa Bakti <strong>${identitas.tahun}</strong> secara daring (E-Pemilos) dengan rincian sebagai berikut:
                </p>
                <ul style="line-height:1.8; margin:12px 0; font-size:11pt;">
                    <li>Jumlah Daftar Pemilih Tetap (DPT): <strong>${d.totalDPT} Pemilih</strong> (${d.jmlSiswa} Siswa &amp; ${d.jmlGuru} Guru/Karyawan)</li>
                    <li>Jumlah Suara Sah Masuk: <strong>${d.totalSuara} Suara</strong></li>
                    <li>Jumlah Pemilih Tidak Menggunakan Hak Pilih: <strong>${d.belumMemilih} Pemilih</strong></li>
                </ul>
                <table style="width:100%; border-collapse:collapse; margin:18px 0; font-size:11pt;">
                    <thead>
                        <tr style="background:#f1f5f9;">
                            <th style="border:1px solid #000; padding:8px; width:80px;">No. Urut</th>
                            <th style="border:1px solid #000; padding:8px; text-align:left;">Nama Pasangan Calon Ketua &amp; Wakil Ketua OSIS</th>
                            <th style="border:1px solid #000; padding:8px; width:130px;">Perolehan Suara</th>
                            <th style="border:1px solid #000; padding:8px; width:110px;">Persentase</th>
                        </tr>
                    </thead>
                    <tbody>${barisPaslon}</tbody>
                </table>
                ${kesimpulanHTML}
                <p style="line-height:1.6; font-size:11pt;">Demikian berita acara ini dibuat dengan sebenar-benarnya untuk dipergunakan sebagaimana mestinya.</p>
                <table style="width:100%; margin-top:40px; text-align:center; font-size:11pt; border:none;">
                    <tr>
                        <td style="width:50%; border:none;">
                            Mengetahui,<br><strong>Pembina OSIS / Urusan Kesiswaan</strong><br><br><br><br>
                            <strong><u>${identitas.pembina}</u></strong><br>NIP. ${identitas.nip}
                        </td>
                        <td style="width:50%; border:none;">
                            Menyetujui,<br><strong>Ketua Panitia Pemilos</strong><br><br><br><br>
                            <strong><u>${identitas.ketuaPanitia}</u></strong>
                        </td>
                    </tr>
                </table>
            `;
        }

        function eksporBeritaAcaraWord() {
            const wordHTML = `
                <html xmlns:o='urn:schemas-microsoft-com:office:office' xmlns:w='urn:schemas-microsoft-com:office:word' xmlns='http://www.w3.org/TR/REC-html40'>
                <head><meta charset="utf-8"><title>Berita Acara Pemilos</title></head>
                <body style="font-family:'Times New Roman',serif;">
                    ${buildBeritaAcaraHTMLBody()}
                </body>
                </html>
            `;
            const blob = new Blob(['\ufeff', wordHTML], { type: 'application/msword;charset=utf-8' });
            downloadBlobFile(blob, `Berita-Acara-Pemilos-${identitas.sekolah.replace(/\s+/g, '-')}.doc`);
            tampilkanToast("File Microsoft Word (.doc) Berita Acara berhasil diunduh!");
        }

        function eksporBeritaAcaraExcel() {
            const d = getRekapData();
            let rowsHTML = "";
            d.rows.forEach(r => {
                rowsHTML += `
                    <tr>
                        <td style="border:1px solid #000; text-align:center;">${r.no}</td>
                        <td style="border:1px solid #000;">${r.nama}</td>
                        <td style="border:1px solid #000; text-align:center; font-weight:bold;">${r.suara}</td>
                        <td style="border:1px solid #000; text-align:center;">${r.persen}</td>
                    </tr>
                `;
            });

            const excelHTML = `
                <html xmlns:o="urn:schemas-microsoft-com:office:office" xmlns:x="urn:schemas-microsoft-com:office:excel" xmlns="http://www.w3.org/TR/REC-html40">
                <head><meta charset="UTF-8"></head>
                <body>
                    <table>
                        <tr><td colspan="4" style="font-weight:bold; font-size:14pt;">REKAPITULASI HASIL PEMILOS MASA BAKTI ${identitas.tahun} - ${identitas.sekolah}</td></tr>
                        <tr><td colspan="4">Tanggal: ${d.tgl}</td></tr>
                        <tr><td colspan="4"></td></tr>
                        <tr><td colspan="2" style="font-weight:bold;">Total DPT (Token)</td><td colspan="2">${d.totalDPT} Pemilih (${d.jmlSiswa} Siswa, ${d.jmlGuru} Guru/Karyawan)</td></tr>
                        <tr><td colspan="2" style="font-weight:bold;">Total Suara Masuk</td><td colspan="2">${d.totalSuara} Suara</td></tr>
                        <tr><td colspan="2" style="font-weight:bold;">Belum Memilih</td><td colspan="2">${d.belumMemilih} Pemilih</td></tr>
                        <tr><td colspan="4"></td></tr>
                        <tr style="background-color:#1e3a8a; color:#ffffff; font-weight:bold;">
                            <th style="border:1px solid #000;">No. Urut</th>
                            <th style="border:1px solid #000;">Nama Pasangan Calon</th>
                            <th style="border:1px solid #000;">Perolehan Suara</th>
                            <th style="border:1px solid #000;">Persentase</th>
                        </tr>
                        ${rowsHTML}
                    </table>
                </body>
                </html>
            `;
            const blob = new Blob(['\ufeff', excelHTML], { type: 'application/vnd.ms-excel;charset=utf-8' });
            downloadBlobFile(blob, `Rekap-Suara-Pemilos-${identitas.sekolah.replace(/\s+/g, '-')}.xls`);
            tampilkanToast("File Microsoft Excel (.xls) Rekap Suara berhasil diunduh!");
        }

        // =========================================================
        // MODAL PRATINJAU DOKUMEN
        // =========================================================
        function bukaPratinjauCetakToken() {
            modePratinjauAktif = "TOKEN";
            const listCetak = getFilteredTokens();
            let html = `
                <div style="text-align:center; border-bottom:2px solid #000; padding-bottom:8px; margin-bottom:14px;">
                    <h2 style="margin:0; font-size:16px; text-transform:uppercase; font-weight:800;">KARTU TOKEN PEMILIHAN KETUA &amp; WAKIL KETUA OSIS</h2>
                    <p style="margin:3px 0 0; font-size:12px; font-weight:bold;">${identitas.sekolah} &bull; MASA BAKTI ${identitas.tahun}</p>
                </div>
                <div style="display:grid; grid-template-columns:repeat(4, 1fr); gap:8px;">
            `;
            listCetak.forEach(t => {
                const labelKat = t.kategori === "SISWA" ? "PEMILIH: SISWA" : "GURU & KARYAWAN";
                html += `
                    <div style="border:1px dashed #333; padding:8px 6px; text-align:center; border-radius:4px; background:#fff;">
                        <div style="font-size:10px; font-weight:bold;">E-PEMILOS OSIS</div>
                        <div style="font-size:9px; color:#333; margin-top:2px;">${labelKat}</div>
                        <div style="font-family:monospace; font-size:15px; font-weight:900; letter-spacing:1.5px; margin:5px 0; border-top:1px solid #999; border-bottom:1px solid #999; padding:3px 0;">
                            ${t.kode}
                        </div>
                        <div style="font-size:8px; color:#555;">Gunakan 1x di Bilik Suara</div>
                    </div>
                `;
            });
            html += `</div>`;

            document.getElementById('judul-modal-cetak').innerText = `Pratinjau Kartu Token (${listCetak.length} Kartu)`;
            document.getElementById('konten-pratinjau-cetak').innerHTML = html;
            document.getElementById('modal-pratinjau-cetak').classList.remove('hidden');
        }

        function bukaPratinjauBeritaAcara() {
            modePratinjauAktif = "BERITA_ACARA";
            document.getElementById('judul-modal-cetak').innerText = "Pratinjau Berita Acara Rekapitulasi Suara";
            document.getElementById('konten-pratinjau-cetak').innerHTML = buildBeritaAcaraHTMLBody();
            document.getElementById('modal-pratinjau-cetak').classList.remove('hidden');
        }

        function unduhDariPratinjauPDF() {
            if (modePratinjauAktif === "TOKEN") eksporTokenPDF();
            else eksporBeritaAcaraPDF();
        }

        function unduhDariPratinjauWord() {
            if (modePratinjauAktif === "TOKEN") eksporTokenWord();
            else eksporBeritaAcaraWord();
        }

        function unduhDariPratinjauExcel() {
            if (modePratinjauAktif === "TOKEN") eksporTokenExcel();
            else eksporBeritaAcaraExcel();
        }

        // =========================================================
        // UTILITAS NAVIGASI & MODAL
        // =========================================================
        function tampilkanView(idView) {
            ['view-login', 'view-bilik', 'view-thanks', 'view-hasil-publik', 'view-admin'].forEach(id => {
                document.getElementById(id).classList.add('hidden');
            });
            document.getElementById(idView).classList.remove('hidden');
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        function tutupModal(idModal) {
            document.getElementById(idModal).classList.add('hidden');
        }

        function bukaModalKonfirmasi(judul, pesan, onConfirm) {
            document.getElementById('modal-konf-judul').innerText = judul;
            document.getElementById('modal-konf-pesan').innerText = pesan;
            aksiKonfirmasiAktif = onConfirm;
            document.getElementById('modal-konfirmasi').classList.remove('hidden');
        }

        document.getElementById('modal-konf-ya').onclick = function() {
            tutupModal('modal-konfirmasi');
            if (typeof aksiKonfirmasiAktif === 'function') aksiKonfirmasiAktif();
        };

        // Ekspos fungsi ke global window agar atribut onclick HTML tetap bekerja di dalam <script type="module">
        Object.assign(window, {
            bukaModalAdmin,
            verifikasiAdmin,
            keluarAdmin,
            pilihTabAdmin,
            verifikasiToken,
            konfirmasiCoblos,
            batalPilih,
            kembaliKeDepan,
            tampilkanHasilPublik,
            prosesUploadFoto,
            simpanSemuaPaslon,
            simpanIdentitas,
            ubahKataSandiAdmin,
            konfirmasiGenerateUlangToken,
            renderTabelToken,
            konfirmasiResetSatuToken,
            bukaModalTambahToken,
            eksekusiTambahToken,
            toggleStatusPemilu,
            bukaModalKonfirmasi,
            eksekusiResetSemua,
            eksporBackupJSON,
            prosesRestoreJSON,
            eksporTokenPDF,
            eksporTokenWord,
            eksporTokenExcel,
            bukaPratinjauCetakToken,
            eksporBeritaAcaraPDF,
            eksporBeritaAcaraWord,
            eksporBeritaAcaraExcel,
            bukaPratinjauBeritaAcara,
            unduhDariPratinjauPDF,
            unduhDariPratinjauWord,
            unduhDariPratinjauExcel,
            tutupModal,
            bukaModalConfigServer,
            simpanKonfigurasiServerManual
        });

        window.onload = function() {
            initApp();
        };
    </script>
</body>
</html>
