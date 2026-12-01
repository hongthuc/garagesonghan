<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Garage Ôtô Sông Hàn | Sửa Chữa, Bảo Dưỡng & Cứu Hộ Ô Tô 24/7 Hội An - Đà Nẵng</title>
    <meta name="description" content="Garage Ôtô Sông Hàn - 579 Nguyễn Tất Thành, Hội An, Đà Nẵng. Chuyên bảo dưỡng định kỳ, sửa chữa động cơ, hộp số, gầm lái phanh, điện lạnh ô tô và cứu hộ 24/7. Hotline: 0707.401.555">
    <meta name="keywords" content="Garage Ôtô Sông Hàn, garagesonghan.com, sửa chữa ô tô Hội An, cứu hộ ô tô 24/7 Đà Nẵng, bảo dưỡng ô tô định kỳ">

    <!-- Ảnh Thumbnail (Open Graph / Zalo / Facebook) lấy từ Logo trang web -->
    <meta property="og:type" content="website">
    <meta property="og:site_name" content="Garage Ôtô Sông Hàn">
    <meta property="og:url" content="https://garagesonghan.com/">
    <meta property="og:title" content="Garage Ôtô Sông Hàn | Sửa Chữa & Cứu Hộ Ô Tô 24/7 Hội An - Đà Nẵng">
    <meta property="og:description" content="Địa chỉ: 579 Nguyễn Tất Thành, Hội An, Đà Nẵng. Hotline cứu hộ 24/7: 0707.401.555. Bảo dưỡng định kỳ, sửa chữa máy - gầm - điện lạnh chuyên sâu.">
    <meta property="og:image" content="https://lh3.googleusercontent.com/d/1zuezzUfkC69vh97GfRK8n14EGFX9eHD1=w1200">
    <meta property="og:image:alt" content="Logo Garage Ôtô Sông Hàn">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:title" content="Garage Ôtô Sông Hàn - garagesonghan.com">
    <meta name="twitter:description" content="Sửa chữa, bảo dưỡng ô tô chuyên nghiệp và cứu hộ 24/7 tại Hội An - Đà Nẵng. Hotline: 0707.401.555">
    <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/1zuezzUfkC69vh97GfRK8n14EGFX9eHD1=w1200">
    <link rel="icon" type="image/png" href="https://lh3.googleusercontent.com/d/1zuezzUfkC69vh97GfRK8n14EGFX9eHD1=w256">

    <!-- Font chữ Inter chuẩn giao diện hiện đại -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">

    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'system-ui', '-apple-system', 'sans-serif'],
                    },
                    colors: {
                        /* Bảng màu đồng bộ theo nhận diện Garage Ôtô Sông Hàn (Xanh Navy Sông Hàn & Đỏ Kỹ Thuật) */
                        brand: {
                            navy: '#0B3568',
                            dark: '#072245',
                            blue: '#15549A',
                            red: '#D62828',
                            redDark: '#B01E1E',
                            light: '#F4F7FB',
                            border: '#E2E8F0'
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* Cấu hình chung: chống tràn viền ngang và lệch trang trên mọi thiết bị */
        *, *::before, *::after {
            box-sizing: border-box;
        }

        html {
            scroll-behavior: smooth;
            overflow-x: hidden;
            width: 100%;
        }

        body {
            font-family: 'Inter', sans-serif;
            overflow-x: hidden;
            width: 100%;
            margin: 0;
            padding: 0;
            color: #1E293B;
            background-color: #FFFFFF;
            -webkit-font-smoothing: antialiased;
        }

        /* Khung chuẩn Flatsome: 95% chiều ngang màn hình máy tính, 100% gọn gàng trên điện thoại */
        .flatsome-container {
            width: 100%;
            max-width: 100%;
            margin-left: auto;
            margin-right: auto;
            padding-left: 12px;
            padding-right: 12px;
        }

        @media (min-width: 1024px) {
            .flatsome-container {
                width: 95%;
                max-width: 95%;
                padding-left: 0;
                padding-right: 0;
            }
        }

        /* ==============================================================
           BANNER SLIDER CHUẨN KÍCH THƯỚC:
           - Điện thoại (< 768px): tỷ lệ chuẩn 300 x 250 px
           - Máy tính (>= 768px): tỷ lệ chuẩn 1920 x 600 px
           Đảm bảo toàn bộ ảnh và chữ nằm gọn trong khung, cách xa viền.
           ============================================================== */
        .hero-slider-wrapper {
            position: relative;
            width: 100%;
            overflow: hidden;
            background-color: #072245;
        }

        .hero-slide-box {
            position: relative;
            width: 100%;
            /* Tỷ lệ 300 x 250 trên điện thoại */
            aspect-ratio: 300 / 250;
            min-height: 250px;
            max-height: 310px;
            overflow: hidden;
        }

        @media (min-width: 768px) {
            .hero-slide-box {
                /* Tỷ lệ 1920 x 600 trên máy tính */
                aspect-ratio: 1920 / 600;
                min-height: 320px;
                max-height: 600px;
            }
        }

        .hero-slides-track {
            display: flex;
            width: 100%;
            height: 100%;
            transition: transform 0.65s cubic-bezier(0.25, 0.8, 0.25, 1);
        }

        .hero-slide {
            flex: 0 0 100%;
            width: 100%;
            height: 100%;
            position: relative;
            overflow: hidden;
        }

        .hero-slide img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            object-position: center;
            display: block;
        }

        /* Menu dropdown Flatsome mượt mà */
        .nav-dropdown-parent:hover .nav-dropdown-menu {
            opacity: 1;
            visibility: visible;
            transform: translateY(0);
        }

        .nav-dropdown-menu {
            opacity: 0;
            visibility: hidden;
            transform: translateY(6px);
            transition: all 0.2s ease;
        }

        /* Hiệu ứng nhịp nhẹ cho nút Hotline nổi */
        @keyframes softPulse {
            0% { box-shadow: 0 0 0 0 rgba(214, 40, 40, 0.55); }
            70% { box-shadow: 0 0 0 10px rgba(214, 40, 40, 0); }
            100% { box-shadow: 0 0 0 0 rgba(214, 40, 40, 0); }
        }
        .pulse-hotline {
            animation: softPulse 2s infinite;
        }

        /* Ẩn thanh cuộn cho danh mục lướt ngang trên mobile */
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }

        /* Đảm bảo ảnh và iframe không bao giờ tràn viền */
        img, iframe {
            max-width: 100%;
        }
    </style>
</head>
<body class="bg-white text-slate-800">

    <!-- =========================================================================
         [UX BUILDER SECTION]: HEADER (Hàng trên: Logo gọn + Ô tìm kiếm | Hàng dưới: Danh mục 1 hàng)
         Lưu ý: Không đặt nút Gọi ngay trên Header để tránh tràn viền trên mọi màn hình
         ========================================================================= -->
    <header class="sticky top-0 z-40 bg-white border-b border-slate-200 shadow-sm w-full">
        <!-- Hàng 1: Logo gọn nhỏ + Thanh tìm kiếm + Nút Menu Mobile -->
        <div class="flatsome-container py-2.5 lg:py-3">
            <div class="flex items-center justify-between gap-2 sm:gap-4">
                <!-- Logo Garage Ôtô Sông Hàn (Chỉnh gọn nhỏ lại) -->
                <a href="#trang-chu" class="flex items-center gap-2 shrink-0 group" aria-label="Garage Ôtô Sông Hàn">
                    <img
                        src="https://lh3.googleusercontent.com/d/1zuezzUfkC69vh97GfRK8n14EGFX9eHD1=w500"
                        data-drive-id="1zuezzUfkC69vh97GfRK8n14EGFX9eHD1"
                        alt="Logo Garage Ôtô Sông Hàn"
                        class="h-10 sm:h-11 lg:h-12 w-auto max-w-[130px] sm:max-w-[165px] object-contain rounded"
                        onerror="handleImageError(this, 'Garage+Song+Han')"
                    >
                    <div class="hidden sm:flex flex-col leading-tight">
                        <span class="text-sm lg:text-base font-extrabold text-brand-navy tracking-tight uppercase">Garage Ôtô Sông Hàn</span>
                        <span class="text-[11px] text-slate-500 font-medium">garagesonghan.com</span>
                    </div>
                </a>

                <!-- Ô tìm kiếm ở hàng trên -->
                <div class="flex-1 max-w-xl relative">
                    <form id="headerSearchForm" class="flex items-center w-full" onsubmit="handleSiteSearch(event)">
                        <input
                            type="text"
                            id="siteSearchInput"
                            placeholder="Tìm dịch vụ sửa chữa, bảo dưỡng, cứu hộ..."
                            class="w-full h-9 sm:h-10 pl-3 pr-2 text-xs sm:text-sm bg-slate-50 border border-slate-300 border-r-0 rounded-l-lg focus:outline-none focus:border-brand-navy focus:bg-white transition-colors"
                            autocomplete="off"
                        >
                        <button
                            type="submit"
                            aria-label="Tìm kiếm"
                            class="h-9 sm:h-10 px-3 sm:px-4 bg-brand-navy hover:bg-brand-dark text-white rounded-r-lg flex items-center justify-center gap-1.5 text-xs sm:text-sm font-semibold transition-colors shrink-0"
                        >
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35M17 11a6 6 0 11-12 0 6 6 0 0112 0z"/>
                            </svg>
                            <span class="hidden sm:inline">Tìm kiếm</span>
                        </button>
                    </form>
                    <!-- Kết quả tìm kiếm nhanh -->
                    <div id="searchResultsBox" class="hidden absolute left-0 right-0 top-full mt-1 bg-white border border-slate-200 rounded-lg shadow-xl z-50 max-h-72 overflow-y-auto"></div>
                </div>

                <!-- Nút mở danh mục trên điện thoại -->
                <button
                    type="button"
                    id="mobileMenuToggle"
                    onclick="toggleMobileMenu()"
                    aria-label="Mở danh mục"
                    class="lg:hidden p-2 rounded-lg border border-slate-200 text-brand-navy hover:bg-slate-100 shrink-0"
                >
                    <svg id="menuIconOpen" class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16"/>
                    </svg>
                    <svg id="menuIconClose" class="w-6 h-6 hidden" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/>
                    </svg>
                </button>
            </div>
        </div>

        <!-- Hàng 2 (Máy tính): Thanh Danh Mục 1 hàng chữ nhỏ gọn, viết liền không xuống dòng -->
        <nav class="hidden lg:block bg-brand-navy text-white w-full border-t border-brand-blue/40" aria-label="Danh mục chính">
            <div class="flatsome-container">
                <ul class="flex items-center justify-center flex-nowrap gap-1 xl:gap-2 py-0 text-[13px] font-semibold">
                    <li class="shrink-0">
                        <a href="#trang-chu" class="block px-3 xl:px-4 py-2.5 whitespace-nowrap hover:bg-brand-red transition-colors rounded-sm">Trang chủ</a>
                    </li>
                    <li class="shrink-0">
                        <a href="#gioi-thieu" class="block px-3 xl:px-4 py-2.5 whitespace-nowrap hover:bg-brand-red transition-colors rounded-sm">Giới thiệu</a>
                    </li>
                    <!-- Dropdown Dịch vụ sửa chữa -->
                    <li class="relative shrink-0 nav-dropdown-parent">
                        <a href="#dich-vu" class="flex items-center gap-1 px-3 xl:px-4 py-2.5 whitespace-nowrap hover:bg-brand-red transition-colors rounded-sm">
                            <span>Dịch vụ sửa chữa</span>
                            <svg class="w-3.5 h-3.5 opacity-80" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/>
                            </svg>
                        </a>
                        <ul class="nav-dropdown-menu absolute left-0 top-full w-72 bg-white text-slate-800 shadow-xl rounded-b-lg border border-slate-200 py-1.5 z-50">
                            <li>
                                <a href="#dich-vu" onclick="focusServiceCard('bao-duong')" class="block px-4 py-2 text-[13px] font-medium hover:bg-brand-light hover:text-brand-navy transition-colors border-b border-slate-100">
                                    Bảo dưỡng định kỳ
                                </a>
                            </li>
                            <li>
                                <a href="#dich-vu" onclick="focusServiceCard('dong-co')" class="block px-4 py-2 text-[13px] font-medium hover:bg-brand-light hover:text-brand-navy transition-colors border-b border-slate-100">
                                    Sửa chữa Động cơ – Hộp số
                                </a>
                            </li>
                            <li>
                                <a href="#dich-vu" onclick="focusServiceCard('gam-lai-phanh')" class="block px-4 py-2 text-[13px] font-medium hover:bg-brand-light hover:text-brand-navy transition-colors border-b border-slate-100">
                                    Sửa chữa Hệ thống Gầm – Lái – Phanh
                                </a>
                            </li>
                            <li>
                                <a href="#dich-vu" onclick="focusServiceCard('dien-lanh')" class="block px-4 py-2 text-[13px] font-medium hover:bg-brand-light hover:text-brand-navy transition-colors border-b border-slate-100">
                                    Điện – Điện lạnh ô tô
                                </a>
                            </li>
                            <li>
                                <a href="#dich-vu" onclick="focusServiceCard('cuu-ho')" class="block px-4 py-2 text-[13px] font-medium hover:bg-brand-light hover:text-brand-red transition-colors">
                                    Cứu hộ ô tô 24/7
                                </a>
                            </li>
                        </ul>
                    </li>
                    <li class="shrink-0">
                        <a href="#bang-gia" class="block px-3 xl:px-4 py-2.5 whitespace-nowrap hover:bg-brand-red transition-colors rounded-sm">Bảng giá</a>
                    </li>
                    <li class="shrink-0">
                        <a href="#tin-tuc" class="block px-3 xl:px-4 py-2.5 whitespace-nowrap hover:bg-brand-red transition-colors rounded-sm">Tin tức</a>
                    </li>
                    <li class="shrink-0">
                        <a href="#hinh-anh-gara" class="block px-3 xl:px-4 py-2.5 whitespace-nowrap hover:bg-brand-red transition-colors rounded-sm">Hình ảnh gara</a>
                    </li>
                    <li class="shrink-0">
                        <a href="#bao-gia-form" class="block px-3 xl:px-4 py-2.5 whitespace-nowrap hover:bg-brand-red transition-colors rounded-sm">Đặt lịch &amp; Báo giá</a>
                    </li>
                    <li class="shrink-0">
                        <a href="#lien-he" class="block px-3 xl:px-4 py-2.5 whitespace-nowrap hover:bg-brand-red transition-colors rounded-sm">Liên hệ</a>
                    </li>
                </ul>
            </div>
        </nav>

        <!-- Thanh danh mục nhanh nhỏ gọn trên điện thoại (trượt ngang mượt, không tràn trang) -->
        <div class="lg:hidden bg-brand-navy text-white border-t border-brand-blue/40">
            <div class="flex items-center overflow-x-auto no-scrollbar px-2 py-2 gap-1.5 text-xs font-semibold">
                <a href="#trang-chu" class="shrink-0 px-2.5 py-1 rounded bg-white/10 whitespace-nowrap">Trang chủ</a>
                <a href="#gioi-thieu" class="shrink-0 px-2.5 py-1 rounded bg-white/10 whitespace-nowrap">Giới thiệu</a>
                <a href="#dich-vu" class="shrink-0 px-2.5 py-1 rounded bg-white/10 whitespace-nowrap">Dịch vụ sửa chữa</a>
                <a href="#bang-gia" class="shrink-0 px-2.5 py-1 rounded bg-white/10 whitespace-nowrap">Bảng giá</a>
                <a href="#tin-tuc" class="shrink-0 px-2.5 py-1 rounded bg-white/10 whitespace-nowrap">Tin tức</a>
                <a href="#lien-he" class="shrink-0 px-2.5 py-1 rounded bg-white/10 whitespace-nowrap">Liên hệ</a>
            </div>
        </div>

        <!-- Menu xổ xuống đầy đủ cho điện thoại -->
        <div id="mobileMenuDrawer" class="hidden lg:hidden bg-white border-t border-slate-200 shadow-lg">
            <div class="px-4 py-3 space-y-1 text-sm font-semibold text-slate-800">
                <a href="#trang-chu" onclick="closeMobileMenu()" class="block py-2.5 px-3 rounded-lg hover:bg-brand-light text-brand-navy">Trang chủ</a>
                <a href="#gioi-thieu" onclick="closeMobileMenu()" class="block py-2.5 px-3 rounded-lg hover:bg-brand-light">Giới thiệu</a>
                <!-- Mục con Dịch vụ sửa chữa -->
                <div>
                    <button type="button" onclick="toggleMobileSubmenu()" class="w-full flex items-center justify-between py-2.5 px-3 rounded-lg hover:bg-brand-light text-left">
                        <span>Dịch vụ sửa chữa</span>
                        <svg id="mobileSubIcon" class="w-4 h-4 transition-transform" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/>
                        </svg>
                    </button>
                    <div id="mobileSubmenu" class="pl-5 pr-2 pb-1 space-y-1 text-xs font-medium text-slate-600">
                        <a href="#dich-vu" onclick="focusServiceCard('bao-duong'); closeMobileMenu();" class="block py-2 px-3 rounded hover:bg-slate-100">• Bảo dưỡng định kỳ</a>
                        <a href="#dich-vu" onclick="focusServiceCard('dong-co'); closeMobileMenu();" class="block py-2 px-3 rounded hover:bg-slate-100">• Sửa chữa Động cơ – Hộp số</a>
                        <a href="#dich-vu" onclick="focusServiceCard('gam-lai-phanh'); closeMobileMenu();" class="block py-2 px-3 rounded hover:bg-slate-100">• Sửa chữa Hệ thống Gầm – Lái – Phanh</a>
                        <a href="#dich-vu" onclick="focusServiceCard('dien-lanh'); closeMobileMenu();" class="block py-2 px-3 rounded hover:bg-slate-100">• Điện – Điện lạnh ô tô</a>
                        <a href="#dich-vu" onclick="focusServiceCard('cuu-ho'); closeMobileMenu();" class="block py-2 px-3 rounded hover:bg-slate-100">• Cứu hộ ô tô 24/7</a>
                    </div>
                </div>
                <a href="#bang-gia" onclick="closeMobileMenu()" class="block py-2.5 px-3 rounded-lg hover:bg-brand-light">Bảng giá</a>
                <a href="#tin-tuc" onclick="closeMobileMenu()" class="block py-2.5 px-3 rounded-lg hover:bg-brand-light">Tin tức</a>
                <a href="#hinh-anh-gara" onclick="closeMobileMenu()" class="block py-2.5 px-3 rounded-lg hover:bg-brand-light">Hình ảnh thực tế tại gara</a>
                <a href="#bao-gia-form" onclick="closeMobileMenu()" class="block py-2.5 px-3 rounded-lg hover:bg-brand-light">Yêu cầu báo giá</a>
                <a href="#lien-he" onclick="closeMobileMenu()" class="block py-2.5 px-3 rounded-lg hover:bg-brand-light">Liên hệ &amp; Bản đồ</a>
            </div>
        </div>
    </header>

    <main id="trang-chu" class="w-full overflow-x-hidden">

        <!-- =========================================================================
             [UX BUILDER SECTION]: 2 BANNER TỰ TRƯỢT CHUYÊN NGHIỆP
             - Kích thước trên máy tính: tỉ lệ 1920 x 600 px
             - Kích thước trên điện thoại: tỉ lệ 300 x 250 px
             - Chữ và hình ảnh nằm trọn bên trong, cách xa viền ảnh, không bị thiếu chữ
             ========================================================================= -->
        <section aria-label="Banner nổi bật" class="w-full bg-brand-dark">
            <div class="flatsome-container !px-0 lg:!px-0 py-0 lg:py-3">
                <div class="hero-slider-wrapper lg:rounded-xl shadow-md" id="heroSlider">
                    <div class="hero-slide-box">
                        <div class="hero-slides-track" id="heroTrack">
                            <!-- BANNER 1: Garage Ôtô Sông Hàn -->
                            <div class="hero-slide">
                                <img
                                    src="https://lh3.googleusercontent.com/d/1GVI5KTbsJjr0-wGqoInVvuehckYvDN_c=w1920"
                                    data-drive-id="1GVI5KTbsJjr0-wGqoInVvuehckYvDN_c"
                                    alt="Garage Ôtô Sông Hàn - 579 Nguyễn Tất Thành, Hội An, Đà Nẵng"
                                    onerror="handleImageError(this, 'Garage+Oto+Song+Han')"
                                >
                                <!-- Lớp phủ nền tối đảm bảo chữ luôn nổi bật rõ nét -->
                                <div class="absolute inset-0 bg-gradient-to-r from-brand-dark/90 via-brand-navy/75 to-brand-dark/45"></div>
                                <!-- Vùng chứa chữ cách xa viền trên cả điện thoại và máy tính -->
                                <div class="absolute inset-0 flex items-center">
                                    <div class="w-full px-10 sm:px-14 md:px-20 lg:px-24 py-6">
                                        <div class="max-w-2xl space-y-2 sm:space-y-3 md:space-y-4">
                                            <p class="text-[11px] sm:text-xs md:text-sm font-semibold uppercase tracking-wider text-sky-200">
                                                579 Nguyễn Tất Thành, Hội An, Đà Nẵng
                                            </p>
                                            <h1 class="text-lg sm:text-2xl md:text-4xl lg:text-[42px] font-extrabold text-white leading-snug md:leading-tight">
                                                GARAGE ÔTÔ SÔNG HÀN
                                            </h1>
                                            <p class="text-xs sm:text-sm md:text-base lg:text-lg text-slate-100 leading-relaxed max-w-xl">
                                                Bảo dưỡng định kỳ, sửa chữa máy – gầm – điện lạnh chuyên sâu. Phụ tùng chính hãng, báo giá minh bạch.
                                            </p>
                                            <div class="pt-1 sm:pt-2 flex flex-wrap items-center gap-2 sm:gap-3">
                                                <a href="#bao-gia-form" class="inline-flex items-center justify-center px-3.5 py-2 sm:px-5 sm:py-2.5 rounded-lg bg-brand-red hover:bg-brand-redDark text-white text-xs sm:text-sm font-bold transition-colors shadow">
                                                    Đặt lịch &amp; Báo giá
                                                </a>
                                                <a href="#dich-vu" class="inline-flex items-center justify-center px-3.5 py-2 sm:px-5 sm:py-2.5 rounded-lg bg-white/15 hover:bg-white/25 text-white border border-white/40 text-xs sm:text-sm font-semibold transition-colors">
                                                    Xem dịch vụ
                                                </a>
                                            </div>
                                        </div>
                                    </div>
                                </div>
                            </div>

                            <!-- BANNER 2: Cứu hộ ô tô 24/7 -->
                            <div class="hero-slide">
                                <img
                                    src="https://lh3.googleusercontent.com/d/1l8_Trlzl6Y02yqYKv9tCcwYt0gHNJ514=w1920"
                                    data-drive-id="1l8_Trlzl6Y02yqYKv9tCcwYt0gHNJ514"
                                    alt="Cứu hộ ô tô 24/7 Garage Ôtô Sông Hàn"
                                    onerror="handleImageError(this, 'Cuu+Ho+Oto+24+7')"
                                >
                                <div class="absolute inset-0 bg-gradient-to-r from-brand-dark/90 via-brand-navy/80 to-brand-dark/45"></div>
                                <div class="absolute inset-0 flex items-center">
                                    <div class="w-full px-10 sm:px-14 md:px-20 lg:px-24 py-6">
                                        <div class="max-w-2xl space-y-2 sm:space-y-3 md:space-y-4">
                                            <p class="text-[11px] sm:text-xs md:text-sm font-semibold uppercase tracking-wider text-amber-300">
                                                Hỗ trợ khẩn cấp tại Hội An &amp; Đà Nẵng
                                            </p>
                                            <h2 class="text-lg sm:text-2xl md:text-4xl lg:text-[42px] font-extrabold text-white leading-snug md:leading-tight">
                                                CỨU HỘ Ô TÔ 24/7 NHANH CHÓNG
                                            </h2>
                                            <p class="text-xs sm:text-sm md:text-base lg:text-lg text-slate-100 leading-relaxed max-w-xl">
                                                Kích bình ắc quy, thay lốp dự phòng, cẩu kéo xe gặp sự cố về xưởng an toàn. Hotline trực 24/24: 0707.401.555.
                                            </p>
                                            <div class="pt-1 sm:pt-2 flex flex-wrap items-center gap-2 sm:gap-3">
                                                <a href="tel:0707401555" class="inline-flex items-center justify-center px-3.5 py-2 sm:px-5 sm:py-2.5 rounded-lg bg-brand-red hover:bg-brand-redDark text-white text-xs sm:text-sm font-bold transition-colors shadow">
                                                    Gọi cứu hộ: 0707.401.555
                                                </a>
                                                <a href="#bang-gia" class="inline-flex items-center justify-center px-3.5 py-2 sm:px-5 sm:py-2.5 rounded-lg bg-white/15 hover:bg-white/25 text-white border border-white/40 text-xs sm:text-sm font-semibold transition-colors">
                                                    Xem bảng giá
                                                </a>
                                            </div>
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Nút chuyển trái / phải gọn gàng sát mép ngoài vùng chữ -->
                    <button
                        type="button"
                        onclick="moveBanner(-1)"
                        aria-label="Banner trước"
                        class="absolute left-1.5 sm:left-3 top-1/2 -translate-y-1/2 w-7 h-7 sm:w-10 sm:h-10 rounded-full bg-black/35 hover:bg-brand-navy text-white flex items-center justify-center transition-colors z-10"
                    >
                        <svg class="w-4 h-4 sm:w-5 sm:h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7"/>
                        </svg>
                    </button>
                    <button
                        type="button"
                        onclick="moveBanner(1)"
                        aria-label="Banner tiếp theo"
                        class="absolute right-1.5 sm:right-3 top-1/2 -translate-y-1/2 w-7 h-7 sm:w-10 sm:h-10 rounded-full bg-black/35 hover:bg-brand-navy text-white flex items-center justify-center transition-colors z-10"
                    >
                        <svg class="w-4 h-4 sm:w-5 sm:h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7"/>
                        </svg>
                    </button>

                    <!-- Dấu chấm chỉ báo slide -->
                    <div class="absolute bottom-2.5 sm:bottom-4 left-1/2 -translate-x-1/2 flex items-center gap-2 z-10">
                        <button type="button" onclick="goToBanner(0)" id="bannerDot0" aria-label="Slide 1" class="w-6 h-2 rounded-full bg-brand-red transition-all"></button>
                        <button type="button" onclick="goToBanner(1)" id="bannerDot1" aria-label="Slide 2" class="w-2.5 h-2 rounded-full bg-white/60 hover:bg-white transition-all"></button>
                    </div>
                </div>
            </div>
        </section>

        <!-- =========================================================================
             [UX BUILDER SECTION]: 4 CAM KẾT CHẤT LƯỢNG (ICON BOX 4 CỘT KIỂU OTOBAOKHOA)
             ========================================================================= -->
        <section class="py-6 sm:py-8 bg-brand-light border-b border-slate-200">
            <div class="flatsome-container">
                <div class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-5">
                    <div class="bg-white p-3.5 sm:p-5 rounded-xl border border-slate-200 flex flex-col sm:flex-row items-start sm:items-center gap-3 shadow-sm">
                        <div class="w-10 h-10 rounded-lg bg-brand-navy/10 text-brand-navy flex items-center justify-center shrink-0">
                            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"/>
                            </svg>
                        </div>
                        <div>
                            <h3 class="text-xs sm:text-sm font-bold text-brand-navy">Cứu hộ 24/7</h3>
                            <p class="text-[11px] sm:text-xs text-slate-600 mt-0.5">Hotline: 0707.401.555</p>
                        </div>
                    </div>

                    <div class="bg-white p-3.5 sm:p-5 rounded-xl border border-slate-200 flex flex-col sm:flex-row items-start sm:items-center gap-3 shadow-sm">
                        <div class="w-10 h-10 rounded-lg bg-brand-navy/10 text-brand-navy flex items-center justify-center shrink-0">
                            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z"/>
                            </svg>
                        </div>
                        <div>
                            <h3 class="text-xs sm:text-sm font-bold text-brand-navy">Bảo hành chu đáo</h3>
                            <p class="text-[11px] sm:text-xs text-slate-600 mt-0.5">Phụ tùng chuẩn chính hãng</p>
                        </div>
                    </div>

                    <div class="bg-white p-3.5 sm:p-5 rounded-xl border border-slate-200 flex flex-col sm:flex-row items-start sm:items-center gap-3 shadow-sm">
                        <div class="w-10 h-10 rounded-lg bg-brand-navy/10 text-brand-navy flex items-center justify-center shrink-0">
                            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z"/>
                                <path stroke-linecap="round" stroke-linejoin="round" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"/>
                            </svg>
                        </div>
                        <div>
                            <h3 class="text-xs sm:text-sm font-bold text-brand-navy">Kỹ thuật viên giỏi</h3>
                            <p class="text-[11px] sm:text-xs text-slate-600 mt-0.5">Kinh nghiệm sửa đa dòng xe</p>
                        </div>
                    </div>

                    <div class="bg-white p-3.5 sm:p-5 rounded-xl border border-slate-200 flex flex-col sm:flex-row items-start sm:items-center gap-3 shadow-sm">
                        <div class="w-10 h-10 rounded-lg bg-brand-navy/10 text-brand-navy flex items-center justify-center shrink-0">
                            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2m-6 9l2 2 4-4"/>
                            </svg>
                        </div>
                        <div>
                            <h3 class="text-xs sm:text-sm font-bold text-brand-navy">Minh bạch giá cả</h3>
                            <p class="text-[11px] sm:text-xs text-slate-600 mt-0.5">Báo giá rõ ràng trước khi làm</p>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- =========================================================================
             [UX BUILDER SECTION]: DỊCH VỤ SỬA CHỮA (2 CỘT TRÊN MOBILE, ĐẦY ĐỦ CHỮ)
             ========================================================================= -->
        <section id="dich-vu" class="py-10 sm:py-14 bg-white">
            <div class="flatsome-container">
                <div class="text-center max-w-2xl mx-auto mb-8">
                    <h2 class="text-xl sm:text-2xl lg:text-3xl font-extrabold text-brand-navy uppercase tracking-tight">
                        Dịch vụ sửa chữa &amp; Bảo dưỡng
                    </h2>
                    <div class="w-16 h-1 bg-brand-red mx-auto mt-2.5 rounded-full"></div>
                    <p class="text-xs sm:text-sm text-slate-600 mt-3">
                        Cung cấp giải pháp bảo dưỡng, sửa chữa máy – gầm – điện lạnh và cứu hộ ô tô toàn diện tại Hội An – Đà Nẵng.
                    </p>
                </div>

                <!-- Lưới 2 cột trên điện thoại, 3 cột tablet, 5 cột máy tính (tên dịch vụ không bị cắt hay tràn chữ) -->
                <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-5 gap-3 sm:gap-4 lg:gap-5">
                    <!-- Dịch vụ 1: Bảo dưỡng định kỳ -->
                    <article id="card-bao-duong" class="service-card bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition-all flex flex-col">
                        <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
                            <img
                                src="https://lh3.googleusercontent.com/d/1a3CRD0OD18IqYnifu1aszKoBytwDypd0=w800"
                                data-drive-id="1a3CRD0OD18IqYnifu1aszKoBytwDypd0"
                                alt="Bảo dưỡng định kỳ ô tô tại Garage Ôtô Sông Hàn"
                                class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
                                onerror="handleImageError(this, 'Bao+Duong+Dinh+Ky')"
                            >
                        </div>
                        <div class="p-3 sm:p-4 flex flex-col flex-1 justify-between">
                            <div>
                                <h3 class="text-[13px] sm:text-[15px] font-bold text-brand-navy leading-snug break-words">
                                    Bảo dưỡng định kỳ
                                </h3>
                                <p class="text-[11px] sm:text-xs text-slate-600 mt-1.5 leading-relaxed">
                                    Thay nhớt, lọc nhớt, lọc gió, bảo dưỡng theo cấp (5.000km, 10.000km, 40.000km...).
                                </p>
                            </div>
                            <div class="mt-3 pt-2.5 border-t border-slate-100 flex items-center justify-between gap-1">
                                <button type="button" onclick="openServiceModal('bao-duong')" class="text-[11px] sm:text-xs font-bold text-brand-navy hover:text-brand-red transition-colors">
                                    Xem chi tiết &rarr;
                                </button>
                                <button type="button" onclick="selectQuoteService('Bảo dưỡng định kỳ')" class="text-[11px] sm:text-xs font-semibold text-brand-red hover:underline">
                                    Báo giá
                                </button>
                            </div>
                        </div>
                    </article>

                    <!-- Dịch vụ 2: Sửa chữa Động cơ – Hộp số -->
                    <article id="card-dong-co" class="service-card bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition-all flex flex-col">
                        <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
                            <img
                                src="https://lh3.googleusercontent.com/d/1bwA_RtcsGJ0VgVWxRtSeAhQ0HHiUpQtX=w800"
                                data-drive-id="1bwA_RtcsGJ0VgVWxRtSeAhQ0HHiUpQtX"
                                alt="Sửa chữa Động cơ Hộp số ô tô"
                                class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
                                onerror="handleImageError(this, 'Dong+Co+Hop+So')"
                            >
                        </div>
                        <div class="p-3 sm:p-4 flex flex-col flex-1 justify-between">
                            <div>
                                <h3 class="text-[13px] sm:text-[15px] font-bold text-brand-navy leading-snug break-words">
                                    Sửa chữa Động cơ – Hộp số
                                </h3>
                                <p class="text-[11px] sm:text-xs text-slate-600 mt-1.5 leading-relaxed">
                                    Đại tu máy, sửa chữa hộp số tự động/số sàn, xử lý chảy nhớt, máy yếu, hao xăng.
                                </p>
                            </div>
                            <div class="mt-3 pt-2.5 border-t border-slate-100 flex items-center justify-between gap-1">
                                <button type="button" onclick="openServiceModal('dong-co')" class="text-[11px] sm:text-xs font-bold text-brand-navy hover:text-brand-red transition-colors">
                                    Xem chi tiết &rarr;
                                </button>
                                <button type="button" onclick="selectQuoteService('Sửa chữa Động cơ – Hộp số')" class="text-[11px] sm:text-xs font-semibold text-brand-red hover:underline">
                                    Báo giá
                                </button>
                            </div>
                        </div>
                    </article>

                    <!-- Dịch vụ 3: Sửa chữa Hệ thống Gầm – Lái – Phanh -->
                    <article id="card-gam-lai-phanh" class="service-card bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition-all flex flex-col">
                        <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
                            <img
                                src="https://lh3.googleusercontent.com/d/1AoLFE4393wmaqfoAvjz33WQyvPIuwKm0=w800"
                                data-drive-id="1AoLFE4393wmaqfoAvjz33WQyvPIuwKm0"
                                alt="Sửa chữa Hệ thống Gầm Lái Phanh ô tô"
                                class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
                                onerror="handleImageError(this, 'Gam+Lai+Phanh')"
                            >
                        </div>
                        <div class="p-3 sm:p-4 flex flex-col flex-1 justify-between">
                            <div>
                                <h3 class="text-[13px] sm:text-[15px] font-bold text-brand-navy leading-snug break-words">
                                    Sửa chữa Hệ thống Gầm – Lái – Phanh
                                </h3>
                                <p class="text-[11px] sm:text-xs text-slate-600 mt-1.5 leading-relaxed">
                                    Cân chỉnh thước lái, thay phuộc giảm xóc, bảo dưỡng hệ thống phanh (thắng), thay rô-tuyn.
                                </p>
                            </div>
                            <div class="mt-3 pt-2.5 border-t border-slate-100 flex items-center justify-between gap-1">
                                <button type="button" onclick="openServiceModal('gam-lai-phanh')" class="text-[11px] sm:text-xs font-bold text-brand-navy hover:text-brand-red transition-colors">
                                    Xem chi tiết &rarr;
                                </button>
                                <button type="button" onclick="selectQuoteService('Sửa chữa Hệ thống Gầm – Lái – Phanh')" class="text-[11px] sm:text-xs font-semibold text-brand-red hover:underline">
                                    Báo giá
                                </button>
                            </div>
                        </div>
                    </article>

                    <!-- Dịch vụ 4: Điện – Điện lạnh ô tô -->
                    <article id="card-dien-lanh" class="service-card bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition-all flex flex-col">
                        <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
                            <img
                                src="https://lh3.googleusercontent.com/d/1O0lIIKE-xsv0omoPKIpISNm6YtLoQOOQ=w800"
                                data-drive-id="1O0lIIKE-xsv0omoPKIpISNm6YtLoQOOQ"
                                alt="Điện và Điện lạnh ô tô"
                                class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
                                onerror="handleImageError(this, 'Dien+Dien+Lanh')"
                            >
                        </div>
                        <div class="p-3 sm:p-4 flex flex-col flex-1 justify-between">
                            <div>
                                <h3 class="text-[13px] sm:text-[15px] font-bold text-brand-navy leading-snug break-words">
                                    Điện – Điện lạnh ô tô
                                </h3>
                                <p class="text-[11px] sm:text-xs text-slate-600 mt-1.5 leading-relaxed">
                                    Sửa chữa hệ thống điều hòa (bơm gas, vệ sinh dàn lạnh), chẩn đoán lỗi bằng máy đọc lỗi chuyên dụng, sửa hệ thống khởi động/máy phát.
                                </p>
                            </div>
                            <div class="mt-3 pt-2.5 border-t border-slate-100 flex items-center justify-between gap-1">
                                <button type="button" onclick="openServiceModal('dien-lanh')" class="text-[11px] sm:text-xs font-bold text-brand-navy hover:text-brand-red transition-colors">
                                    Xem chi tiết &rarr;
                                </button>
                                <button type="button" onclick="selectQuoteService('Điện – Điện lạnh ô tô')" class="text-[11px] sm:text-xs font-semibold text-brand-red hover:underline">
                                    Báo giá
                                </button>
                            </div>
                        </div>
                    </article>

                    <!-- Dịch vụ 5: Cứu hộ ô tô 24/7 -->
                    <article id="card-cuu-ho" class="service-card col-span-2 md:col-span-1 bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition-all flex flex-col">
                        <div class="aspect-[16/9] md:aspect-[4/3] w-full overflow-hidden bg-slate-100">
                            <img
                                src="https://lh3.googleusercontent.com/d/1l8_Trlzl6Y02yqYKv9tCcwYt0gHNJ514=w800"
                                data-drive-id="1l8_Trlzl6Y02yqYKv9tCcwYt0gHNJ514"
                                alt="Cứu hộ ô tô 24/7 Garage Ôtô Sông Hàn"
                                class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
                                onerror="handleImageError(this, 'Cuu+Ho+24+7')"
                            >
                        </div>
                        <div class="p-3 sm:p-4 flex flex-col flex-1 justify-between">
                            <div>
                                <h3 class="text-[13px] sm:text-[15px] font-bold text-brand-navy leading-snug break-words">
                                    Cứu hộ ô tô 24/7
                                </h3>
                                <p class="text-[11px] sm:text-xs text-slate-600 mt-1.5 leading-relaxed">
                                    Kích bình ắc quy, thay lốp dự phòng, cẩu kéo xe gặp sự cố nhanh chóng mọi khung giờ.
                                </p>
                            </div>
                            <div class="mt-3 pt-2.5 border-t border-slate-100 flex items-center justify-between gap-1">
                                <button type="button" onclick="openServiceModal('cuu-ho')" class="text-[11px] sm:text-xs font-bold text-brand-navy hover:text-brand-red transition-colors">
                                    Xem chi tiết &rarr;
                                </button>
                                <button type="button" onclick="selectQuoteService('Cứu hộ ô tô 24/7')" class="text-[11px] sm:text-xs font-semibold text-brand-red hover:underline">
                                    Báo giá
                                </button>
                            </div>
                        </div>
                    </article>
                </div>
            </div>
        </section>

        <!-- =========================================================================
             [UX BUILDER SECTION]: GIỚI THIỆU GARAGE ÔTÔ SÔNG HÀN
             ========================================================================= -->
        <section id="gioi-thieu" class="py-10 sm:py-14 bg-brand-light border-y border-slate-200">
            <div class="flatsome-container">
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 lg:gap-10 items-center">
                    <!-- Ảnh thực tế mặt tiền Gara -->
                    <div class="lg:col-span-6">
                        <div class="rounded-xl overflow-hidden shadow-md border border-slate-200 bg-white">
                            <img
                                src="https://lh3.googleusercontent.com/d/1GVI5KTbsJjr0-wGqoInVvuehckYvDN_c=w1200"
                                data-drive-id="1GVI5KTbsJjr0-wGqoInVvuehckYvDN_c"
                                alt="Toàn cảnh xưởng dịch vụ Garage Ôtô Sông Hàn"
                                class="w-full h-auto aspect-[16/10] object-cover"
                                onerror="handleImageError(this, 'Garage+Oto+Song+Han')"
                            >
                        </div>
                    </div>

                    <!-- Nội dung giới thiệu -->
                    <div class="lg:col-span-6 space-y-4">
                        <div>
                            <p class="text-xs font-bold uppercase tracking-wider text-brand-red">Về Garage Ôtô Sông Hàn</p>
                            <h2 class="text-xl sm:text-2xl lg:text-3xl font-extrabold text-brand-navy mt-1 leading-snug">
                                Trung tâm sửa chữa, bảo dưỡng &amp; cứu hộ ô tô uy tín tại Hội An – Đà Nẵng
                            </h2>
                        </div>
                        <p class="text-sm text-slate-600 leading-relaxed">
                            Tọa lạc tại vị trí thuận lợi số <strong>579 Nguyễn Tất Thành, Hội An, Đà Nẵng</strong>, <strong>Garage Ôtô Sông Hàn</strong> là địa chỉ tin cậy của đông đảo khách hàng sở hữu xe du lịch, xe gia đình và xe dịch vụ khu vực Hội An – Đà Nẵng.
                        </p>
                        <p class="text-sm text-slate-600 leading-relaxed">
                            Xưởng được đầu tư đầy đủ cầu nâng 2 trụ, máy chẩn đoán lỗi ECU/OBD-II chuyên dụng, thiết bị kiểm tra hệ thống điều hòa, gầm – phanh cùng đội ngũ kỹ thuật viên dày dạn kinh nghiệm. Chúng tôi luôn kiểm tra kỹ lưỡng, báo đúng lỗi, báo giá rõ ràng trước khi sửa chữa.
                        </p>

                        <!-- Các thông số nổi bật dạng đơn giản dễ dựng Flatsome -->
                        <div class="grid grid-cols-2 sm:grid-cols-4 gap-3 pt-2">
                            <div class="bg-white p-3 rounded-lg border border-slate-200 text-center">
                                <div class="text-lg sm:text-xl font-extrabold text-brand-navy">24/7</div>
                                <div class="text-[11px] text-slate-600 mt-0.5">Cứu hộ tận nơi</div>
                            </div>
                            <div class="bg-white p-3 rounded-lg border border-slate-200 text-center">
                                <div class="text-lg sm:text-xl font-extrabold text-brand-navy">4.9/5</div>
                                <div class="text-[11px] text-slate-600 mt-0.5">Đánh giá Google</div>
                            </div>
                            <div class="bg-white p-3 rounded-lg border border-slate-200 text-center">
                                <div class="text-lg sm:text-xl font-extrabold text-brand-navy">100%</div>
                                <div class="text-[11px] text-slate-600 mt-0.5">Phụ tùng rõ nguồn</div>
                            </div>
                            <div class="bg-white p-3 rounded-lg border border-slate-200 text-center">
                                <div class="text-lg sm:text-xl font-extrabold text-brand-red">Minh bạch</div>
                                <div class="text-[11px] text-slate-600 mt-0.5">Không vẽ bệnh</div>
                            </div>
                        </div>

                        <div class="pt-2 flex flex-wrap gap-3">
                            <a href="#bao-gia-form" class="px-5 py-2.5 rounded-lg bg-brand-navy hover:bg-brand-dark text-white text-sm font-bold transition-colors">
                                Đặt lịch kiểm tra xe
                            </a>
                            <a href="tel:0707401555" class="px-5 py-2.5 rounded-lg border border-brand-navy text-brand-navy hover:bg-brand-navy hover:text-white text-sm font-bold transition-colors">
                                Tư vấn: 0707.401.555
                            </a>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- =========================================================================
             [UX BUILDER SECTION]: BẢNG GIÁ DỊCH VỤ THAM KHẢO
             ========================================================================= -->
        <section id="bang-gia" class="py-10 sm:py-14 bg-white">
            <div class="flatsome-container">
                <div class="text-center max-w-2xl mx-auto mb-8">
                    <h2 class="text-xl sm:text-2xl lg:text-3xl font-extrabold text-brand-navy uppercase tracking-tight">
                        Bảng giá dịch vụ tham khảo
                    </h2>
                    <div class="w-16 h-1 bg-brand-red mx-auto mt-2.5 rounded-full"></div>
                    <p class="text-xs sm:text-sm text-slate-600 mt-3">
                        Chi phí có thể thay đổi theo dòng xe (Sedan, SUV, Bán tải, Xe sang) và loại dầu/phụ tùng khách hàng lựa chọn. Liên hệ <strong>0707.401.555</strong> để nhận báo giá chính xác.
                    </p>
                </div>

                <!-- Bảng giá gọn gàng, hiển thị tốt trên cả điện thoại và máy tính -->
                <div class="grid grid-cols-1 lg:grid-cols-2 gap-5">
                    <!-- Bảng 1: Bảo dưỡng & Gầm phanh -->
                    <div class="bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm">
                        <div class="bg-brand-navy text-white px-4 py-3 font-bold text-sm sm:text-base">
                            Bảo dưỡng định kỳ &amp; Gầm – Lái – Phanh
                        </div>
                        <div class="divide-y divide-slate-200 text-xs sm:text-sm">
                            <div class="p-3.5 sm:p-4 flex items-center justify-between gap-3">
                                <div>
                                    <div class="font-semibold text-slate-800">Bảo dưỡng cấp nhỏ (5.000km)</div>
                                    <div class="text-[11px] sm:text-xs text-slate-500">Thay nhớt, kiểm tra lọc gió, phanh, nước làm mát</div>
                                </div>
                                <div class="text-right shrink-0">
                                    <div class="font-bold text-brand-red">Từ 650.000đ</div>
                                    <button type="button" onclick="selectQuoteService('Bảo dưỡng định kỳ')" class="text-[11px] font-semibold text-brand-navy hover:underline">Đặt lịch</button>
                                </div>
                            </div>
                            <div class="p-3.5 sm:p-4 flex items-center justify-between gap-3">
                                <div>
                                    <div class="font-semibold text-slate-800">Bảo dưỡng cấp trung (10.000km – 20.000km)</div>
                                    <div class="text-[11px] sm:text-xs text-slate-500">Thay nhớt, lọc nhớt, vệ sinh phanh 4 bánh, đảo lốp</div>
                                </div>
                                <div class="text-right shrink-0">
                                    <div class="font-bold text-brand-red">Từ 1.200.000đ</div>
                                    <button type="button" onclick="selectQuoteService('Bảo dưỡng định kỳ')" class="text-[11px] font-semibold text-brand-navy hover:underline">Đặt lịch</button>
                                </div>
                            </div>
                            <div class="p-3.5 sm:p-4 flex items-center justify-between gap-3">
                                <div>
                                    <div class="font-semibold text-slate-800">Bảo dưỡng cấp lớn (40.000km – 80.000km)</div>
                                    <div class="text-[11px] sm:text-xs text-slate-500">Thay nhớt hộp số, lọc nhiên liệu, bugi, dầu phanh, dây curoa</div>
                                </div>
                                <div class="text-right shrink-0">
                                    <div class="font-bold text-brand-red">Từ 2.800.000đ</div>
                                    <button type="button" onclick="selectQuoteService('Bảo dưỡng định kỳ')" class="text-[11px] font-semibold text-brand-navy hover:underline">Đặt lịch</button>
                                </div>
                            </div>
                            <div class="p-3.5 sm:p-4 flex items-center justify-between gap-3">
                                <div>
                                    <div class="font-semibold text-slate-800">Cân chỉnh thước lái, bảo dưỡng phanh &amp; thay rô-tuyn</div>
                                    <div class="text-[11px] sm:text-xs text-slate-500">Kiểm tra gầm, phuộc giảm xóc, láng đĩa phanh</div>
                                </div>
                                <div class="text-right shrink-0">
                                    <div class="font-bold text-brand-red">Từ 450.000đ</div>
                                    <button type="button" onclick="selectQuoteService('Sửa chữa Hệ thống Gầm – Lái – Phanh')" class="text-[11px] font-semibold text-brand-navy hover:underline">Đặt lịch</button>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Bảng 2: Động cơ, Điện lạnh & Cứu hộ -->
                    <div class="bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm">
                        <div class="bg-brand-navy text-white px-4 py-3 font-bold text-sm sm:text-base">
                            Động cơ – Hộp số, Điện lạnh &amp; Cứu hộ 24/7
                        </div>
                        <div class="divide-y divide-slate-200 text-xs sm:text-sm">
                            <div class="p-3.5 sm:p-4 flex items-center justify-between gap-3">
                                <div>
                                    <div class="font-semibold text-slate-800">Kiểm tra &amp; đọc xóa lỗi ECU bằng máy chuyên dụng</div>
                                    <div class="text-[11px] sm:text-xs text-slate-500">Chẩn đoán chính xác lỗi động cơ, ABS, túi khí, điện thân xe</div>
                                </div>
                                <div class="text-right shrink-0">
                                    <div class="font-bold text-brand-red">Từ 200.000đ</div>
                                    <button type="button" onclick="selectQuoteService('Điện – Điện lạnh ô tô')" class="text-[11px] font-semibold text-brand-navy hover:underline">Đặt lịch</button>
                                </div>
                            </div>
                            <div class="p-3.5 sm:p-4 flex items-center justify-between gap-3">
                                <div>
                                    <div class="font-semibold text-slate-800">Vệ sinh dàn lạnh &amp; bơm gas điều hòa ô tô</div>
                                    <div class="text-[11px] sm:text-xs text-slate-500">Nạp gas R134a chuẩn áp suất, kiểm tra lốc lạnh, lọc gió điều hòa</div>
                                </div>
                                <div class="text-right shrink-0">
                                    <div class="font-bold text-brand-red">Từ 500.000đ</div>
                                    <button type="button" onclick="selectQuoteService('Điện – Điện lạnh ô tô')" class="text-[11px] font-semibold text-brand-navy hover:underline">Đặt lịch</button>
                                </div>
                            </div>
                            <div class="p-3.5 sm:p-4 flex items-center justify-between gap-3">
                                <div>
                                    <div class="font-semibold text-slate-800">Sửa chữa Động cơ – Hộp số (xử lý chảy nhớt, đại tu)</div>
                                    <div class="text-[11px] sm:text-xs text-slate-500">Kiểm tra thực tế tại xưởng &amp; lập bảng báo giá chi tiết từng hạng mục</div>
                                </div>
                                <div class="text-right shrink-0">
                                    <div class="font-bold text-brand-navy">Báo giá trực tiếp</div>
                                    <button type="button" onclick="selectQuoteService('Sửa chữa Động cơ – Hộp số')" class="text-[11px] font-semibold text-brand-red hover:underline">Nhận báo giá</button>
                                </div>
                            </div>
                            <div class="p-3.5 sm:p-4 flex items-center justify-between gap-3">
                                <div>
                                    <div class="font-semibold text-slate-800">Cứu hộ ô tô 24/7 (Kích bình, thay lốp, cẩu kéo)</div>
                                    <div class="text-[11px] sm:text-xs text-slate-500">Phục vụ nhanh khu vực Hội An, Điện Bàn, Đà Nẵng</div>
                                </div>
                                <div class="text-right shrink-0">
                                    <div class="font-bold text-brand-red">Từ 250.000đ</div>
                                    <button type="button" onclick="selectQuoteService('Cứu hộ ô tô 24/7')" class="text-[11px] font-semibold text-brand-navy hover:underline">Gọi hỗ trợ</button>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- =========================================================================
             [UX BUILDER SECTION]: HÌNH ẢNH THỰC TẾ TẠI GARA (9 ẢNH THỰC TẾ)
             ========================================================================= -->
        <section id="hinh-anh-gara" class="py-10 sm:py-14 bg-brand-light border-y border-slate-200">
            <div class="flatsome-container">
                <div class="text-center max-w-2xl mx-auto mb-8">
                    <h2 class="text-xl sm:text-2xl lg:text-3xl font-extrabold text-brand-navy uppercase tracking-tight">
                        Hình ảnh thực tế tại Garage Ôtô Sông Hàn
                    </h2>
                    <div class="w-16 h-1 bg-brand-red mx-auto mt-2.5 rounded-full"></div>
                    <p class="text-xs sm:text-sm text-slate-600 mt-3">
                        Không gian xưởng dịch vụ và quá trình sửa chữa, bảo dưỡng, cứu hộ thực tế cho khách hàng tại 579 Nguyễn Tất Thành.
                    </p>
                </div>

                <!-- 2 cột trên điện thoại, 3 cột trên máy tính (9 ảnh thực tế chuẩn chỉnh) -->
                <div class="grid grid-cols-2 md:grid-cols-3 gap-3 sm:gap-4">
                    <div class="group cursor-pointer overflow-hidden rounded-xl border border-slate-200 bg-white shadow-sm" onclick="openLightbox('1jExzF72wBtUtRnMLuPbChR_xIO2amiqy', 'Hoạt động tiếp nhận và kiểm tra xe tại Garage Ôtô Sông Hàn')">
                        <img src="https://lh3.googleusercontent.com/d/1jExzF72wBtUtRnMLuPbChR_xIO2amiqy=w800" data-drive-id="1jExzF72wBtUtRnMLuPbChR_xIO2amiqy" alt="Hình ảnh thực tế tại Garage Ôtô Sông Hàn 1" class="w-full aspect-[4/3] object-cover group-hover:scale-105 transition-transform duration-300" onerror="handleImageError(this, 'Hinh+Anh+Gara+1')">
                    </div>
                    <div class="group cursor-pointer overflow-hidden rounded-xl border border-slate-200 bg-white shadow-sm" onclick="openLightbox('1RyKTw2bLOOM1PRi1lpLvlPdfRtk1Jiuu', 'Kỹ thuật viên bảo dưỡng kiểm tra khoang máy')">
                        <img src="https://lh3.googleusercontent.com/d/1RyKTw2bLOOM1PRi1lpLvlPdfRtk1Jiuu=w800" data-drive-id="1RyKTw2bLOOM1PRi1lpLvlPdfRtk1Jiuu" alt="Hình ảnh thực tế tại Garage Ôtô Sông Hàn 2" class="w-full aspect-[4/3] object-cover group-hover:scale-105 transition-transform duration-300" onerror="handleImageError(this, 'Hinh+Anh+Gara+2')">
                    </div>
                    <div class="group cursor-pointer overflow-hidden rounded-xl border border-slate-200 bg-white shadow-sm" onclick="openLightbox('19FKSSFk_7mhto7FhTzZSajWCLP2X7oby', 'Sửa chữa chuyên sâu tại xưởng Garage Ôtô Sông Hàn')">
                        <img src="https://lh3.googleusercontent.com/d/19FKSSFk_7mhto7FhTzZSajWCLP2X7oby=w800" data-drive-id="19FKSSFk_7mhto7FhTzZSajWCLP2X7oby" alt="Hình ảnh thực tế tại Garage Ôtô Sông Hàn 3" class="w-full aspect-[4/3] object-cover group-hover:scale-105 transition-transform duration-300" onerror="handleImageError(this, 'Hinh+Anh+Gara+3')">
                    </div>
                    <div class="group cursor-pointer overflow-hidden rounded-xl border border-slate-200 bg-white shadow-sm" onclick="openLightbox('1SjGfDH-v0IXOcqtUZmiOgF1A3neJyzUB', 'Kiểm tra hệ thống gầm và phanh trên cầu nâng')">
                        <img src="https://lh3.googleusercontent.com/d/1SjGfDH-v0IXOcqtUZmiOgF1A3neJyzUB=w800" data-drive-id="1SjGfDH-v0IXOcqtUZmiOgF1A3neJyzUB" alt="Hình ảnh thực tế tại Garage Ôtô Sông Hàn 4" class="w-full aspect-[4/3] object-cover group-hover:scale-105 transition-transform duration-300" onerror="handleImageError(this, 'Hinh+Anh+Gara+4')">
                    </div>
                    <div class="group cursor-pointer overflow-hidden rounded-xl border border-slate-200 bg-white shadow-sm" onclick="openLightbox('1twsG_D9GTBmM1x14Wq3N2vERXXd2hX8r', 'Sửa chữa động cơ và bảo dưỡng định kỳ')">
                        <img src="https://lh3.googleusercontent.com/d/1twsG_D9GTBmM1x14Wq3N2vERXXd2hX8r=w800" data-drive-id="1twsG_D9GTBmM1x14Wq3N2vERXXd2hX8r" alt="Hình ảnh thực tế tại Garage Ôtô Sông Hàn 5" class="w-full aspect-[4/3] object-cover group-hover:scale-105 transition-transform duration-300" onerror="handleImageError(this, 'Hinh+Anh+Gara+5')">
                    </div>
                    <div class="group cursor-pointer overflow-hidden rounded-xl border border-slate-200 bg-white shadow-sm" onclick="openLightbox('1q8-x6lw-IF9oE4uXyyU8g-vIwEXFjcmY', 'Hệ thống trang thiết bị hiện đại tại gara')">
                        <img src="https://lh3.googleusercontent.com/d/1q8-x6lw-IF9oE4uXyyU8g-vIwEXFjcmY=w800" data-drive-id="1q8-x6lw-IF9oE4uXyyU8g-vIwEXFjcmY" alt="Hình ảnh thực tế tại Garage Ôtô Sông Hàn 6" class="w-full aspect-[4/3] object-cover group-hover:scale-105 transition-transform duration-300" onerror="handleImageError(this, 'Hinh+Anh+Gara+6')">
                    </div>
                    <div class="group cursor-pointer overflow-hidden rounded-xl border border-slate-200 bg-white shadow-sm" onclick="openLightbox('1wp3WJ9iO4ufpA6A22OrlsJ5NgkX3elAr', 'Chẩn đoán lỗi và sửa chữa điện – điện lạnh')">
                        <img src="https://lh3.googleusercontent.com/d/1wp3WJ9iO4ufpA6A22OrlsJ5NgkX3elAr=w800" data-drive-id="1wp3WJ9iO4ufpA6A22OrlsJ5NgkX3elAr" alt="Hình ảnh thực tế tại Garage Ôtô Sông Hàn 7" class="w-full aspect-[4/3] object-cover group-hover:scale-105 transition-transform duration-300" onerror="handleImageError(this, 'Hinh+Anh+Gara+7')">
                    </div>
                    <div class="group cursor-pointer overflow-hidden rounded-xl border border-slate-200 bg-white shadow-sm" onclick="openLightbox('1ao5xVECmAkAeT1EviHnuARrHJY5Kq3AN', 'Bàn giao xe hoàn thiện cho khách hàng')">
                        <img src="https://lh3.googleusercontent.com/d/1ao5xVECmAkAeT1EviHnuARrHJY5Kq3AN=w800" data-drive-id="1ao5xVECmAkAeT1EviHnuARrHJY5Kq3AN" alt="Hình ảnh thực tế tại Garage Ôtô Sông Hàn 8" class="w-full aspect-[4/3] object-cover group-hover:scale-105 transition-transform duration-300" onerror="handleImageError(this, 'Hinh+Anh+Gara+8')">
                    </div>
                    <div class="col-span-2 md:col-span-1 group cursor-pointer overflow-hidden rounded-xl border border-slate-200 bg-white shadow-sm" onclick="openLightbox('1ExYuc2uQhI-YWtkyaXWa3-fpebEUr42Z', 'Khu vực xưởng sửa chữa Garage Ôtô Sông Hàn')">
                        <img src="https://lh3.googleusercontent.com/d/1ExYuc2uQhI-YWtkyaXWa3-fpebEUr42Z=w800" data-drive-id="1ExYuc2uQhI-YWtkyaXWa3-fpebEUr42Z" alt="Hình ảnh thực tế tại Garage Ôtô Sông Hàn 9" class="w-full aspect-[16/9] md:aspect-[4/3] object-cover group-hover:scale-105 transition-transform duration-300" onerror="handleImageError(this, 'Hinh+Anh+Gara+9')">
                    </div>
                </div>
            </div>
        </section>

        <!-- =========================================================================
             [UX BUILDER SECTION]: DANH MỤC CÁC BÀI VIẾT & TIN TỨC TRANG CHỦ
             ========================================================================= -->
        <section id="tin-tuc" class="py-10 sm:py-14 bg-white">
            <div class="flatsome-container">
                <div class="text-center max-w-2xl mx-auto mb-6">
                    <h2 class="text-xl sm:text-2xl lg:text-3xl font-extrabold text-brand-navy uppercase tracking-tight">
                        Tin tức &amp; Cẩm nang chăm sóc xe
                    </h2>
                    <div class="w-16 h-1 bg-brand-red mx-auto mt-2.5 rounded-full"></div>
                </div>

                <!-- Danh mục các bài viết trang chủ (Lọc bài viết nhanh, gọn gàng trên 1 hàng máy tính) -->
                <div class="flex flex-wrap items-center justify-center gap-2 mb-8">
                    <button type="button" onclick="filterArticles('all', this)" class="article-cat-btn px-3.5 py-1.5 rounded-lg text-xs sm:text-sm font-semibold bg-brand-navy text-white transition-colors">
                        Tất cả bài viết
                    </button>
                    <button type="button" onclick="filterArticles('bao-duong', this)" class="article-cat-btn px-3.5 py-1.5 rounded-lg text-xs sm:text-sm font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200 transition-colors">
                        Kinh nghiệm bảo dưỡng
                    </button>
                    <button type="button" onclick="filterArticles('ky-thuat', this)" class="article-cat-btn px-3.5 py-1.5 rounded-lg text-xs sm:text-sm font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200 transition-colors">
                        Kỹ thuật Máy – Gầm – Điện
                    </button>
                    <button type="button" onclick="filterArticles('cuu-ho', this)" class="article-cat-btn px-3.5 py-1.5 rounded-lg text-xs sm:text-sm font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200 transition-colors">
                        An toàn &amp; Cứu hộ 24/7
                    </button>
                </div>

                <!-- 3 Bài viết Tin tức với 3 ảnh thực tế của khách hàng -->
                <div class="grid grid-cols-1 md:grid-cols-3 gap-5" id="articlesGrid">
                    <!-- Bài viết 1 -->
                    <article data-category="bao-duong" class="article-item bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition-all flex flex-col">
                        <div class="aspect-[16/10] w-full overflow-hidden bg-slate-100">
                            <img
                                src="https://lh3.googleusercontent.com/d/1Q-SrJKiINXm4dsXyn8XqGn3lCTm2h7O1=w800"
                                data-drive-id="1Q-SrJKiINXm4dsXyn8XqGn3lCTm2h7O1"
                                alt="Lịch bảo dưỡng ô tô định kỳ theo mốc km"
                                class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
                                onerror="handleImageError(this, 'Tin+Tuc+1')"
                            >
                        </div>
                        <div class="p-4 sm:p-5 flex flex-col flex-1 justify-between">
                            <div>
                                <div class="text-xs text-slate-500 font-medium mb-1.5">Kinh nghiệm bảo dưỡng • Garage Ôtô Sông Hàn</div>
                                <h3 class="text-base font-bold text-brand-navy leading-snug">
                                    Lịch bảo dưỡng ô tô định kỳ mốc 5.000km – 10.000km – 40.000km cần biết
                                </h3>
                                <p class="text-xs sm:text-sm text-slate-600 mt-2 leading-relaxed">
                                    Thay nhớt, lọc nhớt, lọc gió và kiểm tra tổng quát đúng hạn giúp động cơ bền bỉ, tiết kiệm nhiên liệu và tránh hư hỏng lớn tốn kém.
                                </p>
                            </div>
                            <div class="mt-4 pt-3 border-t border-slate-100">
                                <button type="button" onclick="openArticleModal(0)" class="text-xs sm:text-sm font-bold text-brand-red hover:text-brand-navy transition-colors">
                                    Đọc chi tiết bài viết &rarr;
                                </button>
                            </div>
                        </div>
                    </article>

                    <!-- Bài viết 2 -->
                    <article data-category="ky-thuat" class="article-item bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition-all flex flex-col">
                        <div class="aspect-[16/10] w-full overflow-hidden bg-slate-100">
                            <img
                                src="https://lh3.googleusercontent.com/d/1tGP-z_UF1Of5n-yrcZ8xQcMy8I0Dcii1=w800"
                                data-drive-id="1tGP-z_UF1Of5n-yrcZ8xQcMy8I0Dcii1"
                                alt="Dấu hiệu hệ thống gầm, lái và phanh ô tô cần kiểm tra"
                                class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
                                onerror="handleImageError(this, 'Tin+Tuc+2')"
                            >
                        </div>
                        <div class="p-4 sm:p-5 flex flex-col flex-1 justify-between">
                            <div>
                                <div class="text-xs text-slate-500 font-medium mb-1.5">Kỹ thuật Máy – Gầm – Điện • Garage Ôtô Sông Hàn</div>
                                <h3 class="text-base font-bold text-brand-navy leading-snug">
                                    5 dấu hiệu cảnh báo hệ thống gầm, thước lái và phanh ô tô cần kiểm tra ngay
                                </h3>
                                <p class="text-xs sm:text-sm text-slate-600 mt-2 leading-relaxed">
                                    Xe bị lệch lái, vô lăng rung, gầm phát tiếng kêu lục cục hoặc phanh có tiếng rít là những tín hiệu quan trọng không nên bỏ qua.
                                </p>
                            </div>
                            <div class="mt-4 pt-3 border-t border-slate-100">
                                <button type="button" onclick="openArticleModal(1)" class="text-xs sm:text-sm font-bold text-brand-red hover:text-brand-navy transition-colors">
                                    Đọc chi tiết bài viết &rarr;
                                </button>
                            </div>
                        </div>
                    </article>

                    <!-- Bài viết 3 -->
                    <article data-category="cuu-ho" class="article-item bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition-all flex flex-col">
                        <div class="aspect-[16/10] w-full overflow-hidden bg-slate-100">
                            <img
                                src="https://lh3.googleusercontent.com/d/1xGMnyh1VJU2aUqWkzhdEE8DQ5VtI4weI=w800"
                                data-drive-id="1xGMnyh1VJU2aUqWkzhdEE8DQ5VtI4weI"
                                alt="Kinh nghiệm xử lý sự cố ô tô giữa đường và gọi cứu hộ 24/7"
                                class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
                                onerror="handleImageError(this, 'Tin+Tuc+3')"
                            >
                        </div>
                        <div class="p-4 sm:p-5 flex flex-col flex-1 justify-between">
                            <div>
                                <div class="text-xs text-slate-500 font-medium mb-1.5">An toàn &amp; Cứu hộ 24/7 • Garage Ôtô Sông Hàn</div>
                                <h3 class="text-base font-bold text-brand-navy leading-snug">
                                    Hướng dẫn xử lý khi xe hết bình ắc quy, thủng lốp hoặc chết máy dọc đường
                                </h3>
                                <p class="text-xs sm:text-sm text-slate-600 mt-2 leading-relaxed">
                                    Các bước giữ an toàn cho hành khách, đặt cảnh báo và cung cấp vị trí chính xác để đội cứu hộ 24/7 có mặt hỗ trợ nhanh nhất.
                                </p>
                            </div>
                            <div class="mt-4 pt-3 border-t border-slate-100">
                                <button type="button" onclick="openArticleModal(2)" class="text-xs sm:text-sm font-bold text-brand-red hover:text-brand-navy transition-colors">
                                    Đọc chi tiết bài viết &rarr;
                                </button>
                            </div>
                        </div>
                    </article>
                </div>
            </div>
        </section>

        <!-- =========================================================================
             [UX BUILDER SECTION]: FORM YÊU CẦU & BÁO GIÁ TRANG CHỦ
             ========================================================================= -->
        <section id="bao-gia-form" class="py-10 sm:py-14 bg-brand-navy text-white">
            <div class="flatsome-container">
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
                    <!-- Thông tin tư vấn bên trái -->
                    <div class="lg:col-span-5 space-y-4">
                        <p class="text-xs font-bold uppercase tracking-wider text-sky-300">Đặt lịch ưu tiên – Không chờ đợi</p>
                        <h2 class="text-2xl sm:text-3xl font-extrabold leading-tight">
                            Gửi yêu cầu kiểm tra &amp; nhận báo giá nhanh
                        </h2>
                        <p class="text-sm text-slate-200 leading-relaxed">
                            Để lại thông tin dòng xe và tình trạng hiện tại, kỹ thuật viên <strong>Garage Ôtô Sông Hàn</strong> sẽ liên hệ tư vấn phương án sửa chữa tối ưu và gửi báo giá minh bạch trong vòng 15 phút.
                        </p>
                        <div class="space-y-2.5 pt-2 text-sm">
                            <div class="flex items-start gap-2.5">
                                <span class="text-amber-300 font-bold">Địa chỉ:</span>
                                <span>579 Nguyễn Tất Thành, Hội An, Đà Nẵng</span>
                            </div>
                            <div class="flex items-start gap-2.5">
                                <span class="text-amber-300 font-bold">Hotline / Zalo:</span>
                                <a href="tel:0707401555" class="font-bold hover:underline">0707.401.555</a>
                            </div>
                            <div class="flex items-start gap-2.5">
                                <span class="text-amber-300 font-bold">Thời gian:</span>
                                <span>Hỗ trợ tiếp nhận &amp; cứu hộ 24/7</span>
                            </div>
                        </div>
                    </div>

                    <!-- Form báo giá bên phải -->
                    <div class="lg:col-span-7">
                        <form id="quoteRequestForm" onsubmit="handleQuoteSubmit(event)" class="bg-white text-slate-800 p-5 sm:p-7 rounded-xl shadow-xl space-y-4">
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                                <div>
                                    <label for="customerName" class="block text-xs font-bold text-slate-700 mb-1">Họ và tên *</label>
                                    <input type="text" id="customerName" required placeholder="Nhập họ tên của bạn" class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-navy">
                                </div>
                                <div>
                                    <label for="customerPhone" class="block text-xs font-bold text-slate-700 mb-1">Số điện thoại / Zalo *</label>
                                    <input type="tel" id="customerPhone" required placeholder="Ví dụ: 0905 xxx xxx" class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-navy">
                                </div>
                            </div>

                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                                <div>
                                    <label for="carModel" class="block text-xs font-bold text-slate-700 mb-1">Dòng xe / Đời xe</label>
                                    <input type="text" id="carModel" placeholder="Ví dụ: Toyota Vios 2021, Mazda CX-5..." class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-navy">
                                </div>
                                <div>
                                    <label for="serviceType" class="block text-xs font-bold text-slate-700 mb-1">Dịch vụ cần báo giá *</label>
                                    <select id="serviceType" required class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-lg bg-white focus:outline-none focus:border-brand-navy">
                                        <option value="Bảo dưỡng định kỳ">Bảo dưỡng định kỳ</option>
                                        <option value="Sửa chữa Động cơ – Hộp số">Sửa chữa Động cơ – Hộp số</option>
                                        <option value="Sửa chữa Hệ thống Gầm – Lái – Phanh">Sửa chữa Hệ thống Gầm – Lái – Phanh</option>
                                        <option value="Điện – Điện lạnh ô tô">Điện – Điện lạnh ô tô</option>
                                        <option value="Cứu hộ ô tô 24/7">Cứu hộ ô tô 24/7</option>
                                    </select>
                                </div>
                            </div>

                            <div>
                                <label for="carNote" class="block text-xs font-bold text-slate-700 mb-1">Mô tả tình trạng xe hoặc yêu cầu thêm</label>
                                <textarea id="carNote" rows="3" placeholder="Ví dụ: Xe đến mốc bảo dưỡng 40.000km, điều hòa mát yếu, cần kiểm tra phanh..." class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-navy"></textarea>
                            </div>

                            <div class="flex flex-col sm:flex-row items-center justify-between gap-3 pt-1">
                                <p class="text-xs text-slate-500">Thông tin của bạn được bảo mật tuyệt đối.</p>
                                <button type="submit" class="w-full sm:w-auto px-6 py-3 rounded-lg bg-brand-red hover:bg-brand-redDark text-white text-sm font-bold transition-colors shadow">
                                    Gửi yêu cầu báo giá ngay
                                </button>
                            </div>
                        </form>
                    </div>
                </div>
            </div>
        </section>

        <!-- =========================================================================
             [UX BUILDER SECTION]: LIÊN HỆ, GOOGLE MAP & FANPAGE FACEBOOK NGOÀI TRANG CHỦ
             ========================================================================= -->
        <section id="lien-he" class="py-10 sm:py-14 bg-brand-light">
            <div class="flatsome-container">
                <div class="text-center max-w-2xl mx-auto mb-8">
                    <h2 class="text-xl sm:text-2xl lg:text-3xl font-extrabold text-brand-navy uppercase tracking-tight">
                        Bản đồ đường đi &amp; Fanpage chính thức
                    </h2>
                    <div class="w-16 h-1 bg-brand-red mx-auto mt-2.5 rounded-full"></div>
                    <p class="text-xs sm:text-sm text-slate-600 mt-3">
                        Địa chỉ: 579 Nguyễn Tất Thành, Hội An, Đà Nẵng • Hotline 24/7: <strong>0707.401.555</strong>
                    </p>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-stretch">
                    <!-- Cột trái (7 phần): Google Map trực tiếp ngoài trang chủ -->
                    <div class="lg:col-span-7 bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm flex flex-col">
                        <div class="px-4 py-3 bg-white border-b border-slate-200 flex items-center justify-between gap-2">
                            <h3 class="text-sm font-bold text-brand-navy">Bản đồ Garage Ôtô Sông Hàn</h3>
                            <a
                                href="https://www.google.com/maps/place//data=!4m2!3m1!19sChIJy-nrn84PQjER--JWLpLduW0"
                                target="_blank"
                                rel="noopener noreferrer"
                                class="text-xs font-bold text-brand-red hover:underline shrink-0"
                            >
                                Mở chỉ đường Google Maps &rarr;
                            </a>
                        </div>
                        <div class="w-full flex-1 min-h-[320px] sm:min-h-[380px]">
                            <iframe
                                title="Bản đồ Garage Ôtô Sông Hàn - 579 Nguyễn Tất Thành, Hội An, Đà Nẵng"
                                src="https://maps.google.com/maps?q=C%E1%BB%A8U+H%E1%BB%98+%C3%94+T%C3%94+24%2F24-GARA+S%C3%94NG+H%C3%80N-H%E1%BB%98I+AN+579+Nguy%E1%BB%85n+T%E1%BA%A5t+Th%C3%A0nh&t=&z=16&ie=UTF8&iwloc=&output=embed"
                                class="w-full h-full min-h-[320px] sm:min-h-[380px] border-0"
                                loading="lazy"
                                referrerpolicy="no-referrer-when-downgrade"
                                allowfullscreen
                            ></iframe>
                        </div>
                    </div>

                    <!-- Cột phải (5 phần): Fanpage Facebook ngoài trang chủ -->
                    <div class="lg:col-span-5 bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm flex flex-col">
                        <div class="px-4 py-3 bg-white border-b border-slate-200 flex items-center justify-between gap-2">
                            <h3 class="text-sm font-bold text-brand-navy">Fanpage Facebook Chính Thức</h3>
                            <a
                                href="https://www.facebook.com/garasonghan579"
                                target="_blank"
                                rel="noopener noreferrer"
                                class="text-xs font-bold text-blue-600 hover:underline shrink-0"
                            >
                                Theo dõi trang &rarr;
                            </a>
                        </div>

                        <!-- Khung nhúng Fanpage Facebook -->
                        <div class="p-4 flex flex-col justify-between flex-1 gap-4">
                            <div class="w-full overflow-hidden rounded-lg border border-slate-200 bg-slate-50 flex justify-center">
                                <iframe
                                    title="Fanpage Garage Ôtô Sông Hàn"
                                    src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fgarasonghan579&tabs=timeline&width=500&height=300&small_header=false&adapt_container_width=true&hide_cover=false&show_facepile=true"
                                    class="w-full h-[300px] border-0 overflow-hidden"
                                    scrolling="no"
                                    frameborder="0"
                                    allowfullscreen="true"
                                    allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share"
                                ></iframe>
                            </div>

                            <!-- Thẻ truy cập nhanh Fanpage (hiển thị đẹp ngay cả khi trình duyệt chặn plugin Facebook) -->
                            <div class="p-3.5 rounded-lg bg-brand-light border border-slate-200 flex items-center justify-between gap-3">
                                <div class="flex items-center gap-3 min-w-0">
                                    <img
                                        src="https://lh3.googleusercontent.com/d/1zuezzUfkC69vh97GfRK8n14EGFX9eHD1=w200"
                                        data-drive-id="1zuezzUfkC69vh97GfRK8n14EGFX9eHD1"
                                        alt="Avatar Fanpage Garage Ôtô Sông Hàn"
                                        class="w-11 h-11 rounded-full object-contain bg-white border border-slate-200 p-1 shrink-0"
                                        onerror="handleImageError(this, 'FB')"
                                    >
                                    <div class="min-w-0">
                                        <div class="text-sm font-bold text-brand-navy truncate">Garage Ôtô Sông Hàn</div>
                                        <div class="text-xs text-slate-500 truncate">facebook.com/garasonghan579</div>
                                    </div>
                                </div>
                                <a
                                    href="https://www.facebook.com/garasonghan579"
                                    target="_blank"
                                    rel="noopener noreferrer"
                                    class="px-3.5 py-2 rounded-lg bg-[#1877F2] hover:bg-blue-700 text-white text-xs font-bold shrink-0 transition-colors"
                                >
                                    Xem Fanpage
                                </a>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

    </main>

    <!-- =========================================================================
         [UX BUILDER SECTION]: FOOTER (CHÂN TRANG CHUẨN FLATSOME)
         ========================================================================= -->
    <footer class="bg-brand-dark text-slate-300 pt-10 pb-20 lg:pb-10 border-t border-brand-blue/30">
        <div class="flatsome-container">
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8 pb-8 border-b border-white/10">
                <!-- Cột 1: Thông tin Gara -->
                <div class="space-y-3">
                    <div class="flex items-center gap-2.5">
                        <img
                            src="https://lh3.googleusercontent.com/d/1zuezzUfkC69vh97GfRK8n14EGFX9eHD1=w400"
                            data-drive-id="1zuezzUfkC69vh97GfRK8n14EGFX9eHD1"
                            alt="Logo Garage Ôtô Sông Hàn"
                            class="h-11 w-auto object-contain bg-white rounded-lg p-1"
                            onerror="handleImageError(this, 'Logo')"
                        >
                        <div>
                            <div class="text-white font-extrabold text-sm uppercase">Garage Ôtô Sông Hàn</div>
                            <div class="text-xs text-sky-300">garagesonghan.com</div>
                        </div>
                    </div>
                    <p class="text-xs leading-relaxed text-slate-300">
                        Chuyên bảo dưỡng định kỳ, sửa chữa động cơ – hộp số, hệ thống gầm – lái – phanh, điện – điện lạnh ô tô và cứu hộ 24/7 uy tín tại Hội An – Đà Nẵng.
                    </p>
                </div>

                <!-- Cột 2: Dịch vụ chính -->
                <div>
                    <h4 class="text-white font-bold text-sm uppercase mb-3">Dịch vụ sửa chữa</h4>
                    <ul class="space-y-2 text-xs">
                        <li><a href="#dich-vu" onclick="focusServiceCard('bao-duong')" class="hover:text-white transition-colors">• Bảo dưỡng định kỳ</a></li>
                        <li><a href="#dich-vu" onclick="focusServiceCard('dong-co')" class="hover:text-white transition-colors">• Sửa chữa Động cơ – Hộp số</a></li>
                        <li><a href="#dich-vu" onclick="focusServiceCard('gam-lai-phanh')" class="hover:text-white transition-colors">• Sửa chữa Hệ thống Gầm – Lái – Phanh</a></li>
                        <li><a href="#dich-vu" onclick="focusServiceCard('dien-lanh')" class="hover:text-white transition-colors">• Điện – Điện lạnh ô tô</a></li>
                        <li><a href="#dich-vu" onclick="focusServiceCard('cuu-ho')" class="hover:text-white transition-colors">• Cứu hộ ô tô 24/7</a></li>
                    </ul>
                </div>

                <!-- Cột 3: Danh mục nhanh -->
                <div>
                    <h4 class="text-white font-bold text-sm uppercase mb-3">Liên kết nhanh</h4>
                    <ul class="space-y-2 text-xs">
                        <li><a href="#trang-chu" class="hover:text-white transition-colors">• Trang chủ</a></li>
                        <li><a href="#gioi-thieu" class="hover:text-white transition-colors">• Giới thiệu</a></li>
                        <li><a href="#bang-gia" class="hover:text-white transition-colors">• Bảng giá dịch vụ</a></li>
                        <li><a href="#tin-tuc" class="hover:text-white transition-colors">• Tin tức &amp; Cẩm nang xe</a></li>
                        <li><a href="#bao-gia-form" class="hover:text-white transition-colors">• Đặt lịch &amp; Báo giá</a></li>
                    </ul>
                </div>

                <!-- Cột 4: Thông tin liên hệ -->
                <div>
                    <h4 class="text-white font-bold text-sm uppercase mb-3">Thông tin liên hệ</h4>
                    <ul class="space-y-2.5 text-xs">
                        <li><strong class="text-white">Địa chỉ:</strong> 579 Nguyễn Tất Thành, Hội An, Đà Nẵng</li>
                        <li><strong class="text-white">Hotline 24/7:</strong> <a href="tel:0707401555" class="text-amber-300 font-bold hover:underline">0707.401.555</a></li>
                        <li><strong class="text-white">Website:</strong> garagesonghan.com</li>
                        <li>
                            <strong class="text-white">Fanpage:</strong>
                            <a href="https://www.facebook.com/garasonghan579" target="_blank" rel="noopener noreferrer" class="text-sky-300 hover:underline">facebook.com/garasonghan579</a>
                        </li>
                    </ul>
                </div>
            </div>

            <div class="pt-5 flex flex-col sm:flex-row items-center justify-between gap-2 text-xs text-slate-400 text-center sm:text-left">
                <div>© 2026 Garage Ôtô Sông Hàn (garagesonghan.com). Bảo lưu mọi quyền.</div>
                <div>579 Nguyễn Tất Thành, Hội An, Đà Nẵng • Hotline: 0707.401.555</div>
            </div>
        </div>
    </footer>

    <!-- =========================================================================
         CÁC NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE
         Tương thích tối ưu trên cả máy tính và điện thoại, không gây tràn viền
         ========================================================================= -->
    <div class="fixed right-3 bottom-4 z-50 flex flex-col items-end gap-2.5" aria-label="Liên hệ nhanh">
        <!-- Nút Facebook -->
        <a
            href="https://www.facebook.com/garasonghan579"
            target="_blank"
            rel="noopener noreferrer"
            title="Nhắn tin Facebook Garage Ôtô Sông Hàn"
            class="group flex items-center gap-2 bg-[#1877F2] hover:bg-blue-700 text-white rounded-full shadow-lg p-2.5 sm:px-3.5 sm:py-2.5 transition-all"
        >
            <svg class="w-5 h-5 shrink-0 fill-current" viewBox="0 0 24 24">
                <path d="M22.675 0H1.325C.593 0 0 .593 0 1.325v21.351C0 23.407.593 24 1.325 24H12.82v-9.294H9.692v-3.622h3.128V8.413c0-3.1 1.893-4.788 4.659-4.788 1.325 0 2.463.099 2.795.143v3.24l-1.918.001c-1.504 0-1.795.715-1.795 1.763v2.313h3.587l-.467 3.622h-3.12V24h6.116c.73 0 1.323-.593 1.323-1.325V1.325C24 .593 23.407 0 22.675 0z"/>
            </svg>
            <span class="hidden sm:inline text-xs font-bold whitespace-nowrap">Facebook</span>
        </a>

        <!-- Nút Zalo -->
        <a
            href="https://zalo.me/0707401555"
            target="_blank"
            rel="noopener noreferrer"
            title="Chat Zalo 0707.401.555"
            class="group flex items-center gap-2 bg-[#0068FF] hover:bg-blue-600 text-white rounded-full shadow-lg p-2.5 sm:px-3.5 sm:py-2.5 transition-all"
        >
            <span class="w-5 h-5 rounded-full bg-white text-[#0068FF] font-extrabold text-[10px] flex items-center justify-center shrink-0">Zalo</span>
            <span class="hidden sm:inline text-xs font-bold whitespace-nowrap">Chat Zalo</span>
        </a>

        <!-- Nút Hotline -->
        <a
            href="tel:0707401555"
            title="Gọi Hotline 0707.401.555"
            class="pulse-hotline flex items-center gap-2 bg-brand-red hover:bg-brand-redDark text-white rounded-full shadow-lg p-2.5 sm:px-4 sm:py-2.5 transition-all"
        >
            <svg class="w-5 h-5 shrink-0" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"/>
            </svg>
            <span class="hidden sm:inline text-xs font-bold whitespace-nowrap">0707.401.555</span>
        </a>
    </div>

    <!-- =========================================================================
         MODAL HIỂN THỊ CHI TIẾT DỊCH VỤ / BÀI VIẾT / THÔNG BÁO / XEM ẢNH LỚN
         (Thay thế hoàn toàn alert(), thân thiện trên mọi màn hình)
         ========================================================================= -->
    <div id="infoModal" class="hidden fixed inset-0 z-50 bg-black/65 flex items-center justify-center p-3 sm:p-4" onclick="closeInfoModal(event)">
        <div class="bg-white rounded-xl max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl" onclick="event.stopPropagation()">
            <div class="sticky top-0 bg-brand-navy text-white px-5 py-3.5 flex items-center justify-between gap-3">
                <h3 id="modalTitle" class="text-sm sm:text-base font-bold">Thông tin chi tiết</h3>
                <button type="button" onclick="hideInfoModal()" aria-label="Đóng" class="p-1 rounded hover:bg-white/20">
                    <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/>
                    </svg>
                </button>
            </div>
            <div id="modalBody" class="p-5 text-sm text-slate-700 space-y-4"></div>
            <div class="px-5 py-3.5 bg-slate-50 border-t border-slate-200 flex flex-wrap justify-end gap-2">
                <a href="tel:0707401555" class="px-4 py-2 rounded-lg bg-brand-red hover:bg-brand-redDark text-white text-xs sm:text-sm font-bold">
                    Gọi 0707.401.555
                </a>
                <button type="button" onclick="hideInfoModal()" class="px-4 py-2 rounded-lg bg-slate-200 hover:bg-slate-300 text-slate-800 text-xs sm:text-sm font-semibold">
                    Đóng lại
                </button>
            </div>
        </div>
    </div>

    <script>
        /* =====================================================================
           1. XỬ LÝ TẢI ẢNH GOOGLE DRIVE DỰ PHÒNG (ĐẢM BẢO ẢNH LUÔN HIỂN THỊ)
           ===================================================================== */
        function handleImageError(img, fallbackLabel) {
            try {
                const driveId = img.getAttribute('data-drive-id');
                const attempt = parseInt(img.getAttribute('data-attempt') || '0', 10);

                if (driveId && attempt === 0) {
                    img.setAttribute('data-attempt', '1');
                    img.src = 'https://drive.google.com/thumbnail?id=' + driveId + '&sz=w1000';
                    return;
                }
                if (driveId && attempt === 1) {
                    img.setAttribute('data-attempt', '2');
                    img.src = 'https://drive.google.com/uc?export=view&id=' + driveId;
                    return;
                }
                img.onerror = null;
                img.src = 'https://placehold.co/800x500/0B3568/FFFFFF?text=' + (fallbackLabel || 'Garage+Song+Han');
            } catch (err) {
                img.onerror = null;
            }
        }

        /* =====================================================================
           2. ĐIỀU KHIỂN 2 BANNER TỰ TRƯỢT + VUỐT CẢM ỨNG TRÊN ĐIỆN THOẠI
           ===================================================================== */
        let currentBanner = 0;
        const totalBanners = 2;
        let bannerInterval = null;

        function updateBannerUI() {
            const track = document.getElementById('heroTrack');
            if (!track) return;
            track.style.transform = 'translateX(-' + (currentBanner * 100) + '%)';

            for (let i = 0; i < totalBanners; i++) {
                const dot = document.getElementById('bannerDot' + i);
                if (!dot) continue;
                if (i === currentBanner) {
                    dot.className = 'w-6 h-2 rounded-full bg-brand-red transition-all';
                } else {
                    dot.className = 'w-2.5 h-2 rounded-full bg-white/60 hover:bg-white transition-all';
                }
            }
        }

        function moveBanner(step) {
            currentBanner = (currentBanner + step + totalBanners) % totalBanners;
            updateBannerUI();
            resetBannerTimer();
        }

        function goToBanner(index) {
            currentBanner = index;
            updateBannerUI();
            resetBannerTimer();
        }

        function resetBannerTimer() {
            if (bannerInterval) clearInterval(bannerInterval);
            bannerInterval = setInterval(function () {
                currentBanner = (currentBanner + 1) % totalBanners;
                updateBannerUI();
            }, 5000);
        }

        // Hỗ trợ vuốt trái/phải trên điện thoại cho Banner
        (function initBannerTouch() {
            const slider = document.getElementById('heroSlider');
            if (!slider) return;
            let startX = 0;
            slider.addEventListener('touchstart', function (e) {
                startX = e.changedTouches[0].screenX;
            }, { passive: true });
            slider.addEventListener('touchend', function (e) {
                const diff = e.changedTouches[0].screenX - startX;
                if (Math.abs(diff) > 40) {
                    moveBanner(diff < 0 ? 1 : -1);
                }
            }, { passive: true });
        })();

        /* =====================================================================
           3. MENU ĐIỆN THOẠI & TÌM KIẾM TRÊN HEADER
           ===================================================================== */
        function toggleMobileMenu() {
            const drawer = document.getElementById('mobileMenuDrawer');
            const openIcon = document.getElementById('menuIconOpen');
            const closeIcon = document.getElementById('menuIconClose');
            if (!drawer) return;
            const isHidden = drawer.classList.contains('hidden');
            drawer.classList.toggle('hidden', !isHidden);
            openIcon.classList.toggle('hidden', isHidden);
            closeIcon.classList.toggle('hidden', !isHidden);
        }

        function closeMobileMenu() {
            const drawer = document.getElementById('mobileMenuDrawer');
            const openIcon = document.getElementById('menuIconOpen');
            const closeIcon = document.getElementById('menuIconClose');
            if (drawer) drawer.classList.add('hidden');
            if (openIcon) openIcon.classList.remove('hidden');
            if (closeIcon) closeIcon.classList.add('hidden');
        }

        function toggleMobileSubmenu() {
            const sub = document.getElementById('mobileSubmenu');
            const icon = document.getElementById('mobileSubIcon');
            if (!sub) return;
            sub.classList.toggle('hidden');
            if (icon) icon.classList.toggle('rotate-180');
        }

        // Dữ liệu tìm kiếm nhanh dịch vụ và bài viết
        const searchableItems = [
            { title: 'Bảo dưỡng định kỳ (5.000km, 10.000km, 40.000km...)', target: '#card-bao-duong', type: 'Dịch vụ', key: 'bao-duong' },
            { title: 'Sửa chữa Động cơ – Hộp số (Đại tu máy, hộp số, chảy nhớt)', target: '#card-dong-co', type: 'Dịch vụ', key: 'dong-co' },
            { title: 'Sửa chữa Hệ thống Gầm – Lái – Phanh (Thước lái, phuộc, rô-tuyn)', target: '#card-gam-lai-phanh', type: 'Dịch vụ', key: 'gam-lai-phanh' },
            { title: 'Điện – Điện lạnh ô tô (Bơm gas điều hòa, vệ sinh dàn lạnh, đọc lỗi)', target: '#card-dien-lanh', type: 'Dịch vụ', key: 'dien-lanh' },
            { title: 'Cứu hộ ô tô 24/7 (Kích bình ắc quy, thay lốp, cẩu kéo xe)', target: '#card-cuu-ho', type: 'Dịch vụ', key: 'cuu-ho' },
            { title: 'Bảng giá bảo dưỡng & sửa chữa ô tô tham khảo', target: '#bang-gia', type: 'Bảng giá' },
            { title: 'Lịch bảo dưỡng ô tô định kỳ mốc 5.000km – 40.000km', target: '#tin-tuc', type: 'Tin tức' },
            { title: '5 dấu hiệu hệ thống gầm, lái và phanh cần kiểm tra', target: '#tin-tuc', type: 'Tin tức' },
            { title: 'Hướng dẫn xử lý xe chết máy giữa đường và gọi cứu hộ 24/7', target: '#tin-tuc', type: 'Tin tức' }
        ];

        function handleSiteSearch(e) {
            e.preventDefault();
            const input = document.getElementById('siteSearchInput');
            const box = document.getElementById('searchResultsBox');
            if (!input || !box) return;

            const keyword = input.value.trim().toLowerCase();
            if (!keyword) {
                box.classList.add('hidden');
                return;
            }

            const matches = searchableItems.filter(function (item) {
                return item.title.toLowerCase().includes(keyword) || item.type.toLowerCase().includes(keyword);
            });

            if (matches.length === 0) {
                box.innerHTML = '<div class="p-3 text-xs text-slate-500">Không tìm thấy kết quả phù hợp. Vui lòng gọi <strong>0707.401.555</strong> để được tư vấn trực tiếp.</div>';
            } else {
                box.innerHTML = matches.map(function (item) {
                    return '<a href="' + item.target + '" onclick="closeSearchBox(\'' + (item.key || '') + '\')" class="block px-3.5 py-2.5 hover:bg-brand-light border-b border-slate-100 last:border-0">' +
                        '<div class="text-xs font-bold text-brand-navy">' + item.title + '</div>' +
                        '<div class="text-[11px] text-slate-500">' + item.type + '</div>' +
                        '</a>';
                }).join('');
            }
            box.classList.remove('hidden');
        }

        function closeSearchBox(serviceKey) {
            const box = document.getElementById('searchResultsBox');
            if (box) box.classList.add('hidden');
            if (serviceKey) focusServiceCard(serviceKey);
        }

        document.addEventListener('click', function (e) {
            const form = document.getElementById('headerSearchForm');
            const box = document.getElementById('searchResultsBox');
            if (box && form && !form.contains(e.target) && !box.contains(e.target)) {
                box.classList.add('hidden');
            }
        });

        /* =====================================================================
           4. CHI TIẾT DỊCH VỤ, BÀI VIẾT, LỌC DANH MỤC & LIGHTBOX ẢNH
           ===================================================================== */
        const servicesData = {
            'bao-duong': {
                title: 'Bảo dưỡng định kỳ ô tô',
                imgId: '1a3CRD0OD18IqYnifu1aszKoBytwDypd0',
                summary: 'Thực hiện đầy đủ quy trình bảo dưỡng theo từng cấp độ km (5.000km, 10.000km, 20.000km, 40.000km, 80.000km...).',
                bullets: [
                    'Thay dầu nhớt động cơ, lọc nhớt, lọc gió động cơ, lọc gió điều hòa chính hãng.',
                    'Kiểm tra và bổ sung nước làm mát, dầu phanh, dầu trợ lực lái, nước rửa kính.',
                    'Kiểm tra hệ thống phanh 4 bánh, áp suất lốp, ắc quy và hệ thống chiếu sáng.',
                    'Lưu lịch sử bảo dưỡng và nhắc lịch định kỳ giúp xe vận hành bền bỉ, tiết kiệm nhiên liệu.'
                ]
            },
            'dong-co': {
                title: 'Sửa chữa Động cơ – Hộp số',
                imgId: '1bwA_RtcsGJ0VgVWxRtSeAhQ0HHiUpQtX',
                summary: 'Chuyên xử lý các sự cố phức tạp về máy và hộp số tự động / số sàn với độ chính xác kỹ thuật cao.',
                bullets: [
                    'Đại tu động cơ, thay xéc-măng, phớt git, gioăng quy lát, xử lý động cơ quá nhiệt.',
                    'Sửa chữa, thay dầu tuần hoàn và phục hồi hộp số tự động, hộp số sàn bị giật, trễ số.',
                    'Khắc phục triệt để tình trạng chảy nhớt máy, động cơ yếu, rung giật, hao xăng bất thường.',
                    'Vệ sinh kim phun, họng ga, buồng đốt giúp máy nổ êm và bốc hơn.'
                ]
            },
            'gam-lai-phanh': {
                title: 'Sửa chữa Hệ thống Gầm – Lái – Phanh',
                imgId: '1AoLFE4393wmaqfoAvjz33WQyvPIuwKm0',
                summary: 'Đảm bảo xe vận hành đầm chắc, đánh lái chính xác và phanh an toàn tuyệt đối trên mọi cung đường.',
                bullets: [
                    'Cân chỉnh thước lái, kiểm tra và phục hồi thước lái điện / thước lái dầu.',
                    'Thay phuộc giảm xóc, càng A, rô-tuyn lái, rô-tuyn cân bằng, cao su chân máy.',
                    'Bảo dưỡng hệ thống phanh (thắng), thay má phanh, láng đĩa phanh, xả gió dầu phanh.',
                    'Xử lý tiếng kêu lọc cọc dưới gầm khi đi qua ổ gà hoặc đánh lái.'
                ]
            },
            'dien-lanh': {
                title: 'Điện – Điện lạnh ô tô',
                imgId: '1O0lIIKE-xsv0omoPKIpISNm6YtLoQOOQ',
                summary: 'Chẩn đoán đúng bệnh bằng máy đọc lỗi chuyên dụng và xử lý triệt để hệ thống điều hòa, điện thân xe.',
                bullets: [
                    'Sửa chữa hệ thống điều hòa: bơm gas chuẩn định lượng, vệ sinh dàn lạnh, thay lọc gas, sửa lốc lạnh.',
                    'Đọc và xóa lỗi hộp đen ECU/OBD-II cho đa dạng dòng xe Châu Á, Châu Âu, Mỹ.',
                    'Sửa chữa hệ thống khởi động (củ đề), máy phát điện, thay bình ắc quy chính hãng.',
                    'Khắc phục lỗi đèn báo taplo (Check Engine, ABS, túi khí), hệ thống gương kính, khóa cửa.'
                ]
            },
            'cuu-ho': {
                title: 'Cứu hộ ô tô 24/7 Hội An – Đà Nẵng',
                imgId: '1l8_Trlzl6Y02yqYKv9tCcwYt0gHNJ514',
                summary: 'Đội cứu hộ túc trực 24/24, hỗ trợ nhanh chóng khi xe gặp sự cố bất ngờ dọc đường.',
                bullets: [
                    'Kích bình ắc quy tận nơi, thay bình ắc quy mới tận chỗ khi xe không đề nổ được.',
                    'Thay lốp dự phòng, vá lốp lưu động nhanh chóng, an toàn.',
                    'Cẩu kéo, vận chuyển xe bị hỏng máy hoặc tai nạn về Garage Ôtô Sông Hàn bằng xe chuyên dụng.',
                    'Hotline tiếp nhận cứu hộ khẩn cấp 24/7: 0707.401.555.'
                ]
            }
        };

        const articlesData = [
            {
                title: 'Lịch bảo dưỡng ô tô định kỳ mốc 5.000km – 10.000km – 40.000km cần biết',
                imgId: '1Q-SrJKiINXm4dsXyn8XqGn3lCTm2h7O1',
                content: '<p>Bảo dưỡng định kỳ là cách tốt nhất để duy trì độ bền của động cơ và đảm bảo an toàn khi di chuyển. Dưới đây là các mốc quan trọng chủ xe cần lưu ý:</p>' +
                    '<ul class="list-disc pl-5 space-y-1.5 mt-2">' +
                    '<li><strong>Mốc 5.000km:</strong> Thay dầu nhớt máy, vệ sinh lọc gió động cơ và lọc gió điều hòa, kiểm tra mức nước làm mát, dầu phanh.</li>' +
                    '<li><strong>Mốc 10.000km:</strong> Thay nhớt máy, thay lọc nhớt, đảo lốp, vệ sinh hệ thống phanh 4 bánh và kiểm tra gầm xe.</li>' +
                    '<li><strong>Mốc 40.000km (Cấp lớn):</strong> Thay dầu hộp số, dầu cầu, lọc nhiên liệu, lọc gió, bugi, dầu phanh, kiểm tra dây curoa và hệ thống treo.</li>' +
                    '</ul>' +
                    '<p class="mt-2">Hãy đưa xe đến <strong>Garage Ôtô Sông Hàn – 579 Nguyễn Tất Thành, Hội An</strong> để được kiểm tra tổng quát và báo giá minh bạch trước khi thực hiện.</p>'
            },
            {
                title: '5 dấu hiệu cảnh báo hệ thống gầm, thước lái và phanh ô tô cần kiểm tra ngay',
                imgId: '1tGP-z_UF1Of5n-yrcZ8xQcMy8I0Dcii1',
                content: '<p>Hệ thống gầm, lái và phanh ảnh hưởng trực tiếp đến sự an toàn của người ngồi trên xe. Nếu xe bạn có các dấu hiệu sau, hãy kiểm tra sớm:</p>' +
                    '<ul class="list-disc pl-5 space-y-1.5 mt-2">' +
                    '<li>Vô lăng bị lệch, xe tự nhao sang một bên khi chạy thẳng.</li>' +
                    '<li>Gầm xe phát tiếng kêu lục cục khi đi qua gờ giảm tốc hoặc đánh lái.</li>' +
                    '<li>Đạp phanh thấy sâu, quãng đường phanh dài hoặc có tiếng kêu rít kim loại.</li>' +
                    '<li>Lốp xe mòn không đều giữa bên trong và bên ngoài.</li>' +
                    '<li>Phuộc giảm xóc bị chảy dầu, xe bồng bềnh kém ổn định.</li>' +
                    '</ul>'
            },
            {
                title: 'Hướng dẫn xử lý khi xe hết bình ắc quy, thủng lốp hoặc chết máy dọc đường',
                imgId: '1xGMnyh1VJU2aUqWkzhdEE8DQ5VtI4weI',
                content: '<p>Khi ô tô gặp sự cố bất ngờ trên đường, sự bình tĩnh và xử lý đúng quy trình sẽ đảm bảo an toàn tối đa:</p>' +
                    '<ul class="list-disc pl-5 space-y-1.5 mt-2">' +
                    '<li>Bật ngay đèn cảnh báo nguy hiểm (Hazard) và cố gắng đưa xe vào sát lề đường an toàn.</li>' +
                    '<li>Đặt vật cảnh báo cách đuôi xe khoảng 30 – 50m (nhất là vào ban đêm hoặc trên tuyến đường lớn).</li>' +
                    '<li>Không cố đề máy liên tục khi xe báo lỗi nhiệt độ cao hoặc cạn bình để tránh hư hỏng thêm.</li>' +
                    '<li>Liên hệ ngay <strong>Cứu hộ 24/7 Garage Ôtô Sông Hàn: 0707.401.555</strong> và gửi vị trí qua Zalo để kỹ thuật viên có mặt hỗ trợ nhanh nhất.</li>' +
                    '</ul>'
            }
        ];

        function focusServiceCard(key) {
            const card = document.getElementById('card-' + key);
            if (!card) return;
            card.classList.add('ring-2', 'ring-brand-red');
            setTimeout(function () {
                card.classList.remove('ring-2', 'ring-brand-red');
            }, 2000);
        }

        function openServiceModal(key) {
            const item = servicesData[key];
            if (!item) return;
            document.getElementById('modalTitle').textContent = item.title;
            document.getElementById('modalBody').innerHTML =
                '<img src="https://lh3.googleusercontent.com/d/' + item.imgId + '=w900" data-drive-id="' + item.imgId + '" alt="' + item.title + '" class="w-full h-56 object-cover rounded-lg border border-slate-200" onerror="handleImageError(this, \'Dich+Vu\')">' +
                '<p class="font-medium text-slate-800">' + item.summary + '</p>' +
                '<ul class="list-disc pl-5 space-y-1.5 text-slate-600">' +
                item.bullets.map(function (b) { return '<li>' + b + '</li>'; }).join('') +
                '</ul>' +
                '<div class="pt-2"><button type="button" onclick="hideInfoModal(); selectQuoteService(\'' + item.title + '\')" class="px-4 py-2 rounded-lg bg-brand-navy hover:bg-brand-dark text-white text-xs sm:text-sm font-bold">Nhận báo giá dịch vụ này</button></div>';
            document.getElementById('infoModal').classList.remove('hidden');
        }

        function openArticleModal(index) {
            const art = articlesData[index];
            if (!art) return;
            document.getElementById('modalTitle').textContent = art.title;
            document.getElementById('modalBody').innerHTML =
                '<img src="https://lh3.googleusercontent.com/d/' + art.imgId + '=w900" data-drive-id="' + art.imgId + '" alt="' + art.title + '" class="w-full h-56 object-cover rounded-lg border border-slate-200" onerror="handleImageError(this, \'Tin+Tuc\')">' +
                '<div class="leading-relaxed text-slate-700">' + art.content + '</div>';
            document.getElementById('infoModal').classList.remove('hidden');
        }

        function openLightbox(driveId, caption) {
            document.getElementById('modalTitle').textContent = 'Hình ảnh thực tế tại Garage Ôtô Sông Hàn';
            document.getElementById('modalBody').innerHTML =
                '<img src="https://lh3.googleusercontent.com/d/' + driveId + '=w1400" data-drive-id="' + driveId + '" alt="' + caption + '" class="w-full max-h-[65vh] object-contain rounded-lg bg-slate-100" onerror="handleImageError(this, \'Gara+Song+Han\')">' +
                '<p class="text-center text-xs sm:text-sm font-medium text-slate-600">' + caption + '</p>';
            document.getElementById('infoModal').classList.remove('hidden');
        }

        function hideInfoModal() {
            document.getElementById('infoModal').classList.add('hidden');
        }

        function closeInfoModal(e) {
            if (e.target.id === 'infoModal') hideInfoModal();
        }

        function filterArticles(cat, btn) {
            const buttons = document.querySelectorAll('.article-cat-btn');
            buttons.forEach(function (b) {
                b.className = 'article-cat-btn px-3.5 py-1.5 rounded-lg text-xs sm:text-sm font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200 transition-colors';
            });
            if (btn) {
                btn.className = 'article-cat-btn px-3.5 py-1.5 rounded-lg text-xs sm:text-sm font-semibold bg-brand-navy text-white transition-colors';
            }

            const cards = document.querySelectorAll('.article-item');
            cards.forEach(function (card) {
                if (cat === 'all' || card.getAttribute('data-category') === cat) {
                    card.classList.remove('hidden');
                } else {
                    card.classList.add('hidden');
                }
            });
        }

        /* =====================================================================
           5. CHỌN DỊCH VỤ & GỬI FORM YÊU CẦU BÁO GIÁ
           ===================================================================== */
        function selectQuoteService(serviceName) {
            const select = document.getElementById('serviceType');
            const formSection = document.getElementById('bao-gia-form');
            if (select) {
                for (let i = 0; i < select.options.length; i++) {
                    if (select.options[i].value === serviceName) {
                        select.selectedIndex = i;
                        break;
                    }
                }
            }
            if (formSection) {
                formSection.scrollIntoView({ behavior: 'smooth' });
            }
        }

        function handleQuoteSubmit(e) {
            e.preventDefault();
            const name = document.getElementById('customerName').value.trim();
            const phone = document.getElementById('customerPhone').value.trim();
            const model = document.getElementById('carModel').value.trim() || 'Chưa cung cấp';
            const service = document.getElementById('serviceType').value;

            document.getElementById('modalTitle').textContent = 'Gửi yêu cầu báo giá thành công';
            document.getElementById('modalBody').innerHTML =
                '<div class="p-4 rounded-lg bg-emerald-50 border border-emerald-200 text-emerald-900 space-y-2">' +
                '<p class="font-bold text-base">Cảm ơn ' + escapeHtml(name) + ' đã liên hệ Garage Ôtô Sông Hàn!</p>' +
                '<p>Chúng tôi đã tiếp nhận thông tin đặt lịch / yêu cầu báo giá của bạn:</p>' +
                '<ul class="text-xs sm:text-sm space-y-1 pl-4 list-disc">' +
                '<li><strong>Số điện thoại:</strong> ' + escapeHtml(phone) + '</li>' +
                '<li><strong>Dòng xe:</strong> ' + escapeHtml(model) + '</li>' +
                '<li><strong>Dịch vụ:</strong> ' + escapeHtml(service) + '</li>' +
                '</ul>' +
                '<p class="pt-1">Kỹ thuật viên sẽ liên hệ tư vấn trong thời gian sớm nhất. Trường hợp cần cứu hộ gấp, vui lòng gọi trực tiếp <strong>0707.401.555</strong>.</p>' +
                '</div>';
            document.getElementById('infoModal').classList.remove('hidden');
            document.getElementById('quoteRequestForm').reset();
        }

        function escapeHtml(text) {
            const div = document.createElement('div');
            div.textContent = text;
            return div.innerHTML;
        }

        // Khởi chạy slider khi tải trang
        window.addEventListener('DOMContentLoaded', function () {
            updateBannerUI();
            resetBannerTimer();
        });
    </script>
</body>
</html>
