<!DOCTYPE html>  
<html lang="id" class="scroll-smooth">  
<head>  
    <meta charset="UTF-8">  
    <meta name="viewport" content="width=device-width, initial-scale=1.0">  
    <title>Segar - Belanja Sayur &amp; Buah Segar Langsung dari Petani</title>  
    <script src="https://cdn.tailwindcss.com"></script>  
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Plus+Jakarta+Sans:wght@600;700;800&display=swap" rel="stylesheet">  
    <script src="https://unpkg.com/lucide@latest"></script>  
    <!-- Leaflet Maps untuk Peta Pengantaran Status Dikirim -->  
    <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" crossorigin="">  
    <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js" crossorigin=""></script>  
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
        @media print {  
            body * { visibility: hidden !important; }  
            #invoicePrintableArea, #invoicePrintableArea * {  
                visibility: visible !important;  
                -webkit-print-color-adjust: exact !important;  
                print-color-adjust: exact !important;  
            }  
            #invoicePrintableArea {  
                position: fixed !important;  
                left: 0 !important;  
                top: 0 !important;  
                width: 100% !important;  
                max-width: 100% !important;  
                box-shadow: none !important;  
                border: none !important;  
                padding: 16px !important;  
            }  
            .no-print { display: none !important; }  
        }  
    </style>  
</head>  
<body class="bg-gray-50 text-gray-800 font-sans antialiased selection:bg-segar-200 selection:text-segar-900">  
  
    <!-- 1. STICKY NAVIGATION BAR -->  
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-gray-100 shadow-xs no-print">  
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">  
            <div class="flex items-center justify-between h-16 md:h-20 gap-2 sm:gap-3">  
  
                <!-- Logo & Nama Toko Dinamis (Klik 3x dalam 2 detik untuk login admin) -->  
                <a href="#top" onclick="handleLogoSecretClick(event)" class="flex items-center gap-2.5 flex-shrink-0 group select-none">  
                    <div id="headerLogoContainer" class="w-10 h-10 bg-segar-600 rounded-xl flex items-center justify-center text-white shadow-md shadow-segar-600/20 overflow-hidden group-hover:bg-segar-700 transition-colors text-xl font-bold">  
                        <i data-lucide="leaf" class="w-6 h-6"></i>  
                    </div>  
                    <div>  
                        <span id="headerStoreName" class="font-heading font-extrabold text-xl sm:text-2xl tracking-tight text-segar-800 block leading-none">Segar</span>  
                        <span id="headerStoreTagline" class="text-[10px] sm:text-[11px] font-medium text-segar-600 mt-0.5 tracking-wider uppercase block">Fresh Market</span>  
                    </div>  
                </a>  
  
                <!-- Search Bar (Hanya tampilan pelanggan) -->  
                <div id="desktopSearchWrapper" class="hidden md:flex flex-1 max-w-md mx-4">  
                    <div class="relative w-full">  
                        <input type="text" id="searchInput" oninput="handleSearchInput(this.value)" placeholder="Cari bayam organik, apel fuji, beras..."  
                            class="w-full pl-11 pr-4 py-2.5 bg-gray-100 border border-transparent rounded-full text-sm focus:bg-white focus:border-segar-500 focus:ring-2 focus:ring-segar-200 transition-all outline-none">  
                        <i data-lucide="search" class="w-5 h-5 text-gray-400 absolute left-4 top-1/2 -translate-y-1/2"></i>  
                    </div>  
                </div>  
  
                <!-- Tombol Aksi: Akun Pelanggan + Keranjang + Kontrol Admin -->  
                <div class="flex items-center gap-1.5 sm:gap-2.5">  
                    <div id="customerNavControls" class="flex items-center gap-1.5 sm:gap-2"></div>  
  
                    <button id="headerCartBtn" onclick="toggleCart()" class="relative flex items-center gap-2 bg-segar-50 hover:bg-segar-100 text-segar-800 px-3 sm:px-4 py-2.5 rounded-full font-semibold text-sm transition-all border border-segar-200 cursor-pointer">  
                        <i data-lucide="shopping-bag" class="w-5 h-5 text-segar-600"></i>  
                        <span class="hidden sm:inline">Keranjang</span>  
                        <span id="cartBadge" class="bg-segar-600 text-white text-xs font-bold min-w-[20px] h-5 px-1 rounded-full flex items-center justify-center">0</span>  
                    </button>  
  
                    <!-- Kosong saat mode pelanggan -->  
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
  
    <!-- VIEW 1: HALAMAN TOKO PELANGGAN -->  
    <div id="storeView" class="no-print">  
        <!-- Sub-bar Pesanan & Status Pengiriman Pelanggan -->  
        <section id="customerOrdersSection" class="hidden max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 pt-8">  
            <div class="bg-white rounded-3xl border border-gray-200 shadow-xs p-6 space-y-5">  
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 border-b border-gray-100 pb-4">  
                    <div>  
                        <span class="inline-flex items-center gap-1.5 text-xs font-bold uppercase tracking-wider text-segar-700 bg-segar-50 border border-segar-200 px-3 py-1 rounded-full mb-1.5">  
                            <i data-lucide="user-check" class="w-3.5 h-3.5"></i>  
                            <span>Akun Pelanggan: <span id="activeCustomerNameLabel">-</span></span>  
                        </span>  
                        <h2 class="font-heading text-xl sm:text-2xl font-extrabold text-gray-900">Riwayat &amp; Status Pesanan Saya</h2>  
                        <p class="text-xs text-gray-500 mt-0.5">Pantau status terbaru pesanan dan lihat peta pengantaran saat berstatus <strong>Dikirim</strong>.</p>  
                    </div>  
                    <div class="flex items-center gap-2">  
                        <button onclick="renderCustomerOrders()" class="px-3.5 py-2 bg-gray-100 hover:bg-gray-200 text-gray-800 text-xs font-bold rounded-xl flex items-center gap-1.5 cursor-pointer">  
                            <i data-lucide="refresh-cw" class="w-3.5 h-3.5"></i>  
                            <span>Segarkan</span>  
                        </button>  
                        <button onclick="logoutCustomer()" class="px-3.5 py-2 bg-rose-50 hover:bg-rose-100 text-rose-700 text-xs font-bold rounded-xl flex items-center gap-1.5 cursor-pointer">  
                            <i data-lucide="log-out" class="w-3.5 h-3.5"></i>  
                            <span>Keluar Akun</span>  
                        </button>  
                    </div>  
                </div>  
  
                <div id="customerOrdersList" class="grid grid-cols-1 lg:grid-cols-2 gap-5"></div>  
            </div>  
        </section>  
  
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
                            <span id="heroPromoSubtitle">Panen Pagi Ini • Gratis Ongkir Min. Rp 100rb (Di Bawah Rp 100rb Mulai Rp 5rb)</span>  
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
                            <h3 class="font-bold text-sm text-gray-900">Ongkir Sesuai Jarak</h3>  
                            <p class="text-xs text-gray-500">Gratis min. Rp 100rb; di bawah Rp 100rb mulai Rp 5rb</p>  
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
  
        <main id="katalog" class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12">  
            <div class="flex flex-col md:flex-row md:items-end justify-between gap-4 mb-8">  
                <div>  
                    <h2 class="font-heading text-2xl sm:text-3xl font-bold text-gray-900">Katalog Produk Segar</h2>  
                    <p class="text-gray-500 text-sm mt-1">Cek foto, video pendek produk &amp; stok sayuran, buah, daging &amp; ikan, atau bahan pokok</p>  
                </div>  
  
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
  
            <div id="productGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6"></div>  
  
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
  
        <footer class="bg-gray-900 text-gray-300 py-10 mt-8">  
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col sm:flex-row items-start sm:items-center justify-between gap-4">  
                <div>  
                    <p id="footerStoreName" class="font-heading font-extrabold text-lg text-white">Segar</p>  
                    <p id="footerStoreDesc" class="text-xs text-gray-400 mt-1 max-w-md">Belanja bahan segar harian langsung dari sumber terpercaya.</p>  
                    <p id="footerStoreAddress" class="text-xs text-segar-400 mt-1">Jl. Raya Segar No. 1</p>  
                </div>  
                <p class="text-xs text-gray-500">&copy; <span id="footerYear">2026</span> Hak Cipta Dilindungi.</p>  
            </div>  
        </footer>  
    </div>  
  
    <!-- VIEW 2: DASHBOARD ADMIN -->  
    <div id="adminDashboardView" class="hidden max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8 no-print">  
        <div class="bg-white rounded-3xl p-6 border border-gray-200 shadow-xs mb-6 flex flex-col lg:flex-row lg:items-center justify-between gap-4">  
            <div>  
                <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-segar-700 bg-segar-50 border border-segar-200 px-3 py-1 rounded-full mb-2">  
                    <span class="w-2 h-2 rounded-full bg-segar-600 animate-pulse"></span>  
                    <span>Dashboard Admin • <span id="adminActiveUserLabel">admin</span> • Toko: <span id="adminActiveStoreLabel" class="underline">Segar</span></span>  
                </div>  
                <h1 class="font-heading text-2xl sm:text-3xl font-extrabold text-gray-900">Panel Pengelolaan Toko</h1>  
                <p class="text-sm text-gray-500 mt-0.5">Kelola pesanan, katalog produk (foto &amp; video pendek), pengaturan toko &amp; ongkir jarak, invoice, dan buat toko baru.</p>  
            </div>  
            <div class="flex flex-wrap items-center gap-2.5">  
                <div id="adminCreateStoreActionSlot"></div>  
                <button onclick="switchView('store')" class="px-4 py-2.5 bg-gray-100 hover:bg-gray-200 text-gray-800 font-semibold text-sm rounded-xl flex items-center gap-2 transition-colors cursor-pointer">  
                    <i data-lucide="external-link" class="w-4 h-4"></i>  
                    <span>Lihat Halaman Toko</span>  
                </button>  
                <button onclick="logoutAdmin()" class="px-4 py-2.5 bg-rose-50 hover:bg-rose-100 text-rose-700 font-semibold text-sm rounded-xl flex items-center gap-2 transition-colors cursor-pointer">  
                    <i data-lucide="log-out" class="w-4 h-4"></i>  
                    <span>Keluar</span>  
                </button>  
            </div>  
        </div>  
  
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
                <span>Pengaturan Toko &amp; Ongkir</span>  
            </button>  
            <button onclick="switchAdminTab('stores')" id="tabBtnStores" class="px-5 py-3 font-heading font-bold text-sm rounded-t-xl border-b-2 border-transparent text-gray-500 hover:text-gray-800 flex items-center gap-2 whitespace-nowrap cursor-pointer">  
                <i data-lucide="store" class="w-4 h-4"></i>  
                <span>Daftar &amp; Buat Toko (<span id="adminStoreCount">1</span>)</span>  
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
  
        <!-- TAB 2: KELOLA PRODUK (FOTO & VIDEO PENDEK) -->  
        <div id="adminTabProducts" class="hidden grid-cols-1 lg:grid-cols-12 gap-8 items-start">  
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
  
                    <!-- Foto Produk -->  
                    <div class="p-3.5 bg-gray-50/80 rounded-2xl border border-gray-200/80 space-y-2.5">  
                        <label class="block text-xs font-bold text-gray-700 uppercase tracking-wider">Foto Produk (Upload Perangkat atau URL)</label>  
                        <div class="flex items-center gap-3">  
                            <div class="w-16 h-16 rounded-2xl bg-white border border-gray-200 overflow-hidden flex-shrink-0 flex items-center justify-center">  
                                <img id="prodImagePreview" src="https://placehold.co/200x200/ecfdf5/047857?text=Foto" alt="Preview Produk" class="w-full h-full object-cover">  
                            </div>  
                            <div class="flex-1 space-y-1.5">  
                                <label class="inline-flex items-center gap-1.5 px-3.5 py-2 bg-segar-50 hover:bg-segar-100 text-segar-700 border border-segar-200 text-xs font-bold rounded-xl cursor-pointer transition-colors">  
                                    <i data-lucide="upload" class="w-3.5 h-3.5"></i>  
                                    <span>Pilih Foto</span>  
                                    <input type="file" id="prodImageFile" accept="image/*" onchange="handleProductImageFile(event)" class="hidden">  
                                </label>  
                                <p class="text-[11px] text-gray-400">JPG, PNG, atau WebP.</p>  
                            </div>  
                        </div>  
                        <input type="url" id="prodImageUrl" oninput="handleProductImageUrlInput(this.value)" placeholder="https://contoh.com/foto-produk.jpg"  
                            class="w-full px-3.5 py-2 bg-white border border-gray-200 rounded-xl text-xs focus:border-segar-500 outline-none">  
                    </div>  
  
                    <!-- Video Pendek Produk -->  
                    <div class="p-3.5 bg-amber-50/40 rounded-2xl border border-amber-200/70 space-y-2.5">  
                        <div class="flex items-center justify-between">  
                            <label class="block text-xs font-bold text-gray-800 uppercase tracking-wider flex items-center gap-1.5">  
                                <i data-lucide="video" class="w-3.5 h-3.5 text-amber-600"></i>  
                                <span>Video Pendek Produk (Opsional)</span>  
                            </label>  
                            <button type="button" id="clearProdVideoBtn" onclick="clearProductVideo()" class="hidden text-[11px] font-bold text-rose-600 hover:underline cursor-pointer">  
                                Hapus Video  
                            </button>  
                        </div>  
  
                        <div class="flex flex-wrap items-center gap-2">  
                            <label class="inline-flex items-center gap-1.5 px-3.5 py-2 bg-amber-100/80 hover:bg-amber-200/80 text-amber-900 border border-amber-300 text-xs font-bold rounded-xl cursor-pointer transition-colors">  
                                <i data-lucide="film" class="w-3.5 h-3.5"></i>  
                                <span>Upload Video Pendek</span>  
                                <input type="file" id="prodVideoFile" accept="video/mp4,video/webm,video/ogg,video/quicktime,video/*" onchange="handleProductVideoFile(event)" class="hidden">  
                            </label>  
                            <span id="prodVideoStatusText" class="text-[11px] text-gray-500">Disarankan durasi singkat &amp; ukuran ringan (&lt; 10 MB untuk penyimpanan lokal).</span>  
                        </div>  
  
                        <input type="url" id="prodVideoUrl" oninput="handleProductVideoUrlInput(this.value)" placeholder="Atau tempel URL video (.mp4 / .webm / YouTube)"  
                            class="w-full px-3.5 py-2 bg-white border border-gray-200 rounded-xl text-xs focus:border-segar-500 outline-none">  
  
                        <div id="prodVideoPreviewBox" class="hidden rounded-xl overflow-hidden bg-gray-900 border border-gray-200 aspect-video"></div>  
                    </div>  
  
                    <button type="submit" id="submitProductBtn" class="w-full py-3 bg-segar-600 hover:bg-segar-700 text-white font-bold text-sm rounded-xl shadow-md shadow-segar-600/20 flex items-center justify-center gap-2 transition-all cursor-pointer">  
                        <i data-lucide="save" class="w-4 h-4"></i>  
                        <span>Simpan Produk ke Etalase</span>  
                    </button>  
                </form>  
            </div>  
  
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
  
        <!-- TAB 3: PENGATURAN TOKO & ONGKIR -->  
        <div id="adminTabSettings" class="hidden max-w-4xl space-y-8">  
            <form id="storeSettingsForm" onsubmit="handleSettingsSave(event)" class="bg-white rounded-3xl p-6 sm:p-8 border border-gray-200 shadow-xs space-y-8">  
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
  
                <!-- Pengaturan Biaya Antar / Ongkir Jarak -->  
                <div class="space-y-4">  
                    <h3 class="font-heading font-bold text-lg text-gray-900 border-b border-gray-100 pb-2 flex items-center gap-2">  
                        <i data-lucide="truck" class="w-5 h-5 text-segar-600"></i>  
                        <span>Aturan Biaya Antar (Ongkir) Berdasarkan Jarak</span>  
                    </h3>  
                    <p class="text-xs text-gray-500">Belanja di bawah batas gratis ongkir (default Rp 100.000) akan dikenakan biaya antar minimal sesuai pengaturan di bawah dan bertambah per km sesuai jarak pelanggan.</p>  
                    <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">  
                        <div>  
                            <label class="block text-xs font-bold text-gray-700 uppercase tracking-wider mb-1.5">Batas Gratis Ongkir (Rp)</label>  
                            <input type="number" id="setFreeShippingThreshold" min="0" step="1000" required class="w-full px-4 py-2.5 bg-gray-50 border border-gray-200 rounded-xl text-sm focus:bg-white focus:border-segar-500 outline-none">  
                        </div>  
                        <div>  
                            <label class="block text-xs font-bold text-gray-700 uppercase tracking-wider mb-1.5">Ongkir Minimal (Rp)</label>  
                            <input type="number" id="setMinShippingFee" min="5000" step="500" required class="w-full px-4 py-2.5 bg-gray-50 border border-gray-200 rounded-xl text-sm focus:bg-white focus:border-segar-500 outline-none">  
                        </div>  
                        <div>  
                            <label class="block text-xs font-bold text-gray-700 uppercase tracking-wider mb-1.5">Tarif Tambahan / km (Rp)</label>  
                            <input type="number" id="setShippingPerKm" min="0" step="500" required class="w-full px-4 py-2.5 bg-gray-50 border border-gray-200 rounded-xl text-sm focus:bg-white focus:border-segar-500 outline-none">  
                        </div>  
                    </div>  
                </div>  
  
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
                        <span>Reset Data Toko Aktif</span>  
                    </button>  
                    <button type="submit" class="w-full sm:w-auto px-8 py-3 bg-segar-600 hover:bg-segar-700 text-white font-bold text-sm rounded-xl shadow-lg shadow-segar-600/20 flex items-center justify-center gap-2 transition-all cursor-pointer">  
                        <i data-lucide="check-circle" class="w-4 h-4"></i>  
                        <span>Simpan Pengaturan Toko</span>  
                    </button>  
                </div>  
            </form>  
        </div>  
  
        <!-- TAB 4: DAFTAR & BUAT TOKO BARU (KHUSUS ADMIN) -->  
        <div id="adminTabStores" class="hidden space-y-6">  
            <div class="bg-white rounded-3xl p-6 border border-gray-200 shadow-xs flex flex-col sm:flex-row sm:items-center justify-between gap-4">  
                <div>  
                    <h3 class="font-heading font-bold text-lg text-gray-900">Manajemen Toko Milik Anda</h3>  
                    <p class="text-xs text-gray-500 mt-1">Hanya akun admin yang terautentikasi yang dapat membuat toko baru. Toko baru dibuat tanpa menu create toko untuk pengunjung/toko baru.</p>  
                </div>  
                <button type="button" onclick="openCreateStoreModal()" class="px-5 py-2.5 bg-segar-600 hover:bg-segar-700 text-white font-bold text-sm rounded-xl shadow-md shadow-segar-600/20 inline-flex items-center gap-2 cursor-pointer">  
                    <i data-lucide="plus-circle" class="w-4 h-4"></i>  
                    <span>Create Toko Baru</span>  
                </button>  
            </div>  
            <div id="adminStoresListGrid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-5"></div>  
        </div>  
  
        <!-- TAB 5: AKUN & KEAMANAN -->  
        <div id="adminTabSecurity" class="hidden max-w-2xl">  
            <form id="adminSecurityForm" onsubmit="handleAdminCredentialsSave(event)" class="bg-white rounded-3xl p-6 sm:p-8 border border-gray-200 shadow-xs space-y-6">  
                <div class="border-b border-gray-100 pb-4 flex flex-col sm:flex-row sm:items-center justify-between gap-2">  
                    <div>  
                        <h3 class="font-heading font-bold text-lg text-gray-900 flex items-center gap-2">  
                            <i data-lucide="key-round" class="w-5 h-5 text-amber-500"></i>  
                            <span>Keamanan Akun Admin</span>  
                        </h3>  
                        <p class="text-xs text-gray-500 mt-1">Ubah username dan password admin.</p>  
                    </div>  
                    <span class="inline-flex items-center gap-1.5 text-[11px] font-bold text-emerald-700 bg-emerald-50 border border-emerald-200 px-3 py-1 rounded-full self-start sm:self-center">  
                        <i data-lucide="shield-check" class="w-3.5 h-3.5"></i>  
                        <span>Terlindungi</span>  
                    </span>  
                </div>  
  
                <div id="securityFeedbackBox" class="hidden p-3.5 rounded-2xl text-xs font-semibold border"></div>  
  
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">  
                    <div>  
                        <label class="block text-xs font-bold text-gray-700 uppercase tracking-wider mb-1.5">Username Baru *</label>  
                        <input type="text" id="secNewUsername" required placeholder="Contoh: admin_segar"  
                            class="w-full px-4 py-2.5 bg-gray-50 border border-gray-200 rounded-xl text-sm focus:bg-white focus:border-segar-500 outline-none">  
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
  
    <!-- MODAL DETAIL PRODUK (FOTO & VIDEO PENDEK) -->  
    <div id="productDetailModal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-black/60 backdrop-blur-xs no-print">  
        <div class="bg-white rounded-3xl max-w-2xl w-full p-6 shadow-2xl space-y-5 relative max-h-[90vh] overflow-y-auto">  
            <button onclick="closeProductDetailModal()" class="absolute top-5 right-5 p-2 text-gray-400 hover:text-gray-700 hover:bg-gray-100 rounded-full transition-colors cursor-pointer z-10">  
                <i data-lucide="x" class="w-5 h-5"></i>  
            </button>  
  
            <div class="grid grid-cols-1 md:grid-cols-2 gap-5 items-start">  
                <div class="space-y-2.5">  
                    <div id="detailMediaContainer" class="aspect-square rounded-2xl overflow-hidden bg-gray-100 border border-gray-200 flex items-center justify-center"></div>  
                    <div id="detailMediaSwitcher" class="flex gap-2"></div>  
                </div>  
                <div class="space-y-3 pt-1">  
                    <span id="detailProdCategory" class="inline-block px-3 py-1 bg-segar-50 text-segar-700 text-xs font-bold rounded-full border border-segar-200">Kategori</span>  
                    <h3 id="detailProdName" class="font-heading font-extrabold text-xl text-gray-900">Nama Produk</h3>  
                    <div class="flex items-baseline gap-1.5">  
                        <span id="detailProdPrice" class="font-heading font-extrabold text-2xl text-segar-700">Rp 0</span>  
                        <span id="detailProdUnit" class="text-xs text-gray-500">/ikat</span>  
                    </div>  
                    <p id="detailProdStock" class="text-xs font-semibold text-gray-600">Stok: 0</p>  
                    <p id="detailProdDesc" class="text-xs text-gray-600 leading-relaxed bg-gray-50 p-3.5 rounded-2xl border border-gray-100"></p>  
                    <button id="detailAddToCartBtn" type="button" class="w-full py-3 bg-segar-600 hover:bg-segar-700 text-white font-bold text-sm rounded-xl shadow-md shadow-segar-600/20 flex items-center justify-center gap-2 cursor-pointer">  
                        <i data-lucide="plus" class="w-4 h-4"></i>  
                        <span>Tambah ke Keranjang</span>  
                    </button>  
                </div>  
            </div>  
        </div>  
    </div>  
  
    <!-- MODAL DAFTAR & LOGIN KUSTOMER -->  
    <div id="customerAuthModal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-black/60 backdrop-blur-xs no-print">  
        <div class="bg-white rounded-3xl max-w-md w-full p-6 sm:p-8 shadow-2xl space-y-5 relative">  
            <button onclick="closeCustomerAuthModal()" class="absolute top-5 right-5 p-2 text-gray-400 hover:text-gray-700 hover:bg-gray-100 rounded-full transition-colors cursor-pointer">  
                <i data-lucide="x" class="w-5 h-5"></i>  
            </button>  
  
            <div class="text-center space-y-1">  
                <div class="w-12 h-12 bg-segar-100 text-segar-700 rounded-2xl flex items-center justify-center mx-auto">  
                    <i data-lucide="user-circle" class="w-7 h-7"></i>  
                </div>  
                <h3 class="font-heading font-extrabold text-xl text-gray-900">Akun Pelanggan</h3>  
                <p class="text-xs text-gray-500">Daftar atau masuk untuk melakukan pemesanan, melacak status &amp; peta pengantaran.</p>  
            </div>  
  
            <div class="grid grid-cols-2 gap-2 bg-gray-100 p-1 rounded-2xl">  
                <button type="button" id="authTabLoginBtn" onclick="switchCustomerAuthTab('login')" class="py-2 rounded-xl text-xs font-bold bg-white text-segar-800 shadow-2xs cursor-pointer">  
                    Login Kustomer  
                </button>  
                <button type="button" id="authTabRegisterBtn" onclick="switchCustomerAuthTab('register')" class="py-2 rounded-xl text-xs font-bold text-gray-600 hover:text-gray-900 cursor-pointer">  
                    Daftar Akun Baru  
                </button>  
            </div>  
  
            <p id="customerAuthError" class="hidden text-xs font-semibold text-rose-600 bg-rose-50 p-2.5 rounded-xl border border-rose-200"></p>  
  
            <form id="customerLoginForm" onsubmit="handleCustomerLogin(event)" class="space-y-3.5">  
                <div>  
                    <label class="block text-xs font-bold text-gray-700 uppercase tracking-wider mb-1">Email atau Username *</label>  
                    <input type="text" id="custLoginIdentifier" required placeholder="contoh: rina@email.com atau rina"  
                        class="w-full px-4 py-2.5 bg-gray-50 border border-gray-200 rounded-xl text-sm focus:bg-white focus:border-segar-500 outline-none">  
                </div>  
                <div>  
                    <label class="block text-xs font-bold text-gray-700 uppercase tracking-wider mb-1">Password *</label>  
                    <input type="password" id="custLoginPassword" required placeholder="Masukkan password"  
                        class="w-full px-4 py-2.5 bg-gray-50 border border-gray-200 rounded-xl text-sm focus:bg-white focus:border-segar-500 outline-none">  
                </div>  
                <button type="submit" class="w-full py-3 bg-segar-600 hover:bg-segar-700 text-white font-bold text-sm rounded-xl shadow-md shadow-segar-600/20 cursor-pointer">  
                    Masuk &amp; Lanjut Pesan  
                </button>  
            </form>  
  
            <form id="customerRegisterForm" onsubmit="handleCustomerRegister(event)" class="hidden space-y-3">  
                <div>  
                    <label class="block text-xs font-bold text-gray-700 uppercase tracking-wider mb-1">Nama Lengkap *</label>  
                    <input type="text" id="custRegName" required placeholder="Contoh: Rina Wijaya"  
                        class="w-full px-3.5 py-2 bg-gray-50 border border-gray-200 rounded-xl text-sm focus:bg-white focus:border-segar-500 outline-none">  
                </div>  
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">  
                    <div>  
                        <label class="block text-xs font-bold text-gray-700 uppercase tracking-wider mb-1">Email / Username *</label>  
                        <input type="text" id="custRegEmail" required placeholder="rina@email.com"  
                            class="w-full px-3.5 py-2 bg-gray-50 border border-gray-200 rounded-xl text-sm focus:bg-white focus:border-segar-500 outline-none">  
                    </div>  
                    <div>  
                        <label class="block text-xs font-bold text-gray-700 uppercase tracking-wider mb-1">No. WhatsApp *</label>  
                        <input type="tel" id="custRegWa" required placeholder="081234567890"  
                            class="w-full px-3.5 py-2 bg-gray-50 border border-gray-200 rounded-xl text-sm focus:bg-white focus:border-segar-500 outline-none">  
                    </div>  
                </div>  
                <div>  
                    <label class="block text-xs font-bold text-gray-700 uppercase tracking-wider mb-1">Alamat Pengiriman *</label>  
                    <textarea id="custRegAddress" rows="2" required placeholder="Jl. Mawar No. 10, Bekasi"  
                        class="w-full px-3.5 py-2 bg-gray-50 border border-gray-200 rounded-xl text-xs focus:bg-white focus:border-segar-500 outline-none"></textarea>  
                </div>  
                <div>  
                    <label class="block text-xs font-bold text-gray-700 uppercase tracking-wider mb-1">Password *</label>  
                    <input type="password" id="custRegPassword" required minlength="4" placeholder="Minimal 4 karakter"  
                        class="w-full px-3.5 py-2 bg-gray-50 border border-gray-200 rounded-xl text-sm focus:bg-white focus:border-segar-500 outline-none">  
                </div>  
                <button type="submit" class="w-full py-3 bg-segar-600 hover:bg-segar-700 text-white font-bold text-sm rounded-xl shadow-md shadow-segar-600/20 cursor-pointer">  
                    Daftar &amp; Lanjut Pesan  
                </button>  
            </form>  
        </div>  
    </div>  
  
    <!-- MODAL PETA PENGANTARAN (STATUS DIKIRIM) -->  
    <div id="deliveryMapModal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-black/60 backdrop-blur-xs no-print">  
        <div class="bg-white rounded-3xl max-w-2xl w-full p-6 shadow-2xl space-y-4 relative">  
            <button onclick="closeDeliveryMapModal()" class="absolute top-5 right-5 p-2 text-gray-400 hover:text-gray-700 hover:bg-gray-100 rounded-full transition-colors cursor-pointer">  
                <i data-lucide="x" class="w-5 h-5"></i>  
            </button>  
  
            <div>  
                <span class="inline-flex items-center gap-1.5 px-3 py-1 bg-sky-50 text-sky-700 text-xs font-bold rounded-full border border-sky-200 mb-1.5">  
                    <i data-lucide="truck" class="w-3.5 h-3.5"></i>  
                    <span>Status: Dikirim • Peta Rute Pengantaran</span>  
                </span>  
                <h3 id="mapModalTitle" class="font-heading font-extrabold text-xl text-gray-900">Rute Pengiriman Pesanan</h3>  
                <p id="mapModalSubtitle" class="text-xs text-gray-500 mt-0.5"></p>  
            </div>  
  
            <div id="deliveryMapCanvas" class="w-full h-72 sm:h-80 rounded-2xl border border-gray-200 overflow-hidden bg-emerald-50 relative flex items-center justify-center">  
                <div class="text-center p-4 text-xs text-gray-500">Memuat peta rute pengantaran...</div>  
            </div>  
  
            <div class="grid grid-cols-1 sm:grid-cols-3 gap-3 text-xs bg-gray-50 p-3.5 rounded-2xl border border-gray-100">  
                <div>  
                    <p class="text-gray-400 font-semibold">Titik Awal (Toko)</p>  
                    <p id="mapOriginLabel" class="font-bold text-gray-800 mt-0.5">-</p>  
                </div>  
                <div>  
                    <p class="text-gray-400 font-semibold">Tujuan (Alamat Pelanggan)</p>  
                    <p id="mapDestLabel" class="font-bold text-gray-800 mt-0.5">-</p>  
                </div>  
                <div>  
                    <p class="text-gray-400 font-semibold">Estimasi Pengiriman</p>  
                    <p id="mapEtaLabel" class="font-bold text-segar-700 mt-0.5">~20-35 menit</p>  
                </div>  
            </div>  
        </div>  
    </div>  
  
    <!-- MODAL PRINT & KIRIM INVOICE (KHUSUS ADMIN) -->  
    <div id="invoiceModal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-black/60 backdrop-blur-xs">  
        <div class="bg-white rounded-3xl max-w-lg w-full p-6 shadow-2xl space-y-5 relative">  
            <button onclick="closeInvoiceModal()" class="no-print absolute top-5 right-5 p-2 text-gray-400 hover:text-gray-700 hover:bg-gray-100 rounded-full transition-colors cursor-pointer">  
                <i data-lucide="x" class="w-5 h-5"></i>  
            </button>  
  
            <div id="invoicePrintableArea" class="space-y-4 border border-gray-200 rounded-2xl p-5 bg-white">  
                <div class="flex justify-center pb-2 border-b border-dashed border-gray-200">  
                    <img id="invHeaderLogo" src="" alt="Logo Segar" class="h-14 w-auto object-contain">  
                </div>  
  
                <div class="flex items-start justify-between border-b border-gray-200 pb-3">  
                    <div>  
                        <p class="text-[11px] font-bold uppercase tracking-wider text-segar-700">INVOICE PESANAN (ADMIN)</p>  
                        <h3 id="invStoreName" class="font-heading font-extrabold text-xl text-gray-900">Segar</h3>  
                        <p id="invStoreAddress" class="text-xs text-gray-500">-</p>  
                    </div>  
                    <div class="text-right">  
                        <span id="invOrderId" class="font-mono font-extrabold text-sm text-gray-900 block">#SGR-0000</span>  
                        <span id="invOrderDate" class="text-[11px] text-gray-400 block">-</span>  
                        <span id="invOrderStatus" class="inline-block mt-1 px-2.5 py-0.5 text-[11px] font-bold rounded-full bg-segar-50 text-segar-800 border border-segar-200">-</span>  
                    </div>  
                </div>  
  
                <div class="text-xs space-y-1 text-gray-700">  
                    <p><strong>Pelanggan:</strong> <span id="invCustName">-</span></p>  
                    <p><strong>No. WhatsApp:</strong> <span id="invCustWa">-</span></p>  
                    <p><strong>Alamat Kirim:</strong> <span id="invCustAddress">-</span></p>  
                    <p><strong>Jarak Antar:</strong> <span id="invDistance">-</span></p>  
                    <p><strong>Pembayaran:</strong> <span id="invPayment">-</span></p>  
                </div>  
  
                <div class="border-t border-b border-gray-200 py-3 space-y-2 text-xs">  
                    <div id="invItemsList" class="space-y-1.5"></div>  
                </div>  
  
                <div class="space-y-1 text-xs text-gray-700">  
                    <div class="flex items-center justify-between">  
                        <span>Subtotal Produk</span>  
                        <span id="invSubtotalAmount" class="font-semibold">Rp 0</span>  
                    </div>  
                    <div class="flex items-center justify-between">  
                        <span>Biaya Antar</span>  
                        <span id="invShippingAmount" class="font-semibold">Rp 0</span>  
                    </div>  
                </div>  
  
                <div class="flex items-center justify-between text-sm font-extrabold text-gray-900 pt-2 border-t border-gray-200">  
                    <span>Total Tagihan</span>  
                    <span id="invTotalAmount" class="text-lg text-segar-700">Rp 0</span>  
                </div>  
            </div>  
  
            <div class="no-print flex flex-col sm:flex-row gap-2.5">  
                <button type="button" onclick="handleAdminPrintInvoice()" class="flex-1 py-3 px-4 bg-gray-900 hover:bg-gray-800 text-white font-bold text-xs sm:text-sm rounded-xl flex items-center justify-center gap-2 cursor-pointer">  
                    <i data-lucide="printer" class="w-4 h-4"></i>  
                    <span>Print Invoice</span>  
                </button>  
                <a id="invSendWaBtn" href="#" target="_blank" rel="noopener noreferrer" onclick="return requireAdmin()" class="flex-1 py-3 px-4 bg-segar-600 hover:bg-segar-700 text-white font-bold text-xs sm:text-sm rounded-xl flex items-center justify-center gap-2">  
                    <i data-lucide="send" class="w-4 h-4"></i>  
                    <span>Kirim Invoice (WA)</span>  
                </a>  
            </div>  
        </div>  
    </div>  
  
    <!-- MODAL BUAT TOKO BARU (KHUSUS ADMIN) -->  
    <div id="createStoreModal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-black/60 backdrop-blur-xs no-print">  
        <div class="bg-white rounded-3xl max-w-lg w-full p-6 sm:p-8 shadow-2xl space-y-5 relative">  
            <button onclick="closeCreateStoreModal()" class="absolute top-5 right-5 p-2 text-gray-400 hover:text-gray-700 hover:bg-gray-100 rounded-full transition-colors cursor-pointer">  
                <i data-lucide="x" class="w-5 h-5"></i>  
            </button>  
  
            <div>  
                <span class="inline-block px-3 py-1 bg-segar-50 text-segar-700 text-xs font-bold rounded-full border border-segar-200 mb-2">Khusus Admin</span>  
                <h3 class="font-heading font-extrabold text-xl text-gray-900">Buat Toko Baru</h3>  
                <p class="text-xs text-gray-500 mt-1">Toko baru akan dibuat dengan katalog &amp; pengaturan terpisah, serta tanpa menu create toko pada tampilan toko baru.</p>  
            </div>  
  
            <form id="createStoreForm" onsubmit="handleCreateStoreSubmit(event)" class="space-y-4">  
                <div>  
                    <label class="block text-xs font-bold text-gray-700 uppercase tracking-wider mb-1.5">Nama Toko Baru *</label>  
                    <input type="text" id="newStoreName" required placeholder="Contoh: Kebun Segar Nusantara"  
                        class="w-full px-4 py-2.5 bg-gray-50 border border-gray-200 rounded-xl text-sm focus:bg-white focus:border-segar-500 outline-none">  
                </div>  
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">  
                    <div>  
                        <label class="block text-xs font-bold text-gray-700 uppercase tracking-wider mb-1.5">Tagline Toko</label>  
                        <input type="text" id="newStoreTagline" placeholder="Fresh Market"  
                            class="w-full px-4 py-2.5 bg-gray-50 border border-gray-200 rounded-xl text-sm focus:bg-white focus:border-segar-500 outline-none">  
                    </div>  
                    <div>  
                        <label class="block text-xs font-bold text-gray-700 uppercase tracking-wider mb-1.5">No. WhatsApp (628...)</label>  
                        <input type="text" id="newStoreWa" placeholder="6281234567890"  
                            class="w-full px-4 py-2.5 bg-gray-50 border border-gray-200 rounded-xl text-sm focus:bg-white focus:border-segar-500 outline-none">  
                    </div>  
                </div>  
                <div>  
                    <label class="block text-xs font-bold text-gray-700 uppercase tracking-wider mb-1.5">Alamat Toko</label>  
                    <input type="text" id="newStoreAddress" placeholder="Jl. Kebun Raya No. 88"  
                        class="w-full px-4 py-2.5 bg-gray-50 border border-gray-200 rounded-xl text-sm focus:bg-white focus:border-segar-500 outline-none">  
                </div>  
                <div class="pt-2 flex justify-end gap-2.5">  
                    <button type="button" onclick="closeCreateStoreModal()" class="px-4 py-2.5 bg-gray-100 hover:bg-gray-200 text-gray-700 font-bold text-xs sm:text-sm rounded-xl cursor-pointer">  
                        Batal  
                    </button>  
                    <button type="submit" class="px-6 py-2.5 bg-segar-600 hover:bg-segar-700 text-white font-bold text-xs sm:text-sm rounded-xl shadow-md shadow-segar-600/20 cursor-pointer">  
                        Buat &amp; Aktifkan Toko  
                    </button>  
                </div>  
            </form>  
        </div>  
    </div>  
  
    <!-- MODAL LOGIN ADMIN RAHASIA -->  
    <div id="adminLoginModal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-black/60 backdrop-blur-xs no-print">  
        <div class="bg-white rounded-3xl max-w-sm w-full p-6 sm:p-8 shadow-2xl space-y-5 relative">  
            <button onclick="closeAdminLoginModal()" class="absolute top-5 right-5 p-2 text-gray-400 hover:text-gray-700 hover:bg-gray-100 rounded-full transition-colors cursor-pointer">  
                <i data-lucide="x" class="w-5 h-5"></i>  
            </button>  
  
            <div class="text-center space-y-1">  
                <div class="w-12 h-12 bg-gray-900 text-amber-400 rounded-2xl flex items-center justify-center mx-auto">  
                    <i data-lucide="shield" class="w-6 h-6"></i>  
                </div>  
                <h3 class="font-heading font-extrabold text-xl text-gray-900">Login Admin</h3>  
                <p class="text-xs text-gray-500">Masuk untuk mengelola produk, pesanan, ongkir &amp; pengaturan toko.</p>  
            </div>  
  
            <p id="adminLoginError" class="hidden text-xs font-semibold text-rose-600 bg-rose-50 p-2.5 rounded-xl border border-rose-200"></p>  
  
            <form id="adminLoginForm" onsubmit="handleAdminLogin(event)" class="space-y-3.5">  
                <div>  
                    <label class="block text-xs font-bold text-gray-700 uppercase tracking-wider mb-1">Username *</label>  
                    <input type="text" id="adminLoginUsername" required placeholder="admin"  
                        class="w-full px-4 py-2.5 bg-gray-50 border border-gray-200 rounded-xl text-sm focus:bg-white focus:border-segar-500 outline-none">  
                </div>  
                <div>  
                    <label class="block text-xs font-bold text-gray-700 uppercase tracking-wider mb-1">Password *</label>  
                    <input type="password" id="adminLoginPassword" required placeholder="••••••••"  
                        class="w-full px-4 py-2.5 bg-gray-50 border border-gray-200 rounded-xl text-sm focus:bg-white focus:border-segar-500 outline-none">  
                </div>  
                <button type="submit" class="w-full py-3 bg-gray-900 hover:bg-gray-800 text-white font-bold text-sm rounded-xl shadow-md cursor-pointer">  
                    Masuk ke Dashboard  
                </button>  
            </form>  
        </div>  
    </div>  
  
    <!-- MODAL KONFIRMASI RESET TOKO & KREDENSIAL -->  
    <div id="confirmActionModal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-black/60 backdrop-blur-xs no-print">  
        <div class="bg-white rounded-3xl max-w-sm w-full p-6 shadow-2xl space-y-4">  
            <h3 id="confirmModalTitle" class="font-heading font-bold text-lg text-gray-900">Konfirmasi Tindakan</h3>  
            <p id="confirmModalMessage" class="text-xs text-gray-600 leading-relaxed"></p>  
            <div class="flex justify-end gap-2 pt-2">  
                <button type="button" onclick="closeConfirmModal()" class="px-4 py-2 bg-gray-100 hover:bg-gray-200 text-gray-700 font-bold text-xs rounded-xl cursor-pointer">Batal</button>  
                <button type="button" id="confirmModalExecuteBtn" class="px-4 py-2 bg-rose-600 hover:bg-rose-700 text-white font-bold text-xs rounded-xl cursor-pointer">Ya, Lanjutkan</button>  
            </div>  
        </div>  
    </div>  
  
    <!-- DRAWER KERANJANG & CHECKOUT PELANGGAN -->  
    <div id="cartDrawerBackdrop" onclick="toggleCart(false)" class="fixed inset-0 z-50 hidden bg-black/50 backdrop-blur-2xs no-print"></div>  
    <aside id="cartDrawer" class="fixed top-0 right-0 z-50 h-full w-full max-w-md bg-white shadow-2xl translate-x-full transition-transform duration-300 flex flex-col no-print">  
        <div class="p-5 border-b border-gray-100 flex items-center justify-between">  
            <div class="flex items-center gap-2.5">  
                <i data-lucide="shopping-bag" class="w-5 h-5 text-segar-600"></i>  
                <h3 class="font-heading font-bold text-lg text-gray-900">Keranjang Belanja</h3>  
            </div>  
            <button onclick="toggleCart(false)" class="p-2 text-gray-400 hover:text-gray-700 hover:bg-gray-100 rounded-full cursor-pointer">  
                <i data-lucide="x" class="w-5 h-5"></i>  
            </button>  
        </div>  
  
        <div id="cartItemsContainer" class="flex-1 overflow-y-auto p-5 space-y-4"></div>  
  
        <!-- Ringkasan Ongkir & Checkout -->  
        <div class="p-5 border-t border-gray-100 bg-gray-50/70 space-y-4">  
            <div class="bg-white p-3.5 rounded-2xl border border-gray-200 space-y-2.5">  
                <div class="flex items-center justify-between text-xs">  
                    <label for="checkoutDistanceKm" class="font-bold text-gray-700 flex items-center gap-1.5">  
                        <i data-lucide="map-pin" class="w-3.5 h-3.5 text-segar-600"></i>  
                        <span>Perkiraan Jarak Antar (km)</span>  
                    </label>  
                    <span id="shippingRuleBadge" class="text-[11px] font-bold text-segar-700 bg-segar-50 px-2 py-0.5 rounded-full">Min. Rp 5rb (&lt;100rb)</span>  
                </div>  
                <div class="flex items-center gap-2">  
                    <input type="number" id="checkoutDistanceKm" min="0.5" max="50" step="0.5" value="2" oninput="updateCartSummaryUI()"  
                        class="w-24 px-3 py-1.5 bg-gray-50 border border-gray-200 rounded-xl text-xs font-bold text-gray-900 focus:bg-white focus:border-segar-500 outline-none">  
                    <div class="flex gap-1.5 flex-wrap">  
                        <button type="button" onclick="setDistancePreset(1)" class="px-2 py-1 text-[11px] font-semibold bg-gray-100 hover:bg-segar-50 hover:text-segar-700 rounded-lg cursor-pointer">1 km</button>  
                        <button type="button" onclick="setDistancePreset(3)" class="px-2 py-1 text-[11px] font-semibold bg-gray-100 hover:bg-segar-50 hover:text-segar-700 rounded-lg cursor-pointer">3 km</button>  
                        <button type="button" onclick="setDistancePreset(5)" class="px-2 py-1 text-[11px] font-semibold bg-gray-100 hover:bg-segar-50 hover:text-segar-700 rounded-lg cursor-pointer">5 km</button>  
                        <button type="button" onclick="setDistancePreset(10)" class="px-2 py-1 text-[11px] font-semibold bg-gray-100 hover:bg-segar-50 hover:text-segar-700 rounded-lg cursor-pointer">10 km</button>  
                    </div>  
                </div>  
                <p id="shippingInfoNote" class="text-[11px] text-gray-500"></p>  
            </div>  
  
            <div class="space-y-1.5 text-xs text-gray-700">  
                <div class="flex items-center justify-between">  
                    <span>Subtotal Produk</span>  
                    <span id="cartSubtotalDisplay" class="font-semibold">Rp 0</span>  
                </div>  
                <div class="flex items-center justify-between">  
                    <span>Biaya Antar</span>  
                    <span id="cartShippingDisplay" class="font-bold text-segar-700">Rp 0</span>  
                </div>  
                <div class="flex items-center justify-between text-sm font-extrabold text-gray-900 pt-2 border-t border-gray-200">  
                    <span>Total Bayar</span>  
                    <span id="cartGrandTotalDisplay" class="text-base text-segar-700">Rp 0</span>  
                </div>  
            </div>  
  
            <form id="checkoutForm" onsubmit="handleCheckoutSubmit(event)" class="space-y-2.5">  
                <select id="checkoutPaymentMethod" class="w-full px-3.5 py-2 bg-white border border-gray-200 rounded-xl text-xs font-semibold text-gray-700 focus:border-segar-500 outline-none">  
                    <option value="COD (Bayar di Tempat)">COD (Bayar di Tempat)</option>  
                    <option value="Transfer Bank / QRIS">Transfer Bank / QRIS</option>  
                </select>  
                <input type="text" id="checkoutNote" placeholder="Catatan pesanan (opsional, misal: potong kecil)"  
                    class="w-full px-3.5 py-2 bg-white border border-gray-200 rounded-xl text-xs focus:border-segar-500 outline-none">  
                <button type="submit" id="checkoutSubmitBtn" class="w-full py-3 bg-segar-600 hover:bg-segar-700 disabled:bg-gray-300 disabled:cursor-not-allowed text-white font-bold text-sm rounded-xl shadow-md shadow-segar-600/20 flex items-center justify-center gap-2 transition-all cursor-pointer">  
                    <i data-lucide="check-circle" class="w-4 h-4"></i>  
                    <span>Buat Pesanan Sekarang</span>  
                </button>  
            </form>  
        </div>  
    </aside>  
  
    <!-- TOAST NOTIFIKASI -->  
    <div id="toastContainer" class="fixed bottom-5 right-5 z-[60] flex flex-col gap-2 pointer-events-none no-print"></div>  
  
    <script>  
        const STORAGE_KEYS = {  
            STORES: 'segar_multi_stores_v1',  
            ACTIVE_STORE: 'segar_active_store_id_v1',  
            ADMIN_CREDS: 'segar_admin_creds_v1',  
            CUSTOMERS: 'segar_customers_v1',  
            SESSION_CUSTOMER: 'segar_session_customer_v1',  
            SESSION_ADMIN: 'segar_session_admin_v1'  
        };  
  
        const DEFAULT_LOGO_SVG_DATA_URI = "data:image/svg+xml;utf8," + encodeURIComponent(  
            `<svg xmlns="http://www.w3.org/2000/svg" width="120" height="120" viewBox="0 0 120 120">  
                <rect width="120" height="120" rx="28" fill="#059669"/>  
                <path d="M88 30C58 30 34 50 34 78c0 5 1 9 3 13 6-14 19-27 38-35-13 11-22 24-26 39 19 2 39-10 43-34 2-12-1-24-4-31z" fill="#ffffff"/>  
            </svg>`  
        );  
  
        const DEFAULT_PRODUCTS = [  
            {  
                id: 'p1',  
                name: 'Bayam Hijau Segar',  
                category: 'Sayuran',  
                unit: '/ikat',  
                price: 5000,  
                stock: 30,  
                desc: 'Dipanen pagi hari dari kebun lokal, daun lebar dan segar untuk sayur bening atau tumis.',  
                image: 'https://images.unsplash.com/photo-1576045057995-568f588f82fb?auto=format&fit=crop&w=600&q=80',  
                video: ''  
            },  
            {  
                id: 'p2',  
                name: 'Apel Fuji Manis',  
                category: 'Buah',  
                unit: '/500gr',  
                price: 24000,  
                stock: 18,  
                desc: 'Daging buah renyah, berair, dan manis alami. Cocok untuk camilan sehat atau jus segar.',  
                image: 'https://images.unsplash.com/photo-1560806887-1e4cd0b6cbd6?auto=format&fit=crop&w=600&q=80',  
                video: ''  
            },  
            {  
                id: 'p3',  
                name: 'Fillet Dada Ayam Segar',  
                category: 'Daging & Ikan',  
                unit: '/500gr',  
                price: 28000,  
                stock: 15,  
                desc: 'Potongan dada ayam tanpa tulang yang bersih dan segar, siap diolah menjadi berbagai menu.',  
                image: 'https://images.unsplash.com/photo-1604503468506-a8da13d82791?auto=format&fit=crop&w=600&q=80',  
                video: ''  
            },  
            {  
                id: 'p4',  
                name: 'Beras Pulen Pilihan',  
                category: 'Bahan Pokok',  
                unit: '/5kg',  
                price: 72000,  
                stock: 20,  
                desc: 'Beras putih pilihan dengan tekstur nasi pulen dan wangi alami untuk santapan keluarga.',  
                image: 'https://images.unsplash.com/photo-1586201375761-83865001e31c?auto=format&fit=crop&w=600&q=80',  
                video: ''  
            }  
        ];  
  
        function createDefaultStore(id = 'store_segar_main', name = 'Segar', isRootStore = true, overrides = {}) {  
            return {  
                id,  
                isRootStore,  
                canCreateStore: Boolean(isRootStore),  
                settings: {  
                    storeName: name,  
                    storeTagline: overrides.storeTagline || 'Fresh Market',  
                    logoData: overrides.logoData || '',  
                    promoSubtitle: overrides.promoSubtitle || 'Panen Pagi Ini • Gratis Ongkir Min. Rp 100rb (Di Bawah Rp 100rb Mulai Rp 5rb)',  
                    heroTitle: overrides.heroTitle || 'Belanja Sayur & Buah Segar Langsung dari Petani',  
                    heroDesc: overrides.heroDesc || 'Kami menjamin kesegaran 100% bahan makanan harian Anda. Dipetik langsung saat fajar dan diantar cepat sampai ke depan pintu rumah Anda.',  
                    heroBtnText: overrides.heroBtnText || 'Belanja Sekarang',  
                    heroImage: overrides.heroImage || 'https://images.unsplash.com/photo-1542838132-92c53300491e?auto=format&fit=crop&w=800&q=80',  
                    whatsappNumber: overrides.whatsappNumber || '6281234567890',  
                    storeAddress: overrides.storeAddress || 'Jl. Raya Segar No. 1, Bekasi',  
                    footerDesc: overrides.footerDesc || 'Belanja bahan segar harian langsung dari sumber terpercaya.',  
                    freeShippingThreshold: overrides.freeShippingThreshold ?? 100000,  
                    minShippingFee: Math.max(5000, overrides.minShippingFee ?? 5000),  
                    shippingPerKm: overrides.shippingPerKm ?? 1500  
                },  
                products: DEFAULT_PRODUCTS.map(p => ({ ...p })),  
                orders: []  
            };  
        }  
  
        function loadStores() {  
            try {  
                const raw = localStorage.getItem(STORAGE_KEYS.STORES);  
                if (raw) {  
                    const parsed = JSON.parse(raw);  
                    if (Array.isArray(parsed) && parsed.length > 0) {  
                        return parsed.map((st, idx) => {  
                            const def = createDefaultStore(st.id || `store_${idx}`, st.settings?.storeName || 'Segar', idx === 0);  
                            return {  
                                ...def,  
                                ...st,  
                                isRootStore: idx === 0 ? true : Boolean(st.isRootStore),  
                                canCreateStore: idx === 0 ? true : false,  
                                settings: {  
                                    ...def.settings,  
                                    ...(st.settings || {}),  
                                    freeShippingThreshold: (st.settings?.freeShippingThreshold ?? 100000),  
                                    minShippingFee: Math.max(5000, st.settings?.minShippingFee ?? 5000),  
                                    shippingPerKm: (st.settings?.shippingPerKm ?? 1500)  
                                },  
                                products: Array.isArray(st.products) ? st.products : def.products,  
                                orders: Array.isArray(st.orders) ? st.orders : []  
                            };  
                        });  
                    }  
                }  
            } catch (e) {}  
            const initial = [createDefaultStore('store_segar_main', 'Segar', true)];  
            saveStores(initial);  
            return initial;  
        }  
  
        function saveStores(storesArr) {  
            localStorage.setItem(STORAGE_KEYS.STORES, JSON.stringify(storesArr));  
        }  
  
        function getActiveStoreId() {  
            const saved = localStorage.getItem(STORAGE_KEYS.ACTIVE_STORE);  
            if (saved && stores.some(s => s.id === saved)) return saved;  
            return stores[0].id;  
        }  
  
        function getActiveStore() {  
            return stores.find(s => s.id === activeStoreId) || stores[0];  
        }  
  
        function loadAdminCreds() {  
            try {  
                const raw = localStorage.getItem(STORAGE_KEYS.ADMIN_CREDS);  
                if (raw) {  
                    const p = JSON.parse(raw);  
                    if (p && p.username && p.password) return p;  
                }  
            } catch (e) {}  
            return { username: 'admin', password: '123' };  
        }  
  
        function saveAdminCreds(creds) {  
            localStorage.setItem(STORAGE_KEYS.ADMIN_CREDS, JSON.stringify(creds));  
        }  
  
        function loadCustomers() {  
            try {  
                const raw = localStorage.getItem(STORAGE_KEYS.CUSTOMERS);  
                if (raw) return JSON.parse(raw);  
            } catch (e) {}  
            return [];  
        }  
  
        function saveCustomers(list) {  
            localStorage.setItem(STORAGE_KEYS.CUSTOMERS, JSON.stringify(list));  
        }  
  
        function getSessionCustomer() {  
            const id = sessionStorage.getItem(STORAGE_KEYS.SESSION_CUSTOMER);  
            if (!id) return null;  
            return customers.find(c => c.id === id) || null;  
        }  
  
        function isAdminAuthenticated() {  
            return sessionStorage.getItem(STORAGE_KEYS.SESSION_ADMIN) === 'true';  
        }  
  
        let stores = loadStores();  
        let activeStoreId = getActiveStoreId();  
        let adminCreds = loadAdminCreds();  
        let customers = loadCustomers();  
        let currentCustomer = getSessionCustomer();  
  
        let cart = [];  
        let selectedCategory = 'Semua';  
        let searchQuery = '';  
        let adminOrderFilter = 'Semua';  
        let currentInvoiceOrderId = null;  
        let pendingConfirmCallback = null;  
        let deliveryLeafletMap = null;  
        let logoClickTimestamps = [];  
        let tempProductImageData = '';  
        let tempProductVideoData = '';  
        let tempLogoData = '';  
  
        function formatRp(num) {  
            return 'Rp ' + Number(num || 0).toLocaleString('id-ID');  
        }  
  
        function showToast(message, type = 'success') {  
            const container = document.getElementById('toastContainer');  
            const toast = document.createElement('div');  
            const bgClass = type === 'error'  
                ? 'bg-rose-600 text-white'  
                : type === 'warning'  
                    ? 'bg-amber-500 text-gray-950'  
                    : 'bg-segar-700 text-white';  
            toast.className = `${bgClass} px-4 py-3 rounded-2xl shadow-xl text-xs sm:text-sm font-semibold flex items-center gap-2 pointer-events-auto transition-all`;  
            toast.innerHTML = `<span>${escapeHtml(message)}</span>`;  
            container.appendChild(toast);  
            setTimeout(() => {  
                toast.style.opacity = '0';  
                toast.style.transform = 'translateY(8px)';  
                setTimeout(() => toast.remove(), 250);  
            }, 2800);  
        }  
  
        function escapeHtml(str) {  
            return String(str ?? '')  
                .replace(/&/g, '&amp;')  
                .replace(/</g, '&lt;')  
                .replace(/>/g, '&gt;')  
                .replace(/"/g, '&quot;')  
                .replace(/'/g, '&#39;');  
        }  
  
        // --- LOGIKA BIAYA ANTAR (ONGKIR) BERDASARKAN JARAK ---  
        function getDistanceKm() {  
            const input = document.getElementById('checkoutDistanceKm');  
            const val = parseFloat(input ? input.value : '2');  
            if (isNaN(val) || val < 0.5) return 0.5;  
            return Math.min(50, Math.round(val * 10) / 10);  
        }  
  
        function setDistancePreset(km) {  
            const input = document.getElementById('checkoutDistanceKm');  
            if (input) {  
                input.value = km;  
                updateCartSummaryUI();  
            }  
        }  
  
        function calculateShippingCost(subtotal, distanceKm) {  
            const st = getActiveStore().settings;  
            const threshold = Number(st.freeShippingThreshold ?? 100000);  
            const minFee = Math.max(5000, Number(st.minShippingFee ?? 5000));  
            const perKm = Math.max(0, Number(st.shippingPerKm ?? 1500));  
  
            if (subtotal <= 0) return 0;  
            if (subtotal >= threshold) return 0;  
  
            const extraKm = Math.max(0, distanceKm - 1);  
            const rawFee = minFee + Math.round(extraKm * perKm);  
            return Math.max(minFee, rawFee);  
        }  
  
        function requireAdmin() {  
            if (!isAdminAuthenticated()) {  
                showToast('Akses ditolak. Silakan login admin terlebih dahulu.', 'error');  
                openAdminLoginModal();  
                return false;  
            }  
            return true;  
        }  
  
        function handleLogoSecretClick(e) {  
            e.preventDefault();  
            const now = Date.now();  
            logoClickTimestamps = logoClickTimestamps.filter(t => now - t < 2000);  
            logoClickTimestamps.push(now);  
  
            if (logoClickTimestamps.length >= 3) {  
                logoClickTimestamps = [];  
                if (isAdminAuthenticated()) {  
                    switchView('admin');  
                } else {  
                    openAdminLoginModal();  
                }  
            } else {  
                switchView('store');  
                window.scrollTo({ top: 0, behavior: 'smooth' });  
            }  
        }  
  
        function openAdminLoginModal() {  
            document.getElementById('adminLoginError').classList.add('hidden');  
            document.getElementById('adminLoginForm').reset();  
            const modal = document.getElementById('adminLoginModal');  
            modal.classList.remove('hidden');  
            modal.classList.add('flex');  
            setTimeout(() => document.getElementById('adminLoginUsername').focus(), 50);  
        }  
  
        function closeAdminLoginModal() {  
            const modal = document.getElementById('adminLoginModal');  
            modal.classList.add('hidden');  
            modal.classList.remove('flex');  
        }  
  
        function handleAdminLogin(e) {  
            e.preventDefault();  
            const u = document.getElementById('adminLoginUsername').value.trim();  
            const p = document.getElementById('adminLoginPassword').value;  
            const errEl = document.getElementById('adminLoginError');  
  
            if (u === adminCreds.username && p === adminCreds.password) {  
                sessionStorage.setItem(STORAGE_KEYS.SESSION_ADMIN, 'true');  
                closeAdminLoginModal();  
                showToast(`Selamat datang, ${u}!`);  
                switchView('admin');  
            } else {  
                errEl.textContent = 'Username atau password admin salah.';  
                errEl.classList.remove('hidden');  
            }  
        }  
  
        function logoutAdmin() {  
            sessionStorage.removeItem(STORAGE_KEYS.SESSION_ADMIN);  
            showToast('Anda telah keluar dari mode admin.');  
            switchView('store');  
        }  
  
        function renderHeaderControls() {  
            const custNav = document.getElementById('customerNavControls');  
            const adminNav = document.getElementById('adminNavControls');  
            const cartBtn = document.getElementById('headerCartBtn');  
            const desktopSearch = document.getElementById('desktopSearchWrapper');  
            const mobileSearch = document.getElementById('mobileSearchWrapper');  
            const adminViewVisible = !document.getElementById('adminDashboardView').classList.contains('hidden');  
  
            if (isAdminAuthenticated() && adminViewVisible) {  
                custNav.classList.add('hidden');  
                cartBtn.classList.add('hidden');  
                desktopSearch.classList.add('md:hidden');  
                mobileSearch.classList.add('hidden');  
                adminNav.classList.remove('hidden');  
                adminNav.classList.add('flex');  
                adminNav.innerHTML = `  
                    <span class="hidden sm:inline-flex items-center gap-1.5 px-3 py-1.5 rounded-full bg-amber-50 text-amber-800 border border-amber-200 text-xs font-bold">  
                        <i data-lucide="shield-check" class="w-3.5 h-3.5"></i>  
                        <span>Mode Admin</span>  
                    </span>  
                `;  
            } else {  
                adminNav.classList.add('hidden');  
                adminNav.classList.remove('flex');  
                custNav.classList.remove('hidden');  
                cartBtn.classList.remove('hidden');  
                desktopSearch.classList.remove('md:hidden');  
                desktopSearch.classList.add('md:flex');  
                mobileSearch.classList.remove('hidden');  
  
                if (currentCustomer) {  
                    custNav.innerHTML = `  
                        <button type="button" onclick="scrollToCustomerOrders()" class="flex items-center gap-1.5 bg-white hover:bg-gray-50 text-gray-800 px-3 py-2 rounded-full text-xs sm:text-sm font-semibold border border-gray-200 cursor-pointer">  
                            <i data-lucide="package-check" class="w-4 h-4 text-segar-600"></i>  
                            <span class="hidden sm:inline">Pesanan Saya</span>  
                        </button>  
                        <button type="button" onclick="logoutCustomer()" class="flex items-center gap-1.5 bg-gray-100 hover:bg-rose-50 text-gray-700 hover:text-rose-700 px-3 py-2 rounded-full text-xs font-semibold border border-gray-200 cursor-pointer" title="Keluar Akun">  
                            <i data-lucide="log-out" class="w-3.5 h-3.5"></i>  
                            <span class="hidden md:inline">${escapeHtml(currentCustomer.name.split(' ')[0])}</span>  
                        </button>  
                    `;  
                } else {  
                    custNav.innerHTML = `  
                        <button type="button" onclick="openCustomerAuthModal('login')" class="flex items-center gap-1.5 bg-white hover:bg-segar-50 text-gray-800 hover:text-segar-800 px-3 sm:px-3.5 py-2 rounded-full text-xs sm:text-sm font-semibold border border-gray-200 transition-colors cursor-pointer">  
                            <i data-lucide="user" class="w-4 h-4 text-segar-600"></i>  
                            <span>Masuk / Daftar</span>  
                        </button>  
                    `;  
                }  
            }  
            lucide.createIcons();  
        }  
  
        function switchView(viewName) {  
            const storeView = document.getElementById('storeView');  
            const adminView = document.getElementById('adminDashboardView');  
  
            if (viewName === 'admin') {  
                if (!requireAdmin()) return;  
                toggleCart(false);  
                storeView.classList.add('hidden');  
                adminView.classList.remove('hidden');  
                renderHeaderControls();  
                renderAdminDashboard();  
                window.scrollTo({ top: 0, behavior: 'smooth' });  
            } else {  
                adminView.classList.add('hidden');  
                storeView.classList.remove('hidden');  
                renderHeaderControls();  
                renderStorefront();  
                renderCustomerOrders();  
            }  
        }  
  
        function renderLogoInto(containerEl, logoData, iconSizeClass = 'w-6 h-6') {  
            if (!containerEl) return;  
            if (!logoData) {  
                containerEl.innerHTML = `<i data-lucide="leaf" class="${iconSizeClass}"></i>`;  
                return;  
            }  
            if (logoData.startsWith('data:image/') || logoData.startsWith('http://') || logoData.startsWith('https://')) {  
                containerEl.innerHTML = `<img src="${escapeHtml(logoData)}" alt="Logo Toko" class="w-full h-full object-cover">`;  
            } else {  
                containerEl.innerHTML = `<span class="leading-none select-none">${escapeHtml(logoData)}</span>`;  
            }  
        }  
  
        function applyStoreBranding() {  
            const store = getActiveStore();  
            const s = store.settings;  
  
            document.title = `${s.storeName} - ${s.storeTagline}`;  
            document.getElementById('headerStoreName').textContent = s.storeName;  
            document.getElementById('headerStoreTagline').textContent = s.storeTagline;  
            renderLogoInto(document.getElementById('headerLogoContainer'), s.logoData, 'w-6 h-6');  
  
            document.getElementById('heroPromoSubtitle').textContent = s.promoSubtitle;  
            document.getElementById('heroMainTitle').textContent = s.heroTitle;  
            document.getElementById('heroDescription').textContent = s.heroDesc;  
            document.getElementById('heroBtnText').textContent = s.heroBtnText;  
            if (s.heroImage) {  
                document.getElementById('heroBannerImage').src = s.heroImage;  
            }  
  
            document.getElementById('footerStoreName').textContent = s.storeName;  
            document.getElementById('footerStoreDesc').textContent = s.footerDesc;  
            document.getElementById('footerStoreAddress').textContent = s.storeAddress;  
            document.getElementById('footerYear').textContent = new Date().getFullYear();  
  
            lucide.createIcons();  
        }  
  
        // --- VIDEO HELPER (UPLOAD LOKAL / MP4 / YOUTUBE) ---  
        function extractYouTubeId(url) {  
            if (!url) return '';  
            const match = url.match(/(?:youtube\.com\/(?:watch\?v=|shorts\/|embed\/)|youtu\.be\/)([A-Za-z0-9_-]{6,})/);  
            return match ? match[1] : '';  
        }  
  
        function buildVideoPlayerHtml(videoSrc, autoplayMuted = false) {  
            if (!videoSrc) return '';  
            const ytId = extractYouTubeId(videoSrc);  
            if (ytId) {  
                return `<iframe src="https://www.youtube.com/embed/${escapeHtml(ytId)}" class="w-full h-full" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>`;  
            }  
            return `<video src="${escapeHtml(videoSrc)}" controls ${autoplayMuted ? 'muted playsinline' : 'playsinline'} class="w-full h-full object-cover bg-black"></video>`;  
        }  
  
        function handleProductVideoFile(e) {  
            const file = e.target.files && e.target.files[0];  
            if (!file) return;  
            if (!file.type.startsWith('video/')) {  
                showToast('Pilih file video yang valid (MP4/WebM).', 'error');  
                return;  
            }  
            if (file.size > 12 * 1024 * 1024) {  
                showToast('Ukuran video melebihi 12 MB. Gunakan video pendek yang lebih ringan.', 'warning');  
            }  
            const reader = new FileReader();  
            reader.onload = () => {  
                tempProductVideoData = reader.result;  
                document.getElementById('prodVideoUrl').value = '';  
                updateProductVideoPreview(tempProductVideoData, file.name);  
            };  
            reader.readAsDataURL(file);  
        }  
  
        function handleProductVideoUrlInput(val) {  
            const trimmed = val.trim();  
            tempProductVideoData = trimmed;  
            document.getElementById('prodVideoFile').value = '';  
            updateProductVideoPreview(trimmed, trimmed ? 'URL Video' : '');  
        }  
  
        function clearProductVideo() {  
            tempProductVideoData = '';  
            document.getElementById('prodVideoFile').value = '';  
            document.getElementById('prodVideoUrl').value = '';  
            updateProductVideoPreview('', '');  
        }  
  
        function updateProductVideoPreview(src, label = '') {  
            const box = document.getElementById('prodVideoPreviewBox');  
            const clearBtn = document.getElementById('clearProdVideoBtn');  
            const statusEl = document.getElementById('prodVideoStatusText');  
  
            if (!src) {  
                box.classList.add('hidden');  
                box.innerHTML = '';  
                clearBtn.classList.add('hidden');  
                statusEl.textContent = 'Disarankan durasi singkat & ukuran ringan (< 10 MB untuk penyimpanan lokal).';  
                return;  
            }  
  
            box.classList.remove('hidden');  
            box.innerHTML = buildVideoPlayerHtml(src, false);  
            clearBtn.classList.remove('hidden');  
            statusEl.textContent = label ? `Video aktif: ${label}` : 'Video pendek siap disimpan.';  
        }  
  
        // --- KATALOG & DETAIL PRODUK PELANGGAN ---  
        function filterByCategory(cat) {  
            selectedCategory = cat;  
            document.querySelectorAll('.cat-btn').forEach(btn => {  
                const isActive = btn.dataset.cat === cat;  
                btn.classList.toggle('active', isActive);  
                btn.classList.toggle('bg-segar-600', isActive);  
                btn.classList.toggle('text-white', isActive);  
                btn.classList.toggle('bg-white', !isActive);  
                btn.classList.toggle('text-gray-600', !isActive);  
            });  
            renderStorefront();  
        }  
  
        function handleSearchInput(val) {  
            searchQuery = val.trim().toLowerCase();  
            const dInput = document.getElementById('searchInput');  
            const mInput = document.getElementById('mobileSearchInput');  
            if (dInput && dInput.value !== val) dInput.value = val;  
            if (mInput && mInput.value !== val) mInput.value = val;  
            renderStorefront();  
        }  
  
        function resetFilters() {  
            selectedCategory = 'Semua';  
            searchQuery = '';  
            const dInput = document.getElementById('searchInput');  
            const mInput = document.getElementById('mobileSearchInput');  
            if (dInput) dInput.value = '';  
            if (mInput) mInput.value = '';  
            filterByCategory('Semua');  
        }  
  
        function renderStorefront() {  
            const store = getActiveStore();  
            const grid = document.getElementById('productGrid');  
            const emptyState = document.getElementById('emptyState');  
  
            const filtered = store.products.filter(p => {  
                const matchCat = selectedCategory === 'Semua' || p.category === selectedCategory;  
                const matchSearch = !searchQuery ||  
                    p.name.toLowerCase().includes(searchQuery) ||  
                    p.category.toLowerCase().includes(searchQuery) ||  
                    (p.desc || '').toLowerCase().includes(searchQuery);  
                return matchCat && matchSearch;  
            });  
  
            if (filtered.length === 0) {  
                grid.innerHTML = '';  
                emptyState.classList.remove('hidden');  
                lucide.createIcons();  
                return;  
            }  
  
            emptyState.classList.add('hidden');  
            grid.innerHTML = filtered.map(p => {  
                const outOfStock = Number(p.stock) <= 0;  
                const hasVideo = Boolean(p.video && p.video.trim());  
                const safeImg = p.image || 'https://placehold.co/600x600/ecfdf5/047857?text=Produk+Segar';  
  
                return `  
                    <article class="bg-white rounded-3xl border border-gray-100 shadow-xs hover:shadow-md transition-all overflow-hidden flex flex-col justify-between group">  
                        <div>  
                            <div class="relative aspect-square bg-gray-100 overflow-hidden cursor-pointer" onclick="openProductDetailModal('${escapeHtml(p.id)}')">  
                                <img src="${escapeHtml(safeImg)}" alt="${escapeHtml(p.name)}"  
                                     onerror="this.src='https://placehold.co/600x600/ecfdf5/047857?text=Produk+Segar'"  
                                     class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300">  
                                <span class="absolute top-3 left-3 px-2.5 py-1 rounded-full text-[11px] font-bold bg-white/90 text-gray-800 backdrop-blur-xs">  
                                    ${escapeHtml(p.category)}  
                                </span>  
                                ${hasVideo ? `  
                                    <span class="absolute top-3 right-3 inline-flex items-center gap-1 px-2.5 py-1 rounded-full text-[11px] font-bold bg-gray-900/85 text-amber-300 backdrop-blur-xs">  
                                        <i data-lucide="play-circle" class="w-3.5 h-3.5"></i>  
                                        <span>Video</span>  
                                    </span>  
                                ` : ''}  
                                ${outOfStock ? `  
                                    <div class="absolute inset-0 bg-black/50 flex items-center justify-center">  
                                        <span class="px-3.5 py-1.5 bg-rose-600 text-white text-xs font-extrabold rounded-full uppercase tracking-wider">Stok Habis</span>  
                                    </div>  
                                ` : ''}  
                            </div>  
  
                            <div class="p-4 pb-2">  
                                <div class="flex items-start justify-between gap-2">  
                                    <h3 onclick="openProductDetailModal('${escapeHtml(p.id)}')" class="font-heading font-bold text-base text-gray-900 hover:text-segar-700 cursor-pointer line-clamp-1">${escapeHtml(p.name)}</h3>  
                                </div>  
                                <p class="text-xs text-gray-500 mt-1 line-clamp-2">${escapeHtml(p.desc || 'Produk segar pilihan.')}</p>  
                                <div class="flex items-center justify-between mt-3">  
                                    <div>  
                                        <span class="font-heading font-extrabold text-lg text-segar-700">${formatRp(p.price)}</span>  
                                        <span class="text-xs text-gray-400">${escapeHtml(p.unit)}</span>  
                                    </div>  
                                    <span class="text-[11px] font-semibold ${outOfStock ? 'text-rose-600' : 'text-gray-500'}">  
                                        Stok: ${Number(p.stock)}  
                                    </span>  
                                </div>  
                            </div>  
                        </div>  
  
                        <div class="p-4 pt-2 flex items-center gap-2">  
                            <button type="button" onclick="openProductDetailModal('${escapeHtml(p.id)}')" class="px-3 py-2.5 bg-gray-100 hover:bg-gray-200 text-gray-700 text-xs font-bold rounded-xl transition-colors cursor-pointer" title="Lihat Foto & Video">  
                                <i data-lucide="eye" class="w-4 h-4"></i>  
                            </button>  
                            <button type="button" ${outOfStock ? 'disabled' : ''} onclick="addToCart('${escapeHtml(p.id)}')"  
                                class="flex-1 py-2.5 px-4 bg-segar-600 hover:bg-segar-700 disabled:bg-gray-200 disabled:text-gray-400 disabled:cursor-not-allowed text-white text-xs font-bold rounded-xl flex items-center justify-center gap-1.5 transition-colors cursor-pointer">  
                                <i data-lucide="plus" class="w-4 h-4"></i>  
                                <span>${outOfStock ? 'Habis' : 'Tambah'}</span>  
                            </button>  
                        </div>  
                    </article>  
                `;  
            }).join('');  
  
            lucide.createIcons();  
        }  
  
        function openProductDetailModal(prodId) {  
            const p = getActiveStore().products.find(item => item.id === prodId);  
            if (!p) return;  
  
            const safeImg = p.image || 'https://placehold.co/600x600/ecfdf5/047857?text=Produk+Segar';  
            const hasVideo = Boolean(p.video && p.video.trim());  
  
            document.getElementById('detailProdCategory').textContent = p.category;  
            document.getElementById('detailProdName').textContent = p.name;  
            document.getElementById('detailProdPrice').textContent = formatRp(p.price);  
            document.getElementById('detailProdUnit').textContent = p.unit;  
            document.getElementById('detailProdStock').textContent = `Tersedia: ${Number(p.stock)} item`;  
            document.getElementById('detailProdDesc').textContent = p.desc || 'Bahan segar berkualitas.';  
  
            const addBtn = document.getElementById('detailAddToCartBtn');  
            addBtn.disabled = Number(p.stock) <= 0;  
            addBtn.onclick = () => {  
                addToCart(p.id);  
                closeProductDetailModal();  
            };  
  
            const switcher = document.getElementById('detailMediaSwitcher');  
            if (hasVideo) {  
                switcher.innerHTML = `  
                    <button type="button" onclick="switchDetailMedia('${escapeHtml(p.id)}', 'photo')" class="flex-1 py-2 px-3 rounded-xl text-xs font-bold bg-segar-600 text-white cursor-pointer">Foto Produk</button>  
                    <button type="button" onclick="switchDetailMedia('${escapeHtml(p.id)}', 'video')" class="flex-1 py-2 px-3 rounded-xl text-xs font-bold bg-amber-100 text-amber-900 hover:bg-amber-200 cursor-pointer">▶ Video Pendek</button>  
                `;  
            } else {  
                switcher.innerHTML = '';  
            }  
  
            switchDetailMedia(p.id, 'photo');  
  
            const modal = document.getElementById('productDetailModal');  
            modal.classList.remove('hidden');  
            modal.classList.add('flex');  
            lucide.createIcons();  
        }  
  
        function switchDetailMedia(prodId, mode) {  
            const p = getActiveStore().products.find(item => item.id === prodId);  
            if (!p) return;  
            const container = document.getElementById('detailMediaContainer');  
            const safeImg = p.image || 'https://placehold.co/600x600/ecfdf5/047857?text=Produk+Segar';  
  
            if (mode === 'video' && p.video) {  
                container.className = 'aspect-video rounded-2xl overflow-hidden bg-black border border-gray-200 flex items-center justify-center';  
                container.innerHTML = buildVideoPlayerHtml(p.video, false);  
            } else {  
                container.className = 'aspect-square rounded-2xl overflow-hidden bg-gray-100 border border-gray-200 flex items-center justify-center';  
                container.innerHTML = `<img src="${escapeHtml(safeImg)}" alt="${escapeHtml(p.name)}" class="w-full h-full object-cover">`;  
            }  
        }  
  
        function closeProductDetailModal() {  
            const container = document.getElementById('detailMediaContainer');  
            if (container) container.innerHTML = '';  
            const modal = document.getElementById('productDetailModal');  
            modal.classList.add('hidden');  
            modal.classList.remove('flex');  
        }  
  
        // --- KERANJANG & ONGKIR ---  
        function toggleCart(forceState = null) {  
            const drawer = document.getElementById('cartDrawer');  
            const backdrop = document.getElementById('cartDrawerBackdrop');  
            const isOpen = !drawer.classList.contains('translate-x-full');  
            const nextOpen = forceState !== null ? forceState : !isOpen;  
  
            if (nextOpen) {  
                backdrop.classList.remove('hidden');  
                drawer.classList.remove('translate-x-full');  
                renderCart();  
            } else {  
                drawer.classList.add('translate-x-full');  
                backdrop.classList.add('hidden');  
            }  
        }  
  
        function addToCart(prodId) {  
            const prod = getActiveStore().products.find(p => p.id === prodId);  
            if (!prod) return;  
            if (Number(prod.stock) <= 0) {  
                showToast('Stok produk sedang habis.', 'error');  
                return;  
            }  
            const existing = cart.find(item => item.id === prodId);  
            const currentQty = existing ? existing.qty : 0;  
            if (currentQty + 1 > Number(prod.stock)) {  
                showToast(`Maksimal stok tersedia ${prod.stock}.`, 'warning');  
                return;  
            }  
            if (existing) {  
                existing.qty += 1;  
            } else {  
                cart.push({ id: prod.id, qty: 1 });  
            }  
            updateCartBadge();  
            updateCartSummaryUI();  
            showToast(`${prod.name} ditambahkan ke keranjang.`);  
        }  
  
        function updateCartQty(prodId, delta) {  
            const prod = getActiveStore().products.find(p => p.id === prodId);  
            const item = cart.find(i => i.id === prodId);  
            if (!item || !prod) return;  
            const nextQty = item.qty + delta;  
            if (nextQty <= 0) {  
                cart = cart.filter(i => i.id !== prodId);  
            } else if (nextQty > Number(prod.stock)) {  
                showToast(`Stok maksimum ${prod.stock}.`, 'warning');  
                return;  
            } else {  
                item.qty = nextQty;  
            }  
            renderCart();  
        }  
  
        function updateCartBadge() {  
            const totalQty = cart.reduce((acc, i) => acc + i.qty, 0);  
            document.getElementById('cartBadge').textContent = totalQty;  
        }  
  
        function updateCartSummaryUI() {  
            const store = getActiveStore();  
            const st = store.settings;  
            const threshold = Number(st.freeShippingThreshold ?? 100000);  
            const minFee = Math.max(5000, Number(st.minShippingFee ?? 5000));  
  
            let subtotal = 0;  
            cart.forEach(item => {  
                const prod = store.products.find(p => p.id === item.id);  
                if (prod) subtotal += Number(prod.price) * item.qty;  
            });  
  
            const distKm = getDistanceKm();  
            const shipping = calculateShippingCost(subtotal, distKm);  
            const grandTotal = subtotal + shipping;  
  
            document.getElementById('shippingRuleBadge').textContent = `Min. ${formatRp(minFee)} (<${formatRp(threshold)})`;  
            document.getElementById('cartSubtotalDisplay').textContent = formatRp(subtotal);  
  
            const shipEl = document.getElementById('cartShippingDisplay');  
            const noteEl = document.getElementById('shippingInfoNote');  
  
            if (subtotal <= 0) {  
                shipEl.textContent = 'Rp 0';  
                noteEl.textContent = `Gratis ongkir mulai ${formatRp(threshold)}. Di bawah itu kena ongkir min. ${formatRp(minFee)} sesuai jarak.`;  
            } else if (subtotal >= threshold) {  
                shipEl.textContent = 'GRATIS';  
                noteEl.textContent = `Selamat! Belanja Anda sudah mencapai ${formatRp(threshold)} (Gratis Ongkir).`;  
            } else {  
                shipEl.textContent = formatRp(shipping);  
                const kurang = threshold - subtotal;  
                noteEl.textContent = `Jarak ${distKm} km • Tambah ${formatRp(kurang)} lagi agar gratis ongkir.`;  
            }  
  
            document.getElementById('cartGrandTotalDisplay').textContent = formatRp(grandTotal);  
            document.getElementById('checkoutSubmitBtn').disabled = cart.length === 0;  
        }  
  
        function renderCart() {  
            updateCartBadge();  
            const store = getActiveStore();  
            const container = document.getElementById('cartItemsContainer');  
  
            if (cart.length === 0) {  
                container.innerHTML = `  
                    <div class="text-center py-12 text-gray-400 space-y-2">  
                        <i data-lucide="shopping-bag" class="w-10 h-10 mx-auto opacity-50"></i>  
                        <p class="text-sm font-semibold text-gray-600">Keranjang masih kosong</p>  
                        <p class="text-xs">Pilih sayur, buah, atau bahan pokok segar di katalog.</p>  
                    </div>  
                `;  
                updateCartSummaryUI();  
                lucide.createIcons();  
                return;  
            }  
  
            container.innerHTML = cart.map(item => {  
                const prod = store.products.find(p => p.id === item.id);  
                if (!prod) return '';  
                const lineTotal = Number(prod.price) * item.qty;  
                return `  
                    <div class="flex items-center gap-3 bg-gray-50 p-3 rounded-2xl border border-gray-100">  
                        <img src="${escapeHtml(prod.image || 'https://placehold.co/150x150/ecfdf5/047857?text=Segar')}" alt="${escapeHtml(prod.name)}"  
                             class="w-14 h-14 rounded-xl object-cover flex-shrink-0 bg-white">  
                        <div class="flex-1 min-w-0">  
                            <h4 class="font-bold text-xs sm:text-sm text-gray-900 truncate">${escapeHtml(prod.name)}</h4>  
                            <p class="text-[11px] text-gray-500">${formatRp(prod.price)} ${escapeHtml(prod.unit)}</p>  
                            <p class="text-xs font-extrabold text-segar-700 mt-0.5">${formatRp(lineTotal)}</p>  
                        </div>  
                        <div class="flex items-center gap-1.5">  
                            <button type="button" onclick="updateCartQty('${escapeHtml(prod.id)}', -1)" class="w-7 h-7 rounded-lg bg-white border border-gray-200 hover:bg-gray-100 flex items-center justify-center text-xs font-bold cursor-pointer">-</button>  
                            <span class="w-6 text-center text-xs font-extrabold">${item.qty}</span>  
                            <button type="button" onclick="updateCartQty('${escapeHtml(prod.id)}', 1)" class="w-7 h-7 rounded-lg bg-white border border-gray-200 hover:bg-gray-100 flex items-center justify-center text-xs font-bold cursor-pointer">+</button>  
                        </div>  
                    </div>  
                `;  
            }).join('');  
  
            updateCartSummaryUI();  
            lucide.createIcons();  
        }  
  
        // --- AUTENTIKASI KUSTOMER ---  
        function openCustomerAuthModal(tab = 'login') {  
            document.getElementById('customerAuthError').classList.add('hidden');  
            switchCustomerAuthTab(tab);  
            const modal = document.getElementById('customerAuthModal');  
            modal.classList.remove('hidden');  
            modal.classList.add('flex');  
        }  
  
        function closeCustomerAuthModal() {  
            const modal = document.getElementById('customerAuthModal');  
            modal.classList.add('hidden');  
            modal.classList.remove('flex');  
        }  
  
        function switchCustomerAuthTab(tab) {  
            const loginForm = document.getElementById('customerLoginForm');  
            const regForm = document.getElementById('customerRegisterForm');  
            const loginBtn = document.getElementById('authTabLoginBtn');  
            const regBtn = document.getElementById('authTabRegisterBtn');  
            document.getElementById('customerAuthError').classList.add('hidden');  
  
            if (tab === 'register') {  
                loginForm.classList.add('hidden');  
                regForm.classList.remove('hidden');  
                regBtn.className = 'py-2 rounded-xl text-xs font-bold bg-white text-segar-800 shadow-2xs cursor-pointer';  
                loginBtn.className = 'py-2 rounded-xl text-xs font-bold text-gray-600 hover:text-gray-900 cursor-pointer';  
            } else {  
                regForm.classList.add('hidden');  
                loginForm.classList.remove('hidden');  
                loginBtn.className = 'py-2 rounded-xl text-xs font-bold bg-white text-segar-800 shadow-2xs cursor-pointer';  
                regBtn.className = 'py-2 rounded-xl text-xs font-bold text-gray-600 hover:text-gray-900 cursor-pointer';  
            }  
        }  
  
        function handleCustomerRegister(e) {  
            e.preventDefault();  
            const name = document.getElementById('custRegName').value.trim();  
            const emailOrUser = document.getElementById('custRegEmail').value.trim();  
            const wa = document.getElementById('custRegWa').value.trim();  
            const address = document.getElementById('custRegAddress').value.trim();  
            const password = document.getElementById('custRegPassword').value;  
            const errEl = document.getElementById('customerAuthError');  
  
            const exists = customers.some(c => c.email.toLowerCase() === emailOrUser.toLowerCase());  
            if (exists) {  
                errEl.textContent = 'Email / username tersebut sudah terdaftar. Silakan login.';  
                errEl.classList.remove('hidden');  
                return;  
            }  
  
            const newCust = {  
                id: 'cust_' + Date.now(),  
                name,  
                email: emailOrUser,  
                wa,  
                address,  
                password  
            };  
            customers.push(newCust);  
            saveCustomers(customers);  
  
            currentCustomer = newCust;  
            sessionStorage.setItem(STORAGE_KEYS.SESSION_CUSTOMER, newCust.id);  
            closeCustomerAuthModal();  
            renderHeaderControls();  
            renderCustomerOrders();  
            showToast(`Akun ${name} berhasil dibuat!`);  
        }  
  
        function handleCustomerLogin(e) {  
            e.preventDefault();  
            const idInput = document.getElementById('custLoginIdentifier').value.trim().toLowerCase();  
            const passInput = document.getElementById('custLoginPassword').value;  
            const errEl = document.getElementById('customerAuthError');  
  
            const found = customers.find(c =>  
                (c.email.toLowerCase() === idInput || c.name.toLowerCase() === idInput) &&  
                c.password === passInput  
            );  
  
            if (!found) {  
                errEl.textContent = 'Email/username atau password kustomer tidak sesuai.';  
                errEl.classList.remove('hidden');  
                return;  
            }  
  
            currentCustomer = found;  
            sessionStorage.setItem(STORAGE_KEYS.SESSION_CUSTOMER, found.id);  
            closeCustomerAuthModal();  
            renderHeaderControls();  
            renderCustomerOrders();  
            showToast(`Selamat datang kembali, ${found.name}!`);  
        }  
  
        function logoutCustomer() {  
            currentCustomer = null;  
            sessionStorage.removeItem(STORAGE_KEYS.SESSION_CUSTOMER);  
            renderHeaderControls();  
            renderCustomerOrders();  
            showToast('Anda keluar dari akun pelanggan.');  
        }  
  
        function scrollToCustomerOrders() {  
            renderCustomerOrders();  
            const sec = document.getElementById('customerOrdersSection');  
            if (sec) sec.scrollIntoView({ behavior: 'smooth' });  
        }  
  
        // --- CHECKOUT & PESANAN ---  
        function handleCheckoutSubmit(e) {  
            e.preventDefault();  
            if (cart.length === 0) return;  
  
            if (!currentCustomer) {  
                toggleCart(false);  
                showToast('Silakan daftar atau login akun pelanggan terlebih dahulu.', 'warning');  
                openCustomerAuthModal('login');  
                return;  
            }  
  
            const store = getActiveStore();  
            const orderItems = [];  
            let subtotal = 0;  
  
            for (const item of cart) {  
                const prod = store.products.find(p => p.id === item.id);  
                if (!prod || Number(prod.stock) < item.qty) {  
                    showToast(`Stok ${prod ? prod.name : 'produk'} tidak mencukupi.`, 'error');  
                    return;  
                }  
                const lineTotal = Number(prod.price) * item.qty;  
                subtotal += lineTotal;  
                orderItems.push({  
                    id: prod.id,  
                    name: prod.name,  
                    unit: prod.unit,  
                    price: Number(prod.price),  
                    qty: item.qty  
                });  
            }  
  
            const distanceKm = getDistanceKm();  
            const shippingCost = calculateShippingCost(subtotal, distanceKm);  
            const total = subtotal + shippingCost;  
  
            orderItems.forEach(oi => {  
                const prod = store.products.find(p => p.id === oi.id);  
                if (prod) prod.stock = Math.max(0, Number(prod.stock) - oi.qty);  
            });  
  
            const newOrder = {  
                id: 'SGR-' + Math.floor(1000 + Math.random() * 9000),  
                customerId: currentCustomer.id,  
                customerName: currentCustomer.name,  
                customerWa: currentCustomer.wa,  
                customerAddress: currentCustomer.address,  
                distanceKm,  
                subtotal,  
                shippingCost,  
                paymentMethod: document.getElementById('checkoutPaymentMethod').value,  
                note: document.getElementById('checkoutNote').value.trim(),  
                items: orderItems,  
                total,  
                status: 'Menunggu Konfirmasi',  
                createdAt: new Date().toLocaleString('id-ID', { dateStyle: 'medium', timeStyle: 'short' })  
            };  
  
            store.orders.unshift(newOrder);  
            saveStores(stores);  
  
            cart = [];  
            document.getElementById('checkoutNote').value = '';  
            toggleCart(false);  
            renderStorefront();  
            renderCustomerOrders();  
            showToast(`Pesanan #${newOrder.id} berhasil dibuat! (Ongkir: ${shippingCost === 0 ? 'Gratis' : formatRp(shippingCost)})`);  
            scrollToCustomerOrders();  
        }  
  
        function getStatusBadgeClass(status) {  
            switch (status) {  
                case 'Menunggu Konfirmasi': return 'bg-amber-50 text-amber-800 border-amber-200';  
                case 'Diproses': return 'bg-blue-50 text-blue-800 border-blue-200';  
                case 'Dikirim': return 'bg-sky-50 text-sky-800 border-sky-200';  
                case 'Selesai': return 'bg-emerald-50 text-emerald-800 border-emerald-200';  
                case 'Dibatalkan': return 'bg-rose-50 text-rose-800 border-rose-200';  
                default: return 'bg-gray-100 text-gray-800 border-gray-200';  
            }  
        }  
  
        function renderCustomerOrders() {  
            const section = document.getElementById('customerOrdersSection');  
            const listEl = document.getElementById('customerOrdersList');  
            const nameLabel = document.getElementById('activeCustomerNameLabel');  
  
            if (!currentCustomer) {  
                section.classList.add('hidden');  
                return;  
            }  
  
            section.classList.remove('hidden');  
            nameLabel.textContent = currentCustomer.name;  
  
            const store = getActiveStore();  
            const myOrders = store.orders.filter(o => o.customerId === currentCustomer.id);  
  
            if (myOrders.length === 0) {  
                listEl.innerHTML = `  
                    <div class="col-span-full text-center py-8 bg-gray-50 rounded-2xl border border-dashed border-gray-200 text-xs text-gray-500">  
                        Belum ada pesanan di toko <strong>${escapeHtml(store.settings.storeName)}</strong>. Silakan pilih produk di katalog di bawah.  
                    </div>  
                `;  
                lucide.createIcons();  
                return;  
            }  
  
            listEl.innerHTML = myOrders.map(o => {  
                const isShipped = o.status === 'Dikirim';  
                const distText = o.distanceKm ? `${o.distanceKm} km` : 'Standar';  
                const shipText = Number(o.shippingCost || 0) === 0 ? 'Gratis' : formatRp(o.shippingCost);  
                return `  
                    <div class="border border-gray-200 rounded-2xl p-4 bg-gray-50/50 space-y-3">  
                        <div class="flex items-start justify-between gap-2">  
                            <div>  
                                <span class="font-mono font-extrabold text-sm text-gray-900">#${escapeHtml(o.id)}</span>  
                                <p class="text-[11px] text-gray-400">${escapeHtml(o.createdAt)}</p>  
                            </div>  
                            <span class="px-2.5 py-1 rounded-full text-[11px] font-bold border ${getStatusBadgeClass(o.status)}">  
                                ${escapeHtml(o.status)}  
                            </span>  
                        </div>  
  
                        <div class="text-xs text-gray-700 space-y-1 border-t border-b border-gray-200/70 py-2">  
                            ${o.items.map(i => `<div class="flex justify-between"><span>${escapeHtml(i.name)} × ${i.qty}</span><span class="font-semibold">${formatRp(i.price * i.qty)}</span></div>`).join('')}  
                            <div class="flex justify-between text-[11px] text-gray-500 pt-1">  
                                <span>Ongkir (${escapeHtml(distText)})</span>  
                                <span class="font-semibold text-segar-700">${shipText}</span>  
                            </div>  
                        </div>  
  
                        <div class="flex items-center justify-between gap-2 pt-1">  
                            <div>  
                                <span class="text-[11px] text-gray-500 block">Total Bayar</span>  
                                <span class="font-heading font-extrabold text-sm text-segar-700">${formatRp(o.total)}</span>  
                            </div>  
                            ${isShipped ? `  
                                <button type="button" onclick="openDeliveryMapModal('${escapeHtml(o.id)}')" class="px-3.5 py-2 bg-sky-600 hover:bg-sky-700 text-white text-xs font-bold rounded-xl inline-flex items-center gap-1.5 shadow-xs cursor-pointer">  
                                    <i data-lucide="map-pin" class="w-3.5 h-3.5"></i>  
                                    <span>Lihat Peta Pengantaran</span>  
                                </button>  
                            ` : `  
                                <span class="text-[11px] text-gray-400 italic">Peta aktif saat status Dikirim</span>  
                            `}  
                        </div>  
                    </div>  
                `;  
            }).join('');  
  
            lucide.createIcons();  
        }  
  
        function openDeliveryMapModal(orderId) {  
            const store = getActiveStore();  
            const order = store.orders.find(o => o.id === orderId);  
            if (!order) return;  
  
            document.getElementById('mapModalTitle').textContent = `Rute Pengiriman #${order.id}`;  
            document.getElementById('mapModalSubtitle').textContent = `Penerima: ${order.customerName} (${order.customerWa}) • Status: ${order.status}`;  
            document.getElementById('mapOriginLabel').textContent = store.settings.storeAddress || 'Lokasi Toko';  
            document.getElementById('mapDestLabel').textContent = order.customerAddress || 'Alamat Pelanggan';  
            document.getElementById('mapEtaLabel').textContent = order.distanceKm ? `~${Math.max(15, Math.round(order.distanceKm * 5 + 10))} menit (${order.distanceKm} km)` : '~20-35 menit';  
  
            const modal = document.getElementById('deliveryMapModal');  
            modal.classList.remove('hidden');  
            modal.classList.add('flex');  
            lucide.createIcons();  
  
            setTimeout(() => {  
                const mapCanvas = document.getElementById('deliveryMapCanvas');  
                if (deliveryLeafletMap) {  
                    deliveryLeafletMap.remove();  
                    deliveryLeafletMap = null;  
                }  
                if (window.L) {  
                    const storeLatLng = [-6.2383, 106.9756];  
                    const hashNum = order.id.split('').reduce((a, b) => a + b.charCodeAt(0), 0);  
                    const offsetLat = ((hashNum % 10) - 4) * 0.004;  
                    const offsetLng = (((hashNum * 3) % 10) - 4) * 0.005;  
                    const custLatLng = [storeLatLng[0] + offsetLat, storeLatLng[1] + offsetLng];  
  
                    deliveryLeafletMap = L.map('deliveryMapCanvas').setView(  
                        [(storeLatLng[0] + custLatLng[0]) / 2, (storeLatLng[1] + custLatLng[1]) / 2],  
                        14  
                    );  
                    L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {  
                        attribution: '&copy; OpenStreetMap'  
                    }).addTo(deliveryLeafletMap);  
  
                    L.marker(storeLatLng).addTo(deliveryLeafletMap).bindPopup(`<strong>Toko:</strong> ${escapeHtml(store.settings.storeName)}`);  
                    L.marker(custLatLng).addTo(deliveryLeafletMap).bindPopup(`<strong>Tujuan:</strong> ${escapeHtml(order.customerName)}`).openPopup();  
                    L.polyline([storeLatLng, custLatLng], { color: '#0284c7', weight: 4, dashArray: '6, 8' }).addTo(deliveryLeafletMap);  
                } else {  
                    mapCanvas.innerHTML = `<div class="p-4 text-xs text-gray-600">Peta tidak dapat dimuat. Tujuan: <strong>${escapeHtml(order.customerAddress)}</strong></div>`;  
                }  
            }, 80);  
        }  
  
        function closeDeliveryMapModal() {  
            if (deliveryLeafletMap) {  
                deliveryLeafletMap.remove();  
                deliveryLeafletMap = null;  
            }  
            const modal = document.getElementById('deliveryMapModal');  
            modal.classList.add('hidden');  
            modal.classList.remove('flex');  
        }  
  
        // --- DASHBOARD ADMIN ---  
        function switchAdminTab(tabName) {  
            if (!requireAdmin()) return;  
            const tabs = ['orders', 'products', 'settings', 'stores', 'security'];  
            tabs.forEach(t => {  
                const cap = t.charAt(0).toUpperCase() + t.slice(1);  
                const panel = document.getElementById(`adminTab${cap}`);  
                const btn = document.getElementById(`tabBtn${cap}`);  
                if (panel) {  
                    panel.classList.toggle('hidden', t !== tabName);  
                    if (t === 'products') {  
                        panel.classList.toggle('grid', t === tabName);  
                    }  
                }  
                if (btn) {  
                    if (t === tabName) {  
                        btn.className = 'px-5 py-3 font-heading font-bold text-sm rounded-t-xl border-b-2 border-segar-600 text-segar-700 bg-white flex items-center gap-2 whitespace-nowrap cursor-pointer';  
                    } else {  
                        btn.className = 'px-5 py-3 font-heading font-bold text-sm rounded-t-xl border-b-2 border-transparent text-gray-500 hover:text-gray-800 flex items-center gap-2 whitespace-nowrap cursor-pointer';  
                    }  
                }  
            });  
  
            if (tabName === 'orders') renderAdminOrders();  
            if (tabName === 'products') renderAdminProductTable();  
            if (tabName === 'settings') populateSettingsForm();  
            if (tabName === 'stores') renderAdminStoresTab();  
            if (tabName === 'security') populateSecurityForm();  
            lucide.createIcons();  
        }  
  
        function renderAdminDashboard() {  
            if (!requireAdmin()) return;  
            const store = getActiveStore();  
            document.getElementById('adminActiveUserLabel').textContent = adminCreds.username;  
            document.getElementById('adminActiveStoreLabel').textContent = store.settings.storeName;  
            document.getElementById('adminProductCount').textContent = store.products.length;  
            document.getElementById('adminStoreCount').textContent = stores.length;  
  
            const createSlot = document.getElementById('adminCreateStoreActionSlot');  
            if (store.canCreateStore) {  
                createSlot.innerHTML = `  
                    <button type="button" onclick="openCreateStoreModal()" class="px-4 py-2.5 bg-segar-600 hover:bg-segar-700 text-white font-bold text-sm rounded-xl shadow-sm flex items-center gap-2 transition-colors cursor-pointer">  
                        <i data-lucide="plus-circle" class="w-4 h-4"></i>  
                        <span>Create Toko</span>  
                    </button>  
                `;  
            } else {  
                createSlot.innerHTML = '';  
            }  
  
            updateOrderStats();  
            renderAdminOrders();  
            renderAdminProductTable();  
            populateSettingsForm();  
            renderAdminStoresTab();  
            populateSecurityForm();  
            lucide.createIcons();  
        }  
  
        function updateOrderStats() {  
            const orders = getActiveStore().orders;  
            const validOrders = orders.filter(o => o.status !== 'Dibatalkan');  
            const revenue = validOrders.reduce((sum, o) => sum + Number(o.total || 0), 0);  
            const pending = orders.filter(o => o.status === 'Menunggu Konfirmasi').length;  
            const completed = orders.filter(o => o.status === 'Selesai').length;  
  
            document.getElementById('statTotalRevenue').textContent = formatRp(revenue);  
            document.getElementById('statTotalOrders').textContent = `${orders.length} Pesanan`;  
            document.getElementById('statPendingOrders').textContent = `${pending} Baru`;  
            document.getElementById('statCompletedOrders').textContent = `${completed} Selesai`;  
            document.getElementById('adminPendingOrderBadge').textContent = pending;  
        }  
  
        function setOrderFilter(status) {  
            adminOrderFilter = status;  
            document.querySelectorAll('.order-filter-btn').forEach(btn => {  
                const active = btn.dataset.ostatus === status;  
                btn.className = active  
                    ? 'order-filter-btn px-3.5 py-1.5 rounded-full text-xs font-bold bg-segar-600 text-white whitespace-nowrap cursor-pointer'  
                    : 'order-filter-btn px-3.5 py-1.5 rounded-full text-xs font-bold bg-gray-100 text-gray-600 hover:bg-gray-200 whitespace-nowrap cursor-pointer';  
            });  
            renderAdminOrders();  
        }  
  
        function renderAdminOrders() {  
            if (!requireAdmin()) return;  
            updateOrderStats();  
            const store = getActiveStore();  
            const container = document.getElementById('adminOrdersContainer');  
            const q = (document.getElementById('adminOrderSearchInput')?.value || '').trim().toLowerCase();  
  
            const list = store.orders.filter(o => {  
                const matchStatus = adminOrderFilter === 'Semua' || o.status === adminOrderFilter;  
                const matchQ = !q ||  
                    o.id.toLowerCase().includes(q) ||  
                    (o.customerName || '').toLowerCase().includes(q) ||  
                    (o.customerWa || '').toLowerCase().includes(q);  
                return matchStatus && matchQ;  
            });  
  
            if (list.length === 0) {  
                container.innerHTML = `  
                    <div class="col-span-full text-center py-10 text-xs text-gray-500 bg-white rounded-2xl border border-gray-200">  
                        Tidak ada pesanan yang cocok dengan filter saat ini.  
                    </div>  
                `;  
                lucide.createIcons();  
                return;  
            }  
  
            const statuses = ['Menunggu Konfirmasi', 'Diproses', 'Dikirim', 'Selesai', 'Dibatalkan'];  
            container.innerHTML = list.map(o => {  
                const shipLabel = Number(o.shippingCost || 0) === 0 ? 'Gratis' : formatRp(o.shippingCost);  
                return `  
                    <div class="bg-white rounded-2xl border border-gray-200 p-4 shadow-2xs space-y-3">  
                        <div class="flex items-start justify-between gap-2">  
                            <div>  
                                <span class="font-mono font-extrabold text-sm text-gray-900">#${escapeHtml(o.id)}</span>  
                                <p class="text-[11px] text-gray-400">${escapeHtml(o.createdAt)}</p>  
                            </div>  
                            <span class="px-2.5 py-1 rounded-full text-[11px] font-bold border ${getStatusBadgeClass(o.status)}">  
                                ${escapeHtml(o.status)}  
                            </span>  
                        </div>  
  
                        <div class="text-xs text-gray-700 space-y-0.5 bg-gray-50 p-3 rounded-xl">  
                            <p><strong>Pembeli:</strong> ${escapeHtml(o.customerName)} (${escapeHtml(o.customerWa)})</p>  
                            <p><strong>Alamat:</strong> ${escapeHtml(o.customerAddress)}</p>  
                            <p><strong>Jarak &amp; Ongkir:</strong> ${escapeHtml(o.distanceKm ? o.distanceKm + ' km' : 'Standar')} • <span class="font-bold text-segar-700">${shipLabel}</span></p>  
                            <p><strong>Bayar:</strong> ${escapeHtml(o.paymentMethod)}</p>  
                            ${o.note ? `<p><strong>Catatan:</strong> ${escapeHtml(o.note)}</p>` : ''}  
                        </div>  
  
                        <div class="text-xs space-y-1 border-t border-gray-100 pt-2">  
                            ${o.items.map(i => `<div class="flex justify-between"><span>${escapeHtml(i.name)} × ${i.qty}</span><span class="font-semibold">${formatRp(i.price * i.qty)}</span></div>`).join('')}  
                            <div class="flex justify-between text-sm font-extrabold text-gray-900 pt-1.5 border-t border-gray-100">  
                                <span>Total</span>  
                                <span class="text-segar-700">${formatRp(o.total)}</span>  
                            </div>  
                        </div>  
  
                        <div class="flex flex-wrap items-center justify-between gap-2 pt-2 border-t border-gray-100">  
                            <select onchange="updateOrderStatus('${escapeHtml(o.id)}', this.value)" class="px-3 py-2 bg-gray-50 border border-gray-200 rounded-xl text-xs font-bold text-gray-800 focus:border-segar-500 outline-none cursor-pointer">  
                                ${statuses.map(st => `<option value="${st}" ${o.status === st ? 'selected' : ''}>${st}</option>`).join('')}  
                            </select>  
  
                            <button type="button" onclick="openInvoiceModal('${escapeHtml(o.id)}')" class="px-3.5 py-2 bg-gray-900 hover:bg-gray-800 text-white text-xs font-bold rounded-xl inline-flex items-center gap-1.5 cursor-pointer">  
                                <i data-lucide="file-text" class="w-3.5 h-3.5"></i>  
                                <span>Invoice &amp; Kirim</span>  
                            </button>  
                        </div>  
                    </div>  
                `;  
            }).join('');  
  
            lucide.createIcons();  
        }  
  
        function updateOrderStatus(orderId, newStatus) {  
            if (!requireAdmin()) return;  
            const store = getActiveStore();  
            const order = store.orders.find(o => o.id === orderId);  
            if (!order) return;  
            order.status = newStatus;  
            saveStores(stores);  
            renderAdminOrders();  
            showToast(`Status #${orderId} diubah menjadi "${newStatus}".`);  
        }  
  
        // --- INVOICE & PRINT (KHUSUS ADMIN) ---  
        function buildInvoiceWaText(order, store) {  
            const lines = [  
                `*INVOICE ${store.settings.storeName.toUpperCase()}*`,  
                `No. Pesanan: #${order.id}`,  
                `Tanggal: ${order.createdAt}`,  
                `Status: ${order.status}`,  
                `Pelanggan: ${order.customerName} (${order.customerWa})`,  
                `Alamat: ${order.customerAddress}`,  
                `Jarak: ${order.distanceKm ? order.distanceKm + ' km' : 'Standar'}`,  
                `Pembayaran: ${order.paymentMethod}`,  
                `---`,  
                ...order.items.map(i => `• ${i.name} (${i.qty}${i.unit}) = ${formatRp(i.price * i.qty)}`),  
                `Subtotal: ${formatRp(order.subtotal ?? order.total)}`,  
                `Biaya Antar: ${Number(order.shippingCost || 0) === 0 ? 'Gratis' : formatRp(order.shippingCost)}`,  
                `*Total Tagihan: ${formatRp(order.total)}*`  
            ];  
            return lines.join('\n');  
        }  
  
        function openInvoiceModal(orderId) {  
            if (!requireAdmin()) return;  
            const store = getActiveStore();  
            const order = store.orders.find(o => o.id === orderId);  
            if (!order) return;  
  
            currentInvoiceOrderId = order.id;  
            const s = store.settings;  
  
            const invLogo = document.getElementById('invHeaderLogo');  
            if (s.logoData && (s.logoData.startsWith('data:image/') || s.logoData.startsWith('http'))) {  
                invLogo.src = s.logoData;  
            } else {  
                invLogo.src = DEFAULT_LOGO_SVG_DATA_URI;  
            }  
  
            const subtotal = order.subtotal ?? order.total;  
            const shipping = Number(order.shippingCost || 0);  
  
            document.getElementById('invStoreName').textContent = s.storeName;  
            document.getElementById('invStoreAddress').textContent = s.storeAddress || '';  
            document.getElementById('invOrderId').textContent = '#' + order.id;  
            document.getElementById('invOrderDate').textContent = order.createdAt;  
            document.getElementById('invOrderStatus').textContent = order.status;  
            document.getElementById('invCustName').textContent = order.customerName;  
            document.getElementById('invCustWa').textContent = order.customerWa;  
            document.getElementById('invCustAddress').textContent = order.customerAddress;  
            document.getElementById('invDistance').textContent = order.distanceKm ? `${order.distanceKm} km` : 'Standar';  
            document.getElementById('invPayment').textContent = order.paymentMethod;  
            document.getElementById('invSubtotalAmount').textContent = formatRp(subtotal);  
            document.getElementById('invShippingAmount').textContent = shipping === 0 ? 'Gratis' : formatRp(shipping);  
            document.getElementById('invTotalAmount').textContent = formatRp(order.total);  
  
            document.getElementById('invItemsList').innerHTML = order.items.map(i => `  
                <div class="flex items-center justify-between">  
                    <span>${escapeHtml(i.name)} <span class="text-gray-400">(${i.qty} × ${formatRp(i.price)})</span></span>  
                    <span class="font-bold">${formatRp(i.price * i.qty)}</span>  
                </div>  
            `).join('');  
  
            const cleanWa = (order.customerWa || '').replace(/\D/g, '');  
            const waPhone = cleanWa.startsWith('0') ? '62' + cleanWa.slice(1) : cleanWa;  
            const waText = encodeURIComponent(buildInvoiceWaText(order, store));  
            document.getElementById('invSendWaBtn').href = waPhone ? `https://wa.me/${waPhone}?text=${waText}` : `https://wa.me/?text=${waText}`;  
  
            const modal = document.getElementById('invoiceModal');  
            modal.classList.remove('hidden');  
            modal.classList.add('flex');  
            lucide.createIcons();  
        }  
  
        function closeInvoiceModal() {  
            currentInvoiceOrderId = null;  
            const modal = document.getElementById('invoiceModal');  
            modal.classList.add('hidden');  
            modal.classList.remove('flex');  
        }  
  
        function handleAdminPrintInvoice() {  
            if (!requireAdmin()) return;  
            window.print();  
        }  
  
        // --- KELOLA PRODUK (ADMIN: FOTO & VIDEO PENDEK) ---  
        function handleProductImageFile(e) {  
            const file = e.target.files && e.target.files[0];  
            if (!file) return;  
            const reader = new FileReader();  
            reader.onload = () => {  
                tempProductImageData = reader.result;  
                document.getElementById('prodImageUrl').value = '';  
                document.getElementById('prodImagePreview').src = tempProductImageData;  
            };  
            reader.readAsDataURL(file);  
        }  
  
        function handleProductImageUrlInput(val) {  
            tempProductImageData = val.trim();  
            document.getElementById('prodImagePreview').src = tempProductImageData || 'https://placehold.co/200x200/ecfdf5/047857?text=Foto';  
        }  
  
        function resetProductForm() {  
            document.getElementById('editProductId').value = '';  
            document.getElementById('productCrudForm').reset();  
            tempProductImageData = '';  
            tempProductVideoData = '';  
            document.getElementById('prodImageFile').value = '';  
            document.getElementById('prodVideoFile').value = '';  
            document.getElementById('prodImagePreview').src = 'https://placehold.co/200x200/ecfdf5/047857?text=Foto';  
            updateProductVideoPreview('', '');  
            document.getElementById('productFormTitle').textContent = 'Tambah Produk Baru';  
            document.getElementById('cancelEditProductBtn').classList.add('hidden');  
        }  
  
        function editProduct(prodId) {  
            if (!requireAdmin()) return;  
            const prod = getActiveStore().products.find(p => p.id === prodId);  
            if (!prod) return;  
  
            document.getElementById('editProductId').value = prod.id;  
            document.getElementById('prodName').value = prod.name;  
            document.getElementById('prodCategory').value = prod.category;  
            document.getElementById('prodUnit').value = prod.unit;  
            document.getElementById('prodPrice').value = prod.price;  
            document.getElementById('prodStock').value = prod.stock;  
            document.getElementById('prodDesc').value = prod.desc || '';  
  
            tempProductImageData = prod.image || '';  
            document.getElementById('prodImagePreview').src = tempProductImageData || 'https://placehold.co/200x200/ecfdf5/047857?text=Foto';  
            document.getElementById('prodImageUrl').value = tempProductImageData.startsWith('http') ? tempProductImageData : '';  
  
            tempProductVideoData = prod.video || '';  
            document.getElementById('prodVideoUrl').value = tempProductVideoData.startsWith('http') ? tempProductVideoData : '';  
            updateProductVideoPreview(tempProductVideoData, tempProductVideoData ? (tempProductVideoData.startsWith('data:') ? 'Video tersimpan' : 'URL Video') : '');  
  
            document.getElementById('productFormTitle').textContent = `Edit Produk: ${prod.name}`;  
            document.getElementById('cancelEditProductBtn').classList.remove('hidden');  
            switchAdminTab('products');  
            window.scrollTo({ top: 0, behavior: 'smooth' });  
        }  
  
        function handleProductSubmit(e) {  
            e.preventDefault();  
            if (!requireAdmin()) return;  
  
            const store = getActiveStore();  
            const editId = document.getElementById('editProductId').value.trim();  
            const name = document.getElementById('prodName').value.trim();  
            const category = document.getElementById('prodCategory').value;  
            const unit = document.getElementById('prodUnit').value.trim();  
            const price = Number(document.getElementById('prodPrice').value);  
            const stock = Number(document.getElementById('prodStock').value);  
            const desc = document.getElementById('prodDesc').value.trim();  
  
            const urlInput = document.getElementById('prodImageUrl').value.trim();  
            const finalImage = tempProductImageData || urlInput || 'https://placehold.co/600x600/ecfdf5/047857?text=Produk+Segar';  
  
            const videoUrlInput = document.getElementById('prodVideoUrl').value.trim();  
            const finalVideo = tempProductVideoData || videoUrlInput || '';  
  
            if (editId) {  
                const idx = store.products.findIndex(p => p.id === editId);  
                if (idx !== -1) {  
                    store.products[idx] = {  
                        ...store.products[idx],  
                        name,  
                        category,  
                        unit,  
                        price,  
                        stock,  
                        desc,  
                        image: finalImage,  
                        video: finalVideo  
                    };  
                    showToast(`Produk "${name}" diperbarui.`);  
                }  
            } else {  
                store.products.unshift({  
                    id: 'prod_' + Date.now(),  
                    name,  
                    category,  
                    unit,  
                    price,  
                    stock,  
                    desc,  
                    image: finalImage,  
                    video: finalVideo  
                });  
                showToast(`Produk "${name}" ditambahkan ke etalase.`);  
            }  
  
            saveStores(stores);  
            resetProductForm();  
            renderAdminProductTable();  
            document.getElementById('adminProductCount').textContent = store.products.length;  
        }  
  
        function deleteProduct(prodId) {  
            if (!requireAdmin()) return;  
            const store = getActiveStore();  
            const target = store.products.find(p => p.id === prodId);  
            if (!target) return;  
  
            openConfirmModal(  
                'Hapus Produk',  
                `Apakah Anda yakin ingin menghapus produk "${target.name}" dari etalase?`,  
                () => {  
                    store.products = store.products.filter(p => p.id !== prodId);  
                    saveStores(stores);  
                    renderAdminProductTable();  
                    document.getElementById('adminProductCount').textContent = store.products.length;  
                    showToast(`Produk "${target.name}" dihapus.`);  
                }  
            );  
        }  
  
        function renderAdminProductTable() {  
            if (!requireAdmin()) return;  
            const store = getActiveStore();  
            const tbody = document.getElementById('adminProductTableBody');  
            const q = (document.getElementById('adminSearchInput')?.value || '').trim().toLowerCase();  
  
            const list = store.products.filter(p => !q || p.name.toLowerCase().includes(q) || p.category.toLowerCase().includes(q));  
            if (list.length === 0) {  
                tbody.innerHTML = `<tr><td colspan="5" class="py-8 text-center text-xs text-gray-400">Belum ada produk.</td></tr>`;  
                return;  
            }  
  
            tbody.innerHTML = list.map(p => {  
                const hasVideo = Boolean(p.video && p.video.trim());  
                return `  
                    <tr class="hover:bg-gray-50/70">  
                        <td class="py-3 px-4">  
                            <div class="flex items-center gap-3">  
                                <img src="${escapeHtml(p.image || 'https://placehold.co/120x120/ecfdf5/047857?text=Segar')}" alt="${escapeHtml(p.name)}"  
                                     class="w-11 h-11 rounded-xl object-cover bg-gray-100 flex-shrink-0">  
                                <div>  
                                    <p class="font-bold text-gray-900 text-xs sm:text-sm">${escapeHtml(p.name)}</p>  
                                    <div class="flex items-center gap-1.5 mt-0.5">  
                                        <span class="text-[11px] text-gray-400">${escapeHtml(p.unit)}</span>  
                                        ${hasVideo ? `<span class="inline-flex items-center gap-0.5 px-1.5 py-0.5 rounded bg-amber-50 text-amber-800 border border-amber-200 text-[10px] font-bold">▶ Video</span>` : ''}  
                                    </div>  
                                </div>  
                            </div>  
                        </td>  
                        <td class="py-3 px-4 text-xs font-semibold text-gray-600">${escapeHtml(p.category)}</td>  
                        <td class="py-3 px-4 text-xs font-extrabold text-segar-700">${formatRp(p.price)}</td>  
                        <td class="py-3 px-4 text-xs font-bold ${Number(p.stock) <= 0 ? 'text-rose-600' : 'text-gray-800'}">${Number(p.stock)}</td>  
                        <td class="py-3 px-4 text-right whitespace-nowrap">  
                            <button type="button" onclick="editProduct('${escapeHtml(p.id)}')" class="p-2 text-blue-600 hover:bg-blue-50 rounded-lg cursor-pointer" title="Edit">  
                                <i data-lucide="pencil" class="w-4 h-4"></i>  
                            </button>  
                            <button type="button" onclick="deleteProduct('${escapeHtml(p.id)}')" class="p-2 text-rose-600 hover:bg-rose-50 rounded-lg cursor-pointer" title="Hapus">  
                                <i data-lucide="trash-2" class="w-4 h-4"></i>  
                            </button>  
                        </td>  
                    </tr>  
                `;  
            }).join('');  
  
            lucide.createIcons();  
        }  
  
        // --- PENGATURAN TOKO & ONGKIR ---  
        function populateSettingsForm() {  
            const s = getActiveStore().settings;  
            tempLogoData = s.logoData || '';  
            document.getElementById('setStoreName').value = s.storeName || '';  
            document.getElementById('setStoreTagline').value = s.storeTagline || '';  
            document.getElementById('setLogoUrl').value = (!tempLogoData.startsWith('data:image/')) ? tempLogoData : '';  
            renderLogoInto(document.getElementById('settingsLogoPreview'), tempLogoData, 'w-8 h-8');  
  
            document.getElementById('setFreeShippingThreshold').value = s.freeShippingThreshold ?? 100000;  
            document.getElementById('setMinShippingFee').value = Math.max(5000, s.minShippingFee ?? 5000);  
            document.getElementById('setShippingPerKm').value = s.shippingPerKm ?? 1500;  
  
            document.getElementById('setPromoSubtitle').value = s.promoSubtitle || '';  
            document.getElementById('setHeroBtnText').value = s.heroBtnText || '';  
            document.getElementById('setHeroTitle').value = s.heroTitle || '';  
            document.getElementById('setHeroDesc').value = s.heroDesc || '';  
            document.getElementById('setWhatsappNumber').value = s.whatsappNumber || '';  
            document.getElementById('setStoreAddress').value = s.storeAddress || '';  
            document.getElementById('setFooterDesc').value = s.footerDesc || '';  
            lucide.createIcons();  
        }  
  
        function handleLogoFileUpload(e) {  
            const file = e.target.files && e.target.files[0];  
            if (!file) return;  
            const reader = new FileReader();  
            reader.onload = () => {  
                tempLogoData = reader.result;  
                document.getElementById('setLogoUrl').value = '';  
                renderLogoInto(document.getElementById('settingsLogoPreview'), tempLogoData, 'w-8 h-8');  
                lucide.createIcons();  
            };  
            reader.readAsDataURL(file);  
        }  
  
        function handleLogoUrlInput(val) {  
            tempLogoData = val.trim();  
            renderLogoInto(document.getElementById('settingsLogoPreview'), tempLogoData, 'w-8 h-8');  
            lucide.createIcons();  
        }  
  
        function clearCustomLogo() {  
            tempLogoData = '';  
            document.getElementById('setLogoUrl').value = '';  
            document.getElementById('setLogoFile').value = '';  
            renderLogoInto(document.getElementById('settingsLogoPreview'), '', 'w-8 h-8');  
            lucide.createIcons();  
        }  
  
        function handleSettingsSave(e) {  
            e.preventDefault();  
            if (!requireAdmin()) return;  
  
            const store = getActiveStore();  
            const urlOrEmoji = document.getElementById('setLogoUrl').value.trim();  
            const finalLogo = tempLogoData || urlOrEmoji || '';  
            const threshold = Math.max(0, Number(document.getElementById('setFreeShippingThreshold').value || 100000));  
            const minFee = Math.max(5000, Number(document.getElementById('setMinShippingFee').value || 5000));  
            const perKm = Math.max(0, Number(document.getElementById('setShippingPerKm').value || 1500));  
  
            store.settings = {  
                ...store.settings,  
                storeName: document.getElementById('setStoreName').value.trim(),  
                storeTagline: document.getElementById('setStoreTagline').value.trim(),  
                logoData: finalLogo,  
                freeShippingThreshold: threshold,  
                minShippingFee: minFee,  
                shippingPerKm: perKm,  
                promoSubtitle: document.getElementById('setPromoSubtitle').value.trim(),  
                heroBtnText: document.getElementById('setHeroBtnText').value.trim(),  
                heroTitle: document.getElementById('setHeroTitle').value.trim(),  
                heroDesc: document.getElementById('setHeroDesc').value.trim(),  
                whatsappNumber: document.getElementById('setWhatsappNumber').value.trim(),  
                storeAddress: document.getElementById('setStoreAddress').value.trim(),  
                footerDesc: document.getElementById('setFooterDesc').value.trim()  
            };  
  
            saveStores(stores);  
            applyStoreBranding();  
            updateCartSummaryUI();  
            document.getElementById('adminActiveStoreLabel').textContent = store.settings.storeName;  
            showToast('Pengaturan toko & aturan ongkir berhasil disimpan.');  
        }  
  
        // --- BUAT & KELOLA TOKO BARU (KHUSUS ADMIN) ---  
        function openCreateStoreModal() {  
            if (!requireAdmin()) return;  
            document.getElementById('createStoreForm').reset();  
            const modal = document.getElementById('createStoreModal');  
            modal.classList.remove('hidden');  
            modal.classList.add('flex');  
        }  
  
        function closeCreateStoreModal() {  
            const modal = document.getElementById('createStoreModal');  
            modal.classList.add('hidden');  
            modal.classList.remove('flex');  
        }  
  
        function handleCreateStoreSubmit(e) {  
            e.preventDefault();  
            if (!requireAdmin()) return;  
  
            const name = document.getElementById('newStoreName').value.trim();  
            if (!name) return;  
  
            const tagline = document.getElementById('newStoreTagline').value.trim() || 'Fresh Market';  
            const wa = document.getElementById('newStoreWa').value.trim() || '6281234567890';  
            const addr = document.getElementById('newStoreAddress').value.trim() || 'Jl. Raya Baru No. 1';  
  
            const newStoreId = 'store_' + Date.now();  
            const newStore = createDefaultStore(newStoreId, name, false, {  
                storeTagline: tagline,  
                whatsappNumber: wa,  
                storeAddress: addr,  
                heroTitle: `Belanja Segar di ${name}`,  
                footerDesc: `${name} - ${tagline}.`  
            });  
            newStore.canCreateStore = false;  
  
            stores.push(newStore);  
            saveStores(stores);  
  
            activeStoreId = newStoreId;  
            localStorage.setItem(STORAGE_KEYS.ACTIVE_STORE, activeStoreId);  
            cart = [];  
            updateCartBadge();  
  
            closeCreateStoreModal();  
            applyStoreBranding();  
            renderAdminDashboard();  
            showToast(`Toko "${name}" berhasil dibuat & diaktifkan (tanpa menu create toko di toko baru).`);  
        }  
  
        function switchActiveStore(storeId) {  
            if (!requireAdmin()) return;  
            if (!stores.some(s => s.id === storeId)) return;  
            activeStoreId = storeId;  
            localStorage.setItem(STORAGE_KEYS.ACTIVE_STORE, activeStoreId);  
            cart = [];  
            updateCartBadge();  
            applyStoreBranding();  
            renderAdminDashboard();  
            showToast(`Toko aktif diganti ke "${getActiveStore().settings.storeName}".`);  
        }  
  
        function renderAdminStoresTab() {  
            if (!requireAdmin()) return;  
            const grid = document.getElementById('adminStoresListGrid');  
            document.getElementById('adminStoreCount').textContent = stores.length;  
  
            grid.innerHTML = stores.map(st => {  
                const isCurrent = st.id === activeStoreId;  
                return `  
                    <div class="bg-white rounded-2xl border ${isCurrent ? 'border-segar-500 ring-2 ring-segar-100' : 'border-gray-200'} p-5 flex flex-col justify-between gap-4">  
                        <div class="space-y-1.5">  
                            <div class="flex items-center justify-between gap-2">  
                                <span class="text-[11px] font-bold px-2.5 py-0.5 rounded-full ${st.canCreateStore ? 'bg-segar-50 text-segar-700 border border-segar-200' : 'bg-gray-100 text-gray-600'}">  
                                    ${st.canCreateStore ? 'Toko Utama (Ada Menu Create Toko)' : 'Toko Cabang/Baru (Tanpa Create Toko)'}  
                                </span>  
                                ${isCurrent ? `<span class="text-[11px] font-extrabold text-segar-700">● Aktif</span>` : ''}  
                            </div>  
                            <h4 class="font-heading font-bold text-base text-gray-900">${escapeHtml(st.settings.storeName)}</h4>  
                            <p class="text-xs text-gray-500">${escapeHtml(st.settings.storeAddress || '-')}</p>  
                            <p class="text-[11px] text-gray-400">Produk: ${st.products.length} • Pesanan: ${st.orders.length}</p>  
                        </div>  
  
                        <div>  
                            ${isCurrent  
                                ? `<button type="button" disabled class="w-full py-2 px-3 rounded-xl bg-segar-50 text-segar-700 text-xs font-bold cursor-default">Sedang Digunakan</button>`  
                                : `<button type="button" onclick="switchActiveStore('${escapeHtml(st.id)}')" class="w-full py-2 px-3 rounded-xl bg-gray-900 hover:bg-gray-800 text-white text-xs font-bold cursor-pointer">Aktifkan Toko Ini</button>`  
                            }  
                        </div>  
                    </div>  
                `;  
            }).join('');  
        }  
  
        // --- KEAMANAN ADMIN & RESET ---  
        function populateSecurityForm() {  
            document.getElementById('secNewUsername').value = adminCreds.username;  
            document.getElementById('secOldPassword').value = '';  
            document.getElementById('secNewPassword').value = '';  
            document.getElementById('secConfirmPassword').value = '';  
            document.getElementById('securityFeedbackBox').classList.add('hidden');  
        }  
  
        function togglePasswordVisibility(inputId, btnEl) {  
            const inp = document.getElementById(inputId);  
            if (!inp) return;  
            inp.type = inp.type === 'password' ? 'text' : 'password';  
            btnEl.innerHTML = `<i data-lucide="${inp.type === 'password' ? 'eye' : 'eye-off'}" class="w-4 h-4"></i>`;  
            lucide.createIcons();  
        }  
  
        function showSecurityFeedback(msg, isError = false) {  
            const box = document.getElementById('securityFeedbackBox');  
            box.textContent = msg;  
            box.className = isError  
                ? 'p-3.5 rounded-2xl text-xs font-semibold border bg-rose-50 text-rose-700 border-rose-200'  
                : 'p-3.5 rounded-2xl text-xs font-semibold border bg-emerald-50 text-emerald-700 border-emerald-200';  
            box.classList.remove('hidden');  
        }  
  
        function handleAdminCredentialsSave(e) {  
            e.preventDefault();  
            if (!requireAdmin()) return;  
  
            const newUser = document.getElementById('secNewUsername').value.trim();  
            const oldPass = document.getElementById('secOldPassword').value;  
            const newPass = document.getElementById('secNewPassword').value;  
            const confirmPass = document.getElementById('secConfirmPassword').value;  
  
            if (!newUser) {  
                showSecurityFeedback('Username tidak boleh kosong.', true);  
                return;  
            }  
            if (oldPass !== adminCreds.password) {  
                showSecurityFeedback('Password lama tidak sesuai.', true);  
                return;  
            }  
            if (newPass) {  
                if (newPass.length < 3) {  
                    showSecurityFeedback('Password baru minimal 3 karakter.', true);  
                    return;  
                }  
                if (newPass !== confirmPass) {  
                    showSecurityFeedback('Konfirmasi password baru tidak cocok.', true);  
                    return;  
                }  
            }  
  
            adminCreds = {  
                username: newUser,  
                password: newPass ? newPass : adminCreds.password  
            };  
            saveAdminCreds(adminCreds);  
            document.getElementById('adminActiveUserLabel').textContent = adminCreds.username;  
            document.getElementById('secOldPassword').value = '';  
            document.getElementById('secNewPassword').value = '';  
            document.getElementById('secConfirmPassword').value = '';  
            showSecurityFeedback('Username dan password admin berhasil diperbarui.');  
        }  
  
        function openResetCredentialsModal() {  
            if (!requireAdmin()) return;  
            openConfirmModal(  
                'Reset Kredensial Admin',  
                'Kembalikan username menjadi "admin" dan password menjadi "123"?',  
                () => {  
                    adminCreds = { username: 'admin', password: '123' };  
                    saveAdminCreds(adminCreds);  
                    populateSecurityForm();  
                    document.getElementById('adminActiveUserLabel').textContent = adminCreds.username;  
                    showToast('Kredensial admin dikembalikan ke bawaan.');  
                }  
            );  
        }  
  
        function openResetConfirmModal() {  
            if (!requireAdmin()) return;  
            const store = getActiveStore();  
            openConfirmModal(  
                'Reset Data Toko Aktif',  
                `Kembalikan produk, pesanan, dan pengaturan toko "${store.settings.storeName}" ke kondisi awal?`,  
                () => {  
                    const idx = stores.findIndex(s => s.id === store.id);  
                    if (idx !== -1) {  
                        stores[idx] = createDefaultStore(store.id, store.settings.storeName, store.isRootStore);  
                        saveStores(stores);  
                        applyStoreBranding();  
                        renderAdminDashboard();  
                        showToast('Data toko aktif telah direset.');  
                    }  
                }  
            );  
        }  
  
        function openConfirmModal(title, message, onConfirm) {  
            pendingConfirmCallback = onConfirm;  
            document.getElementById('confirmModalTitle').textContent = title;  
            document.getElementById('confirmModalMessage').textContent = message;  
            const modal = document.getElementById('confirmActionModal');  
            modal.classList.remove('hidden');  
            modal.classList.add('flex');  
        }  
  
        function closeConfirmModal() {  
            pendingConfirmCallback = null;  
            const modal = document.getElementById('confirmActionModal');  
            modal.classList.add('hidden');  
            modal.classList.remove('flex');  
        }  
  
        document.getElementById('confirmModalExecuteBtn').addEventListener('click', () => {  
            const cb = pendingConfirmCallback;  
            closeConfirmModal();  
            if (typeof cb === 'function') cb();  
        });  
  
        // --- INISIALISASI ---  
        applyStoreBranding();  
        renderHeaderControls();  
        renderStorefront();  
        renderCustomerOrders();  
        updateCartBadge();  
        updateCartSummaryUI();  
        lucide.createIcons();  
    </script>  
</body>  
</html>  
