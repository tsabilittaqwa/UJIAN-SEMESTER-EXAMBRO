# UJIAN-SEMESTER-EXAMBRO
SEMESTER GANJIL
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>EXAM BROWSER - MIS. SABILIT TAQWA</title>
    
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    
    <!-- Font Inter & Amiri (untuk sentuhan kaligrafi/islami) -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Amiri:wght@700&family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    
    <!-- Font Awesome untuk Ikon -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    
    <!-- HTML5-QRCode Library untuk Scan Barcode/QR Code -->
    <script src="https://unpkg.com/html5-qrcode" type="text/javascript"></script>

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        arabic: ['Amiri', 'serif'],
                    },
                    colors: {
                        emerald: {
                            850: '#064e3b',
                            950: '#022c22',
                        },
                        gold: {
                            400: '#fbbf24',
                            500: '#f59e0b',
                            600: '#d97706',
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* Mencegah seleksi teks dan pull-to-refresh di mobile */
        body {
            -webkit-user-select: none;
            -moz-user-select: none;
            -ms-user-select: none;
            user-select: none;
            overscroll-behavior-y: contain;
            background-color: #f0fdf4;
        }

        /* Izinkan seleksi hanya pada input form */
        input, textarea {
            -webkit-user-select: text;
            -moz-user-select: text;
            -ms-user-select: text;
            user-select: text;
        }

        /* Pola Geometris Islami Halus pada Background */
        .islamic-pattern {
            background-color: #064e3b;
            background-image: radial-gradient(#fbbf24 0.75px, transparent 0.75px), radial-gradient(#fbbf24 0.75px, #064e3b 0.75px);
            background-size: 30px 30px;
            background-position: 0 0, 15px 15px;
        }

        /* Kustomisasi tampilan scanner QR */
        #qr-reader {
            border: none !important;
            border-radius: 1rem;
            overflow: hidden;
        }
        #qr-reader video {
            border-radius: 0.75rem;
            object-fit: cover;
        }
        #qr-reader__dashboard_section_csr button {
            background-color: #059669 !important;
            color: white !important;
            padding: 0.5rem 1rem !important;
            border-radius: 0.5rem !important;
            font-weight: 600 !important;
            border: none !important;
            margin: 0.25rem !important;
            cursor: pointer;
        }
        #qr-reader__dashboard_section_swaplink {
            color: #059669 !important;
            text-decoration: underline !important;
            font-size: 0.875rem !important;
        }

        /* Efek Blur saat pelanggaran terjadi */
        .exam-blurred {
            filter: blur(20px) brightness(0.3);
            pointer-events: none;
            transition: all 0.2s ease;
        }

        /* Animasi berkedip untuk alarm */
        @keyframes pulseRed {
            0%, 100% { background-color: rgba(185, 28, 28, 0.95); }
            50% { background-color: rgba(127, 29, 29, 0.98); }
        }
        .alarm-bg {
            animation: pulseRed 1s infinite;
        }
    </style>
</head>
<body class="min-h-screen flex flex-col text-slate-800 antialiased overflow-x-hidden">

    <script>
        // Definisikan fungsi awal yang dipanggil oleh atribut inline HTML sebelum script utama selesai dimuat
        function hideIframeLoader() {
            const loader = document.getElementById('iframe-loader');
            if (loader) {
                loader.classList.add('hidden');
            }
        }
    </script>

    <!-- =====================================================================
         1. HALAMAN UTAMA / LOBBY UJIAN (SEBELUM UJIAN DIMULAI)
    ====================================================================== -->
    <div id="lobby-screen" class="flex-1 flex flex-col">
        
        <!-- Header Islami Modern -->
        <header class="islamic-pattern text-white shadow-lg border-b-4 border-amber-400 relative">
            <div class="bg-emerald-950/85 backdrop-blur-sm">
                <div class="max-w-5xl mx-auto px-4 py-4 sm:py-5 flex flex-col sm:flex-row items-center justify-between gap-4">
                    
                    <!-- Logo & Nama Madrasah -->
                    <div class="flex items-center gap-3.5 text-center sm:text-left">
                        <div class="w-14 h-14 rounded-2xl bg-gradient-to-br from-amber-400 to-amber-600 p-0.5 shadow-lg shrink-0 mx-auto sm:mx-0">
                            <div class="w-full h-full bg-emerald-900 rounded-[14px] flex items-center justify-center">
                                <i class="fa-solid fa-mosque text-2xl text-amber-400"></i>
                            </div>
                        </div>
                        <div>
                            <div class="flex items-center justify-center sm:justify-start gap-2">
                                <span class="px-2 py-0.5 text-[10px] font-bold uppercase tracking-wider bg-amber-400/20 text-amber-300 border border-amber-400/40 rounded-full">
                                    Sistem Ujian Terpadu
                                </span>
                            </div>
                            <h1 class="text-lg sm:text-2xl font-extrabold tracking-tight text-white mt-0.5">
                                EXAM BROWSER
                            </h1>
                            <p class="text-xs sm:text-sm font-semibold text-amber-400 tracking-wide">
                                MIS. SABILIT TAQWA
                            </p>
                        </div>
                    </div>

                    <!-- Status Bar Real-time (Jam, Koneksi, Keamanan) -->
                    <div class="flex flex-wrap items-center justify-center gap-2 sm:gap-3 bg-emerald-900/90 border border-emerald-700/70 px-3.5 py-2 rounded-xl shadow-inner text-xs">
                        <!-- Jam Digital -->
                        <div class="flex items-center gap-1.5 text-emerald-100 font-mono font-semibold pr-2 border-r border-emerald-700">
                            <i class="fa-regular fa-clock text-amber-400"></i>
                            <span id="live-clock">00:00:00</span>
                        </div>
                        
                        <!-- Status Koneksi -->
                        <div id="connection-badge" class="flex items-center gap-1.5 px-2 py-0.5 rounded-md bg-emerald-800 text-emerald-300 font-medium">
                            <span class="w-2 h-2 rounded-full bg-emerald-400 animate-ping"></span>
                            <span id="connection-text">Online</span>
                        </div>

                        <!-- Status Keamanan -->
                        <div class="flex items-center gap-1.5 px-2 py-0.5 rounded-md bg-amber-500/20 text-amber-300 border border-amber-500/30 font-medium">
                            <i class="fa-solid fa-shield-halved text-amber-400"></i>
                            <span>Lockdown Siap</span>
                        </div>
                    </div>

                </div>
            </div>
        </header>

        <!-- Konten Utama Lobby -->
        <main class="flex-1 max-w-5xl w-full mx-auto px-4 py-6 sm:py-8">
            
            <!-- Salam Pembuka -->
            <div class="bg-white rounded-2xl p-4 sm:p-5 shadow-sm border border-emerald-100 mb-6 flex flex-col sm:flex-row items-center justify-between gap-4">
                <div class="flex items-center gap-3.5">
                    <div class="w-11 h-11 rounded-xl bg-emerald-100 text-emerald-700 flex items-center justify-center shrink-0 text-xl">
                        <i class="fa-solid fa-book-quran"></i>
                    </div>
                    <div>
                        <p class="font-arabic text-lg text-emerald-800 leading-none mb-1">بِسْمِ اللَّهِ الرَّحْمَنِ الرَّحِيم</p>
                        <p class="text-xs sm:text-sm text-slate-600">
                            Selamat datang di aplikasi ujian resmi <strong>MIS. SABILIT TAQWA</strong>. Kerjakan ujian dengan jujur, tenang, dan penuh tanggung jawab.
                        </p>
                    </div>
                </div>
                <button onclick="openSettingsModal()" class="w-full sm:w-auto shrink-0 px-3.5 py-2 text-xs font-semibold text-emerald-800 bg-emerald-50 hover:bg-emerald-100 border border-emerald-200 rounded-xl transition flex items-center justify-center gap-2">
                    <i class="fa-solid fa-user-shield"></i>
                    <span>Pengaturan Pengawas</span>
                </button>
            </div>

            <!-- Grid Metode Akses Ujian -->
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
                
                <!-- Kolom Kiri: Scanner QR Code / Barcode (7 Kolom) -->
                <div class="lg:col-span-7 bg-white rounded-2xl shadow-md border border-emerald-100 overflow-hidden flex flex-col">
                    <div class="bg-gradient-to-r from-emerald-800 to-emerald-700 px-5 py-3.5 flex items-center justify-between text-white">
                        <div class="flex items-center gap-2.5">
                            <i class="fa-solid fa-qrcode text-amber-400 text-lg"></i>
                            <h2 class="font-bold text-sm sm:text-base">Scan QR Code / Barcode Ujian</h2>
                        </div>
                        <span class="text-[11px] bg-white/15 px-2.5 py-0.5 rounded-full">Kamera Otomatis</span>
                    </div>

                    <div class="p-5 flex-1 flex flex-col items-center justify-center">
                        <!-- Area Kamera Scanner -->
                        <div class="w-full max-w-md bg-slate-900 rounded-2xl p-2 shadow-inner relative min-h-[260px] flex flex-col items-center justify-center">
                            <div id="qr-reader" class="w-full"></div>
                            
                            <!-- Placeholder sebelum kamera aktif -->
                            <div id="camera-placeholder" class="text-center p-6 text-slate-300">
                                <div class="w-16 h-16 rounded-full bg-emerald-500/20 text-emerald-400 flex items-center justify-center mx-auto mb-3 text-2xl border border-emerald-500/30">
                                    <i class="fa-solid fa-camera"></i>
                                </div>
                                <p class="text-sm font-semibold text-white mb-1">Kamera Pemindai Belum Aktif</p>
                                <p class="text-xs text-slate-400 mb-4">Arahkan kamera ke QR Code soal Google Form yang dibagikan oleh Pengawas.</p>
                                <button id="btn-start-scan" onclick="startQRScanner()" class="px-5 py-2.5 bg-gradient-to-r from-emerald-600 to-emerald-500 hover:from-emerald-500 hover:to-emerald-400 text-white font-semibold text-sm rounded-xl shadow-lg shadow-emerald-900/30 transition transform active:scale-95 inline-flex items-center gap-2">
                                    <i class="fa-solid fa-expand"></i>
                                    <span>Aktifkan Kamera & Scan QR</span>
                                </button>
                            </div>
                        </div>

                        <!-- Kontrol Kamera saat aktif -->
                        <div id="camera-controls" class="hidden mt-4 flex flex-wrap items-center justify-center gap-2 w-full">
                            <button onclick="stopQRScanner()" class="px-4 py-2 bg-rose-100 hover:bg-rose-200 text-rose-700 font-semibold text-xs rounded-xl transition flex items-center gap-1.5">
                                <i class="fa-solid fa-video-slash"></i>
                                <span>Matikan Kamera</span>
                            </button>
                            <label class="px-4 py-2 bg-slate-100 hover:bg-slate-200 text-slate-700 font-semibold text-xs rounded-xl transition flex items-center gap-1.5 cursor-pointer">
                                <i class="fa-solid fa-image"></i>
                                <span>Pilih Gambar QR dari Galeri</span>
                                <input type="file" id="qr-input-file" accept="image/*" class="hidden" onchange="scanQRFromFile(event)">
                            </label>
                        </div>

                        <p class="text-[11px] text-slate-500 text-center mt-4">
                            <i class="fa-solid fa-circle-info text-emerald-600 mr-1"></i>
                            Mendukung QR Code standar Google Form maupun tautan ujian madrasah.
                        </p>
                    </div>
                </div>

                <!-- Kolom Kanan: Input Manual URL / Token & Tata Tertib (5 Kolom) -->
                <div class="lg:col-span-5 flex flex-col gap-6">
                    
                    <!-- Card Input Token / URL Manual -->
                    <div class="bg-white rounded-2xl shadow-md border border-emerald-100 overflow-hidden">
                        <div class="bg-gradient-to-r from-amber-600 to-amber-500 px-5 py-3.5 flex items-center gap-2.5 text-white">
                            <i class="fa-solid fa-key text-white text-base"></i>
                            <h2 class="font-bold text-sm sm:text-base">Akses Token / Tautan Manual</h2>
                        </div>

                        <div class="p-5 space-y-4">
                            <div>
                                <label for="exam-input" class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-1.5">
                                    Masukkan Kode Token atau URL Google Form
                                </label>
                                <div class="relative">
                                    <span class="absolute inset-y-0 left-0 pl-3.5 flex items-center text-slate-400">
                                        <i class="fa-solid fa-link"></i>
                                    </span>
                                    <input type="text" id="exam-input" 
                                        placeholder="Contoh: UJI2026 atau https://forms.gle/..." 
                                        class="w-full pl-10 pr-4 py-3 bg-slate-50 border border-slate-300 rounded-xl text-sm focus:outline-none focus:ring-2 focus:ring-emerald-500 focus:border-emerald-500 transition font-medium"
                                        onkeypress="if(event.key === 'Enter') handleManualStart()">
                                </div>
                                <div class="mt-2 flex items-center justify-between text-[11px] text-slate-500">
                                    <span>Token Demo: <button type="button" onclick="fillDemoToken()" class="font-mono font-bold text-emerald-700 bg-emerald-50 px-1.5 py-0.5 rounded border border-emerald-200 hover:bg-emerald-100">UJI2026</button></span>
                                    <span>PIN Pengawas: <strong class="font-mono text-slate-700" id="display-default-pin">123456</strong></span>
                                </div>
                            </div>

                            <button onclick="handleManualStart()" class="w-full py-3.5 px-4 bg-gradient-to-r from-emerald-800 to-emerald-700 hover:from-emerald-700 hover:to-emerald-600 text-white font-bold text-sm rounded-xl shadow-lg shadow-emerald-900/20 transition transform active:scale-[0.98] flex items-center justify-center gap-2">
                                <i class="fa-solid fa-lock"></i>
                                <span>MULAI UJIAN (MODE TERKUNCI)</span>
                            </button>
                        </div>
                    </div>

                    <!-- Card Tata Tertib & Fitur Keamanan -->
                    <div class="bg-emerald-900 text-emerald-50 rounded-2xl p-5 shadow-md border border-emerald-800 flex-1">
                        <h3 class="font-bold text-sm text-amber-400 flex items-center gap-2 mb-3">
                            <i class="fa-solid fa-triangle-exclamation"></i>
                            <span>PERATURAN KEAMANAN UJIAN</span>
                        </h3>
                        <ul class="space-y-2.5 text-xs text-emerald-100/90 leading-relaxed">
                            <li class="flex items-start gap-2">
                                <i class="fa-solid fa-check-circle text-amber-400 mt-0.5 shrink-0"></i>
                                <span>Aplikasi otomatis masuk ke mode <strong>Layar Penuh (Fullscreen)</strong> saat ujian dimulai.</span>
                            </li>
                            <li class="flex items-start gap-2">
                                <i class="fa-solid fa-check-circle text-amber-400 mt-0.5 shrink-0"></i>
                                <span>Dilarang membuka aplikasi lain, pindah tab, split-screen, atau mengambil screenshot.</span>
                            </li>
                            <li class="flex items-start gap-2">
                                <i class="fa-solid fa-check-circle text-amber-400 mt-0.5 shrink-0"></i>
                                <span>Pelanggaran terdeteksi otomatis dengan <strong>Alarm Peringatan</strong>. Maksimal <strong>3x pelanggaran</strong> ujian akan diblokir permanen.</span>
                            </li>
                            <li class="flex items-start gap-2">
                                <i class="fa-solid fa-check-circle text-amber-400 mt-0.5 shrink-0"></i>
                                <span>Untuk mengakhiri ujian, wajib memasukkan <strong>PIN Pengawas</strong>.</span>
                            </li>
                        </ul>
                    </div>

                </div>
            </div>
        </main>

        <!-- Footer -->
        <footer class="bg-white border-t border-emerald-100 py-4 px-4 text-center text-xs text-slate-500">
            <p>&copy; <span id="year-now">2026</span> <strong>MIS. SABILIT TAQWA</strong> &bull; Sistem Exam Browser Anti-Curang v2.5</p>
        </footer>
    </div>

    <!-- =====================================================================
         2. HALAMAN UJIAN AKTIF (LOCKDOWN MODE + IFRAME GOOGLE FORM)
    ====================================================================== -->
    <div id="exam-screen" class="hidden fixed inset-0 z-40 bg-slate-900 flex flex-col">
        
        <!-- Toolbar Atas Minimalis -->
        <header class="bg-emerald-950 text-white border-b-2 border-amber-500 px-3 sm:px-5 py-2.5 flex items-center justify-between gap-2 shadow-md shrink-0 z-50">
            
            <!-- Kiri: Identitas Madrasah & Status -->
            <div class="flex items-center gap-2.5 min-w-0">
                <div class="w-8 h-8 rounded-lg bg-amber-500/20 border border-amber-400/40 flex items-center justify-center text-amber-400 shrink-0">
                    <i class="fa-solid fa-mosque text-sm"></i>
                </div>
                <div class="truncate">
                    <h1 class="text-xs sm:text-sm font-extrabold tracking-wide text-white truncate">MIS. SABILIT TAQWA</h1>
                    <div class="flex items-center gap-1.5 text-[10px] text-emerald-300">
                        <span class="w-1.5 h-1.5 rounded-full bg-emerald-400 animate-pulse"></span>
                        <span>Mode Terkunci Aktif</span>
                    </div>
                </div>
            </div>

            <!-- Tengah: Timer Ujian & Penghitung Pelanggaran -->
            <div class="flex items-center gap-2 sm:gap-4">
                <!-- Timer Durasi -->
                <div class="bg-emerald-900/90 border border-emerald-700 px-2.5 py-1 rounded-lg flex items-center gap-1.5 text-xs font-mono font-bold text-amber-300">
                    <i class="fa-solid fa-stopwatch text-amber-400"></i>
                    <span id="exam-timer">00:00:00</span>
                </div>

                <!-- Indikator Pelanggaran -->
                <div id="violation-badge" class="bg-emerald-900/90 border border-emerald-700 px-2.5 py-1 rounded-lg flex items-center gap-1.5 text-xs font-bold text-emerald-200 transition-colors">
                    <i class="fa-solid fa-shield-virus"></i>
                    <span>Pelanggaran: <span id="violation-count">0</span>/3</span>
                </div>
            </div>

            <!-- Kanan: Tombol Refresh & Selesai/Keluar -->
            <div class="flex items-center gap-1.5 sm:gap-2 shrink-0">
                <button onclick="reloadExamFrame()" title="Muat Ulang Soal" class="p-2 sm:px-3 sm:py-1.5 bg-emerald-800 hover:bg-emerald-700 text-emerald-100 rounded-lg text-xs font-semibold transition flex items-center gap-1.5">
                    <i class="fa-solid fa-rotate-right"></i>
                    <span class="hidden md:inline">Refresh</span>
                </button>
                <button onclick="requestExitExam()" class="px-3 py-1.5 bg-rose-600 hover:bg-rose-500 text-white rounded-lg text-xs font-bold shadow transition flex items-center gap-1.5">
                    <i class="fa-solid fa-right-from-bracket"></i>
                    <span>Selesai / Keluar</span>
                </button>
            </div>
        </header>

        <!-- Area Iframe Google Form -->
        <div id="iframe-wrapper" class="flex-1 relative bg-white w-full h-full overflow-hidden">
            <!-- Loading Spinner saat memuat form -->
            <div id="iframe-loader" class="absolute inset-0 bg-emerald-50 flex flex-col items-center justify-center z-10">
                <div class="w-12 h-12 border-4 border-emerald-200 border-t-emerald-700 rounded-full animate-spin mb-3"></div>
                <p class="text-sm font-bold text-emerald-900">Memuat Lembar Soal Ujian...</p>
                <p class="text-xs text-slate-500 mt-1">Pastikan koneksi internet stabil</p>
            </div>

            <iframe id="exam-iframe" 
                src="about:blank" 
                class="w-full h-full border-0" 
                sandbox="allow-scripts allow-same-origin allow-forms allow-popups allow-modals"
                onload="hideIframeLoader()">
            </iframe>
        </div>
    </div>

    <!-- =====================================================================
         3. OVERLAY PERINGATAN PELANGGARAN (VIOLATION WARNING MODAL)
    ====================================================================== -->
    <div id="violation-overlay" class="hidden fixed inset-0 z-50 alarm-bg backdrop-blur-md flex items-center justify-center p-4">
        <div class="bg-white rounded-3xl max-w-md w-full p-6 sm:p-8 text-center shadow-2xl border-4 border-rose-500 transform transition-all">
            <div class="w-20 h-20 rounded-full bg-rose-100 text-rose-600 flex items-center justify-center mx-auto mb-4 text-4xl animate-bounce">
                <i class="fa-solid fa-triangle-exclamation"></i>
            </div>
            
            <span class="px-3 py-1 bg-rose-100 text-rose-700 text-xs font-extrabold uppercase tracking-wider rounded-full">
                Peringatan Keamanan Sistem
            </span>
            
            <h2 class="text-xl sm:text-2xl font-extrabold text-slate-900 mt-3">
                PELANGGARAN TERDETEKSI!
            </h2>
            
            <p id="violation-reason" class="text-sm text-slate-600 mt-2 font-medium">
                Anda terdeteksi keluar dari mode layar penuh atau berpindah aplikasi!
            </p>

            <div class="my-5 bg-rose-50 border border-rose-200 rounded-2xl p-4">
                <p class="text-xs text-rose-600 font-semibold uppercase">Status Pelanggaran Anda</p>
                <p class="text-3xl font-black text-rose-700 mt-1">
                    <span id="modal-violation-count">1</span> / 3
                </p>
                <p class="text-[11px] text-slate-500 mt-1">
                    Jika mencapai 3 kali pelanggaran, ujian akan otomatis dikunci total!
                </p>
            </div>

            <!-- Log Waktu Pelanggaran -->
            <div class="text-left bg-slate-100 rounded-xl p-3 mb-5 max-h-24 overflow-y-auto text-[11px] font-mono text-slate-600" id="violation-log-list">
                <!-- Diisi otomatis via JS -->
            </div>

            <button onclick="resumeFromViolation()" class="w-full py-3.5 bg-emerald-700 hover:bg-emerald-600 text-white font-bold text-sm rounded-xl shadow-lg transition flex items-center justify-center gap-2">
                <i class="fa-solid fa-expand"></i>
                <span>SAYA MENGERTI & KEMBALI KE UJIAN</span>
            </button>
        </div>
    </div>

    <!-- =====================================================================
         4. OVERLAY BLOKIR TOTAL (JIKA PELANGGARAN >= 3 KALI)
    ====================================================================== -->
    <div id="lockout-overlay" class="hidden fixed inset-0 z-[60] bg-slate-950/95 backdrop-blur-lg flex items-center justify-center p-4">
        <div class="bg-white rounded-3xl max-w-md w-full p-6 sm:p-8 text-center shadow-2xl border-4 border-rose-600">
            <div class="w-20 h-20 rounded-full bg-rose-600 text-white flex items-center justify-center mx-auto mb-4 text-4xl shadow-lg shadow-rose-600/40">
                <i class="fa-solid fa-ban"></i>
            </div>

            <h2 class="text-xl sm:text-2xl font-black text-rose-700 uppercase">
                UJIAN DIBLOKIR KARENA PELANGGARAN
            </h2>
            
            <p class="text-xs sm:text-sm text-slate-600 mt-2 leading-relaxed">
                Sistem keamanan <strong>MIS. SABILIT TAQWA</strong> telah mengunci layar ujian Anda karena telah melakukan pelanggaran sebanyak <strong>3 kali</strong>.
            </p>

            <div class="my-4 text-left bg-slate-100 rounded-xl p-3 max-h-28 overflow-y-auto text-[11px] font-mono text-slate-700 border border-slate-200" id="lockout-log-list">
                <!-- Log lengkap pelanggaran -->
            </div>

            <div class="border-t border-slate-200 pt-4 mt-4">
                <p class="text-xs font-bold text-slate-700 mb-2">
                    <i class="fa-solid fa-user-shield text-emerald-700 mr-1"></i>
                    Area Khusus Pengawas Ujian
                </p>
                <input type="password" id="unlock-pin-input" inputmode="numeric" maxlength="8"
                    placeholder="Masukkan PIN Pengawas untuk Buka Kunci"
                    class="w-full px-4 py-3 text-center tracking-widest font-mono text-base bg-slate-50 border border-slate-300 rounded-xl focus:outline-none focus:ring-2 focus:ring-emerald-600 mb-3"
                    onkeypress="if(event.key === 'Enter') verifySupervisorUnlock()">
                
                <p id="unlock-error-msg" class="hidden text-xs font-bold text-rose-600 mb-2">PIN Pengawas salah!</p>

                <div class="grid grid-cols-2 gap-2">
                    <button onclick="verifySupervisorUnlock('resume')" class="py-3 px-3 bg-emerald-700 hover:bg-emerald-600 text-white font-bold text-xs rounded-xl transition">
                        Reset & Lanjut Ujian
                    </button>
                    <button onclick="verifySupervisorUnlock('exit')" class="py-3 px-3 bg-slate-700 hover:bg-slate-600 text-white font-bold text-xs rounded-xl transition">
                        Keluar ke Lobby
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- =====================================================================
         5. MODAL KONFIRMASI KELUAR UJIAN (PIN PENGAWAS)
    ====================================================================== -->
    <div id="exit-pin-modal" class="hidden fixed inset-0 z-50 bg-slate-900/80 backdrop-blur-sm flex items-center justify-center p-4">
        <div class="bg-white rounded-2xl max-w-sm w-full p-6 shadow-2xl border border-slate-200 text-center">
            <div class="w-14 h-14 rounded-2xl bg-amber-100 text-amber-600 flex items-center justify-center mx-auto mb-3 text-2xl">
                <i class="fa-solid fa-key"></i>
            </div>
            <h3 class="text-lg font-extrabold text-slate-800">Konfirmasi Keluar Ujian</h3>
            <p class="text-xs text-slate-500 mt-1 mb-4">
                Pastikan Anda sudah menekan tombol <strong>Kirim (Submit)</strong> pada Google Form sebelum keluar. Minta Pengawas memasukkan PIN.
            </p>

            <input type="password" id="exit-pin-input" inputmode="numeric" maxlength="8"
                placeholder="••••••"
                class="w-full px-4 py-3 text-center tracking-[0.5em] font-mono text-lg font-bold bg-slate-50 border border-slate-300 rounded-xl focus:outline-none focus:ring-2 focus:ring-emerald-600 mb-2"
                onkeypress="if(event.key === 'Enter') confirmExitWithPin()">
            
            <p id="exit-pin-error" class="hidden text-xs font-bold text-rose-600 mb-3">PIN Pengawas tidak valid!</p>

            <div class="flex gap-2 mt-4">
                <button onclick="closeExitModal()" class="flex-1 py-2.5 bg-slate-100 hover:bg-slate-200 text-slate-700 font-semibold text-xs rounded-xl transition">
                    Batal
                </button>
                <button onclick="confirmExitWithPin()" class="flex-1 py-2.5 bg-rose-600 hover:bg-rose-500 text-white font-bold text-xs rounded-xl shadow transition">
                    Keluar Ujian
                </button>
            </div>
        </div>
    </div>

    <!-- =====================================================================
         6. MODAL PENGATURAN PENGAWAS (CUSTOM PIN & TOKEN)
    ====================================================================== -->
    <div id="settings-modal" class="hidden fixed inset-0 z-50 bg-slate-900/75 backdrop-blur-sm flex items-center justify-center p-4">
        <div class="bg-white rounded-2xl max-w-md w-full p-6 shadow-2xl border border-emerald-100">
            <div class="flex items-center justify-between border-b border-slate-100 pb-3 mb-4">
                <div class="flex items-center gap-2 text-emerald-800 font-bold">
                    <i class="fa-solid fa-user-shield text-lg"></i>
                    <h3>Pengaturan Pengawas / Admin</h3>
                </div>
                <button onclick="closeSettingsModal()" class="text-slate-400 hover:text-slate-600">
                    <i class="fa-solid fa-xmark text-lg"></i>
                </button>
            </div>

            <div class="space-y-4 text-xs">
                <div>
                    <label class="block font-bold text-slate-700 mb-1">Ubah PIN Pengawas (Default: 123456)</label>
                    <input type="text" id="custom-pin-input" maxlength="8" placeholder="Masukkan PIN baru (angka)"
                        class="w-full px-3.5 py-2.5 bg-slate-50 border border-slate-300 rounded-xl font-mono focus:outline-none focus:ring-2 focus:ring-emerald-600">
                </div>

                <div>
                    <label class="block font-bold text-slate-700 mb-1">Atur URL Target untuk Token "UJI2026"</label>
                    <input type="url" id="custom-token-url" placeholder="https://docs.google.com/forms/..."
                        class="w-full px-3.5 py-2.5 bg-slate-50 border border-slate-300 rounded-xl focus:outline-none focus:ring-2 focus:ring-emerald-600">
                    <p class="text-[11px] text-slate-400 mt-1">Siswa cukup mengetik kode <strong>UJI2026</strong> untuk membuka link ini.</p>
                </div>
            </div>

            <div class="flex gap-2 mt-6">
                <button onclick="closeSettingsModal()" class="flex-1 py-2.5 bg-slate-100 hover:bg-slate-200 text-slate-700 font-semibold text-xs rounded-xl">
                    Tutup
                </button>
                <button onclick="saveSupervisorSettings()" class="flex-1 py-2.5 bg-emerald-700 hover:bg-emerald-600 text-white font-bold text-xs rounded-xl shadow">
                    Simpan Pengaturan
                </button>
            </div>
        </div>
    </div>

    <!-- =====================================================================
         7. TOAST NOTIFICATION (PENGGANTI ALERT)
    ====================================================================== -->
    <div id="toast-box" class="hidden fixed bottom-5 left-1/2 -translate-x-1/2 z-[70] bg-slate-900 text-white px-4 py-3 rounded-xl shadow-xl border border-slate-700 text-xs font-medium flex items-center gap-2.5 max-w-sm w-[90%]">
        <i id="toast-icon" class="fa-solid fa-circle-info text-amber-400 text-base"></i>
        <span id="toast-message">Pesan notifikasi</span>
    </div>

    <!-- =====================================================================
         JAVASCRIPT LOGIC (KEAMANAN, QR SCANNER, AUDIO ALARM, LOCKDOWN)
    ====================================================================== -->
    <script>
        // --- KONFIGURASI & STATE APLIKASI ---
        const APP_STATE = {
            isExamActive: false,
            isLockedOut: false,
            isExitModalOpen: false,
            violationCount: 0,
            maxViolations: 3,
            violationLogs: [],
            supervisorPin: localStorage.getItem('exambro_pin') || '123456',
            tokenMap: {
                'UJI2026': localStorage.getItem('exambro_token_url') || 'https://docs.google.com/forms/d/e/1FAIpQLSfD_example_form_mis_sabilit_taqwa/viewform?embedded=true'
            },
            examStartTime: null,
            timerInterval: null,
            initialScreenWidth: window.innerWidth,
            initialScreenHeight: window.innerHeight,
            lastViolationTimestamp: 0,
            html5QrCode: null,
            isScanning: false
        };

        // --- INISIALISASI SAAT HALAMAN DIMUAT ---
        window.addEventListener('DOMContentLoaded', () => {
            document.getElementById('year-now').textContent = new Date().getFullYear();
            document.getElementById('display-default-pin').textContent = APP_STATE.supervisorPin;
            updateClock();
            setInterval(updateClock, 1000);
            setupNetworkListeners();
            setupSecurityListeners();
        });

        // --- JAM DIGITAL & STATUS KONEKSI ---
        function updateClock() {
            const now = new Date();
            const timeStr = now.toLocaleTimeString('id-ID', { hour12: false });
            document.getElementById('live-clock').textContent = timeStr;
        }

        function setupNetworkListeners() {
            const badge = document.getElementById('connection-badge');
            const text = document.getElementById('connection-text');

            const updateStatus = () => {
                if (navigator.onLine) {
                    badge.className = 'flex items-center gap-1.5 px-2 py-0.5 rounded-md bg-emerald-800 text-emerald-300 font-medium';
                    badge.innerHTML = '<span class="w-2 h-2 rounded-full bg-emerald-400 animate-ping"></span><span>Online</span>';
                } else {
                    badge.className = 'flex items-center gap-1.5 px-2 py-0.5 rounded-md bg-rose-900 text-rose-200 font-medium';
                    badge.innerHTML = '<span class="w-2 h-2 rounded-full bg-rose-400"></span><span>Offline</span>';
                    showToast('Koneksi internet terputus! Periksa jaringan Anda.', 'error');
                }
            };

            window.addEventListener('online', updateStatus);
            window.addEventListener('offline', updateStatus);
            updateStatus();
        }

        // --- NOTIFIKASI TOAST (PENGGANTI ALERT) ---
        let toastTimeout;
        function showToast(message, type = 'info') {
            const toast = document.getElementById('toast-box');
            const msgEl = document.getElementById('toast-message');
            const iconEl = document.getElementById('toast-icon');

            msgEl.textContent = message;
            if (type === 'error') {
                iconEl.className = 'fa-solid fa-circle-exclamation text-rose-400 text-base';
            } else if (type === 'success') {
                iconEl.className = 'fa-solid fa-circle-check text-emerald-400 text-base';
            } else {
                iconEl.className = 'fa-solid fa-circle-info text-amber-400 text-base';
            }

            toast.classList.remove('hidden');
            clearTimeout(toastTimeout);
            toastTimeout = setTimeout(() => {
                toast.classList.add('hidden');
            }, 3500);
        }

        // --- WEB AUDIO API: ALARM PERINGATAN TANPA FILE EKSTERNAL ---
        function playAlarmSound() {
            try {
                const AudioContext = window.AudioContext || window.webkitAudioContext;
                const ctx = new AudioContext();
                
                // Mainkan 3 bunyi bip keras beruntun
                [0, 0.25, 0.5].forEach((delay, idx) => {
                    const osc = ctx.createOscillator();
                    const gain = ctx.createGain();
                    
                    osc.type = 'sawtooth';
                    osc.frequency.setValueAtTime(idx % 2 === 0 ? 880 : 660, ctx.currentTime + delay);
                    
                    gain.gain.setValueAtTime(0.4, ctx.currentTime + delay);
                    gain.gain.exponentialRampToValueAtTime(0.01, ctx.currentTime + delay + 0.2);
                    
                    osc.connect(gain);
                    gain.connect(ctx.destination);
                    
                    osc.start(ctx.currentTime + delay);
                    osc.stop(ctx.currentTime + delay + 0.2);
                });
            } catch (e) {
                console.warn('Audio alarm tidak didukung browser:', e);
            }
        }

        // --- QR CODE / BARCODE SCANNER (HTML5-QRCODE) ---
        async function startQRScanner() {
            const placeholder = document.getElementById('camera-placeholder');
            const controls = document.getElementById('camera-controls');

            try {
                if (!APP_STATE.html5QrCode) {
                    APP_STATE.html5QrCode = new Html5Qrcode("qr-reader");
                }

                placeholder.classList.add('hidden');
                controls.classList.remove('hidden');

                const config = { fps: 10, qrbox: { width: 220, height: 220 } };
                
                await APP_STATE.html5QrCode.start(
                    { facingMode: "environment" }, // Prioritaskan kamera belakang HP
                    config,
                    (decodedText) => {
                        // Berhasil memindai QR Code
                        stopQRScanner();
                        showToast('QR Code terdeteksi! Membuka ujian...', 'success');
                        processExamInput(decodedText);
                    },
                    (errorMessage) => {
                        // Abaikan error scanning frame biasa
                    }
                );
                APP_STATE.isScanning = true;
            } catch (err) {
                placeholder.classList.remove('hidden');
                controls.classList.add('hidden');
                showToast('Gagal mengakses kamera. Pastikan izin kamera diaktifkan atau gunakan input manual.', 'error');
                console.error(err);
            }
        }

        async function stopQRScanner() {
            if (APP_STATE.html5QrCode && APP_STATE.isScanning) {
                try {
                    await APP_STATE.html5QrCode.stop();
                    APP_STATE.isScanning = false;
                } catch (e) {
                    console.warn(e);
                }
            }
            document.getElementById('camera-placeholder').classList.remove('hidden');
            document.getElementById('camera-controls').classList.add('hidden');
        }

        async function scanQRFromFile(event) {
            const file = event.target.files[0];
            if (!file) return;

            try {
                if (!APP_STATE.html5QrCode) {
                    APP_STATE.html5QrCode = new Html5Qrcode("qr-reader");
                }
                const decodedText = await APP_STATE.html5QrCode.scanFile(file, true);
                stopQRScanner();
                showToast('QR Code dari gambar berhasil dibaca!', 'success');
                processExamInput(decodedText);
            } catch (err) {
                showToast('Tidak ditemukan QR Code yang valid pada gambar tersebut.', 'error');
            }
        }

        // --- INPUT MANUAL & VALIDASI URL GOOGLE FORM ---
        function fillDemoToken() {
            document.getElementById('exam-input').value = 'UJI2026';
            showToast('Token demo UJI2026 dimasukkan.', 'info');
        }

        function handleManualStart() {
            const rawVal = document.getElementById('exam-input').value.trim();
            if (!rawVal) {
                showToast('Silakan masukkan Kode Token atau URL Google Form terlebih dahulu!', 'error');
                return;
            }
            processExamInput(rawVal);
        }

        function processExamInput(input) {
            let targetUrl = input.trim();

            // Cek apakah input adalah Token
            const upperInput = targetUrl.toUpperCase();
            if (APP_STATE.tokenMap[upperInput]) {
                targetUrl = APP_STATE.tokenMap[upperInput];
            } else {
                // Tambahkan https:// jika siswa mengetik tanpa protokol
                if (!/^https?:\/\//i.test(targetUrl)) {
                    if (targetUrl.includes('.')) {
                        targetUrl = 'https://' + targetUrl;
                    } else {
                        showToast('Kode Token tidak dikenali atau format URL tidak valid!', 'error');
                        return;
                    }
                }
            }

            // Optimasi URL Google Form agar tampil bersih (embedded) jika memungkinkan
            if (targetUrl.includes('docs.google.com/forms') && !targetUrl.includes('embedded=true')) {
                targetUrl += (targetUrl.includes('?') ? '&' : '?') + 'embedded=true';
            }

            startExamSession(targetUrl);
        }

        // --- MEMULAI SESI UJIAN & LOCKDOWN MODE ---
        async function startExamSession(url) {
            // Hentikan kamera jika masih menyala
            await stopQRScanner();

            // Reset state pelanggaran
            APP_STATE.isExamActive = true;
            APP_STATE.isLockedOut = false;
            APP_STATE.violationCount = 0;
            APP_STATE.violationLogs = [];
            updateViolationUI();

            // Tampilkan layar ujian
            document.getElementById('lobby-screen').classList.add('hidden');
            document.getElementById('exam-screen').classList.remove('hidden');
            document.getElementById('iframe-loader').classList.remove('hidden');

            // Muat URL ke dalam iframe
            const iframe = document.getElementById('exam-iframe');
            iframe.src = url;

            // Aktifkan Fullscreen
            enterFullscreen();

            // Catat ukuran layar awal setelah fullscreen untuk deteksi split-screen
            setTimeout(() => {
                APP_STATE.initialScreenWidth = window.innerWidth;
                APP_STATE.initialScreenHeight = window.innerHeight;
            }, 800);

            // Mulai Timer Durasi Ujian
            startExamTimer();
        }

        function reloadExamFrame() {
            const iframe = document.getElementById('exam-iframe');
            document.getElementById('iframe-loader').classList.remove('hidden');
            iframe.src = iframe.src;
        }

        function startExamTimer() {
            APP_STATE.examStartTime = Date.now();
            clearInterval(APP_STATE.timerInterval);
            
            APP_STATE.timerInterval = setInterval(() => {
                const elapsed = Math.floor((Date.now() - APP_STATE.examStartTime) / 1000);
                const hrs = String(Math.floor(elapsed / 3600)).padStart(2, '0');
                const mins = String(Math.floor((elapsed % 3600) / 60)).padStart(2, '0');
                const secs = String(elapsed % 60).padStart(2, '0');
                document.getElementById('exam-timer').textContent = `${hrs}:${mins}:${secs}`;
            }, 1000);
        }

        // --- FULLSCREEN HANDLER ---
        function enterFullscreen() {
            const elem = document.documentElement;
            if (elem.requestFullscreen) {
                elem.requestFullscreen().catch(() => {});
            } else if (elem.webkitRequestFullscreen) {
                elem.webkitRequestFullscreen();
            } else if (elem.msRequestFullscreen) {
                elem.msRequestFullscreen();
            }
        }

        function exitFullscreen() {
            if (document.fullscreenElement || document.webkitFullscreenElement) {
                if (document.exitFullscreen) {
                    document.exitFullscreen().catch(() => {});
                } else if (document.webkitExitFullscreen) {
                    document.webkitExitFullscreen();
                }
            }
        }

        // --- SISTEM DETEKSI KEAMANAN TINGKAT TINGGI ---
        function setupSecurityListeners() {
            // 1. Blokir Klik Kanan (Context Menu)
            document.addEventListener('contextmenu', (e) => {
                e.preventDefault();
                if (APP_STATE.isExamActive) {
                    showToast('Klik kanan dinonaktifkan selama ujian!', 'error');
                }
            });

            // 2. Blokir Copy, Cut, Paste
            ['copy', 'cut', 'paste'].forEach(evt => {
                document.addEventListener(evt, (e) => {
                    if (APP_STATE.isExamActive) {
                        e.preventDefault();
                        showToast('Fitur Salin/Tempel (Copy-Paste) diblokir!', 'error');
                    }
                });
            });

            // 3. Blokir Pintasan Keyboard (F12, Ctrl+Shift+I, Ctrl+U, Ctrl+C, PrintScreen, Escape, Alt+Tab)
            document.addEventListener('keydown', (e) => {
                if (!APP_STATE.isExamActive) return;

                // Blokir F12, PrintScreen, Escape
                if (e.key === 'F12' || e.key === 'PrintScreen' || e.key === 'Escape') {
                    e.preventDefault();
                    triggerViolation('Mencoba menekan tombol terlarang (' + e.key + ')');
                    return;
                }

                // Blokir kombinasi Ctrl / Meta (Command)
                if (e.ctrlKey || e.metaKey) {
                    const forbiddenKeys = ['c', 'v', 'x', 'u', 's', 'p', 'a', 'i', 'j', 'r', 'w', 't', 'n'];
                    if (forbiddenKeys.includes(e.key.toLowerCase())) {
                        e.preventDefault();
                        showToast('Pintasan keyboard diblokir selama ujian!', 'error');
                    }
                }

                // Deteksi Alt+Tab / Alt
                if (e.altKey) {
                    e.preventDefault();
                    triggerViolation('Mencoba menggunakan pintasan Alt / berpindah jendela');
                }
            });

            // 4. Deteksi Keluar Fullscreen
            document.addEventListener('fullscreenchange', () => {
                if (APP_STATE.isExamActive && !APP_STATE.isLockedOut && !APP_STATE.isExitModalOpen) {
                    if (!document.fullscreenElement) {
                        triggerViolation('Keluar dari mode Layar Penuh (Fullscreen)');
                    }
                }
            });

            // 5. Deteksi Pindah Tab / Minimize Browser (Visibility Change)
            document.addEventListener('visibilitychange', () => {
                if (APP_STATE.isExamActive && !APP_STATE.isLockedOut && !APP_STATE.isExitModalOpen) {
                    if (document.hidden) {
                        triggerViolation('Berpindah tab browser atau membuka aplikasi lain');
                    }
                }
            });

            // 6. Deteksi Kehilangan Fokus Jendela (Window Blur - misal buka floating app / notifikasi)
            window.addEventListener('blur', () => {
                // Beri jeda 300ms agar tidak bentrok dengan klik di dalam iframe Google Form
                setTimeout(() => {
                    if (APP_STATE.isExamActive && !APP_STATE.isLockedOut && !APP_STATE.isExitModalOpen) {
                        if (document.activeElement && document.activeElement.tagName === 'IFRAME') {
                            // Fokus berada di dalam iframe Google Form (aman)
                            return;
                        }
                        if (!document.hasFocus()) {
                            triggerViolation('Fokus layar berpindah ke luar aplikasi ujian');
                        }
                    }
                }, 300);
            });

            // 7. Deteksi Split Screen / Resize Layar Drastis
            window.addEventListener('resize', () => {
                if (!APP_STATE.isExamActive || APP_STATE.isLockedOut) return;

                const widthRatio = window.innerWidth / APP_STATE.initialScreenWidth;
                const heightRatio = window.innerHeight / APP_STATE.initialScreenHeight;

                // Jika ukuran layar menyusut lebih dari 25% (indikasi split-screen di HP/Tablet/PC)
                if (widthRatio < 0.75 || heightRatio < 0.70) {
                    triggerViolation('Terdeteksi mode Split-Screen / perubahan ukuran layar drastis');
                }
            });

            // 8. Peringatan sebelum menutup tab/browser (BeforeUnload)
            window.addEventListener('beforeunload', (e) => {
                if (APP_STATE.isExamActive) {
                    e.preventDefault();
                    e.returnValue = 'Ujian sedang berlangsung! Anda tidak diperbolehkan menutup halaman ini.';
                }
            });
        }

        // --- EKSEKUSI SAAT PELANGGARAN TERDETEKSI ---
        function triggerViolation(reason) {
            const now = Date.now();
            // Debounce 2 detik agar satu kejadian tidak dihitung ganda oleh event blur + visibilitychange bersamaan
            if (now - APP_STATE.lastViolationTimestamp < 2000) return;
            APP_STATE.lastViolationTimestamp = now;

            APP_STATE.violationCount++;
            const timeStr = new Date().toLocaleTimeString('id-ID', { hour12: false });
            APP_STATE.violationLogs.push(`[${timeStr}] Pelanggaran #${APP_STATE.violationCount}: ${reason}`);

            // Bunyikan alarm keras
            playAlarmSound();

            // Buramkan area soal ujian
            document.getElementById('iframe-wrapper').classList.add('exam-blurred');

            // Perbarui UI penghitung
            updateViolationUI();

            // Cek apakah sudah mencapai batas maksimal (3x)
            if (APP_STATE.violationCount >= APP_STATE.maxViolations) {
                lockoutExam();
            } else {
                // Tampilkan modal peringatan
                document.getElementById('violation-reason').textContent = reason;
                document.getElementById('modal-violation-count').textContent = APP_STATE.violationCount;
                
                const logContainer = document.getElementById('violation-log-list');
                logContainer.innerHTML = APP_STATE.violationLogs.map(log => `<div class="py-0.5 border-b border-slate-200 last:border-0">${log}</div>`).join('');

                document.getElementById('violation-overlay').classList.remove('hidden');
            }
        }

        function updateViolationUI() {
            const countEl = document.getElementById('violation-count');
            const badgeEl = document.getElementById('violation-badge');
            countEl.textContent = APP_STATE.violationCount;

            if (APP_STATE.violationCount === 0) {
                badgeEl.className = 'bg-emerald-900/90 border border-emerald-700 px-2.5 py-1 rounded-lg flex items-center gap-1.5 text-xs font-bold text-emerald-200';
            } else if (APP_STATE.violationCount < 3) {
                badgeEl.className = 'bg-amber-600 border border-amber-400 px-2.5 py-1 rounded-lg flex items-center gap-1.5 text-xs font-bold text-white animate-pulse';
            } else {
                badgeEl.className = 'bg-rose-700 border border-rose-400 px-2.5 py-1 rounded-lg flex items-center gap-1.5 text-xs font-bold text-white';
            }
        }

        function resumeFromViolation() {
            document.getElementById('violation-overlay').classList.add('hidden');
            document.getElementById('iframe-wrapper').classList.remove('exam-blurred');
            enterFullscreen();
        }

        // --- BLOKIR TOTAL (LOCKOUT) ---
        function lockoutExam() {
            APP_STATE.isLockedOut = true;
            document.getElementById('violation-overlay').classList.add('hidden');
            document.getElementById('iframe-wrapper').classList.add('exam-blurred');

            const logContainer = document.getElementById('lockout-log-list');
            logContainer.innerHTML = APP_STATE.violationLogs.map(log => `<div class="py-1 border-b border-slate-200 last:border-0 text-rose-700">${log}</div>`).join('');

            document.getElementById('unlock-pin-input').value = '';
            document.getElementById('unlock-error-msg').classList.add('hidden');
            document.getElementById('lockout-overlay').classList.remove('hidden');
        }

        function verifySupervisorUnlock(action) {
            const enteredPin = document.getElementById('unlock-pin-input').value.trim();
            const errorMsg = document.getElementById('unlock-error-msg');

            if (enteredPin === APP_STATE.supervisorPin) {
                errorMsg.classList.add('hidden');
                document.getElementById('lockout-overlay').classList.add('hidden');
                document.getElementById('iframe-wrapper').classList.remove('exam-blurred');

                if (action === 'resume') {
                    // Pengawas memberi kesempatan lanjut ujian (reset pelanggaran ke 0)
                    APP_STATE.isLockedOut = false;
                    APP_STATE.violationCount = 0;
                    APP_STATE.violationLogs = [];
                    updateViolationUI();
                    enterFullscreen();
                    showToast('Kunci dibuka oleh Pengawas. Ujian dilanjutkan.', 'success');
                } else {
                    // Keluar ke lobby
                    finishAndExitExam();
                }
            } else {
                errorMsg.classList.remove('hidden');
                playAlarmSound();
            }
        }

        // --- KELUAR UJIAN DENGAN PIN PENGAWAS ---
        function requestExitExam() {
            APP_STATE.isExitModalOpen = true;
            document.getElementById('exit-pin-input').value = '';
            document.getElementById('exit-pin-error').classList.add('hidden');
            document.getElementById('exit-pin-modal').classList.remove('hidden');
            setTimeout(() => document.getElementById('exit-pin-input').focus(), 100);
        }

        function closeExitModal() {
            APP_STATE.isExitModalOpen = false;
            document.getElementById('exit-pin-modal').classList.add('hidden');
            enterFullscreen();
        }

        function confirmExitWithPin() {
            const enteredPin = document.getElementById('exit-pin-input').value.trim();
            if (enteredPin === APP_STATE.supervisorPin) {
                document.getElementById('exit-pin-modal').classList.add('hidden');
                finishAndExitExam();
            } else {
                document.getElementById('exit-pin-error').classList.remove('hidden');
                playAlarmSound();
            }
        }

        function finishAndExitExam() {
            APP_STATE.isExamActive = false;
            APP_STATE.isLockedOut = false;
            APP_STATE.isExitModalOpen = false;
            clearInterval(APP_STATE.timerInterval);

            exitFullscreen();

            document.getElementById('exam-iframe').src = 'about:blank';
            document.getElementById('exam-screen').classList.add('hidden');
            document.getElementById('lobby-screen').classList.remove('hidden');
            showToast('Sesi ujian selesai. Terima kasih telah mengerjakan dengan jujur.', 'success');
        }

        // --- PENGATURAN PENGAWAS (CUSTOM PIN & TOKEN) ---
        function openSettingsModal() {
            document.getElementById('custom-pin-input').value = APP_STATE.supervisorPin;
            document.getElementById('custom-token-url').value = APP_STATE.tokenMap['UJI2026'];
            document.getElementById('settings-modal').classList.remove('hidden');
        }

        function closeSettingsModal() {
            document.getElementById('settings-modal').classList.add('hidden');
        }

        function saveSupervisorSettings() {
            const newPin = document.getElementById('custom-pin-input').value.trim();
            const newUrl = document.getElementById('custom-token-url').value.trim();

            if (newPin && newPin.length >= 4) {
                APP_STATE.supervisorPin = newPin;
                localStorage.setItem('exambro_pin', newPin);
                document.getElementById('display-default-pin').textContent = newPin;
            } else {
                showToast('PIN Pengawas minimal 4 digit!', 'error');
                return;
            }

            if (newUrl) {
                APP_STATE.tokenMap['UJI2026'] = newUrl;
                localStorage.setItem('exambro_token_url', newUrl);
            }

            closeSettingsModal();
            showToast('Pengaturan Pengawas berhasil disimpan!', 'success');
        }
    </script>
</body>
</html>
