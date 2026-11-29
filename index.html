<!DOCTYPE html>  
<html lang="id" class="scroll-smooth">  
<head>  
    <meta charset="UTF-8">  
    <meta name="viewport" content="width=device-width, initial-scale=1.0">  
    <title>Segar - Belanja Sayur &amp; Buah Segar Langsung dari Petani</title>  
    <!-- Tailwind CSS untuk tata letak responsif dan estetika modern -->  
    <script src="https://cdn.tailwindcss.com"></script>  
    <!-- Google Fonts: Inter & Plus Jakarta Sans -->  
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Plus+Jakarta+Sans:wght@600;700;800&display=swap" rel="stylesheet">  
    <!-- Lucide Icons -->  
    <script src="https://unpkg.com/lucide@latest"></script>  
    <script>  
        tailwind.config = {  
            theme: {  
                extend: {  
                    fontFamily: {  
                        sans: ['Inter', 'sans-serif'],  
                        heading: ['Plus Jakarta Sans', 'sans-serif'],  
                    },  
                    colors: {  
                        segar: {  
                            50: '#ecfdf5',  
                            100: '#d1fae5',  
                            200: '#a7f3d0',  
                            300: '#6ee7b7',  
                            400: '#34d399',  
                            500: '#10b981',  
                            600: '#059669',  
                            700: '#047857',  
                            800: '#065f46',  
                            900: '#064e3b',  
                        }  
                    }  
                }  
            }  
        }  
    </script>  
    <style>  
        .no-scrollbar::-webkit-scrollbar { display: none; }  
        .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }  
    </style>  
</head>  
<body class="bg-gray-50 text-gray-800 font-sans antialiased selection:bg-segar-200 selection:text-segar-900">  
  
    <!-- ===================================================================== -->  
    <!-- 1. STICKY NAVIGATION BAR (ETALASE PELANGGAN & HEADER ADMIN)         -->  
    <!-- ===================================================================== -->  
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-gray-100 shadow-xs">  
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">  
            <div class="flex items-center justify-between h-16 md:h-20 gap-3">  
  
                <!-- Logo & Nama Toko Dinamis (Pintu Rahasia: Klik 3x dalam 2 detik) -->  
                <a href="#top" onclick="handleLogoSecretClick(event)" class="flex items-center gap-2.5 flex-shrink-0 group select-none">  
                    <div id="headerLogoContainer" class="w-10 h-10 bg-segar-600 rounded-xl flex items-center justify-center text-white shadow-md shadow-segar-600/20 overflow-hidden group-hover:bg-segar-700 transition-colors text-xl font-bold">  
                        <i data-lucide="leaf" class="w-6 h-6"></i>  
                    </div>  
                    <div>  
                        <span id="headerStoreName" class="font-heading font-extrabold text-xl sm:text-2xl tracking-tight text-segar-800 block leading-none">Segar</span>  
                        <span id="headerStoreTagline" class="text-[10px] sm:text-[11px] font-medium text-segar-600 mt-0.5 tracking-wider uppercase block">Fresh Market</span>  
                    </div>  
                </a>  
  
                <!-- Search Bar (Desktop & Tablet - Hanya tampil di tampilan pelanggan) -->  
                <div id="desktopSearchWrapper" class="hidden md:flex flex-1 max-w-md mx-4">  
                    <div class="relative w-full">  
                        <input type="text" id="searchInput" oninput="handleSearchInput(this.value)" placeholder="Cari bayam organik, apel fuji, beras..."  
                            class="w-full pl-11 pr-4 py-2.5 bg-gray-100 border border-transparent rounded-full text-sm focus:bg-white focus:border-segar-500 focus:ring-2 focus:ring-segar-200 transition-all outline-none">  
                        <i data-lucide="search" class="w-5 h-5 text-gray-400 absolute left-4 top-1/2 -translate-y-1/2"></i>  
                    </div>  
                </div>  
  
                <!-- Tombol Aksi: Keranjang Belanja + Kontrol Admin (hanya muncul setelah login) -->  
                <div class="flex items-center gap-2 sm:gap-3">  
                    <button id="headerCartBtn" onclick="toggleCart()" class="relative flex items-center gap-2 bg-segar-50 hover:bg-segar-100 text-segar-800 px-3 sm:px-4 py-2.5 rounded-full font-semibold text-sm transition-all border border-segar-200 cursor-pointer">  
                        <i data-lucide="shopping-bag" class="w-5 h-5 text-segar-600"></i>  
                        <span class="hidden sm:inline">Keranjang</span>  
                        <span id="cartBadge" class="bg-segar-600 text-white text-xs font-bold min-w-[20px] h-5 px-1 rounded-full flex items-center justify-center">0</span>  
                    </button>  
  
                    <!-- Kosong saat mode pelanggan agar tidak terlihat oleh pembeli -->  
                    <div id="adminNavControls" class="hidden items-center gap-2"></div>  
                </div>  
            </div>  
  
            <!-- Mobile Search Bar -->  
            <div id="mobileSearchWrapper" class="pb-3 md:hidden">  
                <div class="relative w-full">  
                    <input type="text" id="mobileSearchInput" oninput="handleSearchInput(this.value)" placeholder="Cari sayur, buah, daging, atau bahan pokok..."  
                        class="w-full pl-10 pr-4 py-2 bg-gray-100 border border-transparent rounded-full text-sm focus:bg-white focus:border-segar-500 outline-none">  
                    <i data-lucide="search" class="w-4 h-4 text-gray-400 absolute left-3.5 top-1/2 -translate-y-1/2"></i>  
                </div>  
            </div>  
        </div>  
    </header>  
  
    <!-- ===================================================================== -->  
    <!-- VIEW 1: HALAMAN TOKO PELANGGAN (CUSTOMER VIEW)                        -->  
    <!-- ===================================================================== -->  
    <div id="storeView">  
        <!-- HERO BANNER DINAMIS -->  
        <section class="relative bg-gradient-to-br from-segar-900 via-segar-800 to-segar-700 text-white overflow-hidden">  
            <div class="absolute inset-0 opacity-10 pointer-events-none">  
                <svg class="h-full w-full" viewBox="0 0 100 100" preserveAspectRatio="none">  
                    <circle cx="90" cy="10" r="30" fill="white" />  
                    <circle cx="10" cy="90" r="40" fill="white" />  
                </svg>  
            </div>  
  
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12 md:py-20 relative z-10">  
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">  
                    <div class="lg:col-span-7 space-y-5 text-center lg:text-left">  
                        <div class="inline-flex items-center gap-2 bg-white/10 backdrop-blur-sm border border-white/20 px-4 py-1.5 rounded-full text-xs sm:text-sm font-medium text-segar-100">  
                            <span class="w-2 h-2 rounded-full bg-amber-400 animate-pulse"></span>  
                            <span id="heroPromoSubtitle">Panen Pagi Ini • Gratis Ongkir Min. Rp 100rb</span>  
                        </div>  
                        <h1 id="heroMainTitle" class="font-heading text-3xl sm:text-4xl md:text-5xl font-extrabold leading-tight tracking-tight">  
                            Belanja Sayur &amp; Buah Segar Langsung dari Petani  
                        </h1>  
                        <p id="heroDescription" class="text-segar-100 text-base sm:text-lg max-w-2xl mx-auto lg:mx-0 leading-relaxed">  
                            Kami menjamin kesegaran 100% bahan makanan harian Anda. Dipetik langsung saat fajar dan diantar cepat sampai ke depan pintu rumah Anda.  
                        </p>  
                        <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-2">  
                            <a href="#katalog" class="w-full sm:w-auto px-8 py-3.5 bg-amber-400 hover:bg-amber-300 text-segar-950 font-bold rounded-full shadow-lg shadow-segar-950/30 transition-all flex items-center justify-center gap-2">  
                                <span id="heroBtnText">Belanja Sekarang</span>  
                                <i data-lucide="arrow-right" class="w-5 h-5"></i>  
                            </a>  
                            <div class="flex items-center gap-3 text-sm text-segar-100">  
                                <div class="flex -space-x-2">  
                                    <div class="w-8 h-8 rounded-full bg-segar-200 text-segar-800 flex items-center justify-center font-bold text-xs border-2 border-segar-800">R</div>  
                                    <div class="w-8 h-8 rounded-full bg-amber-200 text-amber-800 flex items-center justify-center font-bold text-xs border-2 border-segar-800">S</div>  
                                    <div class="w-8 h-8 rounded-full bg-blue-200 text-blue-800 flex items-center justify-center font-bold text-xs border-2 border-segar-800">A</div>  
                                </div>  
                                <span>Dipercaya <strong>2.500+</strong> keluarga</span>  
                            </div>  
                        </div>  
                    </div>  
  
                    <!-- Kartu Gambar Hero -->  
                    <div class="lg:col-span-5">  
                        <div class="relative mx-auto max-w-md lg:max-w-none">  
                            <div class="aspect-[4/3] rounded-3xl overflow-hidden shadow-2xl border-4 border-white/15 bg-segar-800">  
                                <img id="heroBannerImage"  
                                     src="https://images.unsplash.com/photo-1542838132-92c53300491e?auto=format&fit=crop&w=800&q=80"  
                                     onerror="this.src='https://placehold.co/800x600/047857/ffffff?text=Sayur+%26+Buah+Segar'"  
                                     alt="Keranjang Sayur dan Buah Segar"  
                                     class="w-full h-full object-cover">  
                            </div>  
                            <div class="hidden sm:flex absolute -bottom-4 -left-6 bg-white text-gray-800 p-4 rounded-2xl shadow-xl border border-gray-100 items-center gap-3">  
                                <div class="w-12 h-12 bg-segar-100 rounded-xl flex items-center justify-center text-segar-600">  
                                    <i data-lucide="shield-check" class="w-7 h-7"></i>  
                                </div>  
                                <div>  
                                    <p class="text-xs text-gray-500 font-medium">Jaminan Kualitas</p>  
                                    <p class="font-bold text-sm text-gray-900">100% Segar &amp; Higienis</p>  
                                </div>  
                            </div>  
                        </div>  
                    </div>  
                </div>  
            </div>  
        </section>  
  
        <!-- KEUNGGULAN TOKO -->  
        <section class="bg-white border-b border-gray-100">  
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-6">  
                <div class="grid grid-cols-1 sm:grid-cols-3 gap-6">  
                    <div class="flex items-center gap-3.5">  
                        <div class="w-10 h-10 rounded-full bg-segar-50 text-segar-600 flex items-center justify-center flex-shrink-0">  
                            <i data-lucide="sprout" class="w-5 h-5"></i>  
                        </div>  
                        <div>  
                            <h3 class="font-bold text-sm text-gray-900">Langsung dari Kebun</h3>  
                            <p class="text-xs text-gray-500">Panen segar setiap pagi tanpa simpan lama</p>  
                        </div>  
                    </div>  
                    <div class="flex items-center gap-3.5">  
                        <div class="w-10 h-10 rounded-full bg-segar-50 text-segar-600 flex items-center justify-center flex-shrink-0">  
                            <i data-lucide="truck" class="w-5 h-5"></i>  
                        </div>  
                        <div>  
                            <h3 class="font-bold text-sm text-gray-900">Pengiriman Cepat</h3>  
                            <p class="text-xs text-gray-500">Diantar rapi langsung ke alamat Anda</p>  
                        </div>  
                    </div>  
                    <div class="flex items-center gap-3.5">  
                        <div class="w-10 h-10 rounded-full bg-segar-50 text-segar-600 flex items-center justify-center flex-shrink-0">  
                            <i data-lucide="badge-percent" class="w-5 h-5"></i>  
                        </div>  
                        <div>  
                            <h3 class="font-bold text-sm text-gray-900">Harga Bersahabat</h3>  
                            <p class="text-xs text-gray-500">Transparan &amp; hemat untuk kebutuhan harian</p>  
                        </div>  
                    </div>  
                </div>  
            </div>  
        </section>  
  
        <!-- FILTER KATEGORI & KATALOG PRODUK -->  
        <main id="katalog" class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12">  
            <div class="flex flex-col md:flex-row md:items-end justify-between gap-4 mb-8">  
                <div>  
                    <h2 class="font-heading text-2xl sm:text-3xl font-bold text-gray-900">Katalog Produk Segar</h2>  
                    <p class="text-gray-500 text-sm mt-1">Pilih sayuran, buah, daging &amp; ikan, atau bahan pokok pilihan</p>  
                </div>  
  
                <!-- Filter Kategori -->  
                <div id="categoryFilters" class="flex items-center gap-2 overflow-x-auto pb-2 md:pb-0 no-scrollbar">  
                    <button onclick="filterByCategory('Semua')" data-cat="Semua" class="cat-btn active px-4 py-2 rounded-full text-sm font-semibold bg-segar-600 text-white shadow-xs transition-all whitespace-nowrap cursor-pointer">  
                        Semua  
                    </button>  
                    <button onclick="filterByCategory('Sayuran')" data-cat="Sayuran" class="cat-btn px-4 py-2 rounded-full text-sm font-semibold bg-white text-gray-600 hover:bg-segar-50 hover:text-segar-700 border border-gray-200 transition-all whitespace-nowrap cursor-pointer">  
                        🥬 Sayuran  
                    </button>  
                    <button onclick="filterByCategory('Buah')" data-cat="Buah" class="cat-btn px-4 py-2 rounded-full text-sm font-semibold bg-white text-gray-600 hover:bg-segar-50 hover:text-segar-700 border border-gray-200 transition-all whitespace-nowrap cursor-pointer">  
                        🍎 Buah  
                    </button>  
                    <button onclick="filterByCategory('Daging & Ikan')" data-cat="Daging & Ikan" class="cat-btn px-4 py-2 rounded-full text-sm font-semibold bg-white text-gray-600 hover:bg-segar-50 hover:text-segar-700 border border-gray-200 transition-all whitespace-nowrap cursor-pointer">  
                        🐟 Daging &amp; Ikan  
                    </button>  
                    <button onclick="filterByCategory('Bahan Pokok')" data-cat="Bahan Pokok" class="cat-btn px-4 py-2 rounded-full text-sm font-semibold bg-white text-gray-600 hover:bg-segar-50 hover:text-segar-700 border border-gray-200 transition-all whitespace-nowrap cursor-pointer">  
                        🌾 Bahan Pokok  
                    </button>  
                </div>  
            </div>  
  
            <!-- Grid Produk -->  
            <div id="productGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6"></div>  
  
            <!-- State Kosong -->  
            <div id="emptyState" class="hidden text-center py-16 bg-white rounded-3xl border border-gray-100">  
                <div class="w-16 h-16 bg-gray-100 text-gray-400 rounded-full flex items-center justify-center mx-auto mb-4">  
                    <i data-lucide="search-x" class="w-8 h-8"></i>  
                </div>  
                <h3 class="font-bold text-lg text-gray-900">Produk tidak ditemukan</h3>  
                <p class="text-gray-500 text-sm mt-1">Coba kata kunci lain atau pilih kategori "Semua"</p>  
                <button onclick="resetFilters()" class="mt-4 px-5 py-2 bg-segar-600 text-white text-sm font-semibold rounded-full hover:bg-segar-700 transition-colors cursor-pointer">  
                    Tampilkan Semua Produk  
                </button>  
            </div>  
        </main>  
    </div>  
  
    <!-- ===================================================================== -->  
    <!-- VIEW 2: DASHBOARD ADMIN (HANYA TERBUKA SETELAH LOGIN ADMIN)          -->  
    <!-- ===================================================================== -->  
    <div id="adminDashboardView" class="hidden max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8">  
        <!-- Header Dashboard -->  
        <div class="bg-white rounded-3xl p-6 border border-gray-200 shadow-xs mb-6 flex flex-col sm:flex-row sm:items-center justify-between gap-4">  
            <div>  
                <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-segar-700 bg-segar-50 border border-segar-200 px-3 py-1 rounded-full mb-2">  
                    <span class="w-2 h-2 rounded-full bg-segar-600 animate-pulse"></span>  
                    <span>Dashboard Admin • <span id="adminActiveUserLabel">admin</span></span>  
                </div>  
                <h1 class="font-heading text-2xl sm:text-3xl font-extrabold text-gray-900">Panel Pengelolaan Toko Segar</h1>  
                <p class="text-sm text-gray-500 mt-0.5">Kelola pesanan masuk, katalog produk, tampilan toko, koneksi cloud, dan kredensial login.</p>  
            </div>  
            <div class="flex flex-wrap items-center gap-2.5">  
                <button onclick="switchView('store')" class="px-4 py-2.5 bg-gray-100 hover:bg-gray-200 text-gray-800 font-semibold text-sm rounded-xl flex items-center gap-2 transition-colors cursor-pointer">  
                    <i data-lucide="external-link" class="w-4 h-4"></i>  
                    <span>Lihat Halaman Toko</span>  
                </button>  
            </div>  
        </div>  
  
        <!-- Tab Navigasi Admin (4 Tab Utama) -->  
        <div class="flex gap-2 mb-6 border-b border-gray-200 pb-px overflow-x-auto no-scrollbar">  
            <button onclick="switchAdminTab('orders')" id="tabBtnOrders" class="px-5 py-3 font-heading font-bold text-sm rounded-t-xl border-b-2 border-segar-600 text-segar-700 bg-white flex items-center gap-2 whitespace-nowrap cursor-pointer">  
                <i data-lucide="clipboard-list" class="w-4 h-4"></i>  
                <span>Pesanan Masuk</span>  
                <span id="adminPendingOrderBadge" class="bg-rose-500 text-white text-[11px] font-extrabold px-2 py-0.5 rounded-full">0</span>  
            </button>  
            <button onclick="switchAdminTab('products')" id="tabBtnProducts" class="px-5 py-3 font-heading font-bold text-sm rounded-t-xl border-b-2 border-transparent text-gray-500 hover:text-gray-800 flex items-center gap-2 whitespace-nowrap cursor-pointer">  
                <i data-lucide="package" class="w-4 h-4"></i>  
                <span>Kelola Produk (<span id="adminProductCount">0</span>)</span>  
            </button>  
            <button onclick="switchAdminTab('settings')" id="tabBtnSettings" class="px-5 py-3 font-heading font-bold text-sm rounded-t-xl border-b-2 border-transparent text-gray-500 hover:text-gray-800 flex items-center gap-2 whitespace-nowrap cursor-pointer">  
                <i data-lucide="sliders" class="w-4 h-4"></i>  
                <span>Pengaturan Toko</span>  
            </button>  
            <button onclick="switchAdminTab('security')" id="tabBtnSecurity" class="px-5 py-3 font-heading font-bold text-sm rounded-t-xl border-b-2 border-transparent text-gray-500 hover:text-gray-800 flex items-center gap-2 whitespace-nowrap cursor-pointer">  
                <i data-lucide="shield-check" class="w-4 h-4"></i>  
                <span>Akun &amp; Keamanan</span>  
            </button>  
        </div>  
  
        <!-- TAB 1: PESANAN MASUK -->  
        <div id="adminTabOrders" class="space-y-6">  
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">  
                <div class="bg-white p-5 rounded-3xl border border-gray-200 shadow-xs flex items-center gap-4">  
                    <div class="w-12 h-12 rounded-2xl bg-segar-50 text-segar-600 flex items-center justify-center flex-shrink-0">  
                        <i data-lucide="wallet" class="w-6 h-6"></i>  
                    </div>  
                    <div>  
                        <p class="text-xs font-semibold text-gray-500">Total Omzet</p>  
                        <p id="statTotalRevenue" class="font-heading font-extrabold text-xl text-gray-900 mt-0.5">Rp 0</p>  
                    </div>  
                </div>  
                <div class="bg-white p-5 rounded-3xl border border-gray-200 shadow-xs flex items-center gap-4">  
                    <div class="w-12 h-12 rounded-2xl bg-blue-50 text-blue-600 flex items-center justify-center flex-shrink-0">  
                        <i data-lucide="shopping-bag" class="w-6 h-6"></i>  
                    </div>  
                    <div>  
                        <p class="text-xs font-semibold text-gray-500">Total Pesanan</p>  
                        <p id="statTotalOrders" class="font-heading font-extrabold text-xl text-gray-900 mt-0.5">0 Pesanan</p>  
                    </div>  
                </div>  
                <div class="bg-white p-5 rounded-3xl border border-gray-200 shadow-xs flex items-center gap-4">  
                    <div class="w-12 h-12 rounded-2xl bg-amber-50 text-amber-600 flex items-center justify-center flex-shrink-0">  
                        <i data-lucide="clock" class="w-6 h-6"></i>  
                    </div>  
                    <div>  
                        <p class="text-xs font-semibold text-gray-500">Menunggu Konfirmasi</p>  
                        <p id="statPendingOrders" class="font-heading font-extrabold text-xl text-amber-600 mt-0.5">0 Baru</p>  
                    </div>  
                </div>  
                <div class="bg-white p-5 rounded-3xl border border-gray-200 shadow-xs flex items-center gap-4">  
                    <div class="w-12 h-12 rounded-2xl bg-emerald-50 text-emerald-600 flex items-center justify-center flex-shrink-0">  
                        <i data-lucide="check-circle-2" class="w-6 h-6"></i>  
                    </div>  
                    <div>  
                        <p class="text-xs font-semibold text-gray-500">Pesanan Selesai</p>  
                        <p id="statCompletedOrders" class="font-heading font-extrabold text-xl text-emerald-600 mt-0.5">0 Selesai</p>  
                    </div>  
                </div>  
            </div>  
  
            <div class="bg-white rounded-3xl border border-gray-200 shadow-xs overflow-hidden">  
                <div class="p-5 border-b border-gray-100 flex flex-col md:flex-row md:items-center justify-between gap-4">  
                    <div class="flex items-center gap-2 overflow-x-auto pb-1 md:pb-0 no-scrollbar">  
                        <button onclick="setOrderFilter('Semua')" data-ostatus="Semua" class="order-filter-btn px-3.5 py-1.5 rounded-full text-xs font-bold bg-segar-600 text-white whitespace-nowrap cursor-pointer">Semua</button>  
                        <button onclick="setOrderFilter('Menunggu Konfirmasi')" data-ostatus="Menunggu Konfirmasi" class="order-filter-btn px-3.5 py-1.5 rounded-full text-xs font-bold bg-gray-100 text-gray-600 hover:bg-gray-200 whitespace-nowrap cursor-pointer">Menunggu Konfirmasi</button>  
                        <button onclick="setOrderFilter('Diproses')" data-ostatus="Diproses" class="order-filter-btn px-3.5 py-1.5 rounded-full text-xs font-bold bg-gray-100 text-gray-600 hover:bg-gray-200 whitespace-nowrap cursor-pointer">Diproses</button>  
                        <button onclick="setOrderFilter('Dikirim')" data-ostatus="Dikirim" class="order-filter-btn px-3.5 py-1.5 rounded-full text-xs font-bold bg-gray-100 text-gray-600 hover:bg-gray-200 whitespace-nowrap cursor-pointer">Dikirim</button>  
                        <button onclick="setOrderFilter('Selesai')" data-ostatus="Selesai" class="order-filter-btn px-3.5 py-1.5 rounded-full text-xs font-bold bg-gray-100 text-gray-600 hover:bg-gray-200 whitespace-nowrap cursor-pointer">Selesai</button>  
                        <button onclick="setOrderFilter('Dibatalkan')" data-ostatus="Dibatalkan" class="order-filter-btn px-3.5 py-1.5 rounded-full text-xs font-bold bg-gray-100 text-gray-600 hover:bg-gray-200 whitespace-nowrap cursor-pointer">Dibatalkan</button>  
                    </div>  
                    <input type="text" id="adminOrderSearchInput" oninput="renderAdminOrders()" placeholder="Cari ID (#SGR-...) atau nama pembeli..."  
                        class="px-3.5 py-2 bg-gray-50 border border-gray-200 rounded-xl text-xs focus:bg-white focus:border-segar-500 outline-none w-full md:w-64">  
                </div>  
  
                <div id="adminOrdersContainer" class="p-5 grid grid-cols-1 lg:grid-cols-2 gap-5 bg-gray-50/40"></div>  
            </div>  
        </div>  
  
        <!-- TAB 2: KELOLA PRODUK (CRUD + UPLOAD FOTO / URL) -->  
        <div id="adminTabProducts" class="hidden grid-cols-1 lg:grid-cols-12 gap-8 items-start">  
            <!-- Form Tambah / Edit Produk -->  
            <div class="lg:col-span-5 bg-white rounded-3xl p-6 border border-gray-200 shadow-xs">  
                <div class="flex items-center justify-between mb-4">  
                    <h3 id="productFormTitle" class="font-heading font-bold text-lg text-gray-900">Tambah Produk Baru</h3>  
                    <button type="button" id="cancelEditProductBtn" onclick="resetProductForm()" class="hidden text-xs font-semibold text-gray-500 hover:text-gray-800 underline cursor-pointer">  
                        Batal Edit  
                    </button>  
                </div>  
  
                <form id="productCrudForm" onsubmit="handleProductSubmit(event)" class="space-y-4">  
                    <input type="hidden" id="editProductId">  
  
                    <div>  
                        <label class="block text-xs font-bold text-gray-700 uppercase tracking-wider mb-1.5">Nama Produk *</label>  
                        <input type="text" id="prodName" required placeholder="Contoh: Bayam Jepang Segar"  
                            class="w-full px-3.5 py-2.5 bg-gray-50 border border-gray-200 rounded-xl text-sm focus:bg-white focus:border-segar-500 outline-none">  
                    </div>  
  
                    <div class="grid grid-cols-2 gap-3">  
                        <div>  
                            <label class="block text-xs font-bold text-gray-700 uppercase tracking-wider mb-1.5">Kategori *</label>  
                            <select id="prodCategory" required class="w-full px-3.5 py-2.5 bg-gray-50 border border-gray-200 rounded-xl text-sm focus:bg-white focus:border-segar-500 outline-none">  
                                <option value="Sayuran">Sayuran</option>  
                                <option value="Buah">Buah</option>  
                                <option value="Daging & Ikan">Daging &amp; Ikan</option>  
                                <option value="Bahan Pokok">Bahan Pokok</option>  
                            </select>  
                        </div>  
                        <div>  
                            <label class="block text-xs font-bold text-gray-700 uppercase tracking-wider mb-1.5">Satuan *</label>  
                            <input type="text" id="prodUnit" required placeholder="/ikat atau /500gr"  
                                class="w-full px-3.5 py-2.5 bg-gray-50 border border-gray-200 rounded-xl text-sm focus:bg-white focus:border-segar-500 outline-none">  
                        </div>  
                    </div>  
  
                    <div class="grid grid-cols-2 gap-3">  
                        <div>  
                            <label class="block text-xs font-bold text-gray-700 uppercase tracking-wider mb-1.5">Harga (Rp) *</label>  
                            <input type="number" id="prodPrice" min="100" required placeholder="12000"  
                                class="w-full px-3.5 py-2.5 bg-gray-50 border border-gray-200 rounded-xl text-sm focus:bg-white focus:border-segar-500 outline-none">  
                        </div>  
                        <div>  
                            <label class="block text-xs font-bold text-gray-700 uppercase tracking-wider mb-1.5">Stok *</label>  
                            <input type="number" id="prodStock" min="0" required placeholder="25"  
                                class="w-full px-3.5 py-2.5 bg-gray-50 border border-gray-200 rounded-xl text-sm focus:bg-white focus:border-segar-500 outline-none">  
                        </div>  
                    </div>  
  
                    <div>  
                        <label class="block text-xs font-bold text-gray-700 uppercase tracking-wider mb-1.5">Deskripsi &amp; Catatan Kesegaran</label>  
                        <textarea id="prodDesc" rows="2" placeholder="Dipanen segar pagi ini, kualitas pilihan untuk masakan keluarga."  
                            class="w-full px-3.5 py-2 bg-gray-50 border border-gray-200 rounded-xl text-xs focus:bg-white focus:border-segar-500 outline-none"></textarea>  
                    </div>  
  
                    <div>  
                        <label class="block text-xs font-bold text-gray-700 uppercase tracking-wider mb-1.5">Foto Produk (Upload Perangkat atau URL)</label>  
                        <div class="flex items-center gap-3 mb-2">  
                            <div class="w-16 h-16 rounded-2xl bg-gray-100 border border-gray-200 overflow-hidden flex-shrink-0 flex items-center justify-center">  
                                <img id="prodImagePreview" src="https://placehold.co/200x200/ecfdf5/047857?text=Foto" alt="Preview Produk" class="w-full h-full object-cover">  
                            </div>  
                            <div class="flex-1 space-y-2">  
                                <label class="inline-flex items-center gap-1.5 px-3.5 py-2 bg-segar-50 hover:bg-segar-100 text-segar-700 border border-segar-200 text-xs font-bold rounded-xl cursor-pointer transition-colors">  
                                    <i data-lucide="upload" class="w-3.5 h-3.5"></i>  
                                    <span>Pilih Foto</span>  
                                    <input type="file" id="prodImageFile" accept="image/*" onchange="handleProductImageFile(event)" class="hidden">  
                                </label>  
                                <p class="text-[11px] text-gray-400">Otomatis dikompresi agar ringan disinkronkan ke Cloud.</p>  
                            </div>  
                        </div>  
                        <input type="url" id="prodImageUrl" oninput="handleProductImageUrlInput(this.value)" placeholder="https://contoh.com/foto-produk.jpg"  
                            class="w-full px-3.5 py-2 bg-gray-50 border border-gray-200 rounded-xl text-xs focus:bg-white focus:border-segar-500 outline-none">  
                    </div>  
  
                    <button type="submit" id="submitProductBtn" class="w-full py-3 bg-segar-600 hover:bg-segar-700 text-white font-bold text-sm rounded-xl shadow-md shadow-segar-600/20 flex items-center justify-center gap-2 transition-all cursor-pointer">  
                        <i data-lucide="save" class="w-4 h-4"></i>  
                        <span>Simpan Produk ke Etalase</span>  
                    </button>  
                </form>  
            </div>  
  
            <!-- Tabel Daftar Produk -->  
            <div class="lg:col-span-7 bg-white rounded-3xl border border-gray-200 shadow-xs overflow-hidden">  
                <div class="p-5 border-b border-gray-100 flex flex-col sm:flex-row sm:items-center justify-between gap-3">  
                    <h3 class="font-heading font-bold text-lg text-gray-900">Daftar Produk Aktif</h3>  
                    <input type="text" id="adminSearchInput" oninput="renderAdminProductTable()" placeholder="Cari nama produk..."  
                        class="px-3.5 py-2 bg-gray-50 border border-gray-200 rounded-xl text-xs focus:bg-white focus:border-segar-500 outline-none w-full sm:w-56">  
                </div>  
  
                <div class="overflow-x-auto">  
                    <table class="w-full text-left border-collapse">  
                        <thead>  
                            <tr class="bg-gray-50/80 border-b border-gray-100 text-[11px] font-bold text-gray-500 uppercase tracking-wider">  
                                <th class="py-3.5 px-4">Produk</th>  
                                <th class="py-3.5 px-4">Kategori</th>  
                                <th class="py-3.5 px-4">Harga</th>  
                                <th class="py-3.5 px-4">Stok</th>  
                                <th class="py-3.5 px-4 text-right">Aksi</th>  
                            </tr>  
                        </thead>  
                        <tbody id="adminProductTableBody" class="divide-y divide-gray-100 text-sm"></tbody>  
                    </table>  
                </div>  
            </div>  
        </div>  
  
        <!-- TAB 3: PENGATURAN TOKO & KONEKSI FIREBASE CLOUD -->  
        <div id="adminTabSettings" class="hidden max-w-4xl space-y-8">  
            <form id="storeSettingsForm" onsubmit="handleSettingsSave(event)" class="bg-white rounded-3xl p-6 sm:p-8 border border-gray-200 shadow-xs space-y-8">  
                <!-- Identitas & Logo Toko -->  
                <div class="space-y-4">  
                    <h3 class="font-heading font-bold text-lg text-gray-900 border-b border-gray-100 pb-2 flex items-center gap-2">  
                        <i data-lucide="store" class="w-5 h-5 text-segar-600"></i>  
                        <span>Identitas &amp; Logo Toko</span>  
                    </h3>  
  
                    <div class="grid grid-cols-1 md:grid-cols-12 gap-6 items-center">  
                        <div class="md:col-span-4 flex flex-col items-center p-4 bg-gray-50 rounded-2xl border border-gray-200 text-center">  
                            <div id="settingsLogoPreview" class="w-16 h-16 bg-segar-600 rounded-2xl flex items-center justify-center text-white shadow-md overflow-hidden mb-3 text-2xl font-bold">  
                                <i data-lucide="leaf" class="w-8 h-8"></i>  
                            </div>  
                            <span class="text-xs font-semibold text-gray-700">Preview Logo</span>  
                            <button type="button" onclick="clearCustomLogo()" class="mt-2 text-[11px] text-rose-600 hover:underline cursor-pointer">  
                                Gunakan Ikon Daun Default  
                            </button>  
                        </div>  
  
                        <div class="md:col-span-8 space-y-4">  
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">  
                                <div>  
                                    <label class="block text-xs font-bold text-gray-700 uppercase tracking-wider mb-1.5">Nama Toko</label>  
                                    <input type="text" id="setStoreName" required class="w-full px-4 py-2.5 bg-gray-50 border border-gray-200 rounded-xl text-sm focus:bg-white focus:border-segar-500 outline-none">  
                                </div>  
                                <div>  
                                    <label class="block text-xs font-bold text-gray-700 uppercase tracking-wider mb-1.5">Tagline Header</label>  
                                    <input type="text" id="setStoreTagline" required class="w-full px-4 py-2.5 bg-gray-50 border border-gray-200 rounded-xl text-sm focus:bg-white focus:border-segar-500 outline-none">  
                                </div>  
                            </div>  
  
                            <div>  
                                <label class="block text-xs font-bold text-gray-700 uppercase tracking-wider mb-1.5">Logo Toko (Upload Gambar, Emoji, atau URL)</label>  
                                <div class="flex flex-col sm:flex-row gap-2">  
                                    <label class="inline-flex items-center justify-center gap-2 px-4 py-2.5 bg-segar-50 hover:bg-segar-100 text-segar-700 border border-segar-200 text-xs font-bold rounded-xl cursor-pointer transition-colors flex-shrink-0">  
                                        <i data-lucide="image-plus" class="w-4 h-4"></i>  
                                        <span>Upload Logo</span>  
                                        <input type="file" id="setLogoFile" accept="image/*" onchange="handleLogoFileUpload(event)" class="hidden">  
                                    </label>  
                                    <input type="text" id="setLogoUrl" oninput="handleLogoUrlInput(this.value)" placeholder="Tempel URL gambar atau ketik 1-2 emoji (misal: 🥬)"  
                                        class="flex-1 px-3.5 py-2.5 bg-gray-50 border border-gray-200 rounded-xl text-xs focus:bg-white focus:border-segar-500 outline-none">  
                                </div>  
                            </div>  
                        </div>  
                    </div>  
                </div>  
  
                <!-- Konten Hero Banner -->  
                <div class="space-y-4">  
                    <h3 class="font-heading font-bold text-lg text-gray-900 border-b border-gray-100 pb-2 flex items-center gap-2">  
                        <i data-lucide="layout" class="w-5 h-5 text-segar-600"></i>  
                        <span>Konten Banner Utama (Hero)</span>  
                    </h3>  
  
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">  
                        <div>  
                            <label class="block text-xs font-bold text-gray-700 uppercase tracking-wider mb-1.5">Badge Promo Singkat</label>  
                            <input type="text" id="setPromoSubtitle" required class="w-full px-4 py-2.5 bg-gray-50 border border-gray-200 rounded-xl text-sm focus:bg-white focus:border-segar-500 outline-none">  
                        </div>  
                        <div>  
                            <label class="block text-xs font-bold text-gray-700 uppercase tracking-wider mb-1.5">Teks Tombol Utama</label>  
                            <input type="text" id="setHeroBtnText" required class="w-full px-4 py-2.5 bg-gray-50 border border-gray-200 rounded-xl text-sm focus:bg-white focus:border-segar-500 outline-none">  
                        </div>  
                    </div>  
  
                    <div>  
                        <label class="block text-xs font-bold text-gray-700 uppercase tracking-wider mb-1.5">Judul Utama Banner</label>  
                        <input type="text" id="setHeroTitle" required class="w-full px-4 py-2.5 bg-gray-50 border border-gray-200 rounded-xl text-sm focus:bg-white focus:border-segar-500 outline-none">  
                    </div>  
  
                    <div>  
                        <label class="block text-xs font-bold text-gray-700 uppercase tracking-wider mb-1.5">Deskripsi Singkat Banner</label>  
                        <textarea id="setHeroDesc" rows="2" required class="w-full px-4 py-2.5 bg-gray-50 border border-gray-200 rounded-xl text-sm focus:bg-white focus:border-segar-500 outline-none"></textarea>  
                    </div>  
                </div>  
  
                <!-- Kontak WhatsApp & Footer -->  
                <div class="space-y-4">  
                    <h3 class="font-heading font-bold text-lg text-gray-900 border-b border-gray-100 pb-2 flex items-center gap-2">  
                        <i data-lucide="phone-call" class="w-5 h-5 text-segar-600"></i>  
                        <span>Kontak WhatsApp &amp; Informasi Footer</span>  
                    </h3>  
  
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">  
                        <div>  
                            <label class="block text-xs font-bold text-gray-700 uppercase tracking-wider mb-1.5">Nomor WhatsApp Admin (Format: 628...)</label>  
                            <input type="text" id="setWhatsappNumber" required placeholder="6281234567890" class="w-full px-4 py-2.5 bg-gray-50 border border-gray-200 rounded-xl text-sm focus:bg-white focus:border-segar-500 outline-none">  
                        </div>  
                        <div>  
                            <label class="block text-xs font-bold text-gray-700 uppercase tracking-wider mb-1.5">Alamat Toko</label>  
                            <input type="text" id="setStoreAddress" required class="w-full px-4 py-2.5 bg-gray-50 border border-gray-200 rounded-xl text-sm focus:bg-white focus:border-segar-500 outline-none">  
                        </div>  
                    </div>  
  
                    <div>  
                        <label class="block text-xs font-bold text-gray-700 uppercase tracking-wider mb-1.5">Deskripsi Footer Toko</label>  
                        <textarea id="setFooterDesc" rows="2" required class="w-full px-4 py-2.5 bg-gray-50 border border-gray-200 rounded-xl text-sm focus:bg-white focus:border-segar-500 outline-none"></textarea>  
                    </div>  
                </div>  
  
                <div class="pt-4 border-t border-gray-100 flex flex-col sm:flex-row items-center justify-between gap-4">  
                    <button type="button" onclick="openResetConfirmModal()" class="w-full sm:w-auto px-5 py-3 bg-rose-50 hover:bg-rose-100 text-rose-700 font-bold text-sm rounded-xl transition-colors flex items-center justify-center gap-2 cursor-pointer">  
                        <i data-lucide="rotate-ccw" class="w-4 h-4"></i>  
                        <span>Reset Data Toko ke Default</span>  
                    </button>  
  
                    <button type="submit" class="w-full sm:w-auto px-8 py-3 bg-segar-600 hover:bg-segar-700 text-white font-bold text-sm rounded-xl shadow-lg shadow-segar-600/20 flex items-center justify-center gap-2 transition-all cursor-pointer">  
                        <i data-lucide="check-circle" class="w-4 h-4"></i>  
                        <span>Simpan &amp; Sinkronkan</span>  
                    </button>  
                </div>  
            </form>  
  
            <!-- Kartu Status & Konfigurasi Firebase Cloud Firestore -->  
            <div class="bg-white rounded-3xl p-6 sm:p-8 border border-gray-200 shadow-xs space-y-5">  
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 border-b border-gray-100 pb-4">  
                    <div>  
                        <h3 class="font-heading font-bold text-lg text-gray-900 flex items-center gap-2">  
                            <i data-lucide="cloud" class="w-5 h-5 text-sky-600"></i>  
                            <span>Status Koneksi Firebase Cloud Firestore</span>  
                        </h3>  
                        <p class="text-xs text-gray-500 mt-1">Konfigurasi proyek <code class="font-mono font-bold text-gray-800">toko-segar</code> tertanam permanen di dalam kode <code class="font-mono">index.html</code>.</p>  
                    </div>  
                    <span id="adminCloudStatusBadge" class="inline-flex items-center gap-1.5 text-xs font-bold px-3 py-1.5 rounded-full bg-gray-100 text-gray-700 border border-gray-200 self-start sm:self-center">  
                        <span class="w-2 h-2 rounded-full bg-gray-400"></span>  
                        <span>Memeriksa Koneksi...</span>  
                    </span>  
                </div>  
  
                <form onsubmit="handleCustomFirebaseSave(event)" class="space-y-4">  
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 text-xs">  
                        <div>  
                            <label class="block font-bold text-gray-700 mb-1">Project ID</label>  
                            <input type="text" id="fbProjectId" required class="w-full px-3 py-2 bg-gray-50 border border-gray-200 rounded-xl font-mono focus:bg-white focus:border-segar-500 outline-none">  
                        </div>  
                        <div>  
                            <label class="block font-bold text-gray-700 mb-1">API Key</label>  
                            <input type="text" id="fbApiKey" required class="w-full px-3 py-2 bg-gray-50 border border-gray-200 rounded-xl font-mono focus:bg-white focus:border-segar-500 outline-none">  
                        </div>  
                        <div>  
                            <label class="block font-bold text-gray-700 mb-1">Auth Domain</label>  
                            <input type="text" id="fbAuthDomain" required class="w-full px-3 py-2 bg-gray-50 border border-gray-200 rounded-xl font-mono focus:bg-white focus:border-segar-500 outline-none">  
                        </div>  
                        <div>  
                            <label class="block font-bold text-gray-700 mb-1">Storage Bucket</label>  
                            <input type="text" id="fbStorageBucket" required class="w-full px-3 py-2 bg-gray-50 border border-gray-200 rounded-xl font-mono focus:bg-white focus:border-segar-500 outline-none">  
                        </div>  
                        <div>  
                            <label class="block font-bold text-gray-700 mb-1">Messaging Sender ID</label>  
                            <input type="text" id="fbMessagingSenderId" required class="w-full px-3 py-2 bg-gray-50 border border-gray-200 rounded-xl font-mono focus:bg-white focus:border-segar-500 outline-none">  
                        </div>  
                        <div>  
                            <label class="block font-bold text-gray-700 mb-1">App ID</label>  
                            <input type="text" id="fbAppId" required class="w-full px-3 py-2 bg-gray-50 border border-gray-200 rounded-xl font-mono focus:bg-white focus:border-segar-500 outline-none">  
                        </div>  
                    </div>  
  
                    <div class="flex flex-wrap items-center justify-between gap-3 pt-2">  
                        <button type="button" onclick="handleResetFirebaseConfig()" class="px-4 py-2 text-xs font-bold text-gray-600 hover:text-gray-900 bg-gray-100 hover:bg-gray-200 rounded-xl cursor-pointer">  
                            Kembalikan ke Config Bawaan (toko-segar)  
                        </button>  
                        <button type="submit" class="px-5 py-2.5 bg-sky-600 hover:bg-sky-700 text-white font-bold text-xs rounded-xl shadow-xs flex items-center gap-2 cursor-pointer">  
                            <i data-lucide="refresh-cw" class="w-3.5 h-3.5"></i>  
                            <span>Terapkan &amp; Hubungkan Ulang</span>  
                        </button>  
                    </div>  
                </form>  
            </div>  
        </div>  
  
        <!-- TAB 4: AKUN & KEAMANAN (UBAH USERNAME & PASSWORD ADMIN) -->  
        <div id="adminTabSecurity" class="hidden max-w-2xl">  
            <form id="adminSecurityForm" onsubmit="handleAdminCredentialsSave(event)" class="bg-white rounded-3xl p-6 sm:p-8 border border-gray-200 shadow-xs space-y-6">  
                <div class="border-b border-gray-100 pb-4 flex flex-col sm:flex-row sm:items-center justify-between gap-2">  
                    <div>  
                        <h3 class="font-heading font-bold text-lg text-gray-900 flex items-center gap-2">  
                            <i data-lucide="key-round" class="w-5 h-5 text-amber-500"></i>  
                            <span>Keamanan Akun Admin</span>  
                        </h3>  
                        <p class="text-xs text-gray-500 mt-1">Ubah username dan password admin. Perubahan tersimpan di Cloud Firestore &amp; browser, serta tidak terhapus saat Reset Data Toko.</p>  
                    </div>  
                    <span class="inline-flex items-center gap-1.5 text-[11px] font-bold text-emerald-700 bg-emerald-50 border border-emerald-200 px-3 py-1 rounded-full self-start sm:self-center">  
                        <i data-lucide="shield-check" class="w-3.5 h-3.5"></i>  
                        <span>Terlindungi</span>  
                    </span>  
                </div>  
  
                <!-- Kotak Umpan Balik Validasi / Sukses -->  
                <div id="securityFeedbackBox" class="hidden p-3.5 rounded-2xl text-xs font-semibold border"></div>  
  
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">  
                    <div>  
                        <label class="block text-xs font-bold text-gray-700 uppercase tracking-wider mb-1.5">Username Baru *</label>  
                        <input type="text" id="secNewUsername" required placeholder="Contoh: admin_segar"  
                            class="w-full px-4 py-2.5 bg-gray-50 border border-gray-200 rounded-xl text-sm focus:bg-white focus:border-segar-500 outline-none">  
                        <p class="text-[11px] text-gray-400 mt-1">Wajib tanpa spasi.</p>  
                    </div>  
                    <div>  
                        <label class="block text-xs font-bold text-gray-700 uppercase tracking-wider mb-1.5">Password Lama (Wajib) *</label>  
                        <div class="relative">  
                            <input type="password" id="secOldPassword" required placeholder="Masukkan password saat ini"  
                                class="w-full pl-4 pr-10 py-2.5 bg-gray-50 border border-gray-200 rounded-xl text-sm focus:bg-white focus:border-segar-500 outline-none">  
                            <button type="button" onclick="togglePasswordVisibility('secOldPassword', this)" class="absolute right-3 top-1/2 -translate-y-1/2 text-gray-400 hover:text-gray-600 cursor-pointer">  
                                <i data-lucide="eye" class="w-4 h-4"></i>  
                            </button>  
                        </div>  
                    </div>  
                </div>  
  
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-2 border-t border-gray-100">  
                    <div>  
                        <label class="block text-xs font-bold text-gray-700 uppercase tracking-wider mb-1.5">Password Baru (Opsional)</label>  
                        <div class="relative">  
                            <input type="password" id="secNewPassword" placeholder="Kosongkan jika tidak ganti password"  
                                class="w-full pl-4 pr-10 py-2.5 bg-gray-50 border border-gray-200 rounded-xl text-sm focus:bg-white focus:border-segar-500 outline-none">  
                            <button type="button" onclick="togglePasswordVisibility('secNewPassword', this)" class="absolute right-3 top-1/2 -translate-y-1/2 text-gray-400 hover:text-gray-600 cursor-pointer">  
                                <i data-lucide="eye" class="w-4 h-4"></i>  
                            </button>  
                        </div>  
                        <p class="text-[11px] text-gray-400 mt-1">Minimal 3 karakter jika mengganti password.</p>  
                    </div>  
                    <div>  
                        <label class="block text-xs font-bold text-gray-700 uppercase tracking-wider mb-1.5">Konfirmasi Password Baru</label>  
                        <div class="relative">  
                            <input type="password" id="secConfirmPassword" placeholder="Ulangi password baru"  
                                class="w-full pl-4 pr-10 py-2.5 bg-gray-50 border border-gray-200 rounded-xl text-sm focus:bg-white focus:border-segar-500 outline-none">  
                            <button type="button" onclick="togglePasswordVisibility('secConfirmPassword', this)" class="absolute right-3 top-1/2 -translate-y-1/2 text-gray-400 hover:text-gray-600 cursor-pointer">  
                                <i data-lucide="eye" class="w-4 h-4"></i>  
                            </button>  
                        </div>  
                    </div>  
                </div>  
  
                <div class="pt-3 flex flex-col sm:flex-row items-center justify-between gap-4 border-t border-gray-100">  
                    <button type="button" onclick="openResetCredentialsModal()" class="text-xs font-semibold text-gray-500 hover:text-rose-600 underline cursor-pointer">  
                        Kembalikan Kredensial ke Bawaan (admin / 123)  
                    </button>  
  
                    <button type="submit" class="w-full sm:w-auto px-7 py-3 bg-gray-900 hover:bg-gray-800 text-white font-bold text-sm rounded-xl shadow-md flex items-center justify-center gap-2 transition-all cursor-pointer">  
                        <i data-lucide="lock" class="w-4 h-4 text-amber-400"></i>  
                        <span>Simpan Username &amp; Password</span>  
                    </button>  
                </div>  
            </form>  
        </div>  
    </div>  
  
    <!-- ===================================================================== -->  
    <!-- MODAL LOGIN ADMIN                                                     -->  
    <!-- ===================================================================== -->  
    <div id="loginModal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-black/60 backdrop-blur-xs">  
        <div class="bg-white rounded-3xl max-w-md w-full p-6 sm:p-8 shadow-2xl space-y-6 relative">  
            <button onclick="closeLoginModal()" class="absolute top-5 right-5 p-2 text-gray-400 hover:text-gray-700 hover:bg-gray-100 rounded-full transition-colors cursor-pointer">  
                <i data-lucide="x" class="w-5 h-5"></i>  
            </button>  
  
            <div class="text-center space-y-2">  
                <div class="w-14 h-14 bg-segar-100 text-segar-600 rounded-2xl flex items-center justify-center mx-auto">  
                    <i data-lucide="shield-lock" class="w-7 h-7"></i>  
                </div>  
                <h3 class="font-heading font-extrabold text-2xl text-gray-900">Login Admin Toko</h3>  
                <p class="text-sm text-gray-500">Masukkan kredensial pengelola toko Segar.</p>  
            </div>  
  
            <form onsubmit="handleAdminLogin(event)" class="space-y-4">  
                <div>  
                    <label class="block text-xs font-bold text-gray-700 uppercase tracking-wider mb-1.5">Username</label>  
                    <input type="text" id="loginUsername" required placeholder="Masukkan username admin"  
                        class="w-full px-4 py-3 bg-gray-50 border border-gray-200 rounded-xl text-sm focus:bg-white focus:border-segar-500 outline-none">  
                </div>  
                <div>  
                    <label class="block text-xs font-bold text-gray-700 uppercase tracking-wider mb-1.5">Password</label>  
                    <input type="password" id="loginPassword" required placeholder="Masukkan password admin"  
                        class="w-full px-4 py-3 bg-gray-50 border border-gray-200 rounded-xl text-sm focus:bg-white focus:border-segar-500 outline-none">  
                </div>  
                <p id="loginErrorMsg" class="hidden text-xs font-semibold text-rose-600 bg-rose-50 p-2.5 rounded-xl border border-rose-200">  
                    Username atau password tidak sesuai!  
                </p>  
                <button type="submit" class="w-full py-3.5 bg-segar-600 hover:bg-segar-700 text-white font-bold text-sm rounded-xl shadow-lg shadow-segar-600/20 transition-all cursor-pointer">  
                    Masuk ke Dashboard Admin  
                </button>  
            </form>  
        </div>  
    </div>  
  
    <!-- ===================================================================== -->  
    <!-- MODAL DETAIL PRODUK (PELANGGAN)                                       -->  
    <!-- ===================================================================== -->  
    <div id="productDetailModal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-black/55 backdrop-blur-xs">  
        <div class="bg-white rounded-3xl max-w-lg w-full overflow-hidden shadow-2xl relative">  
            <button onclick="closeProductDetailModal()" class="absolute top-4 right-4 z-10 p-2 bg-white/90 text-gray-600 hover:text-gray-900 rounded-full shadow-md cursor-pointer">  
                <i data-lucide="x" class="w-5 h-5"></i>  
            </button>  
            <div class="aspect-[16/10] bg-gray-100 overflow-hidden">  
                <img id="detailProdImage" src="" alt="" class="w-full h-full object-cover">  
            </div>  
            <div class="p-6 space-y-4">  
                <div class="flex items-center justify-between gap-2">  
                    <span id="detailProdCategory" class="px-3 py-1 bg-segar-50 text-segar-700 text-xs font-bold rounded-full border border-segar-200">Kategori</span>  
                    <span id="detailProdStock" class="text-xs font-semibold text-gray-500">Stok tersedia</span>  
                </div>  
                <div>  
                    <h3 id="detailProdName" class="font-heading font-extrabold text-2xl text-gray-900">Nama Produk</h3>  
                    <div class="flex items-baseline gap-1.5 mt-1">  
                        <span id="detailProdPrice" class="font-heading font-extrabold text-xl text-segar-700">Rp 0</span>  
                        <span id="detailProdUnit" class="text-xs text-gray-500 font-medium">/unit</span>  
                    </div>  
                </div>  
                <p id="detailProdDesc" class="text-sm text-gray-600 leading-relaxed"></p>  
                <button id="detailAddToCartBtn" class="w-full py-3.5 bg-segar-600 hover:bg-segar-700 text-white font-bold rounded-xl shadow-md shadow-segar-600/20 flex items-center justify-center gap-2 transition-colors cursor-pointer">  
                    <i data-lucide="plus-circle" class="w-5 h-5"></i>  
                    <span>Tambah ke Keranjang</span>  
                </button>  
            </div>  
        </div>  
    </div>  
  
    <!-- ===================================================================== -->  
    <!-- SLIDE-OVER KERANJANG BELANJA & FORM CHECKOUT                          -->  
    <!-- ===================================================================== -->  
    <div id="cartOverlay" onclick="toggleCart()" class="fixed inset-0 bg-black/50 backdrop-blur-xs z-50 hidden transition-opacity"></div>  
    <aside id="cartDrawer" class="fixed top-0 right-0 h-full w-full max-w-md bg-white z-50 shadow-2xl transform translate-x-full transition-transform duration-300 flex flex-col">  
        <div class="p-5 border-b border-gray-100 flex items-center justify-between bg-segar-50/70">  
            <div class="flex items-center gap-2.5">  
                <i data-lucide="shopping-bag" class="w-5 h-5 text-segar-600"></i>  
                <h3 class="font-heading font-bold text-lg text-gray-900">Keranjang Belanja</h3>  
            </div>  
            <button onclick="toggleCart()" class="p-2 text-gray-400 hover:text-gray-700 hover:bg-gray-100 rounded-full transition-colors cursor-pointer">  
                <i data-lucide="x" class="w-5 h-5"></i>  
            </button>  
        </div>  
  
        <div class="flex-1 overflow-y-auto p-5 space-y-5">  
            <div id="cartItemsContainer" class="space-y-3"></div>  
  
            <div id="checkoutFormSection" class="hidden pt-4 border-t border-gray-200 space-y-3">  
                <h4 class="font-heading font-bold text-sm text-gray-900 flex items-center gap-1.5">  
                    <i data-lucide="map-pin" class="w-4 h-4 text-segar-600"></i>  
                    <span>Detail Pengiriman &amp; Pembayaran</span>  
                </h4>  
                <div>  
                    <label class="block text-xs font-semibold text-gray-600 mb-1">Nama Lengkap Pembeli *</label>  
                    <input type="text" id="custName" placeholder="Contoh: Rina Wijaya" class="w-full px-3.5 py-2 bg-gray-50 border border-gray-200 rounded-xl text-sm focus:bg-white focus:border-segar-500 outline-none">  
                </div>  
                <div>  
                    <label class="block text-xs font-semibold text-gray-600 mb-1">Nomor WhatsApp Pembeli *</label>  
                    <input type="tel" id="custWhatsapp" placeholder="Contoh: 081234567890" class="w-full px-3.5 py-2 bg-gray-50 border border-gray-200 rounded-xl text-sm focus:bg-white focus:border-segar-500 outline-none">  
                </div>  
                <div>  
                    <label class="block text-xs font-semibold text-gray-600 mb-1">Alamat Lengkap Pengiriman *</label>  
                    <textarea id="custAddress" rows="2" placeholder="Jl. Mawar No. 10, Kelurahan..." class="w-full px-3.5 py-2 bg-gray-50 border border-gray-200 rounded-xl text-sm focus:bg-white focus:border-segar-500 outline-none"></textarea>  
                </div>  
                <div>  
                    <label class="block text-xs font-semibold text-gray-600 mb-1">Metode Pembayaran</label>  
                    <select id="custPayment" class="w-full px-3.5 py-2 bg-gray-50 border border-gray-200 rounded-xl text-sm focus:bg-white focus:border-segar-500 outline-none">  
                        <option value="COD (Bayar di Tempat)">COD (Bayar di Tempat)</option>  
                        <option value="Transfer Bank (BCA / Mandiri)">Transfer Bank (BCA / Mandiri)</option>  
                        <option value="QRIS / E-Wallet">QRIS / E-Wallet</option>  
                    </select>  
                </div>  
            </div>  
        </div>  
  
        <div id="cartFooter" class="p-5 border-t border-gray-100 bg-gray-50 space-y-3 hidden">  
            <div class="space-y-1 text-sm">  
                <div class="flex justify-between text-gray-500">  
                    <span>Subtotal Produk</span>  
                    <span id="cartSubtotal">Rp 0</span>  
                </div>  
                <div class="flex justify-between text-gray-500">  
                    <span>Ongkos Kirim</span>  
                    <span class="text-segar-600 font-semibold">Gratis</span>  
                </div>  
                <div class="flex justify-between text-base font-extrabold text-gray-900 pt-2 border-t border-gray-200">  
                    <span>Total Bayar</span>  
                    <span id="cartTotal" class="text-segar-700">Rp 0</span>  
                </div>  
            </div>  
  
            <button onclick="processCheckout()" class="w-full py-3.5 px-6 bg-segar-600 hover:bg-segar-700 text-white font-bold rounded-xl shadow-lg shadow-segar-600/20 flex items-center justify-center gap-2 transition-all cursor-pointer">  
                <i data-lucide="check-circle" class="w-5 h-5"></i>  
                <span>Checkout &amp; Pesan Sekarang</span>  
            </button>  
        </div>  
    </aside>  
  
    <!-- MODAL KONFIRMASI CHECKOUT -->  
    <div id="checkoutModal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-black/50 backdrop-blur-xs">  
        <div class="bg-white rounded-3xl max-w-md w-full p-6 shadow-2xl space-y-4">  
            <div class="w-12 h-12 rounded-full bg-segar-100 text-segar-600 flex items-center justify-center mx-auto">  
                <i data-lucide="check-circle-2" class="w-7 h-7"></i>  
            </div>  
            <div class="text-center">  
                <span id="checkoutOrderIdBadge" class="inline-block px-3 py-1 bg-segar-50 text-segar-700 font-mono font-bold text-xs rounded-full border border-segar-200 mb-1.5">#SGR-1001</span>  
                <h3 class="font-heading font-bold text-xl text-gray-900">Pesanan Berhasil Dicatat!</h3>  
                <p class="text-sm text-gray-500 mt-1">Pesanan telah dikirim ke toko. Anda juga dapat mengirim ringkasan ke WhatsApp penjual:</p>  
            </div>  
            <div id="orderSummaryBox" class="bg-gray-50 p-4 rounded-2xl text-xs font-mono text-gray-700 whitespace-pre-line border border-gray-200 max-h-52 overflow-y-auto"></div>  
            <div class="flex flex-col sm:flex-row gap-2.5 pt-2">  
                <a id="waDirectLink" href="#" target="_blank" rel="noopener noreferrer" onclick="finishOrder()" class="flex-1 py-2.5 px-4 bg-segar-600 hover:bg-segar-700 text-white font-bold rounded-xl text-sm text-center flex items-center justify-center gap-1.5 transition-colors">  
                    <i data-lucide="message-circle" class="w-4 h-4"></i>  
                    <span>Kirim ke WhatsApp</span>  
                </a>  
                <button onclick="finishOrder()" class="flex-1 py-2.5 px-4 bg-gray-100 hover:bg-gray-200 text-gray-800 font-semibold rounded-xl text-sm transition-colors cursor-pointer">  
                    Selesai &amp; Tutup  
                </button>  
            </div>  
        </div>  
    </div>  
  
    <!-- MODAL KONFIRMASI RESET DATA TOKO -->  
    <div id="resetConfirmModal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-black/50 backdrop-blur-xs">  
        <div class="bg-white rounded-3xl max-w-sm w-full p-6 shadow-2xl space-y-4 text-center">  
            <div class="w-12 h-12 rounded-full bg-rose-100 text-rose-600 flex items-center justify-center mx-auto">  
                <i data-lucide="alert-triangle" class="w-6 h-6"></i>  
            </div>  
            <h3 class="font-heading font-bold text-lg text-gray-900">Reset Data Toko ke Default?</h3>  
            <p class="text-xs text-gray-500 leading-relaxed">Produk, logo, dan pengaturan tampilan toko akan dikembalikan ke bawaan. <strong>Username &amp; password admin tetap aman.</strong></p>  
            <div class="flex gap-3 pt-2">  
                <button onclick="closeResetConfirmModal()" class="flex-1 py-2.5 bg-gray-100 hover:bg-gray-200 text-gray-700 font-semibold rounded-xl text-sm cursor-pointer">  
                    Batal  
                </button>  
                <button onclick="executeResetDefault()" class="flex-1 py-2.5 bg-rose-600 hover:bg-rose-700 text-white font-bold rounded-xl text-sm cursor-pointer">  
                    Ya, Reset Toko  
                </button>  
            </div>  
        </div>  
    </div>  
  
    <!-- MODAL KONFIRMASI RESET KREDENSIAL ADMIN -->  
    <div id="resetCredentialsModal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-black/50 backdrop-blur-xs">  
        <div class="bg-white rounded-3xl max-w-sm w-full p-6 shadow-2xl space-y-4 text-center">  
            <div class="w-12 h-12 rounded-full bg-amber-100 text-amber-600 flex items-center justify-center mx-auto">  
                <i data-lucide="key-round" class="w-6 h-6"></i>  
            </div>  
            <h3 class="font-heading font-bold text-lg text-gray-900">Kembalikan Username &amp; Password?</h3>  
            <p class="text-xs text-gray-500 leading-relaxed">Kredensial login admin akan dikembalikan ke awal (<code class="font-bold text-gray-800">admin</code> / <code class="font-bold text-gray-800">123</code>).</p>  
            <div class="flex gap-3 pt-2">  
                <button onclick="closeResetCredentialsModal()" class="flex-1 py-2.5 bg-gray-100 hover:bg-gray-200 text-gray-700 font-semibold rounded-xl text-sm cursor-pointer">  
                    Batal  
                </button>  
                <button onclick="executeResetCredentials()" class="flex-1 py-2.5 bg-amber-500 hover:bg-amber-600 text-white font-bold rounded-xl text-sm cursor-pointer">  
                    Ya, Kembalikan  
                </button>  
            </div>  
        </div>  
    </div>  
  
    <!-- TOAST NOTIFICATION -->  
    <div id="toast" class="fixed bottom-5 right-5 z-50 transform translate-y-24 opacity-0 transition-all duration-300 pointer-events-none">  
        <div class="bg-gray-900 text-white px-4 py-3 rounded-2xl shadow-xl flex items-center gap-3 text-sm font-medium border border-gray-800">  
            <div id="toastIconBg" class="w-6 h-6 rounded-full bg-segar-500 flex items-center justify-center text-white flex-shrink-0">  
                <i data-lucide="check" class="w-4 h-4"></i>  
            </div>  
            <span id="toastMessage">Notifikasi berhasil</span>  
        </div>  
    </div>  
  
    <!-- FOOTER DINAMIS + INDIKATOR STATUS CLOUD -->  
    <footer class="bg-white border-t border-gray-200 mt-16">  
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12">  
            <div class="grid grid-cols-1 md:grid-cols-4 gap-8">  
                <div class="md:col-span-2 space-y-4">  
                    <div class="flex items-center gap-2.5">  
                        <div id="footerLogoContainer" class="w-9 h-9 bg-segar-600 rounded-xl flex items-center justify-center text-white overflow-hidden text-lg font-bold">  
                            <i data-lucide="leaf" class="w-5 h-5"></i>  
                        </div>  
                        <span id="footerStoreName" class="font-heading font-extrabold text-xl text-segar-800">Segar</span>  
                    </div>  
                    <p id="footerDescription" class="text-gray-500 text-sm max-w-md leading-relaxed">  
                        Toko online kebutuhan dapur segar terpercaya. Menghubungkan petani dan nelayan lokal langsung ke meja makan Anda dengan kualitas terbaik dan harga jujur.  
                    </p>  
                </div>  
  
                <div class="space-y-3">  
                    <h4 class="font-heading font-bold text-sm text-gray-900 uppercase tracking-wider">Jam Operasional</h4>  
                    <ul class="text-sm text-gray-500 space-y-2">  
                        <li class="flex items-center gap-2">  
                            <i data-lucide="clock" class="w-4 h-4 text-segar-600"></i>  
                            <span>Senin - Minggu: 06.00 - 21.00 WIB</span>  
                        </li>  
                        <li class="flex items-center gap-2">  
                            <i data-lucide="zap" class="w-4 h-4 text-segar-600"></i>  
                            <span>Panen Pagi: 06.30 WIB</span>  
                        </li>  
                    </ul>  
                </div>  
  
                <div class="space-y-3">  
                    <h4 class="font-heading font-bold text-sm text-gray-900 uppercase tracking-wider">Hubungi Kami</h4>  
                    <ul class="text-sm text-gray-500 space-y-2">  
                        <li class="flex items-center gap-2">  
                            <i data-lucide="phone" class="w-4 h-4 text-segar-600"></i>  
                            <span id="footerWhatsappDisplay">6281234567890</span>  
                        </li>  
                        <li class="flex items-center gap-2">  
                            <i data-lucide="map-pin" class="w-4 h-4 text-segar-600"></i>  
                            <span id="footerAddressDisplay">Jl. Kebun Segar No. 12</span>  
                        </li>  
                    </ul>  
                </div>  
            </div>  
  
            <div class="border-t border-gray-100 mt-10 pt-6 flex flex-col sm:flex-row items-center justify-between text-xs text-gray-400 gap-4">  
                <p>&copy; 2026 <span id="footerCopyrightName">Segar</span>. Hak Cipta Dilindungi.</p>  
                <!-- Indikator Status Koneksi Cloud Firestore -->  
                <div id="footerCloudIndicator" class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-gray-100 text-gray-600 font-medium">  
                    <span id="footerCloudDot" class="w-2 h-2 rounded-full bg-amber-400"></span>  
                    <span id="footerCloudText">Menghubungkan ke Cloud...</span>  
                </div>  
            </div>  
        </div>  
    </footer>  
  
    <!-- ===================================================================== -->  
    <!-- FIREBASE CLOUD FIRESTORE (ES MODULES SDK v10+) & APLIKASI TOKO SEGAR -->  
    <!-- ===================================================================== -->  
    <script type="module">  
        import { initializeApp, deleteApp, getApps } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-app.js";  
        import {  
            getFirestore,  
            collection,  
            doc,  
            setDoc,  
            addDoc,  
            updateDoc,  
            deleteDoc,  
            onSnapshot,  
            query,  
            orderBy,  
            writeBatch  
        } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-firestore.js";  
  
        // ---------------------------------------------------------------------  
        // 1. KONFIGURASI PERMANEN FIREBASE PROYEK "toko-segar"  
        // ---------------------------------------------------------------------  
        const DEFAULT_FIREBASE_CONFIG = {  
            apiKey: "AIzaSyD_Gt1gx4x4ftxMQ73hOgzgBK4nBJd5foc",  
            authDomain: "toko-segar.firebaseapp.com",  
            projectId: "toko-segar",  
            storageBucket: "toko-segar.firebasestorage.app",  
            messagingSenderId: "922799364702",  
            appId: "1:922799364702:web:b8c4783bd639167255b2cf",  
            measurementId: "G-6TJ88SKFJE"  
        };  
  
        const DEFAULT_SETTINGS = {  
            storeName: "Segar",  
            storeTagline: "Fresh Market",  
            logoUrl: "",  
            promoSubtitle: "Panen Pagi Ini • Gratis Ongkir Min. Rp 100rb",  
            heroTitle: "Belanja Sayur & Buah Segar Langsung dari Petani",  
            heroDesc: "Kami menjamin kesegaran 100% bahan makanan harian Anda. Dipetik langsung saat fajar dan diantar cepat sampai ke depan pintu rumah Anda.",  
            heroBtnText: "Belanja Sekarang",  
            whatsappNumber: "6281234567890",  
            storeAddress: "Jl. Kebun Segar No. 12, Bekasi",  
            footerDesc: "Toko online kebutuhan dapur segar terpercaya. Menghubungkan petani dan nelayan lokal langsung ke meja makan Anda dengan kualitas terbaik dan harga jujur."  
        };  
  
        const DEFAULT_PRODUCTS = [  
            {  
                id: "prod-1",  
                name: "Bayam Hijau Organik",  
                category: "Sayuran",  
                unit: "/ikat (250gr)",  
                price: 6500,  
                stock: 40,  
                desc: "Daun bayam hijau segar dipanen pagi hari tanpa pestisida kimia berlebih, cocok untuk sayur bening atau tumis.",  
                image: "https://images.unsplash.com/photo-1576045057995-568f588f82fb?auto=format&fit=crop&w=600&q=80"  
            },  
            {  
                id: "prod-2",  
                name: "Apel Fuji Premium",  
                category: "Buah",  
                unit: "/500gr",  
                price: 24000,  
                stock: 25,  
                desc: "Apel Fuji renyah dengan rasa manis alami dan aroma segar, ideal untuk camilan sehat atau jus.",  
                image: "https://images.unsplash.com/photo-1560806887-1e4cd0b6cbd6?auto=format&fit=crop&w=600&q=80"  
            },  
            {  
                id: "prod-3",  
                name: "Wortel Brastagi Manis",  
                category: "Sayuran",  
                unit: "/500gr",  
                price: 9000,  
                stock: 35,  
                desc: "Wortel pilihan berdaging tebal dan manis alami, kaya beta-karoten untuk sup, capcay, maupun mpasi.",  
                image: "https://images.unsplash.com/photo-1598170845058-32b9d6a5da37?auto=format&fit=crop&w=600&q=80"  
            },  
            {  
                id: "prod-4",  
                name: "Fillet Salmon Norwegia",  
                category: "Daging & Ikan",  
                unit: "/200gr",  
                price: 68000,  
                stock: 15,  
                desc: "Potongan fillet ikan salmon segar rendah duri, dikemas higienis untuk panggang, pan-seared, atau sashimi.",  
                image: "https://images.unsplash.com/photo-1599084993091-1cb5c0721cc6?auto=format&fit=crop&w=600&q=80"  
            },  
            {  
                id: "prod-5",  
                name: "Alpukat Mentega Matang",  
                category: "Buah",  
                unit: "/kg",  
                price: 32000,  
                stock: 20,  
                desc: "Alpukat mentega bertekstur lembut dan pulen, siap santap atau diolah menjadi minuman segar.",  
                image: "https://images.unsplash.com/photo-1523049673857-eb18f1d7b578?auto=format&fit=crop&w=600&q=80"  
            },  
            {  
                id: "prod-6",  
                name: "Beras Pandan Wangi Super",  
                category: "Bahan Pokok",  
                unit: "/5kg",  
                price: 74500,  
                stock: 30,  
                desc: "Beras pulen wangi alami tanpa pemutih, menghasilkan nasi yang lembut dan harum untuk santapan keluarga.",  
                image: "https://images.unsplash.com/photo-1586201375761-83865001e31c?auto=format&fit=crop&w=600&q=80"  
            },  
            {  
                id: "prod-7",  
                name: "Dada Ayam Fillet Segar",  
                category: "Daging & Ikan",  
                unit: "/500gr",  
                price: 29500,  
                stock: 22,  
                desc: "Daging dada ayam segar tanpa tulang dan kulit, diproses higienis untuk menu harian sehat.",  
                image: "https://images.unsplash.com/photo-1604503468506-a8da13d82791?auto=format&fit=crop&w=600&q=80"  
            },  
            {  
                id: "prod-8",  
                name: "Telur Ayam Negeri Segar",  
                category: "Bahan Pokok",  
                unit: "/kg",  
                price: 28000,  
                stock: 50,  
                desc: "Telur ayam segar cangkang bersih dan kuat, sumber protein ekonomis untuk kebutuhan dapur setiap hari.",  
                image: "https://images.unsplash.com/photo-1582722872445-44dc5f7e3c8f?auto=format&fit=crop&w=600&q=80"  
            }  
        ];  
  
        const DEFAULT_ADMIN_CREDENTIALS = {  
            username: "admin",  
            password: "123"  
        };  
  
        const STORAGE_KEYS = {  
            SETTINGS: "segar_fb_settings_v1",  
            PRODUCTS: "segar_fb_products_v1",  
            ORDERS: "segar_fb_orders_v1",  
            ADMIN_CREDENTIALS: "segar_fb_admin_creds_v1",  
            FIREBASE_OVERRIDE: "segar_fb_config_override_v1",  
            ADMIN_SESSION: "segar_fb_admin_logged_in_v1"  
        };  
  
        // ---------------------------------------------------------------------  
        // 2. STATE APLIKASI  
        // ---------------------------------------------------------------------  
        let storeSettings = safeParseJSON(localStorage.getItem(STORAGE_KEYS.SETTINGS), DEFAULT_SETTINGS);  
        let products = safeParseJSON(localStorage.getItem(STORAGE_KEYS.PRODUCTS), DEFAULT_PRODUCTS);  
        let orders = safeParseJSON(localStorage.getItem(STORAGE_KEYS.ORDERS), []);  
        let adminCredentials = safeParseJSON(localStorage.getItem(STORAGE_KEYS.ADMIN_CREDENTIALS), DEFAULT_ADMIN_CREDENTIALS);  
        let isAdminLoggedIn = sessionStorage.getItem(STORAGE_KEYS.ADMIN_SESSION) === "true";  
  
        let cart = [];  
        let currentCategory = "Semua";  
        let searchQuery = "";  
        let activeView = "store"; // 'store' atau 'admin'  
        let activeAdminTab = "orders"; // 'orders', 'products', 'settings', 'security'  
        let currentOrderFilter = "Semua";  
  
        let uploadedProductImageBase64 = "";  
        let uploadedLogoBase64 = "";  
  
        // Klik logo 3 kali dalam 2 detik untuk membuka pintu login admin  
        let logoClickCount = 0;  
        let logoClickTimer = null;  
  
        // Instance & unsubscribe listener Cloud Firestore  
        let db = null;  
        let unsubscribers = [];  
        let isCloudConnected = false;  
        let hasSeededProducts = false;  
  
        function safeParseJSON(raw, fallback) {  
            try {  
                if (!raw) return structuredClone(fallback);  
                return JSON.parse(raw);  
            } catch {  
                return structuredClone(fallback);  
            }  
        }  
  
        function getActiveFirebaseConfig() {  
            const override = safeParseJSON(localStorage.getItem(STORAGE_KEYS.FIREBASE_OVERRIDE), null);  
            return override && override.apiKey && override.projectId ? override : { ...DEFAULT_FIREBASE_CONFIG };  
        }  
  
        function saveLocalCache() {  
            try {  
                localStorage.setItem(STORAGE_KEYS.SETTINGS, JSON.stringify(storeSettings));  
                localStorage.setItem(STORAGE_KEYS.PRODUCTS, JSON.stringify(products));  
                localStorage.setItem(STORAGE_KEYS.ORDERS, JSON.stringify(orders));  
                localStorage.setItem(STORAGE_KEYS.ADMIN_CREDENTIALS, JSON.stringify(adminCredentials));  
            } catch (err) {  
                console.warn("Cache lokal penuh:", err);  
            }  
        }  
  
        function setCloudStatus(status, label) {  
            isCloudConnected = status === "connected";  
            const dot = document.getElementById("footerCloudDot");  
            const text = document.getElementById("footerCloudText");  
            const adminBadge = document.getElementById("adminCloudStatusBadge");  
  
            if (dot && text) {  
                dot.className = "w-2 h-2 rounded-full " + (  
                    status === "connected" ? "bg-emerald-500 animate-pulse" :  
                    status === "error" ? "bg-rose-500" : "bg-amber-400"  
                );  
                text.textContent = label;  
            }  
  
            if (adminBadge) {  
                const badgeClass = status === "connected"  
                    ? "inline-flex items-center gap-1.5 text-xs font-bold px-3 py-1.5 rounded-full bg-emerald-50 text-emerald-700 border border-emerald-200 self-start sm:self-center"  
                    : status === "error"  
                    ? "inline-flex items-center gap-1.5 text-xs font-bold px-3 py-1.5 rounded-full bg-rose-50 text-rose-700 border border-rose-200 self-start sm:self-center"  
                    : "inline-flex items-center gap-1.5 text-xs font-bold px-3 py-1.5 rounded-full bg-amber-50 text-amber-800 border border-amber-200 self-start sm:self-center";  
                const dotColor = status === "connected" ? "bg-emerald-500" : status === "error" ? "bg-rose-500" : "bg-amber-400";  
                adminBadge.className = badgeClass;  
                adminBadge.innerHTML = `<span class="w-2 h-2 rounded-full ${dotColor}"></span><span>${label}</span>`;  
            }  
        }  
  
        // ---------------------------------------------------------------------  
        // 3. INISIALISASI & SINKRONISASI REAL-TIME CLOUD FIRESTORE  
        // ---------------------------------------------------------------------  
        async function initFirebaseRealtime() {  
            // Bersihkan listener lama jika re-connect  
            unsubscribers.forEach(fn => {  
                try { fn(); } catch {}  
            });  
            unsubscribers = [];  
  
            const config = getActiveFirebaseConfig();  
            populateFirebaseConfigForm(config);  
  
            try {  
                for (const existingApp of getApps()) {  
                    await deleteApp(existingApp);  
                }  
                const app = initializeApp(config, "segar-cloud-app");  
                db = getFirestore(app);  
  
                // Listener 1: Pengaturan Toko (dokumen storeConfig/main)  
                const unsubSettings = onSnapshot(doc(db, "storeConfig", "main"), (snap) => {  
                    setCloudStatus("connected", `Terhubung • ${config.projectId}`);  
                    if (snap.exists()) {  
                        storeSettings = { ...DEFAULT_SETTINGS, ...snap.data() };  
                        saveLocalCache();  
                        applyStoreSettingsToUI();  
                    } else {  
                        // Seed dokumen pengaturan awal jika belum ada  
                        setDoc(doc(db, "storeConfig", "main"), storeSettings).catch(() => {});  
                    }  
                }, (err) => {  
                    console.error("Firestore settings error:", err);  
                    setCloudStatus("error", "Mode Lokal (Cek Rules Firestore)");  
                });  
  
                // Listener 2: Katalog Produk (koleksi products)  
                const unsubProducts = onSnapshot(collection(db, "products"), (snapshot) => {  
                    setCloudStatus("connected", `Terhubung • ${config.projectId}`);  
                    if (snapshot.empty && !hasSeededProducts) {  
                        hasSeededProducts = true;  
                        seedInitialProductsToFirestore();  
                        return;  
                    }  
                    const cloudProducts = [];  
                    snapshot.forEach((docSnap) => {  
                        cloudProducts.push({ id: docSnap.id, ...docSnap.data() });  
                    });  
                    if (cloudProducts.length > 0 || hasSeededProducts) {  
                        products = cloudProducts;  
                        saveLocalCache();  
                        renderCustomerProducts();  
                        if (isAdminLoggedIn) {  
                            renderAdminProductTable();  
                            updateAdminCounts();  
                        }  
                    }  
                }, (err) => {  
                    console.error("Firestore products error:", err);  
                    setCloudStatus("error", "Mode Lokal (Cek Rules Firestore)");  
                });  
  
                // Listener 3: Kredensial Admin (dokumen adminSecurity/credentials)  
                const unsubCreds = onSnapshot(doc(db, "adminSecurity", "credentials"), (snap) => {  
                    if (snap.exists()) {  
                        const data = snap.data();  
                        if (data.username && data.password) {  
                            adminCredentials = {  
                                username: String(data.username),  
                                password: String(data.password)  
                            };  
                            saveLocalCache();  
                            updateAdminUserLabel();  
                        }  
                    } else {  
                        setDoc(doc(db, "adminSecurity", "credentials"), adminCredentials).catch(() => {});  
                    }  
                }, (err) => {  
                    console.warn("Firestore admin credentials listener:", err);  
                });  
  
                // Listener 4: Pesanan Masuk (koleksi orders)  
                const ordersQuery = query(collection(db, "orders"), orderBy("createdAt", "desc"));  
                const unsubOrders = onSnapshot(ordersQuery, (snapshot) => {  
                    const cloudOrders = [];  
                    snapshot.forEach((docSnap) => {  
                        cloudOrders.push({ docId: docSnap.id, ...docSnap.data() });  
                    });  
                    orders = cloudOrders;  
                    saveLocalCache();  
                    if (isAdminLoggedIn) {  
                        renderAdminOrders();  
                        updateOrderStats();  
                    }  
                }, (err) => {  
                    // Fallback query tanpa orderBy jika index/field belum terbentuk  
                    const fallbackUnsub = onSnapshot(collection(db, "orders"), (snap) => {  
                        const list = [];  
                        snap.forEach((d) => list.push({ docId: d.id, ...d.data() }));  
                        list.sort((a, b) => (b.createdAt || 0) - (a.createdAt || 0));  
                        orders = list;  
                        saveLocalCache();  
                        if (isAdminLoggedIn) {  
                            renderAdminOrders();  
                            updateOrderStats();  
                        }  
                    }, () => {});  
                    unsubscribers.push(fallbackUnsub);  
                    console.warn("Orders orderBy fallback:", err);  
                });  
  
                unsubscribers.push(unsubSettings, unsubProducts, unsubCreds, unsubOrders);  
            } catch (err) {  
                console.error("Gagal menginisialisasi Firebase:", err);  
                setCloudStatus("error", "Mode Lokal (Offline)");  
            }  
        }  
  
        async function seedInitialProductsToFirestore() {  
            if (!db) return;  
            try {  
                const batch = writeBatch(db);  
                DEFAULT_PRODUCTS.forEach((item) => {  
                    const { id, ...payload } = item;  
                    batch.set(doc(db, "products", id), payload);  
                });  
                await batch.commit();  
            } catch (err) {  
                console.warn("Gagal seed produk awal ke Firestore:", err);  
            }  
        }  
  
        // ---------------------------------------------------------------------  
        // 4. FORMAT & NOTIFIKASI TOAST  
        // ---------------------------------------------------------------------  
        function formatRupiah(num) {  
            return "Rp " + Number(num || 0).toLocaleString("id-ID");  
        }  
  
        function escapeHTML(str) {  
            return String(str || "")  
                .replace(/&/g, "&amp;")  
                .replace(/</g, "&lt;")  
                .replace(/>/g, "&gt;")  
                .replace(/"/g, "&quot;");  
        }  
  
        function showToast(message, type = "success") {  
            const toast = document.getElementById("toast");  
            const toastMsg = document.getElementById("toastMessage");  
            const iconBg = document.getElementById("toastIconBg");  
            toastMsg.textContent = message;  
            iconBg.className = "w-6 h-6 rounded-full flex items-center justify-center text-white flex-shrink-0 " +  
                (type === "error" ? "bg-rose-500" : "bg-segar-500");  
            toast.classList.remove("translate-y-24", "opacity-0");  
            toast.classList.add("translate-y-0", "opacity-100");  
            lucide.createIcons();  
  
            clearTimeout(window.__toastTimer);  
            window.__toastTimer = setTimeout(() => {  
                toast.classList.remove("translate-y-0", "opacity-100");  
                toast.classList.add("translate-y-24", "opacity-0");  
            }, 3000);  
        }  
  
        // ---------------------------------------------------------------------  
        // 5. PINTU RAHASIA ADMIN (KLIK LOGO 3 KALI DALAM 2 DETIK)  
        // ---------------------------------------------------------------------  
        window.handleLogoSecretClick = function (e) {  
            e.preventDefault();  
            if (isAdminLoggedIn && activeView === "admin") {  
                return;  
            }  
  
            logoClickCount += 1;  
            clearTimeout(logoClickTimer);  
            logoClickTimer = setTimeout(() => {  
                logoClickCount = 0;  
            }, 2000);  
  
            if (logoClickCount >= 3) {  
                logoClickCount = 0;  
                clearTimeout(logoClickTimer);  
                if (isAdminLoggedIn) {  
                    switchView("admin");  
                } else {  
                    openLoginModal();  
                }  
            } else {  
                window.scrollTo({ top: 0, behavior: "smooth" });  
            }  
        };  
  
        function openLoginModal() {  
            document.getElementById("loginUsername").value = "";  
            document.getElementById("loginPassword").value = "";  
            document.getElementById("loginErrorMsg").classList.add("hidden");  
            const modal = document.getElementById("loginModal");  
            modal.classList.remove("hidden");  
            modal.classList.add("flex");  
            document.getElementById("loginUsername").focus();  
        }  
  
        window.closeLoginModal = function () {  
            const modal = document.getElementById("loginModal");  
            modal.classList.add("hidden");  
            modal.classList.remove("flex");  
        };  
  
        window.handleAdminLogin = function (e) {  
            e.preventDefault();  
            const user = document.getElementById("loginUsername").value.trim();  
            const pass = document.getElementById("loginPassword").value;  
  
            if (user === adminCredentials.username && pass === adminCredentials.password) {  
                isAdminLoggedIn = true;  
                sessionStorage.setItem(STORAGE_KEYS.ADMIN_SESSION, "true");  
                closeLoginModal();  
                renderAdminNavControls();  
                updateAdminUserLabel();  
                switchView("admin");  
                showToast(`Selamat datang, ${adminCredentials.username}!`);  
            } else {  
                document.getElementById("loginErrorMsg").classList.remove("hidden");  
            }  
        };  
  
        window.logoutAdmin = function () {  
            isAdminLoggedIn = false;  
            sessionStorage.removeItem(STORAGE_KEYS.ADMIN_SESSION);  
            renderAdminNavControls();  
            switchView("store");  
            showToast("Anda telah keluar dari mode admin.");  
        };  
  
        function renderAdminNavControls() {  
            const navEl = document.getElementById("adminNavControls");  
            if (!isAdminLoggedIn) {  
                navEl.innerHTML = "";  
                navEl.classList.add("hidden");  
                navEl.classList.remove("flex");  
                return;  
            }  
            navEl.classList.remove("hidden");  
            navEl.classList.add("flex");  
            navEl.innerHTML = `  
                <button onclick="switchView('${activeView === "admin" ? "store" : "admin"}')" class="px-3.5 py-2 bg-segar-600 hover:bg-segar-700 text-white text-xs sm:text-sm font-bold rounded-full flex items-center gap-1.5 transition-colors cursor-pointer">  
                    <i data-lucide="${activeView === "admin" ? "store" : "layout-dashboard"}" class="w-4 h-4"></i>  
                    <span class="hidden sm:inline">${activeView === "admin" ? "Halaman Toko" : "Dashboard"}</span>  
                </button>  
                <button onclick="logoutAdmin()" title="Keluar Admin" class="p-2.5 bg-rose-50 hover:bg-rose-100 text-rose-600 rounded-full border border-rose-200 transition-colors cursor-pointer">  
                    <i data-lucide="log-out" class="w-4 h-4"></i>  
                </button>  
            `;  
            lucide.createIcons();  
        }  
  
        function updateAdminUserLabel() {  
            const lbl = document.getElementById("adminActiveUserLabel");  
            if (lbl) lbl.textContent = adminCredentials.username;  
        }  
  
        window.switchView = function (view) {  
            if (view === "admin" && !isAdminLoggedIn) {  
                openLoginModal();  
                return;  
            }  
            activeView = view;  
            const storeView = document.getElementById("storeView");  
            const adminView = document.getElementById("adminDashboardView");  
            const cartBtn = document.getElementById("headerCartBtn");  
            const deskSearch = document.getElementById("desktopSearchWrapper");  
            const mobSearch = document.getElementById("mobileSearchWrapper");  
  
            if (view === "admin") {  
                storeView.classList.add("hidden");  
                adminView.classList.remove("hidden");  
                cartBtn.classList.add("hidden");  
                deskSearch.classList.add("md:hidden");  
                mobSearch.classList.add("hidden");  
                populateSettingsForm();  
                populateSecurityForm();  
                renderAdminProductTable();  
                renderAdminOrders();  
                updateOrderStats();  
                updateAdminCounts();  
            } else {  
                adminView.classList.add("hidden");  
                storeView.classList.remove("hidden");  
                cartBtn.classList.remove("hidden");  
                deskSearch.classList.remove("md:hidden");  
                mobSearch.classList.remove("hidden");  
                renderCustomerProducts();  
            }  
            renderAdminNavControls();  
            window.scrollTo({ top: 0, behavior: "smooth" });  
        };  
  
        // ---------------------------------------------------------------------  
        // 6. PENERAPAN IDENTITAS & LOGO TOKO KE UI  
        // ---------------------------------------------------------------------  
        function renderLogoHTML(logoValue, iconSizeClass = "w-6 h-6") {  
            const val = String(logoValue || "").trim();  
            if (!val) {  
                return `<i data-lucide="leaf" class="${iconSizeClass}"></i>`;  
            }  
            // Jika berupa URL gambar atau data URL  
            if (/^(https?:\/\/|data:image\/)/i.test(val)) {  
                return `<img src="${escapeHTML(val)}" alt="Logo Toko" onerror="this.style.display='none'" class="w-full h-full object-cover">`;  
            }  
            // Jika berupa emoji atau teks singkat  
            return `<span>${escapeHTML(val)}</span>`;  
        }  
  
        function applyStoreSettingsToUI() {  
            document.title = `${storeSettings.storeName} - ${storeSettings.storeTagline}`;  
  
            document.getElementById("headerStoreName").textContent = storeSettings.storeName;  
            document.getElementById("headerStoreTagline").textContent = storeSettings.storeTagline;  
            document.getElementById("headerLogoContainer").innerHTML = renderLogoHTML(storeSettings.logoUrl, "w-6 h-6");  
  
            document.getElementById("footerStoreName").textContent = storeSettings.storeName;  
            document.getElementById("footerCopyrightName").textContent = storeSettings.storeName;  
            document.getElementById("footerDescription").textContent = storeSettings.footerDesc;  
            document.getElementById("footerWhatsappDisplay").textContent = storeSettings.whatsappNumber;  
            document.getElementById("footerAddressDisplay").textContent = storeSettings.storeAddress;  
            document.getElementById("footerLogoContainer").innerHTML = renderLogoHTML(storeSettings.logoUrl, "w-5 h-5");  
  
            document.getElementById("heroPromoSubtitle").textContent = storeSettings.promoSubtitle;  
            document.getElementById("heroMainTitle").textContent = storeSettings.heroTitle;  
            document.getElementById("heroDescription").textContent = storeSettings.heroDesc;  
            document.getElementById("heroBtnText").textContent = storeSettings.heroBtnText;  
  
            lucide.createIcons();  
        }  
  
        // ---------------------------------------------------------------------  
        // 7. KATALOG PELANGGAN, PENCARIAN, FILTER & DETAIL PRODUK  
        // ---------------------------------------------------------------------  
        window.filterByCategory = function (category) {  
            currentCategory = category;  
            document.querySelectorAll(".cat-btn").forEach((btn) => {  
                const isActive = btn.dataset.cat === category;  
                btn.className = isActive  
                    ? "cat-btn active px-4 py-2 rounded-full text-sm font-semibold bg-segar-600 text-white shadow-xs transition-all whitespace-nowrap cursor-pointer"  
                    : "cat-btn px-4 py-2 rounded-full text-sm font-semibold bg-white text-gray-600 hover:bg-segar-50 hover:text-segar-700 border border-gray-200 transition-all whitespace-nowrap cursor-pointer";  
            });  
            renderCustomerProducts();  
        };  
  
        window.handleSearchInput = function (val) {  
            searchQuery = val.trim().toLowerCase();  
            const dInput = document.getElementById("searchInput");  
            const mInput = document.getElementById("mobileSearchInput");  
            if (dInput && dInput.value !== val) dInput.value = val;  
            if (mInput && mInput.value !== val) mInput.value = val;  
            renderCustomerProducts();  
        };  
  
        window.resetFilters = function () {  
            searchQuery = "";  
            const dInput = document.getElementById("searchInput");  
            const mInput = document.getElementById("mobileSearchInput");  
            if (dInput) dInput.value = "";  
            if (mInput) mInput.value = "";  
            filterByCategory("Semua");  
        };  
  
        function renderCustomerProducts() {  
            const grid = document.getElementById("productGrid");  
            const emptyState = document.getElementById("emptyState");  
            if (!grid) return;  
  
            const filtered = products.filter((p) => {  
                const matchCat = currentCategory === "Semua" || p.category === currentCategory;  
                const matchSearch = !searchQuery ||  
                    String(p.name || "").toLowerCase().includes(searchQuery) ||  
                    String(p.category || "").toLowerCase().includes(searchQuery);  
                return matchCat && matchSearch;  
            });  
  
            if (filtered.length === 0) {  
                grid.innerHTML = "";  
                emptyState.classList.remove("hidden");  
                return;  
            }  
  
            emptyState.classList.add("hidden");  
            grid.innerHTML = filtered.map((prod) => {  
                const outOfStock = Number(prod.stock) <= 0;  
                const imgSrc = prod.image || `https://placehold.co/600x450/ecfdf5/047857?text=${encodeURIComponent(prod.name)}`;  
                return `  
                    <article class="bg-white rounded-3xl border border-gray-100 shadow-xs hover:shadow-xl hover:-translate-y-1 transition-all duration-300 overflow-hidden flex flex-col group">  
                        <div onclick="openProductDetailModal('${escapeHTML(String(prod.id))}')" class="relative aspect-[4/3] bg-gray-100 overflow-hidden cursor-pointer">  
                            <img src="${escapeHTML(imgSrc)}"  
                                 onerror="this.src='https://placehold.co/600x450/ecfdf5/047857?text=Produk+Segar'"  
                                 alt="${escapeHTML(prod.name)}"  
                                 class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500">  
                            <span class="absolute top-3 left-3 bg-white/90 backdrop-blur-xs text-segar-800 text-[11px] font-bold px-3 py-1 rounded-full shadow-xs">  
                                ${escapeHTML(prod.category)}  
                            </span>  
                            ${outOfStock  
                                ? `<span class="absolute top-3 right-3 bg-rose-600 text-white text-[11px] font-bold px-2.5 py-1 rounded-full">Habis</span>`  
                                : `<span class="absolute bottom-3 right-3 bg-gray-900/75 text-white text-[11px] font-medium px-2.5 py-1 rounded-full">Stok: ${Number(prod.stock)}</span>`  
                            }  
                        </div>  
  
                        <div class="p-5 flex-1 flex flex-col justify-between gap-4">  
                            <div onclick="openProductDetailModal('${escapeHTML(String(prod.id))}')" class="cursor-pointer">  
                                <h3 class="font-heading font-bold text-base text-gray-900 group-hover:text-segar-700 transition-colors line-clamp-1">${escapeHTML(prod.name)}</h3>  
                                <div class="flex items-baseline gap-1 mt-1.5">  
                                    <span class="font-heading font-extrabold text-lg text-segar-700">${formatRupiah(prod.price)}</span>  
                                    <span class="text-xs text-gray-400 font-medium">${escapeHTML(prod.unit)}</span>  
                                </div>  
                            </div>  
  
                            <button onclick="addToCart('${escapeHTML(String(prod.id))}')" ${outOfStock ? "disabled" : ""}  
                                class="w-full py-2.5 px-4 rounded-xl font-bold text-xs sm:text-sm flex items-center justify-center gap-2 transition-all ${  
                                    outOfStock  
                                        ? "bg-gray-100 text-gray-400 cursor-not-allowed"  
                                        : "bg-segar-600 hover:bg-segar-700 text-white shadow-sm shadow-segar-600/20 cursor-pointer"  
                                }">  
                                <i data-lucide="${outOfStock ? "x-circle" : "plus"}" class="w-4 h-4"></i>  
                                <span>${outOfStock ? "Stok Habis" : "Tambah ke Keranjang"}</span>  
                            </button>  
                        </div>  
                    </article>  
                `;  
            }).join("");  
  
            lucide.createIcons();  
        }  
  
        window.openProductDetailModal = function (productId) {  
            const prod = products.find((p) => String(p.id) === String(productId));  
            if (!prod) return;  
  
            const outOfStock = Number(prod.stock) <= 0;  
            document.getElementById("detailProdImage").src = prod.image || `https://placehold.co/600x450/ecfdf5/047857?text=${encodeURIComponent(prod.name)}`;  
            document.getElementById("detailProdImage").alt = prod.name;  
            document.getElementById("detailProdCategory").textContent = prod.category;  
            document.getElementById("detailProdStock").textContent = outOfStock ? "Stok habis" : `Tersedia ${prod.stock} item`;  
            document.getElementById("detailProdName").textContent = prod.name;  
            document.getElementById("detailProdPrice").textContent = formatRupiah(prod.price);  
            document.getElementById("detailProdUnit").textContent = prod.unit;  
            document.getElementById("detailProdDesc").textContent = prod.desc || "Produk segar pilihan langsung dari kebun/pemasok terpercaya untuk kebutuhan harian Anda.";  
  
            const btn = document.getElementById("detailAddToCartBtn");  
            btn.disabled = outOfStock;  
            btn.className = outOfStock  
                ? "w-full py-3.5 bg-gray-200 text-gray-500 font-bold rounded-xl flex items-center justify-center gap-2 cursor-not-allowed"  
                : "w-full py-3.5 bg-segar-600 hover:bg-segar-700 text-white font-bold rounded-xl shadow-md shadow-segar-600/20 flex items-center justify-center gap-2 transition-colors cursor-pointer";  
            btn.onclick = () => {  
                addToCart(prod.id);  
                closeProductDetailModal();  
            };  
  
            const modal = document.getElementById("productDetailModal");  
            modal.classList.remove("hidden");  
            modal.classList.add("flex");  
            lucide.createIcons();  
        };  
  
        window.closeProductDetailModal = function () {  
            const modal = document.getElementById("productDetailModal");  
            modal.classList.add("hidden");  
            modal.classList.remove("flex");  
        };  
  
        // ---------------------------------------------------------------------  
        // 8. KERANJANG BELANJA & CHECKOUT KE FIRESTORE + WHATSAPP  
        // ---------------------------------------------------------------------  
        window.toggleCart = function () {  
            const overlay = document.getElementById("cartOverlay");  
            const drawer = document.getElementById("cartDrawer");  
            const isHidden = drawer.classList.contains("translate-x-full");  
            if (isHidden) {  
                overlay.classList.remove("hidden");  
                requestAnimationFrame(() => drawer.classList.remove("translate-x-full"));  
                renderCartDrawer();  
            } else {  
                drawer.classList.add("translate-x-full");  
                setTimeout(() => overlay.classList.add("hidden"), 300);  
            }  
        };  
  
        window.addToCart = function (productId) {  
            const prod = products.find((p) => String(p.id) === String(productId));  
            if (!prod || Number(prod.stock) <= 0) {  
                showToast("Maaf, stok produk ini sedang habis.", "error");  
                return;  
            }  
  
            const existing = cart.find((item) => String(item.id) === String(productId));  
            if (existing) {  
                if (existing.qty >= Number(prod.stock)) {  
                    showToast(`Maksimal pembelian ${prod.stock} item sesuai stok.`, "error");  
                    return;  
                }  
                existing.qty += 1;  
            } else {  
                cart.push({  
                    id: prod.id,  
                    name: prod.name,  
                    price: Number(prod.price),  
                    unit: prod.unit,  
                    image: prod.image,  
                    qty: 1  
                });  
            }  
  
            updateCartBadge();  
            showToast(`${prod.name} ditambahkan ke keranjang!`);  
        };  
  
        window.updateCartQty = function (productId, delta) {  
            const item = cart.find((i) => String(i.id) === String(productId));  
            const prod = products.find((p) => String(p.id) === String(productId));  
            if (!item) return;  
  
            const nextQty = item.qty + delta;  
            if (nextQty <= 0) {  
                cart = cart.filter((i) => String(i.id) !== String(productId));  
            } else if (prod && nextQty > Number(prod.stock)) {  
                showToast(`Stok tersedia hanya ${prod.stock}.`, "error");  
                return;  
            } else {  
                item.qty = nextQty;  
            }  
  
            updateCartBadge();  
            renderCartDrawer();  
        };  
  
        function updateCartBadge() {  
            const totalQty = cart.reduce((acc, item) => acc + item.qty, 0);  
            document.getElementById("cartBadge").textContent = totalQty;  
        }  
  
        function renderCartDrawer() {  
            const container = document.getElementById("cartItemsContainer");  
            const checkoutSection = document.getElementById("checkoutFormSection");  
            const footer = document.getElementById("cartFooter");  
  
            if (cart.length === 0) {  
                container.innerHTML = `  
                    <div class="text-center py-14 space-y-3">  
                        <div class="w-16 h-16 bg-segar-50 text-segar-500 rounded-full flex items-center justify-center mx-auto">  
                            <i data-lucide="shopping-basket" class="w-8 h-8"></i>  
                        </div>  
                        <h4 class="font-heading font-bold text-gray-900">Keranjang masih kosong</h4>  
                        <p class="text-xs text-gray-500 max-w-xs mx-auto">Pilih sayuran, buah, atau bahan pokok segar di katalog untuk mulai berbelanja.</p>  
                    </div>  
                `;  
                checkoutSection.classList.add("hidden");  
                footer.classList.add("hidden");  
                lucide.createIcons();  
                return;  
            }  
  
            checkoutSection.classList.remove("hidden");  
            footer.classList.remove("hidden");  
  
            container.innerHTML = cart.map((item) => `  
                <div class="flex items-center gap-3 p-3 bg-gray-50 rounded-2xl border border-gray-100">  
                    <img src="${escapeHTML(item.image || "https://placehold.co/150x150/ecfdf5/047857?text=Segar")}"  
                         onerror="this.src='https://placehold.co/150x150/ecfdf5/047857?text=Segar'"  
                         alt="${escapeHTML(item.name)}"  
                         class="w-14 h-14 rounded-xl object-cover flex-shrink-0 bg-white">  
                    <div class="flex-1 min-w-0">  
                        <h5 class="font-bold text-sm text-gray-900 truncate">${escapeHTML(item.name)}</h5>  
                        <p class="text-xs font-bold text-segar-700 mt-0.5">${formatRupiah(item.price * item.qty)}</p>  
                        <p class="text-[11px] text-gray-400">${formatRupiah(item.price)} ${escapeHTML(item.unit)}</p>  
                    </div>  
                    <div class="flex items-center gap-1.5 bg-white border border-gray-200 rounded-xl px-1.5 py-1">  
                        <button onclick="updateCartQty('${escapeHTML(String(item.id))}', -1)" class="w-6 h-6 rounded-lg hover:bg-gray-100 flex items-center justify-center text-gray-700 font-bold cursor-pointer">-</button>  
                        <span class="text-xs font-bold w-5 text-center">${item.qty}</span>  
                        <button onclick="updateCartQty('${escapeHTML(String(item.id))}', 1)" class="w-6 h-6 rounded-lg hover:bg-gray-100 flex items-center justify-center text-gray-700 font-bold cursor-pointer">+</button>  
                    </div>  
                </div>  
            `).join("");  
  
            const subtotal = cart.reduce((sum, i) => sum + i.price * i.qty, 0);  
            document.getElementById("cartSubtotal").textContent = formatRupiah(subtotal);  
            document.getElementById("cartTotal").textContent = formatRupiah(subtotal);  
            lucide.createIcons();  
        }  
  
        window.processCheckout = async function () {  
            const custName = document.getElementById("custName").value.trim();  
            const custWhatsapp = document.getElementById("custWhatsapp").value.trim();  
            const custAddress = document.getElementById("custAddress").value.trim();  
            const custPayment = document.getElementById("custPayment").value;  
  
            if (!custName || !custWhatsapp || !custAddress) {  
                showToast("Lengkapi nama, nomor WhatsApp, dan alamat pengiriman.", "error");  
                return;  
            }  
            if (cart.length === 0) return;  
  
            const total = cart.reduce((sum, i) => sum + i.price * i.qty, 0);  
            const orderId = "#SGR-" + Math.floor(1000 + Math.random() * 9000);  
            const now = new Date();  
            const timeStr = now.toLocaleString("id-ID", {  
                day: "2-digit", month: "short", year: "numeric",  
                hour: "2-digit", minute: "2-digit"  
            });  
  
            const newOrder = {  
                orderId,  
                customerName: custName,  
                customerWhatsapp: custWhatsapp,  
                customerAddress: custAddress,  
                paymentMethod: custPayment,  
                items: cart.map((i) => ({  
                    id: i.id,  
                    name: i.name,  
                    price: i.price,  
                    unit: i.unit,  
                    qty: i.qty  
                })),  
                total,  
                status: "Menunggu Konfirmasi",  
                createdAt: Date.now(),  
                createdAtLabel: timeStr  
            };  
  
            // Kurangi stok secara lokal & sinkronkan ke Firestore jika terhubung  
            for (const bought of cart) {  
                const target = products.find((p) => String(p.id) === String(bought.id));  
                if (target) {  
                    const nextStock = Math.max(0, Number(target.stock) - Number(bought.qty));  
                    target.stock = nextStock;  
                    if (db) {  
                        updateDoc(doc(db, "products", String(target.id)), { stock: nextStock }).catch(() => {});  
                    }  
                }  
            }  
  
            if (db) {  
                try {  
                    const addedRef = await addDoc(collection(db, "orders"), newOrder);  
                    newOrder.docId = addedRef.id;  
                } catch (err) {  
                    console.warn("Simpan pesanan ke Firestore gagal, simpan ke cache lokal:", err);  
                    orders.unshift(newOrder);  
                }  
            } else {  
                orders.unshift(newOrder);  
            }  
  
            saveLocalCache();  
            renderCustomerProducts();  
  
            const itemLines = cart.map((i) => `• ${i.name} (${i.qty}x) = ${formatRupiah(i.price * i.qty)}`).join("\n");  
            const summaryText =  
                `ID Pesanan: ${orderId}\n` +  
                `Tanggal: ${timeStr}\n` +  
                `Pembeli: ${custName}\n` +  
                `WA: ${custWhatsapp}\n` +  
                `Alamat: ${custAddress}\n` +  
                `Bayar: ${custPayment}\n` +  
                `------------------\n` +  
                `${itemLines}\n` +  
                `------------------\n` +  
                `Total: ${formatRupiah(total)}`;  
  
            const waMessage = encodeURIComponent(  
                `Halo *${storeSettings.storeName}*, saya ingin konfirmasi pesanan:\n\n${summaryText}`  
            );  
            const cleanWaAdmin = String(storeSettings.whatsappNumber || "6281234567890").replace(/\D/g, "");  
            document.getElementById("checkoutOrderIdBadge").textContent = orderId;  
            document.getElementById("orderSummaryBox").textContent = summaryText;  
            document.getElementById("waDirectLink").href = `https://wa.me/${cleanWaAdmin}?text=${waMessage}`;  
  
            const modal = document.getElementById("checkoutModal");  
            modal.classList.remove("hidden");  
            modal.classList.add("flex");  
            lucide.createIcons();  
        };  
  
        window.finishOrder = function () {  
            cart = [];  
            updateCartBadge();  
            document.getElementById("custName").value = "";  
            document.getElementById("custWhatsapp").value = "";  
            document.getElementById("custAddress").value = "";  
            const modal = document.getElementById("checkoutModal");  
            modal.classList.add("hidden");  
            modal.classList.remove("flex");  
            toggleCart();  
            showToast("Terima kasih! Pesanan Anda telah tercatat.");  
        };  
  
        // ---------------------------------------------------------------------  
        // 9. DASHBOARD ADMIN: TAB, PESANAN MASUK & KELOLA PRODUK  
        // ---------------------------------------------------------------------  
        window.switchAdminTab = function (tab) {  
            activeAdminTab = tab;  
            const tabs = ["orders", "products", "settings", "security"];  
            tabs.forEach((t) => {  
                const panel = document.getElementById("adminTab" + t.charAt(0).toUpperCase() + t.slice(1));  
                const btn = document.getElementById("tabBtn" + t.charAt(0).toUpperCase() + t.slice(1));  
                if (t === tab) {  
                    panel.classList.remove("hidden");  
                    if (t === "products") panel.classList.add("grid");  
                    btn.className = "px-5 py-3 font-heading font-bold text-sm rounded-t-xl border-b-2 border-segar-600 text-segar-700 bg-white flex items-center gap-2 whitespace-nowrap cursor-pointer";  
                } else {  
                    panel.classList.add("hidden");  
                    if (t === "products") panel.classList.remove("grid");  
                    btn.className = "px-5 py-3 font-heading font-bold text-sm rounded-t-xl border-b-2 border-transparent text-gray-500 hover:text-gray-800 flex items-center gap-2 whitespace-nowrap cursor-pointer";  
                }  
            });  
  
            if (tab === "orders") {  
                renderAdminOrders();  
                updateOrderStats();  
            } else if (tab === "products") {  
                renderAdminProductTable();  
            } else if (tab === "settings") {  
                populateSettingsForm();  
                populateFirebaseConfigForm(getActiveFirebaseConfig());  
            } else if (tab === "security") {  
                populateSecurityForm();  
            }  
            lucide.createIcons();  
        };  
  
        function updateAdminCounts() {  
            const countEl = document.getElementById("adminProductCount");  
            if (countEl) countEl.textContent = products.length;  
        }  
  
        function updateOrderStats() {  
            const validOrders = orders.filter((o) => o.status !== "Dibatalkan");  
            const totalRevenue = validOrders.reduce((sum, o) => sum + Number(o.total || 0), 0);  
            const pendingCount = orders.filter((o) => o.status === "Menunggu Konfirmasi").length;  
            const completedCount = orders.filter((o) => o.status === "Selesai").length;  
  
            document.getElementById("statTotalRevenue").textContent = formatRupiah(totalRevenue);  
            document.getElementById("statTotalOrders").textContent = `${orders.length} Pesanan`;  
            document.getElementById("statPendingOrders").textContent = `${pendingCount} Baru`;  
            document.getElementById("statCompletedOrders").textContent = `${completedCount} Selesai`;  
            document.getElementById("adminPendingOrderBadge").textContent = pendingCount;  
        }  
  
        window.setOrderFilter = function (status) {  
            currentOrderFilter = status;  
            document.querySelectorAll(".order-filter-btn").forEach((btn) => {  
                const active = btn.dataset.ostatus === status;  
                btn.className = active  
                    ? "order-filter-btn px-3.5 py-1.5 rounded-full text-xs font-bold bg-segar-600 text-white whitespace-nowrap cursor-pointer"  
                    : "order-filter-btn px-3.5 py-1.5 rounded-full text-xs font-bold bg-gray-100 text-gray-600 hover:bg-gray-200 whitespace-nowrap cursor-pointer";  
            });  
            renderAdminOrders();  
        };  
  
        window.renderAdminOrders = function () {  
            const container = document.getElementById("adminOrdersContainer");  
            if (!container) return;  
  
            const q = (document.getElementById("adminOrderSearchInput")?.value || "").trim().toLowerCase();  
            const list = orders.filter((o) => {  
                const matchStatus = currentOrderFilter === "Semua" || o.status === currentOrderFilter;  
                const matchText = !q ||  
                    String(o.orderId || "").toLowerCase().includes(q) ||  
                    String(o.customerName || "").toLowerCase().includes(q);  
                return matchStatus && matchText;  
            });  
  
            if (list.length === 0) {  
                container.innerHTML = `  
                    <div class="col-span-full text-center py-12 bg-white rounded-2xl border border-dashed border-gray-200">  
                        <p class="text-sm font-semibold text-gray-600">Belum ada pesanan yang cocok dengan filter ini.</p>  
                    </div>  
                `;  
                return;  
            }  
  
            const statuses = ["Menunggu Konfirmasi", "Diproses", "Dikirim", "Selesai", "Dibatalkan"];  
            container.innerHTML = list.map((order) => {  
                const docKey = order.docId || order.orderId;  
                const itemsHtml = (order.items || []).map((it) =>  
                    `<li class="flex justify-between text-xs text-gray-600">  
                        <span>${escapeHTML(it.name)} <strong>x${Number(it.qty)}</strong></span>  
                        <span>${formatRupiah(Number(it.price) * Number(it.qty))}</span>  
                    </li>`  
                ).join("");  
  
                const cleanBuyerWa = String(order.customerWhatsapp || "").replace(/\D/g, "").replace(/^0/, "62");  
                const waText = encodeURIComponent(`Halo ${order.customerName}, pesanan ${order.orderId} di ${storeSettings.storeName} berstatus: *${order.status}*.`);  
  
                return `  
                    <div class="bg-white rounded-2xl p-5 border border-gray-200 shadow-xs space-y-4">  
                        <div class="flex items-start justify-between gap-2 border-b border-gray-100 pb-3">  
                            <div>  
                                <span class="font-mono text-xs font-extrabold text-segar-700 bg-segar-50 px-2.5 py-1 rounded-lg border border-segar-200">${escapeHTML(order.orderId)}</span>  
                                <h4 class="font-heading font-bold text-base text-gray-900 mt-1.5">${escapeHTML(order.customerName)}</h4>  
                                <p class="text-xs text-gray-500">${escapeHTML(order.createdAtLabel || "")} • ${escapeHTML(order.paymentMethod || "")}</p>  
                            </div>  
                            <select onchange="updateOrderStatus('${escapeHTML(String(docKey))}', this.value)"  
                                class="px-3 py-1.5 rounded-xl text-xs font-bold border border-gray-200 bg-gray-50 focus:bg-white focus:border-segar-500 outline-none cursor-pointer">  
                                ${statuses.map((st) => `<option value="${st}" ${order.status === st ? "selected" : ""}>${st}</option>`).join("")}  
                            </select>  
                        </div>  
  
                        <p class="text-xs text-gray-600 bg-gray-50 p-3 rounded-xl">  
                            <strong>Alamat:</strong> ${escapeHTML(order.customerAddress)} • <strong>WA:</strong> ${escapeHTML(order.customerWhatsapp)}  
                        </p>  
  
                        <ul class="space-y-1.5 border-t border-b border-gray-100 py-3">  
                            ${itemsHtml}  
                        </ul>  
  
                        <div class="flex items-center justify-between gap-2 pt-1">  
                            <div>  
                                <span class="text-[11px] text-gray-400 block">Total Pesanan</span>  
                                <span class="font-heading font-extrabold text-base text-gray-900">${formatRupiah(order.total)}</span>  
                            </div>  
                            <div class="flex items-center gap-2">  
                                ${cleanBuyerWa ? `  
                                    <a href="https://wa.me/${cleanBuyerWa}?text=${waText}" target="_blank" rel="noopener noreferrer"  
                                       class="px-3 py-2 bg-segar-50 hover:bg-segar-100 text-segar-700 border border-segar-200 rounded-xl text-xs font-bold flex items-center gap-1">  
                                        <i data-lucide="message-circle" class="w-3.5 h-3.5"></i>  
                                        <span>Chat WA</span>  
                                    </a>  
                                ` : ""}  
                                <button onclick="deleteOrderItem('${escapeHTML(String(docKey))}')" title="Hapus Pesanan"  
                                    class="p-2 bg-rose-50 hover:bg-rose-100 text-rose-600 rounded-xl border border-rose-200 cursor-pointer">  
                                    <i data-lucide="trash-2" class="w-4 h-4"></i>  
                                </button>  
                            </div>  
                        </div>  
                    </div>  
                `;  
            }).join("");  
  
            lucide.createIcons();  
        };  
  
        window.updateOrderStatus = async function (docKey, nextStatus) {  
            const target = orders.find((o) => (o.docId || o.orderId) === docKey);  
            if (!target) return;  
            target.status = nextStatus;  
            saveLocalCache();  
            updateOrderStats();  
            renderAdminOrders();  
  
            if (db && target.docId) {  
                try {  
                    await updateDoc(doc(db, "orders", target.docId), { status: nextStatus });  
                } catch (err) {  
                    console.warn("Gagal update status di Firestore:", err);  
                }  
            }  
            showToast(`Status ${target.orderId} diubah menjadi "${nextStatus}".`);  
        };  
  
        window.deleteOrderItem = async function (docKey) {  
            const target = orders.find((o) => (o.docId || o.orderId) === docKey);  
            orders = orders.filter((o) => (o.docId || o.orderId) !== docKey);  
            saveLocalCache();  
            updateOrderStats();  
            renderAdminOrders();  
  
            if (db && target && target.docId) {  
                try {  
                    await deleteDoc(doc(db, "orders", target.docId));  
                } catch (err) {  
                    console.warn("Gagal hapus pesanan di Firestore:", err);  
                }  
            }  
            showToast("Riwayat pesanan dihapus.");  
        };  
  
        // Kompresi gambar file agar cepat tersimpan & sinkron di Firestore  
        function compressImageFile(file, maxWidth = 700, quality = 0.72) {  
            return new Promise((resolve, reject) => {  
                const reader = new FileReader();  
                reader.onload = (ev) => {  
                    const img = new Image();  
                    img.onload = () => {  
                        const scale = Math.min(1, maxWidth / img.width);  
                        const canvas = document.createElement("canvas");  
                        canvas.width = Math.round(img.width * scale);  
                        canvas.height = Math.round(img.height * scale);  
                        const ctx = canvas.getContext("2d");  
                        ctx.drawImage(img, 0, 0, canvas.width, canvas.height);  
                        resolve(canvas.toDataURL("image/jpeg", quality));  
                    };  
                    img.onerror = reject;  
                    img.src = ev.target.result;  
                };  
                reader.onerror = reject;  
                reader.readAsDataURL(file);  
            });  
        }  
  
        window.handleProductImageFile = async function (e) {  
            const file = e.target.files?.[0];  
            if (!file) return;  
            try {  
                const dataUrl = await compressImageFile(file, 700, 0.72);  
                uploadedProductImageBase64 = dataUrl;  
                document.getElementById("prodImageUrl").value = "";  
                document.getElementById("prodImagePreview").src = dataUrl;  
                showToast("Foto produk siap digunakan.");  
            } catch {  
                showToast("Gagal memproses file gambar.", "error");  
            }  
        };  
  
        window.handleProductImageUrlInput = function (url) {  
            uploadedProductImageBase64 = "";  
            const clean = url.trim();  
            document.getElementById("prodImagePreview").src = clean || "https://placehold.co/200x200/ecfdf5/047857?text=Foto";  
        };  
  
        window.resetProductForm = function () {  
            document.getElementById("productCrudForm").reset();  
            document.getElementById("editProductId").value = "";  
            uploadedProductImageBase64 = "";  
            document.getElementById("prodImagePreview").src = "https://placehold.co/200x200/ecfdf5/047857?text=Foto";  
            document.getElementById("productFormTitle").textContent = "Tambah Produk Baru";  
            document.getElementById("submitProductBtn").innerHTML = `<i data-lucide="save" class="w-4 h-4"></i><span>Simpan Produk ke Etalase</span>`;  
            document.getElementById("cancelEditProductBtn").classList.add("hidden");  
            lucide.createIcons();  
        };  
  
        window.editProductById = function (id) {  
            const prod = products.find((p) => String(p.id) === String(id));  
            if (!prod) return;  
  
            document.getElementById("editProductId").value = prod.id;  
            document.getElementById("prodName").value = prod.name;  
            document.getElementById("prodCategory").value = prod.category;  
            document.getElementById("prodUnit").value = prod.unit;  
            document.getElementById("prodPrice").value = prod.price;  
            document.getElementById("prodStock").value = prod.stock;  
            document.getElementById("prodDesc").value = prod.desc || "";  
  
            uploadedProductImageBase64 = "";  
            if (/^data:image\//i.test(prod.image || "")) {  
                uploadedProductImageBase64 = prod.image;  
                document.getElementById("prodImageUrl").value = "";  
            } else {  
                document.getElementById("prodImageUrl").value = prod.image || "";  
            }  
            document.getElementById("prodImagePreview").src = prod.image || "https://placehold.co/200x200/ecfdf5/047857?text=Foto";  
  
            document.getElementById("productFormTitle").textContent = "Edit Produk";  
            document.getElementById("submitProductBtn").innerHTML = `<i data-lucide="check" class="w-4 h-4"></i><span>Perbarui Produk</span>`;  
            document.getElementById("cancelEditProductBtn").classList.remove("hidden");  
            lucide.createIcons();  
            window.scrollTo({ top: 180, behavior: "smooth" });  
        };  
  
        window.handleProductSubmit = async function (e) {  
            e.preventDefault();  
            const editId = document.getElementById("editProductId").value;  
            const name = document.getElementById("prodName").value.trim();  
            const category = document.getElementById("prodCategory").value;  
            const unit = document.getElementById("prodUnit").value.trim();  
            const price = Number(document.getElementById("prodPrice").value);  
            const stock = Number(document.getElementById("prodStock").value);  
            const desc = document.getElementById("prodDesc").value.trim();  
            const urlVal = document.getElementById("prodImageUrl").value.trim();  
  
            const finalImage = uploadedProductImageBase64 || urlVal ||  
                `https://placehold.co/600x450/ecfdf5/047857?text=${encodeURIComponent(name)}`;  
  
            const payload = { name, category, unit, price, stock, desc, image: finalImage };  
  
            if (editId) {  
                const idx = products.findIndex((p) => String(p.id) === String(editId));  
                if (idx !== -1) {  
                    products[idx] = { ...products[idx], ...payload };  
                }  
                if (db) {  
                    try {  
                        await setDoc(doc(db, "products", String(editId)), payload, { merge: true });  
                    } catch (err) {  
                        console.warn("Update produk Firestore gagal:", err);  
                    }  
                }  
                showToast(`Produk "${name}" diperbarui.`);  
            } else {  
                const newId = "prod-" + Date.now();  
                const created = { id: newId, ...payload };  
                products.unshift(created);  
                if (db) {  
                    try {  
                        await setDoc(doc(db, "products", newId), payload);  
                    } catch (err) {  
                        console.warn("Tambah produk Firestore gagal:", err);  
                    }  
                }  
                showToast(`Produk "${name}" ditambahkan ke etalase.`);  
            }  
  
            saveLocalCache();  
            renderCustomerProducts();  
            renderAdminProductTable();  
            updateAdminCounts();  
            resetProductForm();  
        };  
  
        window.deleteProductById = async function (id) {  
            const target = products.find((p) => String(p.id) === String(id));  
            products = products.filter((p) => String(p.id) !== String(id));  
            saveLocalCache();  
            renderCustomerProducts();  
            renderAdminProductTable();  
            updateAdminCounts();  
  
            if (db) {  
                try {  
                    await deleteDoc(doc(db, "products", String(id)));  
                } catch (err) {  
                    console.warn("Hapus produk Firestore gagal:", err);  
                }  
            }  
            showToast(`Produk "${target?.name || ""}" dihapus.`);  
        };  
  
        window.renderAdminProductTable = function () {  
            const tbody = document.getElementById("adminProductTableBody");  
            if (!tbody) return;  
  
            const q = (document.getElementById("adminSearchInput")?.value || "").trim().toLowerCase();  
            const list = products.filter((p) =>  
                !q ||  
                String(p.name || "").toLowerCase().includes(q) ||  
                String(p.category || "").toLowerCase().includes(q)  
            );  
  
            if (list.length === 0) {  
                tbody.innerHTML = `<tr><td colspan="5" class="py-8 text-center text-gray-400 text-xs">Tidak ada produk ditemukan.</td></tr>`;  
                return;  
            }  
  
            tbody.innerHTML = list.map((p) => `  
                <tr class="hover:bg-gray-50/70">  
                    <td class="py-3 px-4">  
                        <div class="flex items-center gap-3">  
                            <img src="${escapeHTML(p.image || "https://placehold.co/100x100/ecfdf5/047857?text=Segar")}"  
                                 onerror="this.src='https://placehold.co/100x100/ecfdf5/047857?text=Segar'"  
                                 alt="${escapeHTML(p.name)}" class="w-10 h-10 rounded-xl object-cover bg-gray-100 flex-shrink-0">  
                            <div>  
                                <p class="font-bold text-gray-900 text-xs sm:text-sm">${escapeHTML(p.name)}</p>  
                                <p class="text-[11px] text-gray-400">${escapeHTML(p.unit)}</p>  
                            </div>  
                        </div>  
                    </td>  
                    <td class="py-3 px-4 text-xs font-medium text-gray-600">${escapeHTML(p.category)}</td>  
                    <td class="py-3 px-4 text-xs font-bold text-segar-700">${formatRupiah(p.price)}</td>  
                    <td class="py-3 px-4 text-xs font-semibold ${Number(p.stock) <= 0 ? "text-rose-600" : "text-gray-700"}">${Number(p.stock)}</td>  
                    <td class="py-3 px-4 text-right">  
                        <div class="inline-flex items-center gap-1.5">  
                            <button onclick="editProductById('${escapeHTML(String(p.id))}')" title="Edit" class="p-2 bg-amber-50 hover:bg-amber-100 text-amber-700 rounded-xl cursor-pointer">  
                                <i data-lucide="pencil" class="w-3.5 h-3.5"></i>  
                            </button>  
                            <button onclick="deleteProductById('${escapeHTML(String(p.id))}')" title="Hapus" class="p-2 bg-rose-50 hover:bg-rose-100 text-rose-600 rounded-xl cursor-pointer">  
                                <i data-lucide="trash-2" class="w-3.5 h-3.5"></i>  
                            </button>  
                        </div>  
                    </td>  
                </tr>  
            `).join("");  
  
            lucide.createIcons();  
        };  
  
        // ---------------------------------------------------------------------  
        // 10. PENGATURAN TOKO, LOGO & FIREBASE CONFIG  
        // ---------------------------------------------------------------------  
        function populateSettingsForm() {  
            document.getElementById("setStoreName").value = storeSettings.storeName;  
            document.getElementById("setStoreTagline").value = storeSettings.storeTagline;  
            document.getElementById("setPromoSubtitle").value = storeSettings.promoSubtitle;  
            document.getElementById("setHeroBtnText").value = storeSettings.heroBtnText;  
            document.getElementById("setHeroTitle").value = storeSettings.heroTitle;  
            document.getElementById("setHeroDesc").value = storeSettings.heroDesc;  
            document.getElementById("setWhatsappNumber").value = storeSettings.whatsappNumber;  
            document.getElementById("setStoreAddress").value = storeSettings.storeAddress;  
            document.getElementById("setFooterDesc").value = storeSettings.footerDesc;  
  
            uploadedLogoBase64 = "";  
            if (/^data:image\//i.test(storeSettings.logoUrl || "")) {  
                uploadedLogoBase64 = storeSettings.logoUrl;  
                document.getElementById("setLogoUrl").value = "";  
            } else {  
                document.getElementById("setLogoUrl").value = storeSettings.logoUrl || "";  
            }  
            document.getElementById("settingsLogoPreview").innerHTML = renderLogoHTML(storeSettings.logoUrl, "w-8 h-8");  
            lucide.createIcons();  
        }  
  
        window.handleLogoFileUpload = async function (e) {  
            const file = e.target.files?.[0];  
            if (!file) return;  
            try {  
                const dataUrl = await compressImageFile(file, 240, 0.8);  
                uploadedLogoBase64 = dataUrl;  
                document.getElementById("setLogoUrl").value = "";  
                document.getElementById("settingsLogoPreview").innerHTML = renderLogoHTML(dataUrl, "w-8 h-8");  
                lucide.createIcons();  
            } catch {  
                showToast("Gagal memuat logo.", "error");  
            }  
        };  
  
        window.handleLogoUrlInput = function (val) {  
            uploadedLogoBase64 = "";  
            document.getElementById("settingsLogoPreview").innerHTML = renderLogoHTML(val, "w-8 h-8");  
            lucide.createIcons();  
        };  
  
        window.clearCustomLogo = function () {  
            uploadedLogoBase64 = "";  
            document.getElementById("setLogoUrl").value = "";  
            document.getElementById("settingsLogoPreview").innerHTML = renderLogoHTML("", "w-8 h-8");  
            lucide.createIcons();  
        };  
  
        window.handleSettingsSave = async function (e) {  
            e.preventDefault();  
            const logoUrlVal = uploadedLogoBase64 || document.getElementById("setLogoUrl").value.trim();  
  
            storeSettings = {  
                storeName: document.getElementById("setStoreName").value.trim() || "Segar",  
                storeTagline: document.getElementById("setStoreTagline").value.trim() || "Fresh Market",  
                logoUrl: logoUrlVal,  
                promoSubtitle: document.getElementById("setPromoSubtitle").value.trim(),  
                heroBtnText: document.getElementById("setHeroBtnText").value.trim(),  
                heroTitle: document.getElementById("setHeroTitle").value.trim(),  
                heroDesc: document.getElementById("setHeroDesc").value.trim(),  
                whatsappNumber: document.getElementById("setWhatsappNumber").value.trim(),  
                storeAddress: document.getElementById("setStoreAddress").value.trim(),  
                footerDesc: document.getElementById("setFooterDesc").value.trim()  
            };  
  
            saveLocalCache();  
            applyStoreSettingsToUI();  
  
            if (db) {  
                try {  
                    await setDoc(doc(db, "storeConfig", "main"), storeSettings);  
                } catch (err) {  
                    console.warn("Simpan pengaturan ke Firestore gagal:", err);  
                }  
            }  
            showToast("Pengaturan toko berhasil disimpan!");  
        };  
  
        window.openResetConfirmModal = function () {  
            const modal = document.getElementById("resetConfirmModal");  
            modal.classList.remove("hidden");  
            modal.classList.add("flex");  
        };  
  
        window.closeResetConfirmModal = function () {  
            const modal = document.getElementById("resetConfirmModal");  
            modal.classList.add("hidden");  
            modal.classList.remove("flex");  
        };  
  
        window.executeResetDefault = async function () {  
            storeSettings = { ...DEFAULT_SETTINGS };  
            products = DEFAULT_PRODUCTS.map((p) => ({ ...p }));  
            saveLocalCache();  
            applyStoreSettingsToUI();  
            populateSettingsForm();  
            renderCustomerProducts();  
            renderAdminProductTable();  
            updateAdminCounts();  
  
            if (db) {  
                try {  
                    await setDoc(doc(db, "storeConfig", "main"), storeSettings);  
                    const batch = writeBatch(db);  
                    DEFAULT_PRODUCTS.forEach((item) => {  
                        const { id, ...payload } = item;  
                        batch.set(doc(db, "products", id), payload);  
                    });  
                    await batch.commit();  
                } catch (err) {  
                    console.warn("Reset Firestore gagal:", err);  
                }  
            }  
  
            closeResetConfirmModal();  
            showToast("Data toko dikembalikan ke bawaan.");  
        };  
  
        function populateFirebaseConfigForm(cfg) {  
            if (!document.getElementById("fbProjectId")) return;  
            document.getElementById("fbProjectId").value = cfg.projectId || "";  
            document.getElementById("fbApiKey").value = cfg.apiKey || "";  
            document.getElementById("fbAuthDomain").value = cfg.authDomain || "";  
            document.getElementById("fbStorageBucket").value = cfg.storageBucket || "";  
            document.getElementById("fbMessagingSenderId").value = cfg.messagingSenderId || "";  
            document.getElementById("fbAppId").value = cfg.appId || "";  
        }  
  
        window.handleCustomFirebaseSave = async function (e) {  
            e.preventDefault();  
            const customCfg = {  
                projectId: document.getElementById("fbProjectId").value.trim(),  
                apiKey: document.getElementById("fbApiKey").value.trim(),  
                authDomain: document.getElementById("fbAuthDomain").value.trim(),  
                storageBucket: document.getElementById("fbStorageBucket").value.trim(),  
                messagingSenderId: document.getElementById("fbMessagingSenderId").value.trim(),  
                appId: document.getElementById("fbAppId").value.trim(),  
                measurementId: DEFAULT_FIREBASE_CONFIG.measurementId  
            };  
            localStorage.setItem(STORAGE_KEYS.FIREBASE_OVERRIDE, JSON.stringify(customCfg));  
            await initFirebaseRealtime();  
            showToast("Konfigurasi Firebase diperbarui.");  
        };  
  
        window.handleResetFirebaseConfig = async function () {  
            localStorage.removeItem(STORAGE_KEYS.FIREBASE_OVERRIDE);  
            await initFirebaseRealtime();  
            showToast("Kembali ke konfigurasi Firebase bawaan (toko-segar).");  
        };  
  
        // ---------------------------------------------------------------------  
        // 11. KEAMANAN AKUN ADMIN (UBAH USERNAME & PASSWORD)  
        // ---------------------------------------------------------------------  
        function populateSecurityForm() {  
            const userEl = document.getElementById("secNewUsername");  
            if (!userEl) return;  
            userEl.value = adminCredentials.username;  
            document.getElementById("secOldPassword").value = "";  
            document.getElementById("secNewPassword").value = "";  
            document.getElementById("secConfirmPassword").value = "";  
            const fb = document.getElementById("securityFeedbackBox");  
            if (fb) fb.classList.add("hidden");  
        }  
  
        window.togglePasswordVisibility = function (inputId, btn) {  
            const input = document.getElementById(inputId);  
            if (!input) return;  
            const isPassword = input.type === "password";  
            input.type = isPassword ? "text" : "password";  
            btn.innerHTML = `<i data-lucide="${isPassword ? "eye-off" : "eye"}" class="w-4 h-4"></i>`;  
            lucide.createIcons();  
        };  
  
        function showSecurityFeedback(message, isSuccess = false) {  
            const box = document.getElementById("securityFeedbackBox");  
            box.textContent = message;  
            box.className = isSuccess  
                ? "p-3.5 rounded-2xl text-xs font-semibold border bg-emerald-50 text-emerald-800 border-emerald-200"  
                : "p-3.5 rounded-2xl text-xs font-semibold border bg-rose-50 text-rose-700 border-rose-200";  
            box.classList.remove("hidden");  
        }  
  
        window.handleAdminCredentialsSave = async function (e) {  
            e.preventDefault();  
            const newUsername = document.getElementById("secNewUsername").value.trim();  
            const oldPassword = document.getElementById("secOldPassword").value;  
            const newPassword = document.getElementById("secNewPassword").value;  
            const confirmPassword = document.getElementById("secConfirmPassword").value;  
  
            if (oldPassword !== adminCredentials.password) {  
                showSecurityFeedback("Password lama tidak sesuai! Masukkan password Anda saat ini.", false);  
                showToast("Verifikasi password lama gagal.", "error");  
                return;  
            }  
  
            if (!newUsername) {  
                showSecurityFeedback("Username baru tidak boleh kosong.", false);  
                return;  
            }  
            if (/\s/.test(newUsername)) {  
                showSecurityFeedback("Username baru tidak boleh mengandung spasi.", false);  
                return;  
            }  
  
            let updatedPassword = adminCredentials.password;  
            if (newPassword.length > 0 || confirmPassword.length > 0) {  
                if (newPassword.length < 3) {  
                    showSecurityFeedback("Password baru minimal 3 karakter.", false);  
                    return;  
                }  
                if (newPassword !== confirmPassword) {  
                    showSecurityFeedback("Konfirmasi password baru tidak cocok.", false);  
                    return;  
                }  
                updatedPassword = newPassword;  
            }  
  
            adminCredentials = {  
                username: newUsername,  
                password: updatedPassword  
            };  
            saveLocalCache();  
            updateAdminUserLabel();  
  
            if (db) {  
                try {  
                    await setDoc(doc(db, "adminSecurity", "credentials"), adminCredentials);  
                } catch (err) {  
                    console.warn("Simpan kredensial ke Firestore gagal:", err);  
                }  
            }  
  
            document.getElementById("secOldPassword").value = "";  
            document.getElementById("secNewPassword").value = "";  
            document.getElementById("secConfirmPassword").value = "";  
  
            showSecurityFeedback(  
                newPassword.length > 0  
                    ? `Username ("${newUsername}") dan password admin berhasil diperbarui!`  
                    : `Username admin berhasil diubah menjadi "${newUsername}".`,  
                true  
            );  
            showToast("Kredensial admin berhasil disimpan!");  
        };  
  
        window.openResetCredentialsModal = function () {  
            const modal = document.getElementById("resetCredentialsModal");  
            modal.classList.remove("hidden");  
            modal.classList.add("flex");  
        };  
  
        window.closeResetCredentialsModal = function () {  
            const modal = document.getElementById("resetCredentialsModal");  
            modal.classList.add("hidden");  
            modal.classList.remove("flex");  
        };  
  
        window.executeResetCredentials = async function () {  
            adminCredentials = { ...DEFAULT_ADMIN_CREDENTIALS };  
            saveLocalCache();  
            updateAdminUserLabel();  
            populateSecurityForm();  
            closeResetCredentialsModal();  
  
            if (db) {  
                try {  
                    await setDoc(doc(db, "adminSecurity", "credentials"), adminCredentials);  
                } catch (err) {  
                    console.warn("Reset kredensial Firestore gagal:", err);  
                }  
            }  
  
            showSecurityFeedback("Username & password dikembalikan ke bawaan (admin / 123).", true);  
            showToast("Kredensial admin dikembalikan ke awal.");  
        };  
  
        // ---------------------------------------------------------------------  
        // 12. BOOTSTRAP AWAL  
        // ---------------------------------------------------------------------  
        document.addEventListener("DOMContentLoaded", () => {  
            applyStoreSettingsToUI();  
            renderCustomerProducts();  
            updateCartBadge();  
            renderAdminNavControls();  
            updateAdminUserLabel();  
            initFirebaseRealtime();  
            lucide.createIcons();  
        });  
    </script>  
</body>  
</html>  
