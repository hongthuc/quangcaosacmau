<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0" />
  <title>Quảng Cáo Sắc Màu Nghệ Thuật | Thiết Kế & Thi Công Bảng Hiệu Đà Nẵng - quangcaosacmau.com</title>
  <meta name="description" content="CÔNG TY TNHH QUẢNG CÁO THƯƠNG MẠI VÀ DỊCH VỤ SẮC MÀU NGHỆ THUẬT - Chuyên thiết kế, thi công bảng hiệu chữ nổi Mica, Inox, Hộp đèn LED, Mặt dựng Alu chuyên nghiệp tại 446 Ngô Quyền, An Hải, Đà Nẵng. Hotline: 0905.535.579." />

  <!-- Open Graph & Thumbnail khi chia sẻ link trang web (sử dụng logo công ty) -->
  <meta property="og:type" content="website" />
  <meta property="og:url" content="https://quangcaosacmau.com/" />
  <meta property="og:title" content="CÔNG TY TNHH QUẢNG CÁO THƯƠNG MẠI VÀ DỊCH VỤ SẮC MÀU NGHỆ THUẬT" />
  <meta property="og:description" content="Thiết kế & Thi công bảng hiệu quảng cáo chuyên nghiệp tại Đà Nẵng - Chữ nổi Mica, Inox, Hộp đèn, LED, Mặt dựng Alu. Hotline: 0905.535.579." />
  <meta property="og:image" content="https://drive.google.com/thumbnail?id=1bd_F9fYh3Y-mJKQOfnQoaYcMjEL7igBr&sz=w1000" />
  <meta property="og:image:width" content="1000" />
  <meta property="og:image:height" content="1000" />
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:title" content="Quảng Cáo Sắc Màu Nghệ Thuật - quangcaosacmau.com" />
  <meta name="twitter:description" content="Thiết kế & Thi công bảng hiệu quảng cáo chuyên nghiệp tại Đà Nẵng. Hotline: 0905.535.579." />
  <meta name="twitter:image" content="https://drive.google.com/thumbnail?id=1bd_F9fYh3Y-mJKQOfnQoaYcMjEL7igBr&sz=w1000" />
  <link rel="icon" type="image/png" href="https://drive.google.com/thumbnail?id=1bd_F9fYh3Y-mJKQOfnQoaYcMjEL7igBr&sz=w256" />

  <!-- Google Fonts: Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />

  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Font Awesome Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" />

  <!-- Cấu hình Tailwind màu nhận diện thương hiệu Sắc Màu Nghệ Thuật -->
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
          },
          colors: {
            brand: {
              red: '#D61F26',
              redDark: '#B3151B',
              navy: '#0E2A5C',
              blue: '#0077C8',
              amber: '#F59E0B',
              light: '#F7F8FA',
            }
          }
        }
      }
    };
  </script>

  <style>
    /* Reset chống tràn viền ngang và lệch trang trên mọi thiết bị */
    *, *::before, *::after {
      box-sizing: border-box;
    }

    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      max-width: 100%;
      overflow-x: hidden;
      font-family: 'Inter', sans-serif;
      color: #222222;
      background-color: #FFFFFF;
      scroll-behavior: smooth;
      -webkit-font-smoothing: antialiased;
    }

    /* Chiều ngang giao diện trên máy tính đúng 98% màn hình, điện thoại căn đều không tràn */
    .site-container {
      width: 100%;
      max-width: 100%;
      margin-left: auto;
      margin-right: auto;
      padding-left: 12px;
      padding-right: 12px;
    }

    @media (min-width: 1024px) {
      .site-container {
        width: 98%;
        max-width: 98%;
        padding-left: 8px;
        padding-right: 8px;
      }
    }

    /* Tiêu đề section chuẩn phong cách UX Builder Flatsome */
    .flatsome-section-title {
      display: flex;
      align-items: center;
      gap: 12px;
      margin-bottom: 18px;
      width: 100%;
    }
    .flatsome-section-title h2 {
      font-size: 16px;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.02em;
      color: #0E2A5C;
      margin: 0;
      white-space: nowrap;
      border-bottom: 2px solid #D61F26;
      padding-bottom: 6px;
    }
    @media (min-width: 768px) {
      .flatsome-section-title h2 {
        font-size: 18px;
      }
    }
    .flatsome-section-title .divider-line {
      flex: 1;
      height: 1px;
      background-color: #E5E7EB;
      margin-top: 2px;
    }

    /* Banner tự trượt: Tỷ lệ chuẩn 300x250 trên điện thoại và 1920x1000 trên máy tính */
    .hero-slider-wrapper {
      position: relative;
      width: 100%;
      overflow: hidden;
      background-color: #0E2A5C;
      border-radius: 8px;
    }

    /* Tỷ lệ Mobile: 300 x 250 (1.2:1) - cân đối tuyệt đối, không mất chữ */
    .hero-aspect-box {
      position: relative;
      width: 100%;
      aspect-ratio: 300 / 250;
      overflow: hidden;
    }

    /* Tỷ lệ Desktop: 1920 x 1000 (1.92:1) */
    @media (min-width: 768px) {
      .hero-aspect-box {
        aspect-ratio: 1920 / 1000;
      }
    }

    .hero-slides-track {
      display: flex;
      width: 100%;
      height: 100%;
      transition: transform 0.65s cubic-bezier(0.4, 0, 0.2, 1);
    }

    .hero-slide-item {
      flex: 0 0 100%;
      width: 100%;
      height: 100%;
      position: relative;
      overflow: hidden;
    }

    /* Vùng an toàn cho nội dung banner: luôn cách xa viền ảnh trên cả Mobile và Desktop */
    .banner-safe-zone {
      position: relative;
      z-index: 10;
      width: 100%;
      height: 100%;
      display: flex;
      align-items: center;
      padding: 20px 26px;
    }

    @media (min-width: 640px) {
      .banner-safe-zone {
        padding: 32px 48px;
      }
    }

    @media (min-width: 1024px) {
      .banner-safe-zone {
        padding: 56px 96px;
      }
    }

    /* Dropdown Menu Desktop chuẩn Flatsome */
    .nav-item-has-dropdown {
      position: relative;
    }
    .nav-dropdown-panel {
      display: none;
      position: absolute;
      top: 100%;
      left: 0;
      z-index: 60;
      background: #FFFFFF;
      border: 1px solid #E5E7EB;
      border-top: 2px solid #D61F26;
      box-shadow: 0 12px 28px rgba(14, 42, 92, 0.14);
      border-radius: 0 0 8px 8px;
    }
    .nav-item-has-dropdown:hover .nav-dropdown-panel {
      display: block;
    }

    /* Thẻ sản phẩm chuẩn Flatsome */
    .flatsome-product-card {
      background: #FFFFFF;
      border: 1px solid #ECEEF2;
      border-radius: 6px;
      overflow: hidden;
      transition: box-shadow 0.25s ease, transform 0.25s ease;
      display: flex;
      flex-direction: column;
      height: 100%;
    }
    .flatsome-product-card:hover {
      box-shadow: 0 8px 22px rgba(14, 42, 92, 0.09);
      transform: translateY(-2px);
    }
    .flatsome-product-img-wrap {
      position: relative;
      width: 100%;
      aspect-ratio: 1 / 1;
      overflow: hidden;
      background-color: #F3F4F6;
    }
    .flatsome-product-img-wrap img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      transition: transform 0.4s ease;
    }
    .flatsome-product-card:hover .flatsome-product-img-wrap img {
      transform: scale(1.05);
    }

    /* Vòng tròn % giảm giá góc trái trên chuẩn Flatsome */
    .flatsome-sale-circle {
      position: absolute;
      top: 8px;
      left: 8px;
      z-index: 10;
      width: 38px;
      height: 38px;
      border-radius: 9999px;
      background-color: #D61F26;
      color: #FFFFFF;
      font-size: 11px;
      font-weight: 700;
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 2px 6px rgba(214, 31, 38, 0.35);
      line-height: 1;
    }

    /* Tên sản phẩm chữ nhỏ chuẩn Flatsome, không cắt mất chữ, không tràn khung */
    .flatsome-product-title {
      font-size: 12.5px;
      line-height: 1.4;
      font-weight: 500;
      color: #1F2937;
      word-break: break-word;
      overflow-wrap: anywhere;
    }
    @media (min-width: 768px) {
      .flatsome-product-title {
        font-size: 13.5px;
      }
    }

    /* Thanh danh mục trang chủ gọn gàng, không ngắt dòng tên danh mục */
    .cat-pill-btn {
      white-space: nowrap;
      flex-shrink: 0;
      transition: all 0.2s ease;
    }

    /* Hiệu ứng rung nhẹ cho nút Hotline nổi */
    @keyframes ringPulse {
      0% { box-shadow: 0 0 0 0 rgba(214, 31, 38, 0.55); }
      70% { box-shadow: 0 0 0 12px rgba(214, 31, 38, 0); }
      100% { box-shadow: 0 0 0 0 rgba(214, 31, 38, 0); }
    }
    .hotline-pulse {
      animation: ringPulse 2s infinite;
    }

    /* Ẩn scrollbar xấu trên thanh cuộn ngang mobile */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }
  </style>
</head>

<body class="bg-white text-gray-800 antialiased">

  <!-- ==================== HEADER (2 HÀNG: TRÊN = LOGO + TÌM KIẾM + GIỎ HÀNG | DƯỚI = DANH MỤC) ==================== -->
  <!-- Không có thanh chỉnh sửa UX Builder, không có nút Gọi Ngay trên header để chống tràn viền -->
  <header class="sticky top-0 z-50 bg-white shadow-sm border-b border-gray-200 w-full">

    <!-- HÀNG TRÊN: Logo gọn nhỏ + Ô tìm kiếm + Giỏ hàng -->
    <div class="border-b border-gray-100">
      <div class="site-container py-2.5 flex items-center justify-between gap-2 sm:gap-4">

        <!-- Nút mở menu trên điện thoại + Logo gọn nhỏ -->
        <div class="flex items-center gap-2 sm:gap-3 shrink-0 min-w-0">
          <button
            type="button"
            id="mobileMenuOpenBtn"
            aria-label="Mở danh mục"
            class="lg:hidden w-9 h-9 flex items-center justify-center rounded-md border border-gray-200 text-brand-navy hover:bg-gray-50 active:scale-95 transition"
          >
            <i class="fa-solid fa-bars text-base"></i>
          </button>

          <a href="#trang-chu" class="flex items-center gap-2 group shrink-0">
            <img
              src="https://drive.google.com/thumbnail?id=1bd_F9fYh3Y-mJKQOfnQoaYcMjEL7igBr&sz=w400"
              data-drive-id="1bd_F9fYh3Y-mJKQOfnQoaYcMjEL7igBr"
              alt="Logo Sắc Màu Nghệ Thuật"
              onerror="handleImgError(this, '1bd_F9fYh3Y-mJKQOfnQoaYcMjEL7igBr', 'SAC MAU')"
              class="h-9 sm:h-11 w-auto max-w-[115px] sm:max-w-[140px] object-contain rounded"
            />
            <div class="hidden sm:flex flex-col leading-tight">
              <span class="text-xs xl:text-sm font-extrabold text-brand-navy tracking-tight">SẮC MÀU NGHỆ THUẬT</span>
              <span class="text-[10px] font-medium text-brand-red">quangcaosacmau.com</span>
            </div>
          </a>
        </div>

        <!-- Thanh tìm kiếm sản phẩm (giữa hàng trên) -->
        <div class="flex-1 max-w-xl min-w-0">
          <form id="headerSearchForm" class="relative flex items-center w-full">
            <input
              type="text"
              id="headerSearchInput"
              placeholder="Tìm bảng hiệu, chữ nổi, hộp đèn, LED..."
              class="w-full h-9 sm:h-10 pl-3.5 pr-10 text-xs sm:text-sm bg-gray-50 border border-gray-300 rounded-full focus:outline-none focus:border-brand-red focus:bg-white transition"
            />
            <button
              type="submit"
              aria-label="Tìm kiếm"
              class="absolute right-1 top-1/2 -translate-y-1/2 w-7 h-7 sm:w-8 sm:h-8 rounded-full bg-brand-red text-white flex items-center justify-center hover:bg-brand-redDark transition"
            >
              <i class="fa-solid fa-magnifying-glass text-xs"></i>
            </button>
          </form>
        </div>

        <!-- Nút Giỏ hàng chuẩn Flatsome (bên phải hàng trên) -->
        <div class="shrink-0">
          <button
            type="button"
            id="cartOpenBtn"
            class="relative flex items-center gap-1.5 sm:gap-2 px-2.5 sm:px-3.5 h-9 sm:h-10 rounded-full border border-gray-200 bg-white hover:border-brand-red hover:text-brand-red text-brand-navy transition"
          >
            <span class="hidden md:inline text-xs font-semibold whitespace-nowrap">Giỏ hàng</span>
            <i class="fa-solid fa-bag-shopping text-sm sm:text-base"></i>
            <span
              id="cartCountBadge"
              class="min-w-[18px] h-[18px] px-1 rounded-full bg-brand-red text-white text-[10px] font-bold flex items-center justify-center"
            >0</span>
          </button>
        </div>

      </div>
    </div>

    <!-- HÀNG DƯỚI: Thanh danh mục điều hướng chính (1 hàng liền mạch trên máy tính, không xuống dòng tên danh mục) -->
    <nav class="hidden lg:block bg-brand-navy text-white w-full">
      <div class="site-container">
        <ul class="flex items-center justify-between gap-1 xl:gap-2 py-0 m-0 list-none">
          <li class="shrink-0">
            <a href="#trang-chu" class="block px-2.5 xl:px-3.5 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase whitespace-nowrap hover:bg-brand-red transition">
              Trang chủ
            </a>
          </li>
          <li class="shrink-0">
            <a href="#gioi-thieu" class="block px-2.5 xl:px-3.5 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase whitespace-nowrap hover:bg-brand-red transition">
              Giới thiệu
            </a>
          </li>

          <!-- Dropdown Dịch vụ / Loại bảng hiệu -->
          <li class="nav-item-has-dropdown shrink-0">
            <a href="#dich-vu" class="flex items-center gap-1 px-2.5 xl:px-3.5 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase whitespace-nowrap hover:bg-brand-red transition">
              <span>Dịch vụ / Loại bảng hiệu</span>
              <i class="fa-solid fa-chevron-down text-[9px]"></i>
            </a>
            <div class="nav-dropdown-panel w-[760px] p-4 text-gray-800">
              <div class="grid grid-cols-3 gap-4">
                <div>
                  <button type="button" onclick="selectCategoryAndScroll('chu-noi')" class="text-left text-xs font-bold uppercase text-brand-red hover:underline mb-1.5 block">
                    Bảng hiệu chữ nổi
                  </button>
                  <ul class="space-y-1 text-xs text-gray-600">
                    <li><a href="#dich-vu" onclick="selectCategoryAndScroll('chu-noi')" class="hover:text-brand-navy block py-0.5">Chữ nổi Mica (có đèn / không đèn)</a></li>
                    <li><a href="#dich-vu" onclick="selectCategoryAndScroll('chu-noi')" class="hover:text-brand-navy block py-0.5">Chữ nổi Inox (vàng gương, trắng xước, đồng...)</a></li>
                    <li><a href="#dich-vu" onclick="selectCategoryAndScroll('chu-noi')" class="hover:text-brand-navy block py-0.5">Chữ nổi Tôn sơn tĩnh điện</a></li>
                    <li><a href="#dich-vu" onclick="selectCategoryAndScroll('chu-noi')" class="hover:text-brand-navy block py-0.5">Chữ nổi Alu</a></li>
                  </ul>
                </div>

                <div>
                  <button type="button" onclick="selectCategoryAndScroll('hop-den')" class="text-left text-xs font-bold uppercase text-brand-red hover:underline mb-1.5 block">
                    Bảng hiệu hộp đèn
                  </button>
                  <ul class="space-y-1 text-xs text-gray-600">
                    <li><a href="#dich-vu" onclick="selectCategoryAndScroll('hop-den')" class="hover:text-brand-navy block py-0.5">Hộp đèn bạt Hiflex / bạt 3M</a></li>
                    <li><a href="#dich-vu" onclick="selectCategoryAndScroll('hop-den')" class="hover:text-brand-navy block py-0.5">Hộp đèn Mica hút nổi (tròn, vuông, elip)</a></li>
                    <li><a href="#dich-vu" onclick="selectCategoryAndScroll('hop-den')" class="hover:text-brand-navy block py-0.5">Hộp đèn siêu mỏng (tranh điện)</a></li>
                    <li><a href="#dich-vu" onclick="selectCategoryAndScroll('hop-den')" class="hover:text-brand-navy block py-0.5">Hộp đèn LED vẫy</a></li>
                  </ul>
                </div>

                <div>
                  <button type="button" onclick="selectCategoryAndScroll('den-led')" class="text-left text-xs font-bold uppercase text-brand-red hover:underline mb-1.5 block">
                    Bảng hiệu đèn LED &amp; Điện tử
                  </button>
                  <ul class="space-y-1 text-xs text-gray-600">
                    <li><a href="#dich-vu" onclick="selectCategoryAndScroll('den-led')" class="hover:text-brand-navy block py-0.5">Bảng hiệu LED ma trận (chạy chữ)</a></li>
                    <li><a href="#dich-vu" onclick="selectCategoryAndScroll('den-led')" class="hover:text-brand-navy block py-0.5">Đèn LED Neon Sign (uốn chữ nghệ thuật)</a></li>
                    <li><a href="#dich-vu" onclick="selectCategoryAndScroll('den-led')" class="hover:text-brand-navy block py-0.5">Màn hình LED quảng cáo</a></li>
                  </ul>
                </div>

                <div>
                  <button type="button" onclick="selectCategoryAndScroll('mat-dung')" class="text-left text-xs font-bold uppercase text-brand-red hover:underline mb-1.5 block">
                    Mặt dựng &amp; Trang trí nội ngoại thất
                  </button>
                  <ul class="space-y-1 text-xs text-gray-600">
                    <li><a href="#dich-vu" onclick="selectCategoryAndScroll('mat-dung')" class="hover:text-brand-navy block py-0.5">Ốp mặt dựng Alu (Aluminium)</a></li>
                    <li><a href="#dich-vu" onclick="selectCategoryAndScroll('mat-dung')" class="hover:text-brand-navy block py-0.5">Vách ngăn CNC / Cắt khắc Laser</a></li>
                    <li><a href="#dich-vu" onclick="selectCategoryAndScroll('mat-dung')" class="hover:text-brand-navy block py-0.5">Tranh dán tường, decal kính văn phòng</a></li>
                  </ul>
                </div>

                <div class="col-span-2">
                  <button type="button" onclick="selectCategoryAndScroll('nganh-nghe')" class="text-left text-xs font-bold uppercase text-brand-red hover:underline mb-1.5 block">
                    Dịch vụ theo ngành nghề
                  </button>
                  <ul class="grid grid-cols-2 gap-x-4 gap-y-1 text-xs text-gray-600">
                    <li><a href="#dich-vu" onclick="selectCategoryAndScroll('nganh-nghe')" class="hover:text-brand-navy block py-0.5">Bảng hiệu Spa / Thẩm mỹ viện</a></li>
                    <li><a href="#dich-vu" onclick="selectCategoryAndScroll('nganh-nghe')" class="hover:text-brand-navy block py-0.5">Bảng hiệu Quán Cafe / Trà sữa / Nhà hàng</a></li>
                    <li><a href="#dich-vu" onclick="selectCategoryAndScroll('nganh-nghe')" class="hover:text-brand-navy block py-0.5">Bảng hiệu Shop thời trang / Showroom</a></li>
                    <li><a href="#dich-vu" onclick="selectCategoryAndScroll('nganh-nghe')" class="hover:text-brand-navy block py-0.5">Bảng hiệu Công ty / Văn phòng / Nhà xưởng</a></li>
                  </ul>
                </div>
              </div>
            </div>
          </li>

          <!-- Dropdown Dự án đã làm -->
          <li class="nav-item-has-dropdown shrink-0">
            <a href="#du-an" class="flex items-center gap-1 px-2.5 xl:px-3.5 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase whitespace-nowrap hover:bg-brand-red transition">
              <span>Dự án đã làm</span>
              <i class="fa-solid fa-chevron-down text-[9px]"></i>
            </a>
            <div class="nav-dropdown-panel w-64 py-2 text-gray-800">
              <a href="#du-an" class="block px-4 py-2 text-xs hover:bg-gray-50 hover:text-brand-red">Bảng hiệu mặt tiền / Mặt dựng Alu</a>
              <a href="#du-an" class="block px-4 py-2 text-xs hover:bg-gray-50 hover:text-brand-red">Hộp đèn / LED vẫy</a>
              <a href="#du-an" class="block px-4 py-2 text-xs hover:bg-gray-50 hover:text-brand-red">Backdrop lễ tân / Văn phòng</a>
              <a href="#du-an" class="block px-4 py-2 text-xs hover:bg-gray-50 hover:text-brand-red">Chữ nổi nghệ thuật / Neon Sign</a>
            </div>
          </li>

          <li class="shrink-0">
            <a href="#bang-gia" class="block px-2.5 xl:px-3.5 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase whitespace-nowrap hover:bg-brand-red transition">
              Bảng giá
            </a>
          </li>
          <li class="shrink-0">
            <a href="#tin-tuc" class="block px-2.5 xl:px-3.5 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase whitespace-nowrap hover:bg-brand-red transition">
              Tin tức
            </a>
          </li>
          <li class="shrink-0">
            <a href="#lien-he" class="block px-2.5 xl:px-3.5 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase whitespace-nowrap hover:bg-brand-red transition">
              Liên hệ
            </a>
          </li>
        </ul>
      </div>
    </nav>

    <!-- HÀNG DANH MỤC NHANH DÀNH CHO ĐIỆN THOẠI (cuộn ngang mượt, không tràn khung) -->
    <div class="lg:hidden bg-brand-navy text-white border-t border-white/10">
      <div class="flex items-center overflow-x-auto no-scrollbar px-2 py-2 gap-1.5">
        <a href="#trang-chu" class="cat-pill-btn px-2.5 py-1 rounded text-[11px] font-semibold uppercase bg-white/10 hover:bg-brand-red">Trang chủ</a>
        <a href="#gioi-thieu" class="cat-pill-btn px-2.5 py-1 rounded text-[11px] font-semibold uppercase bg-white/10 hover:bg-brand-red">Giới thiệu</a>
        <a href="#dich-vu" class="cat-pill-btn px-2.5 py-1 rounded text-[11px] font-semibold uppercase bg-brand-red">Dịch vụ / Bảng hiệu</a>
        <a href="#du-an" class="cat-pill-btn px-2.5 py-1 rounded text-[11px] font-semibold uppercase bg-white/10 hover:bg-brand-red">Dự án đã làm</a>
        <a href="#bang-gia" class="cat-pill-btn px-2.5 py-1 rounded text-[11px] font-semibold uppercase bg-white/10 hover:bg-brand-red">Bảng giá</a>
        <a href="#tin-tuc" class="cat-pill-btn px-2.5 py-1 rounded text-[11px] font-semibold uppercase bg-white/10 hover:bg-brand-red">Tin tức</a>
        <a href="#lien-he" class="cat-pill-btn px-2.5 py-1 rounded text-[11px] font-semibold uppercase bg-white/10 hover:bg-brand-red">Liên hệ</a>
      </div>
    </div>
  </header>

  <!-- ==================== DRAWER MENU TRÊN ĐIỆN THOẠI ==================== -->
  <div id="mobileMenuOverlay" class="fixed inset-0 bg-black/50 z-[70] hidden"></div>
  <aside id="mobileMenuDrawer" class="fixed top-0 left-0 h-full w-[82%] max-w-[320px] bg-white z-[80] shadow-2xl transform -translate-x-full transition-transform duration-300 flex flex-col">
    <div class="p-4 border-b border-gray-200 flex items-center justify-between bg-brand-navy text-white">
      <div class="flex items-center gap-2 min-w-0">
        <img
          src="https://drive.google.com/thumbnail?id=1bd_F9fYh3Y-mJKQOfnQoaYcMjEL7igBr&sz=w200"
          alt="Logo"
          onerror="handleImgError(this, '1bd_F9fYh3Y-mJKQOfnQoaYcMjEL7igBr', 'SM')"
          class="h-8 w-auto bg-white rounded p-0.5 object-contain"
        />
        <span class="text-xs font-bold truncate">SẮC MÀU NGHỆ THUẬT</span>
      </div>
      <button type="button" id="mobileMenuCloseBtn" aria-label="Đóng menu" class="w-8 h-8 flex items-center justify-center rounded-full hover:bg-white/15">
        <i class="fa-solid fa-xmark text-base"></i>
      </button>
    </div>

    <div class="flex-1 overflow-y-auto p-3 space-y-1 text-sm">
      <a href="#trang-chu" onclick="closeMobileMenu()" class="block px-3 py-2.5 rounded-md font-semibold text-gray-800 hover:bg-gray-100">TRANG CHỦ</a>
      <a href="#gioi-thieu" onclick="closeMobileMenu()" class="block px-3 py-2.5 rounded-md font-semibold text-gray-800 hover:bg-gray-100">GIỚI THIỆU</a>

      <!-- Mục xổ xuống Dịch vụ -->
      <div class="border border-gray-100 rounded-md overflow-hidden">
        <button type="button" onclick="toggleMobileSub('subDichVu')" class="w-full flex items-center justify-between px-3 py-2.5 font-semibold text-brand-red bg-gray-50">
          <span>DỊCH VỤ / LOẠI BẢNG HIỆU</span>
          <i class="fa-solid fa-chevron-down text-xs"></i>
        </button>
        <div id="subDichVu" class="px-3 py-2 space-y-2 text-xs bg-white">
          <button type="button" onclick="selectCategoryAndScroll('chu-noi'); closeMobileMenu();" class="block w-full text-left py-1.5 font-semibold text-brand-navy hover:text-brand-red">1. Bảng hiệu chữ nổi (Mica, Inox, Tôn, Alu)</button>
          <button type="button" onclick="selectCategoryAndScroll('hop-den'); closeMobileMenu();" class="block w-full text-left py-1.5 font-semibold text-brand-navy hover:text-brand-red">2. Bảng hiệu hộp đèn (Hiflex, Hút nổi, Siêu mỏng, LED vẫy)</button>
          <button type="button" onclick="selectCategoryAndScroll('den-led'); closeMobileMenu();" class="block w-full text-left py-1.5 font-semibold text-brand-navy hover:text-brand-red">3. Bảng hiệu đèn LED &amp; Điện tử</button>
          <button type="button" onclick="selectCategoryAndScroll('mat-dung'); closeMobileMenu();" class="block w-full text-left py-1.5 font-semibold text-brand-navy hover:text-brand-red">4. Mặt dựng &amp; Trang trí nội ngoại thất</button>
          <button type="button" onclick="selectCategoryAndScroll('nganh-nghe'); closeMobileMenu();" class="block w-full text-left py-1.5 font-semibold text-brand-navy hover:text-brand-red">5. Dịch vụ theo ngành nghề (Spa, Cafe, Shop, Công ty)</button>
        </div>
      </div>

      <a href="#du-an" onclick="closeMobileMenu()" class="block px-3 py-2.5 rounded-md font-semibold text-gray-800 hover:bg-gray-100">DỰ ÁN ĐÃ LÀM</a>
      <a href="#bang-gia" onclick="closeMobileMenu()" class="block px-3 py-2.5 rounded-md font-semibold text-gray-800 hover:bg-gray-100">BẢNG GIÁ</a>
      <a href="#tin-tuc" onclick="closeMobileMenu()" class="block px-3 py-2.5 rounded-md font-semibold text-gray-800 hover:bg-gray-100">TIN TỨC</a>
      <a href="#lien-he" onclick="closeMobileMenu()" class="block px-3 py-2.5 rounded-md font-semibold text-gray-800 hover:bg-gray-100">LIÊN HỆ</a>
    </div>

    <div class="p-4 bg-gray-50 border-t border-gray-200 text-xs text-gray-600 space-y-1">
      <div class="font-bold text-brand-navy">446 Ngô Quyền, An Hải, Đà Nẵng</div>
      <div>Hotline / Zalo: <a href="tel:0905535579" class="font-bold text-brand-red">0905.535.579</a></div>
    </div>
  </aside>

  <!-- ==================== NỘI DUNG CHÍNH ==================== -->
  <main id="trang-chu" class="w-full overflow-x-hidden">

    <!-- ==================== 1. BANNER TỰ TRƯỢT 3 GIÂY (1920x1000 PC | 300x250 MOBILE) ==================== -->
    <section class="site-container pt-3 pb-4">
      <div id="heroSlider" class="hero-slider-wrapper shadow-md">
        <div class="hero-aspect-box">
          <div id="heroSlidesTrack" class="hero-slides-track">

            <!-- BANNER 1 -->
            <div class="hero-slide-item bg-gradient-to-br from-[#0B1F47] via-[#13326B] to-[#8C141A]">
              <!-- Ảnh nền bên phải tạo chiều sâu, luôn nằm gọn trong khung banner -->
              <img
                src="https://drive.google.com/thumbnail?id=1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut&sz=w1400"
                alt="Thi công bảng hiệu chữ nổi chuyên nghiệp"
                onerror="handleImgError(this, '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut', 'BANNER 1')"
                class="absolute inset-0 w-full h-full object-cover opacity-35 mix-blend-luminosity"
              />
              <div class="absolute inset-0 bg-gradient-to-r from-[#091A3B]/95 via-[#0E2A5C]/80 to-[#0E2A5C]/45"></div>

              <!-- Vùng an toàn: chữ nổi bật và luôn cách xa 4 viền ảnh trên cả Mobile (300x250) và PC (1920x1000) -->
              <div class="banner-safe-zone">
                <div class="w-full grid grid-cols-1 md:grid-cols-12 gap-4 lg:gap-8 items-center">
                  <div class="md:col-span-7 text-white space-y-2 sm:space-y-3 lg:space-y-5">
                    <div class="text-[10px] sm:text-xs lg:text-sm font-bold tracking-widest uppercase text-amber-400">
                      QUẢNG CÁO SẮC MÀU NGHỆ THUẬT • ĐÀ NẴNG
                    </div>
                    <h1 class="text-base sm:text-2xl md:text-3xl lg:text-5xl font-extrabold leading-tight drop-shadow-md">
                      THIẾT KẾ &amp; THI CÔNG<br />
                      <span class="text-amber-400">BẢNG HIỆU QUẢNG CÁO</span> TRỌN GÓI
                    </h1>
                    <p class="text-[11px] sm:text-xs md:text-sm lg:text-base text-gray-100 leading-relaxed max-w-xl">
                      Chuyên chữ nổi Mica, Inox 304, Hộp đèn LED, Mặt dựng Alu bền đẹp. Khảo sát tận nơi — Thiết kế 3D miễn phí — Thi công nhanh đúng tiến độ.
                    </p>
                    <div class="pt-1 sm:pt-2 flex flex-wrap items-center gap-2 sm:gap-3">
                      <a href="#bao-gia-form" class="inline-flex items-center gap-1.5 px-3.5 py-2 sm:px-5 sm:py-2.5 lg:px-7 lg:py-3 rounded-md bg-brand-red hover:bg-brand-redDark text-white text-[11px] sm:text-xs lg:text-sm font-bold shadow-lg transition">
                        <span>Nhận Báo Giá Ngay</span>
                        <i class="fa-solid fa-arrow-right text-[10px]"></i>
                      </a>
                      <a href="#dich-vu" class="inline-flex items-center gap-1.5 px-3 py-2 sm:px-4 sm:py-2.5 lg:px-6 lg:py-3 rounded-md border border-white/70 text-white hover:bg-white hover:text-brand-navy text-[11px] sm:text-xs lg:text-sm font-semibold transition">
                        <span>Xem Sản Phẩm</span>
                      </a>
                    </div>
                  </div>

                  <!-- Khung ảnh minh họa bên phải trên máy tính (nằm trọn bên trong banner, cách xa viền) -->
                  <div class="hidden md:flex md:col-span-5 justify-end">
                    <div class="w-full max-w-[380px] lg:max-w-[460px] aspect-[4/3] rounded-xl overflow-hidden border-4 border-white/25 shadow-2xl bg-white/10">
                      <img
                        src="https://drive.google.com/thumbnail?id=1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc&sz=w900"
                        alt="Công trình mặt dựng Alu Sắc Màu Nghệ Thuật"
                        onerror="handleImgError(this, '1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc', 'DU AN')"
                        class="w-full h-full object-cover"
                      />
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <!-- BANNER 2 -->
            <div class="hero-slide-item bg-gradient-to-br from-[#7F1217] via-[#B81D24] to-[#0E2A5C]">
              <img
                src="https://drive.google.com/thumbnail?id=1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z&sz=w1400"
                alt="Thi công đèn LED Neon Sign và màn hình LED"
                onerror="handleImgError(this, '1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z', 'BANNER 2')"
                class="absolute inset-0 w-full h-full object-cover opacity-30 mix-blend-luminosity"
              />
              <div class="absolute inset-0 bg-gradient-to-r from-[#5E0B10]/95 via-[#9E161D]/82 to-[#0E2A5C]/65"></div>

              <!-- Vùng an toàn: chữ nổi bật và luôn cách xa 4 viền ảnh -->
              <div class="banner-safe-zone">
                <div class="w-full grid grid-cols-1 md:grid-cols-12 gap-4 lg:gap-8 items-center">
                  <div class="md:col-span-7 text-white space-y-2 sm:space-y-3 lg:space-y-5">
                    <div class="text-[10px] sm:text-xs lg:text-sm font-bold tracking-widest uppercase text-amber-300">
                      XƯỞNG GIA CÔNG TRỰC TIẾP • GIÁ GỐC TẠI XƯỞNG
                    </div>
                    <h2 class="text-base sm:text-2xl md:text-3xl lg:text-5xl font-extrabold leading-tight drop-shadow-md">
                      NÂNG TẦM THƯƠNG HIỆU<br />
                      <span class="text-amber-300">SẮC NÉT TỪNG CHI TIẾT</span>
                    </h2>
                    <p class="text-[11px] sm:text-xs md:text-sm lg:text-base text-gray-100 leading-relaxed max-w-xl">
                      Đa dạng giải pháp cho Spa, Quán Cafe, Showroom, Văn phòng, Công ty. Bảo hành dài hạn — Tư vấn tận tâm tại 446 Ngô Quyền, Đà Nẵng.
                    </p>
                    <div class="pt-1 sm:pt-2 flex flex-wrap items-center gap-2 sm:gap-3">
                      <a href="#du-an" class="inline-flex items-center gap-1.5 px-3.5 py-2 sm:px-5 sm:py-2.5 lg:px-7 lg:py-3 rounded-md bg-amber-400 hover:bg-amber-300 text-brand-navy text-[11px] sm:text-xs lg:text-sm font-extrabold shadow-lg transition">
                        <span>Xem Dự Án Thực Tế</span>
                        <i class="fa-solid fa-arrow-right text-[10px]"></i>
                      </a>
                      <a href="tel:0905535579" class="inline-flex items-center gap-1.5 px-3 py-2 sm:px-4 sm:py-2.5 lg:px-6 lg:py-3 rounded-md border border-white/75 text-white hover:bg-white hover:text-brand-navy text-[11px] sm:text-xs lg:text-sm font-semibold transition">
                        <i class="fa-solid fa-phone text-[10px]"></i>
                        <span>0905.535.579</span>
                      </a>
                    </div>
                  </div>

                  <!-- Khung ảnh minh họa bên phải trên máy tính -->
                  <div class="hidden md:flex md:col-span-5 justify-end">
                    <div class="w-full max-w-[380px] lg:max-w-[460px] aspect-[4/3] rounded-xl overflow-hidden border-4 border-white/25 shadow-2xl bg-white/10">
                      <img
                        src="https://drive.google.com/thumbnail?id=1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6&sz=w900"
                        alt="Backdrop lễ tân văn phòng Sắc Màu Nghệ Thuật"
                        onerror="handleImgError(this, '1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6', 'BACKDROP')"
                        class="w-full h-full object-cover"
                      />
                    </div>
                  </div>
                </div>
              </div>
            </div>

          </div>

          <!-- Nút chuyển slide trái/phải gọn gàng sát rìa ngoài -->
          <button
            type="button"
            id="prevSlideBtn"
            aria-label="Banner trước"
            class="absolute left-1.5 sm:left-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-9 sm:h-9 rounded-full bg-black/35 hover:bg-brand-red text-white flex items-center justify-center transition"
          >
            <i class="fa-solid fa-chevron-left text-xs"></i>
          </button>
          <button
            type="button"
            id="nextSlideBtn"
            aria-label="Banner tiếp theo"
            class="absolute right-1.5 sm:right-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-9 sm:h-9 rounded-full bg-black/35 hover:bg-brand-red text-white flex items-center justify-center transition"
          >
            <i class="fa-solid fa-chevron-right text-xs"></i>
          </button>

          <!-- Chấm chỉ báo slide -->
          <div class="absolute bottom-2.5 sm:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
            <button type="button" onclick="goToSlide(0)" class="hero-dot w-5 h-1.5 rounded-full bg-amber-400 transition-all" aria-label="Slide 1"></button>
            <button type="button" onclick="goToSlide(1)" class="hero-dot w-2 h-1.5 rounded-full bg-white/60 transition-all" aria-label="Slide 2"></button>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== 2. GIỚI THIỆU CÔNG TY (CHUẨN ROW FLATSOME) ==================== -->
    <section id="gioi-thieu" class="site-container py-6">
      <div class="flatsome-section-title">
        <h2>Giới thiệu</h2>
        <div class="divider-line"></div>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-center bg-brand-light border border-gray-100 rounded-lg p-4 sm:p-6">
        <div class="lg:col-span-7 space-y-3">
          <h3 class="text-base sm:text-lg font-extrabold text-brand-navy leading-snug">
            CÔNG TY TNHH QUẢNG CÁO THƯƠNG MẠI VÀ DỊCH VỤ SẮC MÀU NGHỆ THUẬT
          </h3>
          <p class="text-xs sm:text-sm text-gray-600 leading-relaxed">
            Với nhiều năm kinh nghiệm trong lĩnh vực quảng cáo tại Đà Nẵng và khu vực miền Trung, <strong>Quảng Cáo Sắc Màu Nghệ Thuật</strong> (<code>quangcaosacmau.com</code>) trực tiếp tư vấn, thiết kế và gia công trọn gói các dòng bảng hiệu chữ nổi Mica, Inox 304, Alu, hộp đèn hút nổi, màn hình LED, đèn Neon Sign nghệ thuật và ốp mặt dựng Aluminium.
          </p>
          <p class="text-xs sm:text-sm text-gray-600 leading-relaxed">
            Sở hữu xưởng sản xuất hiện đại ngay tại <strong>446 Ngô Quyền, An Hải, Đà Nẵng</strong>, chúng tôi cam kết mức giá gốc tận xưởng, vật liệu chính hãng, thẩm mỹ sắc nét và chế độ bảo hành chu đáo cho mọi công trình.
          </p>

          <div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5 pt-2">
            <div class="bg-white rounded-md p-2.5 border border-gray-100 text-center">
              <div class="text-base sm:text-lg font-extrabold text-brand-red">10+ Năm</div>
              <div class="text-[11px] text-gray-500">Kinh nghiệm thi công</div>
            </div>
            <div class="bg-white rounded-md p-2.5 border border-gray-100 text-center">
              <div class="text-base sm:text-lg font-extrabold text-brand-navy">100%</div>
              <div class="text-[11px] text-gray-500">Gia công tại xưởng</div>
            </div>
            <div class="bg-white rounded-md p-2.5 border border-gray-100 text-center">
              <div class="text-base sm:text-lg font-extrabold text-brand-red">Miễn phí</div>
              <div class="text-[11px] text-gray-500">Khảo sát &amp; Thiết kế</div>
            </div>
            <div class="bg-white rounded-md p-2.5 border border-gray-100 text-center">
              <div class="text-base sm:text-lg font-extrabold text-brand-navy">Bảo hành</div>
              <div class="text-[11px] text-gray-500">12 - 36 tháng</div>
            </div>
          </div>
        </div>

        <div class="lg:col-span-5 grid grid-cols-2 gap-2.5">
          <div class="rounded-lg overflow-hidden aspect-[4/3] bg-gray-200">
            <img
              src="https://drive.google.com/thumbnail?id=1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy&sz=w600"
              alt="Chữ nổi inox vàng đồng 304"
              onerror="handleImgError(this, '1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy', 'INOX 304')"
              class="w-full h-full object-cover"
            />
          </div>
          <div class="rounded-lg overflow-hidden aspect-[4/3] bg-gray-200">
            <img
              src="https://drive.google.com/thumbnail?id=1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN&sz=w600"
              alt="Thi công ốp mặt dựng Alu"
              onerror="handleImgError(this, '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN', 'MAT DUNG ALU')"
              class="w-full h-full object-cover"
            />
          </div>
          <div class="rounded-lg overflow-hidden aspect-[4/3] bg-gray-200">
            <img
              src="https://drive.google.com/thumbnail?id=1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk&sz=w600"
              alt="Hộp đèn hút nổi mica"
              onerror="handleImgError(this, '1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk', 'HOP DEN MICA')"
              class="w-full h-full object-cover"
            />
          </div>
          <div class="rounded-lg overflow-hidden aspect-[4/3] bg-gray-200">
            <img
              src="https://drive.google.com/thumbnail?id=1_Ybj3TjwIs4Pt_HQz9I20V0a46Vo7R6e&sz=w600"
              alt="Chữ nổi nghệ thuật"
              onerror="handleImgError(this, '1_Ybj3TjwIs4Pt_HQz9I20V0a46Vo7R6e', 'CHU NOI')"
              class="w-full h-full object-cover"
            />
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== 3. DỊCH VỤ / LOẠI BẢNG HIỆU (SẢN PHẨM CHUẨN FLATSOME) ==================== -->
    <section id="dich-vu" class="site-container py-6">
      <div class="flatsome-section-title">
        <h2>Dịch vụ / Loại bảng hiệu</h2>
        <div class="divider-line"></div>
      </div>

      <!-- Thanh lọc danh mục trang chủ: chữ nhỏ gọn, viết liền không xuống dòng tên danh mục -->
      <div id="categoryFilterBar" class="flex flex-wrap items-center gap-1.5 sm:gap-2 mb-5">
        <button type="button" data-cat="all" class="cat-filter-btn cat-pill-btn px-3 py-1.5 rounded-md text-[11px] sm:text-xs font-semibold bg-brand-red text-white border border-brand-red">
          Tất cả dịch vụ (18)
        </button>
        <button type="button" data-cat="chu-noi" class="cat-filter-btn cat-pill-btn px-3 py-1.5 rounded-md text-[11px] sm:text-xs font-semibold bg-gray-50 text-gray-700 border border-gray-200 hover:border-brand-red hover:text-brand-red">
          Bảng hiệu chữ nổi
        </button>
        <button type="button" data-cat="hop-den" class="cat-filter-btn cat-pill-btn px-3 py-1.5 rounded-md text-[11px] sm:text-xs font-semibold bg-gray-50 text-gray-700 border border-gray-200 hover:border-brand-red hover:text-brand-red">
          Bảng hiệu hộp đèn
        </button>
        <button type="button" data-cat="den-led" class="cat-filter-btn cat-pill-btn px-3 py-1.5 rounded-md text-[11px] sm:text-xs font-semibold bg-gray-50 text-gray-700 border border-gray-200 hover:border-brand-red hover:text-brand-red">
          Bảng hiệu đèn LED &amp; Điện tử
        </button>
        <button type="button" data-cat="mat-dung" class="cat-filter-btn cat-pill-btn px-3 py-1.5 rounded-md text-[11px] sm:text-xs font-semibold bg-gray-50 text-gray-700 border border-gray-200 hover:border-brand-red hover:text-brand-red">
          Mặt dựng &amp; Trang trí nội ngoại thất
        </button>
        <button type="button" data-cat="nganh-nghe" class="cat-filter-btn cat-pill-btn px-3 py-1.5 rounded-md text-[11px] sm:text-xs font-semibold bg-gray-50 text-gray-700 border border-gray-200 hover:border-brand-red hover:text-brand-red">
          Dịch vụ theo ngành nghề
        </button>
      </div>

      <!-- Thông báo kết quả tìm kiếm (nếu có) -->
      <div id="searchResultNotice" class="hidden mb-4 p-3 rounded-md bg-blue-50 border border-blue-200 text-xs sm:text-sm text-brand-navy flex items-center justify-between gap-2">
        <span id="searchResultText"></span>
        <button type="button" onclick="clearSearchFilter()" class="text-brand-red font-semibold hover:underline whitespace-nowrap">Xem tất cả</button>
      </div>

      <!-- Khu vực render các nhóm sản phẩm (2 cột trên điện thoại, 3 cột tablet, 4 cột máy tính) -->
      <div id="productSectionsContainer" class="space-y-8"></div>
    </section>

    <!-- ==================== 4. DỰ ÁN ĐÃ LÀM ==================== -->
    <section id="du-an" class="site-container py-6">
      <div class="flatsome-section-title">
        <h2>Dự án đã làm</h2>
        <div class="divider-line"></div>
      </div>

      <div id="projectsGrid" class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-4"></div>
    </section>

    <!-- ==================== 5. BẢNG GIÁ THAM KHẢO ==================== -->
    <section id="bang-gia" class="site-container py-6">
      <div class="flatsome-section-title">
        <h2>Bảng giá tham khảo</h2>
        <div class="divider-line"></div>
      </div>

      <div class="bg-white border border-gray-200 rounded-lg overflow-hidden shadow-sm">
        <div class="overflow-x-auto">
          <table class="w-full text-left border-collapse min-w-[560px]">
            <thead>
              <tr class="bg-brand-navy text-white text-xs sm:text-sm">
                <th class="py-3 px-4 font-semibold">Hạng mục thi công</th>
                <th class="py-3 px-4 font-semibold">Quy cách vật liệu</th>
                <th class="py-3 px-4 font-semibold text-right">Đơn giá tham khảo</th>
                <th class="py-3 px-4 font-semibold text-center">Bảo hành</th>
              </tr>
            </thead>
            <tbody class="divide-y divide-gray-100 text-xs sm:text-sm text-gray-700">
              <tr class="hover:bg-gray-50">
                <td class="py-3 px-4 font-semibold text-brand-navy">Chữ nổi Mica đèn LED</td>
                <td class="py-3 px-4">Mica Đài Loan 2-3mm, hông uốn nổi, LED Hàn Quốc</td>
                <td class="py-3 px-4 text-right font-bold text-brand-red">1.250.000đ - 1.850.000đ/m²</td>
                <td class="py-3 px-4 text-center">24 tháng</td>
              </tr>
              <tr class="hover:bg-gray-50">
                <td class="py-3 px-4 font-semibold text-brand-navy">Chữ nổi Inox 304 vàng gương / đồng</td>
                <td class="py-3 px-4">Inox 304 dày 0.8-1mm, cắt Fiber Laser, sáng chân LED</td>
                <td class="py-3 px-4 text-right font-bold text-brand-red">2.800.000đ - 3.900.000đ/m²</td>
                <td class="py-3 px-4 text-center">36 tháng</td>
              </tr>
              <tr class="hover:bg-gray-50">
                <td class="py-3 px-4 font-semibold text-brand-navy">Ốp mặt dựng Alu (Aluminium)</td>
                <td class="py-3 px-4">Alu Alcorest / Trieuchen 3mm, khung sắt kẽm 25x25</td>
                <td class="py-3 px-4 text-right font-bold text-brand-red">580.000đ - 850.000đ/m²</td>
                <td class="py-3 px-4 text-center">24 tháng</td>
              </tr>
              <tr class="hover:bg-gray-50">
                <td class="py-3 px-4 font-semibold text-brand-navy">Hộp đèn Mica hút nổi (40x60cm)</td>
                <td class="py-3 px-4">Mica Đài Loan hút nổi 2 mặt, viền nhôm sơn tĩnh điện</td>
                <td class="py-3 px-4 text-right font-bold text-brand-red">1.050.000đ - 1.450.000đ/bộ</td>
                <td class="py-3 px-4 text-center">12 tháng</td>
              </tr>
              <tr class="hover:bg-gray-50">
                <td class="py-3 px-4 font-semibold text-brand-navy">Hộp đèn bạt Hiflex / bạt 3M</td>
                <td class="py-3 px-4">Khung sắt mạ kẽm, bạt in KTS UV sắc nét, đèn LED thanh</td>
                <td class="py-3 px-4 text-right font-bold text-brand-red">490.000đ - 1.150.000đ/m²</td>
                <td class="py-3 px-4 text-center">12 tháng</td>
              </tr>
              <tr class="hover:bg-gray-50">
                <td class="py-3 px-4 font-semibold text-brand-navy">Đèn LED Neon Sign &amp; LED Ma Trận</td>
                <td class="py-3 px-4">LED Silicon 12V uốn theo thiết kế / Module P10 ngoài trời</td>
                <td class="py-3 px-4 text-right font-bold text-brand-red">Liên hệ đo thực tế</td>
                <td class="py-3 px-4 text-center">12 - 24 tháng</td>
              </tr>
            </tbody>
          </table>
        </div>
        <div class="bg-gray-50 px-4 py-3 text-[11px] sm:text-xs text-gray-500 flex flex-wrap items-center justify-between gap-2">
          <span>* Đơn giá mang tính tham khảo và có thể tối ưu tốt hơn theo diện tích thực tế.</span>
          <a href="#bao-gia-form" class="text-brand-red font-bold hover:underline">Gửi kích thước nhận báo giá chi tiết &rarr;</a>
        </div>
      </div>
    </section>

    <!-- ==================== 6. DANH MỤC CÁC BÀI VIẾT / TIN TỨC TRANG CHỦ ==================== -->
    <section id="tin-tuc" class="site-container py-6">
      <div class="flatsome-section-title">
        <h2>Tin tức &amp; Kiến thức quảng cáo</h2>
        <div class="divider-line"></div>
      </div>

      <div id="newsGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4"></div>
    </section>

    <!-- ==================== 7. FORM YÊU CẦU BÁO GIÁ + GOOGLE MAP + FANPAGE FACEBOOK ==================== -->
    <section id="lien-he" class="site-container py-6">
      <div class="flatsome-section-title">
        <h2>Yêu cầu báo giá &amp; Liên hệ</h2>
        <div class="divider-line"></div>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-12 gap-5">

        <!-- CỘT 1: FORM YÊU CẦU & BÁO GIÁ TRANG CHỦ -->
        <div id="bao-gia-form" class="lg:col-span-4 bg-brand-light border border-gray-200 rounded-lg p-4 sm:p-5 flex flex-col justify-between">
          <div>
            <h3 class="text-sm sm:text-base font-bold text-brand-navy uppercase mb-1">Gửi yêu cầu báo giá nhanh</h3>
            <p class="text-xs text-gray-500 mb-4">Để lại thông tin, kỹ thuật viên sẽ gọi tư vấn và khảo sát miễn phí trong 15 phút.</p>

            <form id="quoteRequestForm" class="space-y-3">
              <div>
                <label class="block text-xs font-semibold text-gray-700 mb-1">Họ và tên *</label>
                <input type="text" id="qName" required placeholder="Nhập họ tên của bạn" class="w-full px-3 py-2 text-xs sm:text-sm bg-white border border-gray-300 rounded-md focus:outline-none focus:border-brand-red" />
              </div>
              <div>
                <label class="block text-xs font-semibold text-gray-700 mb-1">Số điện thoại / Zalo *</label>
                <input type="tel" id="qPhone" required placeholder="VD: 0905.xxx.xxx" class="w-full px-3 py-2 text-xs sm:text-sm bg-white border border-gray-300 rounded-md focus:outline-none focus:border-brand-red" />
              </div>
              <div>
                <label class="block text-xs font-semibold text-gray-700 mb-1">Loại bảng hiệu quan tâm</label>
                <select id="qService" class="w-full px-3 py-2 text-xs sm:text-sm bg-white border border-gray-300 rounded-md focus:outline-none focus:border-brand-red">
                  <option value="Bảng hiệu chữ nổi (Mica / Inox / Tôn / Alu)">Bảng hiệu chữ nổi (Mica / Inox / Tôn / Alu)</option>
                  <option value="Bảng hiệu hộp đèn (Hiflex / Hút nổi / Siêu mỏng / LED vẫy)">Bảng hiệu hộp đèn (Hiflex / Hút nổi / Siêu mỏng / LED vẫy)</option>
                  <option value="Bảng hiệu đèn LED & Điện tử (Ma trận / Neon Sign / Màn hình LED)">Bảng hiệu đèn LED &amp; Điện tử</option>
                  <option value="Mặt dựng Alu & Trang trí nội ngoại thất (CNC / Tranh 3D)">Mặt dựng Alu &amp; Trang trí nội ngoại thất</option>
                  <option value="Thi công trọn gói theo ngành nghề (Spa / Cafe / Shop / Công ty)">Thi công trọn gói theo ngành nghề</option>
                </select>
              </div>
              <div>
                <label class="block text-xs font-semibold text-gray-700 mb-1">Kích thước dự kiến / Ghi chú</label>
                <textarea id="qNote" rows="3" placeholder="VD: Ngang 4m x cao 1.2m, cần lắp đặt tại quận Sơn Trà..." class="w-full px-3 py-2 text-xs sm:text-sm bg-white border border-gray-300 rounded-md focus:outline-none focus:border-brand-red resize-none"></textarea>
              </div>
              <button type="submit" class="w-full py-2.5 rounded-md bg-brand-red hover:bg-brand-redDark text-white text-xs sm:text-sm font-bold uppercase tracking-wide transition shadow-sm">
                Gửi Yêu Cầu Báo Giá
              </button>
            </form>
          </div>
        </div>

        <!-- CỘT 2: BẢN ĐỒ GOOGLE MAP (446 NGÔ QUYỀN, AN HẢI, ĐÀ NẴNG) -->
        <div class="lg:col-span-4 bg-white border border-gray-200 rounded-lg overflow-hidden flex flex-col">
          <div class="px-4 py-3 bg-brand-navy text-white flex items-center justify-between">
            <span class="text-xs sm:text-sm font-bold uppercase flex items-center gap-2">
              <i class="fa-solid fa-location-dot text-amber-400"></i>
              Bản đồ Google Maps
            </span>
            <a
              href="https://www.google.com/maps/search/?api=1&query=446+Ng%C3%B4+Quy%E1%BB%81n,+An+H%E1%BA%A3i,+%C4%90%C3%A0+N%E1%BA%B5ng"
              target="_blank"
              rel="noopener noreferrer"
              class="text-[11px] text-amber-300 hover:underline whitespace-nowrap"
            >
              Chỉ đường &rarr;
            </a>
          </div>
          <div class="flex-1 min-h-[300px] bg-gray-100 relative">
            <iframe
              title="Bản đồ 446 Ngô Quyền, An Hải, Đà Nẵng"
              src="https://maps.google.com/maps?q=446+Ng%C3%B4+Quy%E1%BB%81n,+An+H%E1%BA%A3i,+%C4%90%C3%A0+N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
              class="w-full h-full min-h-[300px] border-0"
              loading="lazy"
              referrerpolicy="no-referrer-when-downgrade"
            ></iframe>
          </div>
          <div class="px-4 py-2.5 bg-gray-50 border-t border-gray-100 text-xs text-gray-600">
            <strong>Địa chỉ:</strong> 446 Ngô Quyền, An Hải, Đà Nẵng
          </div>
        </div>

        <!-- CỘT 3: FANPAGE FACEBOOK TRANG CHỦ -->
        <div class="lg:col-span-4 bg-white border border-gray-200 rounded-lg overflow-hidden flex flex-col">
          <div class="px-4 py-3 bg-[#1877F2] text-white flex items-center justify-between">
            <span class="text-xs sm:text-sm font-bold uppercase flex items-center gap-2">
              <i class="fa-brands fa-facebook"></i>
              Fanpage Facebook
            </span>
            <a
              href="https://www.facebook.com/sacmauquangcao/"
              target="_blank"
              rel="noopener noreferrer"
              class="text-[11px] text-white/90 hover:underline whitespace-nowrap"
            >
              Mở Fanpage &rarr;
            </a>
          </div>

          <div class="p-3 flex-1 flex flex-col justify-between gap-3">
            <!-- Nhúng chính thức Facebook Page Plugin -->
            <div class="w-full overflow-hidden rounded border border-gray-100 bg-gray-50 flex justify-center">
              <iframe
                title="Fanpage Quảng Cáo Sắc Màu Nghệ Thuật"
                src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fsacmauquangcao%2F&tabs=timeline&width=340&height=260&small_header=false&adapt_container_width=true&hide_cover=false&show_facepile=true"
                width="340"
                height="260"
                style="border:none;overflow:hidden;max-width:100%;"
                scrolling="no"
                frameborder="0"
                allowfullscreen="true"
                allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share"
              ></iframe>
            </div>

            <!-- Thẻ kết nối nhanh Fanpage (đảm bảo luôn đẹp ngay cả khi trình duyệt chặn iframe Facebook) -->
            <div class="flex items-center justify-between gap-2 p-2.5 rounded-md bg-blue-50/70 border border-blue-100">
              <div class="flex items-center gap-2.5 min-w-0">
                <img
                  src="https://drive.google.com/thumbnail?id=1bd_F9fYh3Y-mJKQOfnQoaYcMjEL7igBr&sz=w200"
                  alt="Logo Fanpage"
                  onerror="handleImgError(this, '1bd_F9fYh3Y-mJKQOfnQoaYcMjEL7igBr', 'SM')"
                  class="w-10 h-10 rounded-full object-contain bg-white border border-blue-200 p-0.5 shrink-0"
                />
                <div class="min-w-0">
                  <div class="text-xs font-bold text-brand-navy truncate">Quảng Cáo Sắc Màu Nghệ Thuật</div>
                  <div class="text-[11px] text-gray-500 truncate">facebook.com/sacmauquangcao</div>
                </div>
              </div>
              <a
                href="https://www.facebook.com/sacmauquangcao/"
                target="_blank"
                rel="noopener noreferrer"
                class="shrink-0 px-3 py-1.5 rounded bg-[#1877F2] hover:bg-blue-700 text-white text-[11px] font-bold transition"
              >
                Theo dõi
              </a>
            </div>
          </div>
        </div>

      </div>
    </section>

  </main>

  <!-- ==================== FOOTER CHUẨN FLATSOME ==================== -->
  <footer class="bg-brand-navy text-gray-200 mt-8 border-t-4 border-brand-red">
    <div class="site-container py-8 sm:py-10">
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6 text-xs sm:text-sm">

        <!-- Cột 1: Thông tin công ty -->
        <div class="space-y-2.5">
          <div class="flex items-center gap-2.5">
            <img
              src="https://drive.google.com/thumbnail?id=1bd_F9fYh3Y-mJKQOfnQoaYcMjEL7igBr&sz=w300"
              alt="Logo Sắc Màu Nghệ Thuật"
              onerror="handleImgError(this, '1bd_F9fYh3Y-mJKQOfnQoaYcMjEL7igBr', 'SM')"
              class="h-10 w-auto bg-white rounded p-1 object-contain"
            />
            <div class="font-bold text-white text-xs leading-snug">
              CÔNG TY TNHH QUẢNG CÁO THƯƠNG MẠI VÀ DỊCH VỤ SẮC MÀU NGHỆ THUẬT
            </div>
          </div>
          <p class="text-xs text-gray-300 leading-relaxed">
            Đơn vị thiết kế, gia công và thi công bảng hiệu quảng cáo chuyên nghiệp hàng đầu tại Đà Nẵng.
          </p>
          <ul class="space-y-1.5 text-xs text-gray-300">
            <li><i class="fa-solid fa-location-dot text-amber-400 mr-2"></i>446 Ngô Quyền, An Hải, Đà Nẵng</li>
            <li><i class="fa-solid fa-phone text-amber-400 mr-2"></i>Hotline / Zalo: <a href="tel:0905535579" class="font-bold text-white hover:text-amber-400">0905.535.579</a></li>
            <li><i class="fa-solid fa-globe text-amber-400 mr-2"></i>Website: <a href="https://quangcaosacmau.com" class="hover:text-amber-400">quangcaosacmau.com</a></li>
            <li><i class="fa-solid fa-file-invoice text-amber-400 mr-2"></i>MST: 0401553957</li>
          </ul>
        </div>

        <!-- Cột 2: Dịch vụ chính -->
        <div>
          <h4 class="text-white font-bold uppercase text-xs tracking-wider mb-3 pb-1.5 border-b border-white/15">Dịch vụ bảng hiệu</h4>
          <ul class="space-y-2 text-xs text-gray-300">
            <li><a href="#dich-vu" onclick="selectCategoryAndScroll('chu-noi')" class="hover:text-amber-400 transition">Bảng hiệu chữ nổi Mica, Inox, Tôn, Alu</a></li>
            <li><a href="#dich-vu" onclick="selectCategoryAndScroll('hop-den')" class="hover:text-amber-400 transition">Bảng hiệu hộp đèn Hiflex, Hút nổi, Siêu mỏng</a></li>
            <li><a href="#dich-vu" onclick="selectCategoryAndScroll('den-led')" class="hover:text-amber-400 transition">Bảng hiệu đèn LED ma trận, Neon Sign, Màn hình LED</a></li>
            <li><a href="#dich-vu" onclick="selectCategoryAndScroll('mat-dung')" class="hover:text-amber-400 transition">Ốp mặt dựng Alu, Vách CNC, Tranh 3D</a></li>
            <li><a href="#dich-vu" onclick="selectCategoryAndScroll('nganh-nghe')" class="hover:text-amber-400 transition">Bảng hiệu Spa, Cafe, Shop, Công ty</a></li>
          </ul>
        </div>

        <!-- Cột 3: Hỗ trợ khách hàng -->
        <div>
          <h4 class="text-white font-bold uppercase text-xs tracking-wider mb-3 pb-1.5 border-b border-white/15">Liên kết nhanh</h4>
          <ul class="space-y-2 text-xs text-gray-300">
            <li><a href="#gioi-thieu" class="hover:text-amber-400 transition">Giới thiệu công ty</a></li>
            <li><a href="#du-an" class="hover:text-amber-400 transition">Dự án đã thi công</a></li>
            <li><a href="#bang-gia" class="hover:text-amber-400 transition">Bảng giá thi công bảng hiệu</a></li>
            <li><a href="#tin-tuc" class="hover:text-amber-400 transition">Tin tức &amp; Tư vấn thiết kế</a></li>
            <li><a href="#bao-gia-form" class="hover:text-amber-400 transition">Yêu cầu khảo sát &amp; báo giá</a></li>
          </ul>
        </div>

        <!-- Cột 4: Giờ làm việc & Mạng xã hội -->
        <div>
          <h4 class="text-white font-bold uppercase text-xs tracking-wider mb-3 pb-1.5 border-b border-white/15">Giờ làm việc</h4>
          <ul class="space-y-1.5 text-xs text-gray-300 mb-4">
            <li>Thứ 2 - Thứ 7: 07:30 - 18:00</li>
            <li>Chủ nhật: Hỗ trợ tư vấn &amp; khảo sát hẹn trước</li>
            <li>Hỗ trợ Zalo / Hotline 24/7: <strong class="text-amber-400">0905.535.579</strong></li>
          </ul>
          <div class="flex items-center gap-2.5">
            <a href="https://www.facebook.com/sacmauquangcao/" target="_blank" rel="noopener noreferrer" aria-label="Facebook" class="w-9 h-9 rounded-full bg-[#1877F2] text-white flex items-center justify-center hover:scale-105 transition">
              <i class="fa-brands fa-facebook-f text-sm"></i>
            </a>
            <a href="https://zalo.me/0905535579" target="_blank" rel="noopener noreferrer" aria-label="Zalo" class="w-9 h-9 rounded-full bg-[#0068FF] text-white flex items-center justify-center text-[11px] font-extrabold hover:scale-105 transition">
              Zalo
            </a>
            <a href="tel:0905535579" aria-label="Hotline" class="w-9 h-9 rounded-full bg-brand-red text-white flex items-center justify-center hover:scale-105 transition">
              <i class="fa-solid fa-phone text-sm"></i>
            </a>
          </div>
        </div>

      </div>
    </div>

    <div class="bg-[#091C3E] py-3 text-center text-[11px] sm:text-xs text-gray-400 px-3">
      © 2026 CÔNG TY TNHH QUẢNG CÁO THƯƠNG MẠI VÀ DỊCH VỤ SẮC MÀU NGHỆ THUẬT — quangcaosacmau.com. All rights reserved.
    </div>
  </footer>

  <!-- ==================== CÁC NÚT LIÊN HỆ NỔI BẬT (ZALO, FACEBOOK, HOTLINE) ==================== -->
  <div class="fixed bottom-4 right-3 sm:bottom-6 sm:right-5 z-40 flex flex-col items-end gap-2.5">
    <!-- Facebook -->
    <a
      href="https://www.facebook.com/sacmauquangcao/"
      target="_blank"
      rel="noopener noreferrer"
      aria-label="Chat Facebook Fanpage"
      class="group flex items-center gap-2 bg-[#1877F2] hover:bg-blue-700 text-white rounded-full shadow-lg p-2.5 sm:px-3.5 sm:py-2.5 transition"
    >
      <i class="fa-brands fa-facebook-messenger text-base sm:text-lg w-5 text-center"></i>
      <span class="hidden sm:inline text-xs font-bold whitespace-nowrap">Facebook</span>
    </a>

    <!-- Zalo -->
    <a
      href="https://zalo.me/0905535579"
      target="_blank"
      rel="noopener noreferrer"
      aria-label="Chat Zalo 0905.535.579"
      class="group flex items-center gap-2 bg-[#0068FF] hover:bg-blue-600 text-white rounded-full shadow-lg p-2.5 sm:px-3.5 sm:py-2.5 transition"
    >
      <span class="font-extrabold text-[11px] w-5 text-center leading-none">Zalo</span>
      <span class="hidden sm:inline text-xs font-bold whitespace-nowrap">Chat Zalo</span>
    </a>

    <!-- Hotline -->
    <a
      href="tel:0905535579"
      aria-label="Gọi Hotline 0905.535.579"
      class="hotline-pulse flex items-center gap-2 bg-brand-red hover:bg-brand-redDark text-white rounded-full shadow-xl px-3 py-2.5 sm:px-4 sm:py-2.5 transition"
    >
      <i class="fa-solid fa-phone-volume text-sm sm:text-base"></i>
      <span class="text-xs sm:text-sm font-extrabold whitespace-nowrap">0905.535.579</span>
    </a>
  </div>

  <!-- ==================== DRAWER GIỎ HÀNG FLATSOME ==================== -->
  <div id="cartOverlay" class="fixed inset-0 bg-black/50 z-[70] hidden"></div>
  <aside id="cartDrawer" class="fixed top-0 right-0 h-full w-[88%] max-w-[380px] bg-white z-[80] shadow-2xl transform translate-x-full transition-transform duration-300 flex flex-col">
    <div class="p-4 border-b border-gray-200 flex items-center justify-between bg-brand-navy text-white">
      <h3 class="text-sm font-bold uppercase tracking-wide">Giỏ hàng dự toán</h3>
      <button type="button" id="cartCloseBtn" aria-label="Đóng giỏ hàng" class="w-8 h-8 flex items-center justify-center rounded-full hover:bg-white/15">
        <i class="fa-solid fa-xmark"></i>
      </button>
    </div>

    <div id="cartItemsList" class="flex-1 overflow-y-auto p-4 space-y-3"></div>

    <div class="p-4 border-t border-gray-200 bg-gray-50 space-y-3">
      <div class="flex items-center justify-between text-sm">
        <span class="font-semibold text-gray-700">Tạm tính:</span>
        <span id="cartTotalAmount" class="font-extrabold text-brand-red text-base">0đ</span>
      </div>
      <a href="#bao-gia-form" onclick="closeCartAndFillNote()" class="block w-full text-center py-2.5 rounded-md bg-brand-red hover:bg-brand-redDark text-white text-xs sm:text-sm font-bold uppercase transition">
        Gửi đơn yêu cầu báo giá
      </a>
    </div>
  </aside>

  <!-- ==================== MODAL XEM NHANH SẢN PHẨM / BÀI VIẾT ==================== -->
  <div id="detailModal" class="fixed inset-0 z-[90] hidden items-center justify-center p-3 sm:p-5 bg-black/60">
    <div class="bg-white rounded-xl max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl relative">
      <button
        type="button"
        onclick="closeDetailModal()"
        aria-label="Đóng cửa sổ"
        class="sticky top-3 float-right mr-3 mt-3 z-10 w-8 h-8 rounded-full bg-gray-100 hover:bg-brand-red hover:text-white text-gray-700 flex items-center justify-center transition"
      >
        <i class="fa-solid fa-xmark"></i>
      </button>
      <div id="detailModalBody" class="p-4 sm:p-6 clear-both"></div>
    </div>
  </div>

  <!-- ==================== THÔNG BÁO TOAST (KHÔNG DÙNG ALERT) ==================== -->
  <div id="toastBox" class="fixed top-20 left-1/2 -translate-x-1/2 z-[100] hidden bg-brand-navy text-white px-4 py-2.5 rounded-lg shadow-xl text-xs sm:text-sm font-medium border-l-4 border-amber-400 max-w-[92vw] text-center"></div>

  <!-- ==================== JAVASCRIPT DỮ LIỆU & TƯƠNG TÁC ==================== -->
  <script>
    // =========================================================================
    // 1. HÀM XỬ LÝ ẢNH GOOGLE DRIVE AN TOÀN (CÓ FALLBACK TỰ ĐỘNG)
    // =========================================================================
    function getDriveImgUrl(id, size = 800) {
      return `https://drive.google.com/thumbnail?id=${id}&sz=w${size}`;
    }

    function handleImgError(imgEl, driveId, fallbackLabel) {
      try {
        const step = Number(imgEl.dataset.errStep || 0);
        if (step === 0 && driveId) {
          imgEl.dataset.errStep = '1';
          imgEl.src = `https://lh3.googleusercontent.com/d/${driveId}=w800`;
        } else {
          imgEl.onerror = null;
          const text = encodeURIComponent(fallbackLabel || 'Quang Cao Sac Mau');
          imgEl.src = `https://placehold.co/600x600/f1f5f9/0e2a5c?text=${text}`;
        }
      } catch (err) {
        imgEl.onerror = null;
      }
    }

    // =========================================================================
    // 2. DỮ LIỆU DANH MỤC & 18 SẢN PHẨM CHUẨN THEO ẢNH GOOGLE DRIVE THỰC TẾ
    // =========================================================================
    const categoryGroups = [
      { id: 'chu-noi', name: 'Bảng hiệu chữ nổi' },
      { id: 'hop-den', name: 'Bảng hiệu hộp đèn' },
      { id: 'den-led', name: 'Bảng hiệu đèn LED & Điện tử' },
      { id: 'mat-dung', name: 'Mặt dựng & Trang trí nội ngoại thất' },
      { id: 'nganh-nghe', name: 'Dịch vụ theo ngành nghề' }
    ];

    const productsData = [
      // --- Bảng hiệu chữ nổi ---
      {
        id: 'sp-1',
        category: 'chu-noi',
        subLabel: 'Chữ nổi Mica (có đèn / không đèn)',
        name: 'Chữ nổi mica vàng, viền inox vàng gương',
        driveId: '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut',
        oldPrice: 1850000,
        salePrice: 1550000,
        discount: 16,
        unit: '/m²',
        desc: 'Gia công mặt Mica Đài Loan màu vàng sắc nét kết hợp viền Inox vàng gương sang trọng, có thể lắp đèn LED hắt sáng mặt nổi bật cả ngày lẫn đêm.'
      },
      {
        id: 'sp-2',
        category: 'chu-noi',
        subLabel: 'Chữ nổi Inox (vàng gương, trắng xước, đồng...)',
        name: 'Chữ nổi inox vàng đồng 304',
        driveId: '1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy',
        oldPrice: 3600000,
        salePrice: 2950000,
        discount: 18,
        unit: '/m²',
        desc: 'Inox 304 cao cấp chống gỉ sét tuyệt đối ngoài trời, cắt Laser Fiber chuẩn xác, bề mặt bóng gương sang trọng phù hợp mặt tiền công ty, showroom.'
      },
      {
        id: 'sp-3',
        category: 'chu-noi',
        subLabel: 'Chữ nổi Tôn sơn tĩnh điện',
        name: 'Chữ Tôn Sơn Tĩnh Điện',
        driveId: '1TshEeIrMXrAU_l5PWq8F-oRKmQSUlcOV',
        oldPrice: 2200000,
        salePrice: 1850000,
        discount: 16,
        unit: '/m²',
        desc: 'Kết cấu tôn mạ kẽm bền bỉ, sơn tĩnh điện màu theo nhận diện thương hiệu, chuyên dùng cho bộ chữ kích thước lớn trên nóc tòa nhà, nhà xưởng.'
      },
      {
        id: 'sp-4',
        category: 'chu-noi',
        subLabel: 'Chữ nổi Alu',
        name: 'Chữ nổi Alu',
        driveId: '11x4Xh18vRUX0F8TfJ6fsrQTIcqeaw48K',
        oldPrice: 1450000,
        salePrice: 1200000,
        discount: 17,
        unit: '/m²',
        desc: 'Chữ nổi Aluminium trọng lượng nhẹ, chịu nắng mưa tốt, đa dạng màu sắc và chi phí tiết kiệm cho cửa hàng, đại lý.'
      },

      // --- Bảng hiệu hộp đèn ---
      {
        id: 'sp-5',
        category: 'hop-den',
        subLabel: 'Hộp đèn bạt Hiflex / bạt 3M',
        name: 'Hộp đèn in bạt Hiflex',
        driveId: '1ZEvhtp7yak4WrE_QgIMjtqWc6b2pjO0i',
        oldPrice: 650000,
        salePrice: 520000,
        discount: 20,
        unit: '/m²',
        desc: 'Khung sắt hộp mạ kẽm chắc chắn, căng bạt Hiflex hoặc bạt 3M xuyên sáng sắc nét, hệ thống đèn LED chiếu sáng đều, tiết kiệm điện.'
      },
      {
        id: 'sp-6',
        category: 'hop-den',
        subLabel: 'Hộp đèn Mica hút nổi (tròn, vuông, elip)',
        name: 'Hộp đèn hút nổi mica chữ nhật 40cmx60cm',
        driveId: '1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk',
        oldPrice: 1350000,
        salePrice: 1120000,
        discount: 17,
        unit: '/bộ',
        desc: 'Hộp đèn 2 mặt Mica Đài Loan hút nổi kích thước 40cmx60cm (nhận làm tròn, vuông, elip theo yêu cầu), khung nhôm định hình bền đẹp, thu hút khách đi đường.'
      },
      {
        id: 'sp-7',
        category: 'hop-den',
        subLabel: 'Hộp đèn siêu mỏng (tranh điện)',
        name: 'Hộp đèn siêu mỏng',
        driveId: '1yuCXyWds67pZro1BWb9Nutx4vB1TJnV_',
        oldPrice: 1650000,
        salePrice: 1390000,
        discount: 16,
        unit: '/bộ',
        desc: 'Thiết kế tranh điện siêu mỏng chỉ 1.5 - 2cm, ánh sáng LED dẫn sáng mịn đẹp, thay nội dung poster dễ dàng cho quán trà sữa, nhà hàng, spa.'
      },
      {
        id: 'sp-8',
        category: 'hop-den',
        subLabel: 'Hộp đèn LED vẫy',
        name: 'Hộp Đèn LED Vẫy',
        driveId: '1ytxsaMb693Imk16HhcQ5TDHgAbn2kpY8',
        oldPrice: 1950000,
        salePrice: 1650000,
        discount: 15,
        unit: '/bộ',
        desc: 'Bảng LED vẫy 2 mặt hiệu ứng nhấp nháy nổi bật về đêm, tiết kiệm điện năng, gia tăng khả năng nhận diện cửa hàng từ xa.'
      },

      // --- Bảng hiệu đèn LED & Điện tử ---
      {
        id: 'sp-9',
        category: 'den-led',
        subLabel: 'Bảng hiệu LED ma trận (chạy chữ)',
        name: 'Biển LED ma trận',
        driveId: '1-IwyYV303hzGkMaMufQrhDC9A6xWaV0E',
        oldPrice: 6800000,
        salePrice: 5900000,
        discount: 13,
        unit: '/m²',
        desc: 'Biển điện tử LED ma trận ngoài trời chống nước, dễ dàng thay đổi nội dung chạy chữ quảng cáo, khuyến mãi ngay trên điện thoại hoặc máy tính.'
      },
      {
        id: 'sp-10',
        category: 'den-led',
        subLabel: 'Đèn LED Neon Sign (uốn chữ nghệ thuật)',
        name: 'Thi công đèn Neon Sign LED',
        driveId: '1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z',
        oldPrice: 1750000,
        salePrice: 1450000,
        discount: 17,
        unit: '/bộ',
        desc: 'Uốn chữ nghệ thuật, logo bằng dây LED Neon Silicon 12V an toàn, không tỏa nhiệt, ánh sáng rực rỡ cực hút khách check-in cho quán cafe, bar, shop.'
      },
      {
        id: 'sp-11',
        category: 'den-led',
        subLabel: 'Màn hình LED quảng cáo',
        name: 'Màn hình LED quảng cáo',
        driveId: '1USMMiH87hI6eHzomjhOg3mscwjYdpV3t',
        oldPrice: 14500000,
        salePrice: 12500000,
        discount: 14,
        unit: '/m²',
        desc: 'Thi công màn hình LED Full Color trong nhà và ngoài trời độ phân giải cao, trình chiếu video quảng cáo sống động, vận hành bền bỉ 24/7.'
      },

      // --- Mặt dựng & Trang trí nội ngoại thất ---
      {
        id: 'sp-12',
        category: 'mat-dung',
        subLabel: 'Ốp mặt dựng Alu (Aluminium)',
        name: 'Thi công tấm ALu',
        driveId: '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN',
        oldPrice: 780000,
        salePrice: 650000,
        discount: 17,
        unit: '/m²',
        desc: 'Ốp mặt dựng Aluminium phẳng đẹp, phay gấp góc chuẩn kỹ thuật, khung sắt hộp mạ kẽm chịu gió bão tốt cho mặt tiền cửa hàng, tòa nhà.'
      },
      {
        id: 'sp-13',
        category: 'mat-dung',
        subLabel: 'Vách ngăn CNC / Cắt khắc Laser',
        name: 'Vách ngăn CNC',
        driveId: '1PJ9_XZlkv3TxRKt6_VQ69kOn0x-ayG3u',
        oldPrice: 1400000,
        salePrice: 1150000,
        discount: 18,
        unit: '/m²',
        desc: 'Gia công cắt khắc CNC, Laser hoa văn sắc nét trên gỗ MDF, nhựa PVC Foam, Mica, Alu tạo điểm nhấn thẩm mỹ tinh tế cho văn phòng, nhà ở, spa.'
      },
      {
        id: 'sp-14',
        category: 'mat-dung',
        subLabel: 'Tranh dán tường, decal kính văn phòng',
        name: 'Tranh Dán Tường 3D',
        driveId: '1gEF5dyPZVWtx-t0U232AD8dkFRMuYv0Z',
        oldPrice: 320000,
        salePrice: 250000,
        discount: 22,
        unit: '/m²',
        desc: 'In tranh dán tường 3D công nghệ UV sắc nét, bền màu, chống ẩm mốc và thi công dán decal mờ, decal logo kính văn phòng chuyên nghiệp.'
      },

      // --- Dịch vụ theo ngành nghề ---
      {
        id: 'sp-15',
        category: 'nganh-nghe',
        subLabel: 'Bảng hiệu Spa / Thẩm mỹ viện',
        name: 'Bảng Quảng Cáo Spa',
        driveId: '1yrluJrYy9eBha9EyjVqXCHSfitifufGi',
        oldPrice: 9500000,
        salePrice: 8200000,
        discount: 14,
        unit: '/gói',
        desc: 'Thiết kế sang trọng, tinh tế chuẩn phong cách Spa & Thẩm mỹ viện với mặt dựng Alu/lam sóng kết hợp chữ nổi Inox vàng gương phát sáng.'
      },
      {
        id: 'sp-16',
        category: 'nganh-nghe',
        subLabel: 'Bảng hiệu Quán Cafe / Trà sữa / Nhà hàng',
        name: 'Bảng hiệu Quán Cafe',
        driveId: '1uFmzVZ9x3yK2OGv_9tN_Z2J33XV3Z8eC',
        oldPrice: 7800000,
        salePrice: 6600000,
        discount: 15,
        unit: '/gói',
        desc: 'Phong cách trẻ trung, nổi bật, kết hợp chữ nổi Mica đèn LED, hộp đèn hút nổi và đèn Neon Sign tạo không gian thu hút khách hàng.'
      },
      {
        id: 'sp-17',
        category: 'nganh-nghe',
        subLabel: 'Bảng hiệu Shop thời trang / Showroom',
        name: 'Bảng hiệu Shop thời trang',
        driveId: '1TCAAv9Svq_kbrKWU32xEGsK7FveSN614',
        oldPrice: 8900000,
        salePrice: 7500000,
        discount: 16,
        unit: '/gói',
        desc: 'Thi công bảng hiệu mặt tiền đẳng cấp giúp tôn vinh phong cách thương hiệu thời trang, showroom với ánh sáng chuẩn thẩm mỹ.'
      },
      {
        id: 'sp-18',
        category: 'nganh-nghe',
        subLabel: 'Bảng hiệu Công ty / Văn phòng / Nhà xưởng',
        name: 'Bảng hiệu Công ty',
        driveId: '1C0Z2-gJ7DzmXoYHUz5zqADlBntYW5nOY',
        oldPrice: 5500000,
        salePrice: 4700000,
        discount: 15,
        unit: '/gói',
        desc: 'Nhận làm trọn gói biển tên công ty Inox ăn mòn, biển Mica, bảng mặt tiền nhà xưởng và backdrop văn phòng đúng quy chuẩn.'
      }
    ];

    // =========================================================================
    // 3. DỮ LIỆU 4 DỰ ÁN ĐÃ LÀM (ẢNH GOOGLE DRIVE THỰC TẾ)
    // =========================================================================
    const projectsData = [
      {
        id: 'da-1',
        group: 'Bảng hiệu mặt tiền / Mặt dựng Alu',
        name: 'Quán sữa chua cô Tây',
        driveId: '1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc',
        desc: 'Thi công trọn gói mặt dựng Alu kết hợp bộ chữ nổi Mica phát sáng nổi bật cho mặt tiền Quán sữa chua cô Tây.'
      },
      {
        id: 'da-2',
        group: 'Hộp đèn / LED vẫy',
        name: 'Văn phòng bảo hiểm nhân thọ Hàn Quốc',
        driveId: '1mR0MMFVFvYr_hPUG0iqEz0XckK0kWJBb',
        desc: 'Thi công hệ thống bảng hộp đèn, biển vẫy nhận diện thương hiệu sắc nét, chuẩn màu cho Văn phòng bảo hiểm nhân thọ Hàn Quốc.'
      },
      {
        id: 'da-3',
        group: 'Backdrop lễ tân / Văn phòng',
        name: 'Backdrop Quầy Lễ Tân',
        driveId: '1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6',
        desc: 'Thiết kế và lắp đặt vách Backdrop Quầy Lễ Tân sang trọng kết hợp logo chữ nổi sắc nét tạo ấn tượng chuyên nghiệp.'
      },
      {
        id: 'da-4',
        group: 'Chữ nổi nghệ thuật / Neon Sign',
        name: 'Chữ nổi nghệ thuật',
        driveId: '1_Ybj3TjwIs4Pt_HQz9I20V0a46Vo7R6e',
        desc: 'Gia công bộ chữ nổi nghệ thuật phối ánh sáng LED thẩm mỹ cao, bền đẹp và thu hút mọi góc nhìn.'
      }
    ];

    // =========================================================================
    // 4. DỮ LIỆU DANH MỤC BÀI VIẾT / TIN TỨC TRANG CHỦ
    // =========================================================================
    const newsData = [
      {
        id: 'tin-1',
        date: '18/12/2026',
        driveId: '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut',
        title: 'Nên chọn chữ nổi Mica hay Inox 304 cho bảng hiệu ngoài trời tại Đà Nẵng?',
        excerpt: 'Phân tích độ bền, khả năng chịu gió biển, tính thẩm mỹ và chi phí giữa chữ nổi Mica và Inox 304 giúp chủ shop chọn đúng vật liệu.',
        content: 'Khí hậu ven biển Đà Nẵng có độ ẩm và hơi muối cao, do đó việc lựa chọn vật liệu bảng hiệu rất quan trọng. Chữ nổi Mica Đài Loan có ưu điểm màu sắc đa dạng, xuyên sáng cực đẹp vào ban đêm và giá thành hợp lý. Trong khi đó, chữ nổi Inox 304 vàng gương hoặc trắng xước lại vượt trội về độ bền chống gỉ sét và vẻ ngoài sang trọng. Giải pháp tối ưu nhất hiện nay là kết hợp mặt Mica kết hợp viền Inox 304 để vừa bền bỉ vừa phát sáng rực rỡ.'
      },
      {
        id: 'tin-2',
        date: '12/12/2026',
        driveId: '1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk',
        title: 'Kinh nghiệm làm hộp đèn Mica hút nổi bền đẹp, thu hút khách đi đường',
        excerpt: 'Hộp đèn hút nổi 40x60cm hoặc tròn giúp tăng gấp đôi khả năng nhận diện cửa hàng vào buổi tối với mức đầu tư cực kỳ tiết kiệm.',
        content: 'Hộp đèn Mica hút nổi là lựa chọn không thể thiếu cho các quán cafe, trà sữa, spa và shop thời trang nằm trên tuyến phố đông đúc. Để hộp đèn bền đẹp, nên chọn Mica Đài Loan dày tối thiểu 2mm, viền nhôm định hình chống nước và nguồn đèn LED 12V chất lượng cao. Tại Quảng Cáo Sắc Màu Nghệ Thuật, chúng tôi hỗ trợ thiết kế miễn phí và lắp đặt tận nơi nhanh chóng.'
      },
      {
        id: 'tin-3',
        date: '05/12/2026',
        driveId: '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN',
        title: 'Quy trình thi công ốp mặt dựng Alu đạt chuẩn kỹ thuật và thẩm mỹ',
        excerpt: 'Tìm hiểu các bước khảo sát, hàn khung sắt mạ kẽm, phay gấp tấm Aluminium và xử lý keo silicon chống thấm chuẩn xưởng.',
        content: 'Một mặt dựng Alu đẹp không chỉ nằm ở chất lượng tấm Aluminium mà còn phụ thuộc lớn vào tay nghề thợ hàn khung và phay góc. Khung xương cần dùng sắt hộp mạ kẽm hàn chắc chắn, khoảng cách xương đều để bề mặt không bị gợn sóng. Các đường ron nối được đi keo silicon chuyên dụng giúp chống thấm nước mưa hiệu quả và giữ mặt tiền luôn phẳng phiu nhiều năm.'
      },
      {
        id: 'tin-4',
        date: '28/11/2026',
        driveId: '1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z',
        title: 'Xu hướng trang trí quán Cafe & Spa với đèn LED Neon Sign nghệ thuật',
        excerpt: 'Cách bố trí câu slogan và logo bằng đèn LED Neon Silicon 12V tạo góc check-in ấn tượng giúp khách hàng tự quảng bá cho quán.',
        content: 'Đèn LED Neon Sign thế hệ mới sử dụng ống Silicon dẻo kết hợp LED 12V vừa an toàn, không nóng, tiết kiệm điện vừa dễ dàng uốn theo mọi kiểu chữ nghệ thuật. Đặt một bộ Neon Sign ở khu vực quầy pha chế hoặc tường check-in sẽ giúp quán Cafe, Trà sữa, Spa trở nên nổi bật hơn hẳn trên mạng xã hội.'
      }
    ];

    // =========================================================================
    // 5. TRẠNG THÁI ỨNG DỤNG (FILTER, SEARCH, CART, SLIDER)
    // =========================================================================
    let activeCategory = 'all';
    let searchKeyword = '';
    let cart = [];
    let currentSlide = 0;
    const totalSlides = 2;
    let sliderTimer = null;

    function formatVND(amount) {
      return amount.toLocaleString('vi-VN') + '₫';
    }

    // =========================================================================
    // 6. RENDER SẢN PHẨM CHUẨN FLATSOME (2 CỘT MOBILE, 4 CỘT PC)
    // =========================================================================
    function renderProductCard(product) {
      return `
        <article class="flatsome-product-card">
          <div class="flatsome-product-img-wrap cursor-pointer" onclick="openProductModal('${product.id}')">
            <span class="flatsome-sale-circle">-${product.discount}%</span>
            <img
              src="${getDriveImgUrl(product.driveId, 700)}"
              alt="${product.name}"
              loading="lazy"
              onerror="handleImgError(this, '${product.driveId}', '${product.name}')"
            />
          </div>
          <div class="p-2.5 sm:p-3 flex flex-col flex-1 justify-between gap-2">
            <div>
              <div class="text-[10px] text-gray-400 leading-tight mb-1 break-words">${product.subLabel}</div>
              <h4
                onclick="openProductModal('${product.id}')"
                class="flatsome-product-title cursor-pointer hover:text-brand-red transition"
              >
                ${product.name}
              </h4>
            </div>

            <div class="space-y-2 pt-1 border-t border-gray-50">
              <div class="flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5">
                <span class="text-[10.5px] sm:text-xs text-gray-400 line-through">${formatVND(product.oldPrice)}</span>
                <span class="text-xs sm:text-sm font-bold text-brand-red">${formatVND(product.salePrice)}<span class="text-[10px] font-normal text-gray-500">${product.unit}</span></span>
              </div>
              <button
                type="button"
                onclick="addToCart('${product.id}')"
                class="w-full py-1.5 px-2 rounded bg-gray-100 hover:bg-brand-navy hover:text-white text-brand-navy text-[11px] font-semibold transition flex items-center justify-center gap-1"
              >
                <i class="fa-solid fa-cart-plus text-[10px]"></i>
                <span>Thêm dự toán</span>
              </button>
            </div>
          </div>
        </article>
      `;
    }

    function renderProducts() {
      const container = document.getElementById('productSectionsContainer');
      const searchNotice = document.getElementById('searchResultNotice');
      const searchNoticeText = document.getElementById('searchResultText');

      const kw = searchKeyword.trim().toLowerCase();

      if (kw) {
        const matched = productsData.filter(p =>
          p.name.toLowerCase().includes(kw) ||
          p.subLabel.toLowerCase().includes(kw) ||
          p.desc.toLowerCase().includes(kw)
        );
        searchNotice.classList.remove('hidden');
        searchNoticeText.textContent = `Tìm thấy ${matched.length} sản phẩm cho từ khóa "${searchKeyword}"`;

        if (matched.length === 0) {
          container.innerHTML = `
            <div class="text-center py-10 bg-gray-50 rounded-lg border border-gray-200 text-sm text-gray-500">
              Không tìm thấy sản phẩm phù hợp. Vui lòng thử từ khóa khác hoặc liên hệ Hotline <strong class="text-brand-red">0905.535.579</strong>.
            </div>
          `;
          return;
        }

        container.innerHTML = `
          <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-3 sm:gap-4">
            ${matched.map(renderProductCard).join('')}
          </div>
        `;
        return;
      }

      searchNotice.classList.add('hidden');

      const groupsToShow = activeCategory === 'all'
        ? categoryGroups
        : categoryGroups.filter(g => g.id === activeCategory);

      container.innerHTML = groupsToShow.map(group => {
        const items = productsData.filter(p => p.category === group.id);
        return `
          <div>
            <div class="flex items-center justify-between gap-2 mb-3 pb-1.5 border-b border-gray-200">
              <h3 class="text-xs sm:text-sm font-bold uppercase text-brand-navy tracking-wide">
                ${group.name}
              </h3>
              <span class="text-[11px] text-gray-400 whitespace-nowrap">${items.length} sản phẩm</span>
            </div>
            <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-3 sm:gap-4">
              ${items.map(renderProductCard).join('')}
            </div>
          </div>
        `;
      }).join('');
    }

    // =========================================================================
    // 7. RENDER DỰ ÁN ĐÃ LÀM & TIN TỨC TRANG CHỦ
    // =========================================================================
    function renderProjects() {
      const grid = document.getElementById('projectsGrid');
      grid.innerHTML = projectsData.map(proj => `
        <article class="flatsome-product-card cursor-pointer" onclick="openProjectModal('${proj.id}')">
          <div class="flatsome-product-img-wrap">
            <img
              src="${getDriveImgUrl(proj.driveId, 700)}"
              alt="${proj.name}"
              loading="lazy"
              onerror="handleImgError(this, '${proj.driveId}', '${proj.name}')"
            />
          </div>
          <div class="p-2.5 sm:p-3 space-y-1">
            <div class="text-[10px] font-medium text-brand-red leading-tight break-words">${proj.group}</div>
            <h3 class="flatsome-product-title font-semibold text-brand-navy">${proj.name}</h3>
          </div>
        </article>
      `).join('');
    }

    function renderNews() {
      const grid = document.getElementById('newsGrid');
      grid.innerHTML = newsData.map(post => `
        <article class="bg-white border border-gray-200 rounded-lg overflow-hidden hover:shadow-md transition flex flex-col cursor-pointer" onclick="openNewsModal('${post.id}')">
          <div class="aspect-[16/10] bg-gray-100 overflow-hidden">
            <img
              src="${getDriveImgUrl(post.driveId, 600)}"
              alt="${post.title}"
              loading="lazy"
              onerror="handleImgError(this, '${post.driveId}', 'TIN TUC')"
              class="w-full h-full object-cover hover:scale-105 transition duration-300"
            />
          </div>
          <div class="p-3.5 flex flex-col flex-1 justify-between gap-2">
            <div>
              <div class="text-[10px] text-gray-400 mb-1"><i class="fa-regular fa-calendar mr-1"></i>${post.date}</div>
              <h3 class="text-xs sm:text-sm font-bold text-brand-navy leading-snug hover:text-brand-red transition mb-1.5">
                ${post.title}
              </h3>
              <p class="text-[11px] sm:text-xs text-gray-600 leading-relaxed">
                ${post.excerpt}
              </p>
            </div>
            <span class="text-[11px] font-semibold text-brand-red">Đọc chi tiết &rarr;</span>
          </div>
        </article>
      `).join('');
    }

    // =========================================================================
    // 8. ĐIỀU KHIỂN LỌC DANH MỤC & TÌM KIẾM
    // =========================================================================
    function setActiveCategory(catId) {
      activeCategory = catId;
      searchKeyword = '';
      document.getElementById('headerSearchInput').value = '';

      document.querySelectorAll('.cat-filter-btn').forEach(btn => {
        const isSelected = btn.dataset.cat === catId;
        if (isSelected) {
          btn.classList.remove('bg-gray-50', 'text-gray-700', 'border-gray-200');
          btn.classList.add('bg-brand-red', 'text-white', 'border-brand-red');
        } else {
          btn.classList.remove('bg-brand-red', 'text-white', 'border-brand-red');
          btn.classList.add('bg-gray-50', 'text-gray-700', 'border-gray-200');
        }
      });

      renderProducts();
    }

    function selectCategoryAndScroll(catId) {
      setActiveCategory(catId);
      const target = document.getElementById('dich-vu');
      if (target) {
        target.scrollIntoView({ behavior: 'smooth', block: 'start' });
      }
    }

    function clearSearchFilter() {
      searchKeyword = '';
      document.getElementById('headerSearchInput').value = '';
      renderProducts();
    }

    // =========================================================================
    // 9. BANNER TỰ TRƯỢT 3 GIÂY + HỖ TRỢ VUỐT CHẠM ĐIỆN THOẠI
    // =========================================================================
    function updateSliderUI() {
      const track = document.getElementById('heroSlidesTrack');
      track.style.transform = `translateX(-${currentSlide * 100}%)`;

      document.querySelectorAll('.hero-dot').forEach((dot, idx) => {
        if (idx === currentSlide) {
          dot.classList.remove('w-2', 'bg-white/60');
          dot.classList.add('w-5', 'bg-amber-400');
        } else {
          dot.classList.remove('w-5', 'bg-amber-400');
          dot.classList.add('w-2', 'bg-white/60');
        }
      });
    }

    function goToSlide(index) {
      currentSlide = (index + totalSlides) % totalSlides;
      updateSliderUI();
      restartSliderAutoplay();
    }

    function startSliderAutoplay() {
      if (sliderTimer) clearInterval(sliderTimer);
      sliderTimer = setInterval(() => {
        currentSlide = (currentSlide + 1) % totalSlides;
        updateSliderUI();
      }, 3000); // Tự trượt mỗi 3 giây đúng yêu cầu
    }

    function restartSliderAutoplay() {
      startSliderAutoplay();
    }

    // =========================================================================
    // 10. GIỎ HÀNG DỰ TOÁN & MODAL XEM NHANH
    // =========================================================================
    function addToCart(productId) {
      const product = productsData.find(p => p.id === productId);
      if (!product) return;

      const existing = cart.find(item => item.id === productId);
      if (existing) {
        existing.qty += 1;
      } else {
        cart.push({ ...product, qty: 1 });
      }
      renderCart();
      showToast(`Đã thêm "${product.name}" vào giỏ dự toán`);
    }

    function updateCartQty(productId, delta) {
      const idx = cart.findIndex(item => item.id === productId);
      if (idx === -1) return;
      cart[idx].qty += delta;
      if (cart[idx].qty <= 0) {
        cart.splice(idx, 1);
      }
      renderCart();
    }

    function renderCart() {
      const badge = document.getElementById('cartCountBadge');
      const list = document.getElementById('cartItemsList');
      const totalEl = document.getElementById('cartTotalAmount');

      const totalQty = cart.reduce((sum, item) => sum + item.qty, 0);
      const totalMoney = cart.reduce((sum, item) => sum + item.salePrice * item.qty, 0);

      badge.textContent = totalQty;
      totalEl.textContent = formatVND(totalMoney);

      if (cart.length === 0) {
        list.innerHTML = `
          <div class="text-center py-10 text-xs text-gray-400">
            <i class="fa-solid fa-bag-shopping text-3xl mb-2 block text-gray-300"></i>
            Chưa có sản phẩm nào trong giỏ dự toán.
          </div>
        `;
        return;
      }

      list.innerHTML = cart.map(item => `
        <div class="flex gap-2.5 p-2.5 rounded-lg border border-gray-100 bg-gray-50">
          <img
            src="${getDriveImgUrl(item.driveId, 200)}"
            alt="${item.name}"
            onerror="handleImgError(this, '${item.driveId}', 'SP')"
            class="w-14 h-14 rounded object-cover shrink-0 bg-white"
          />
          <div class="flex-1 min-w-0">
            <div class="text-xs font-semibold text-gray-800 leading-snug break-words">${item.name}</div>
            <div class="text-xs font-bold text-brand-red mt-0.5">${formatVND(item.salePrice)} <span class="font-normal text-gray-400">${item.unit}</span></div>
            <div class="flex items-center gap-2 mt-1.5">
              <button type="button" onclick="updateCartQty('${item.id}', -1)" class="w-6 h-6 rounded border border-gray-300 bg-white text-xs font-bold hover:bg-gray-100">-</button>
              <span class="text-xs font-semibold">${item.qty}</span>
              <button type="button" onclick="updateCartQty('${item.id}', 1)" class="w-6 h-6 rounded border border-gray-300 bg-white text-xs font-bold hover:bg-gray-100">+</button>
            </div>
          </div>
        </div>
      `).join('');
    }

    function openCartDrawer() {
      document.getElementById('cartOverlay').classList.remove('hidden');
      document.getElementById('cartDrawer').classList.remove('translate-x-full');
    }

    function closeCartDrawer() {
      document.getElementById('cartOverlay').classList.add('hidden');
      document.getElementById('cartDrawer').classList.add('translate-x-full');
    }

    function closeCartAndFillNote() {
      closeCartDrawer();
      if (cart.length > 0) {
        const summary = cart.map(i => `${i.name} (SL: ${i.qty})`).join(', ');
        document.getElementById('qNote').value = `Yêu cầu báo giá các sản phẩm: ${summary}`;
      }
    }

    // Modal xem nhanh sản phẩm
    function openProductModal(productId) {
      const p = productsData.find(item => item.id === productId);
      if (!p) return;
      const body = document.getElementById('detailModalBody');
      body.innerHTML = `
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 items-start">
          <div class="relative rounded-lg overflow-hidden aspect-square bg-gray-100">
            <span class="flatsome-sale-circle">-${p.discount}%</span>
            <img src="${getDriveImgUrl(p.driveId, 900)}" alt="${p.name}" onerror="handleImgError(this, '${p.driveId}', '${p.name}')" class="w-full h-full object-cover" />
          </div>
          <div class="space-y-3">
            <div class="text-xs text-gray-400">${p.subLabel}</div>
            <h3 class="text-base sm:text-lg font-bold text-brand-navy leading-snug">${p.name}</h3>
            <div class="flex items-baseline gap-2">
              <span class="text-xs text-gray-400 line-through">${formatVND(p.oldPrice)}</span>
              <span class="text-lg font-extrabold text-brand-red">${formatVND(p.salePrice)} <span class="text-xs font-normal text-gray-500">${p.unit}</span></span>
            </div>
            <p class="text-xs sm:text-sm text-gray-600 leading-relaxed">${p.desc}</p>
            <ul class="text-xs text-gray-600 space-y-1 bg-gray-50 p-3 rounded-md border border-gray-100">
              <li><i class="fa-solid fa-check text-brand-red mr-1.5"></i>Khảo sát &amp; thiết kế demo 3D miễn phí tại Đà Nẵng</li>
              <li><i class="fa-solid fa-check text-brand-red mr-1.5"></i>Gia công trực tiếp tại xưởng 446 Ngô Quyền</li>
              <li><i class="fa-solid fa-check text-brand-red mr-1.5"></i>Bảo hành dài hạn từ 12 - 36 tháng</li>
            </ul>
            <div class="flex flex-wrap gap-2 pt-1">
              <button type="button" onclick="addToCart('${p.id}'); closeDetailModal();" class="flex-1 py-2.5 px-3 rounded-md bg-brand-red hover:bg-brand-redDark text-white text-xs font-bold uppercase transition">
                Thêm vào giỏ
              </button>
              <a href="https://zalo.me/0905535579" target="_blank" rel="noopener noreferrer" class="flex-1 text-center py-2.5 px-3 rounded-md bg-[#0068FF] hover:bg-blue-700 text-white text-xs font-bold uppercase transition">
                Tư vấn Zalo
              </a>
            </div>
          </div>
        </div>
      `;
      const modal = document.getElementById('detailModal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    // Modal xem chi tiết dự án
    function openProjectModal(projectId) {
      const proj = projectsData.find(item => item.id === projectId);
      if (!proj) return;
      const body = document.getElementById('detailModalBody');
      body.innerHTML = `
        <div class="space-y-4">
          <div class="rounded-lg overflow-hidden aspect-[16/10] bg-gray-100">
            <img src="${getDriveImgUrl(proj.driveId, 1000)}" alt="${proj.name}" onerror="handleImgError(this, '${proj.driveId}', '${proj.name}')" class="w-full h-full object-cover" />
          </div>
          <div class="space-y-2">
            <div class="text-xs font-semibold text-brand-red">${proj.group}</div>
            <h3 class="text-lg font-bold text-brand-navy">${proj.name}</h3>
            <p class="text-xs sm:text-sm text-gray-600 leading-relaxed">${proj.desc}</p>
            <div class="pt-2 flex flex-wrap gap-2">
              <a href="#bao-gia-form" onclick="closeDetailModal()" class="px-4 py-2 rounded-md bg-brand-red text-white text-xs font-bold hover:bg-brand-redDark transition">Nhận báo giá mẫu tương tự</a>
              <a href="tel:0905535579" class="px-4 py-2 rounded-md bg-brand-navy text-white text-xs font-bold hover:opacity-90 transition">Gọi 0905.535.579</a>
            </div>
          </div>
        </div>
      `;
      const modal = document.getElementById('detailModal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    // Modal đọc bài viết tin tức
    function openNewsModal(newsId) {
      const post = newsData.find(item => item.id === newsId);
      if (!post) return;
      const body = document.getElementById('detailModalBody');
      body.innerHTML = `
        <div class="space-y-3">
          <div class="text-xs text-gray-400"><i class="fa-regular fa-calendar mr-1"></i>${post.date} • Quảng Cáo Sắc Màu Nghệ Thuật</div>
          <h3 class="text-base sm:text-xl font-bold text-brand-navy leading-snug">${post.title}</h3>
          <div class="rounded-lg overflow-hidden aspect-[16/9] bg-gray-100">
            <img src="${getDriveImgUrl(post.driveId, 900)}" alt="${post.title}" onerror="handleImgError(this, '${post.driveId}', 'TIN TUC')" class="w-full h-full object-cover" />
          </div>
          <p class="text-xs sm:text-sm text-gray-700 leading-relaxed">${post.content}</p>
          <div class="p-3 rounded-md bg-blue-50 text-xs text-brand-navy">
            Cần tư vấn thiết kế bảng hiệu đẹp, giá tốt tại Đà Nẵng? Liên hệ ngay Hotline/Zalo <strong>0905.535.579</strong> hoặc ghé xưởng tại <strong>446 Ngô Quyền, An Hải, Đà Nẵng</strong>.
          </div>
        </div>
      `;
      const modal = document.getElementById('detailModal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeDetailModal() {
      const modal = document.getElementById('detailModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    // =========================================================================
    // 11. MENU ĐIỆN THOẠI & TOAST THÔNG BÁO
    // =========================================================================
    function openMobileMenu() {
      document.getElementById('mobileMenuOverlay').classList.remove('hidden');
      document.getElementById('mobileMenuDrawer').classList.remove('-translate-x-full');
    }

    function closeMobileMenu() {
      document.getElementById('mobileMenuOverlay').classList.add('hidden');
      document.getElementById('mobileMenuDrawer').classList.add('-translate-x-full');
    }

    function toggleMobileSub(id) {
      const el = document.getElementById(id);
      if (el) el.classList.toggle('hidden');
    }

    let toastTimer = null;
    function showToast(msg) {
      const box = document.getElementById('toastBox');
      box.textContent = msg;
      box.classList.remove('hidden');
      if (toastTimer) clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        box.classList.add('hidden');
      }, 3200);
    }

    // =========================================================================
    // 12. KHỞI TẠO SỰ KIỆN KHI TẢI TRANG
    // =========================================================================
    document.addEventListener('DOMContentLoaded', () => {
      try {
        renderProducts();
        renderProjects();
        renderNews();
        renderCart();
        startSliderAutoplay();

        // Sự kiện nút lọc danh mục
        document.querySelectorAll('.cat-filter-btn').forEach(btn => {
          btn.addEventListener('click', () => setActiveCategory(btn.dataset.cat));
        });

        // Sự kiện tìm kiếm
        document.getElementById('headerSearchForm').addEventListener('submit', (e) => {
          e.preventDefault();
          searchKeyword = document.getElementById('headerSearchInput').value;
          renderProducts();
          document.getElementById('dich-vu').scrollIntoView({ behavior: 'smooth' });
        });

        document.getElementById('headerSearchInput').addEventListener('input', (e) => {
          searchKeyword = e.target.value;
          renderProducts();
        });

        // Sự kiện Slider
        document.getElementById('prevSlideBtn').addEventListener('click', () => goToSlide(currentSlide - 1));
        document.getElementById('nextSlideBtn').addEventListener('click', () => goToSlide(currentSlide + 1));

        // Tạm dừng trượt khi rê chuột trên máy tính
        const heroSlider = document.getElementById('heroSlider');
        heroSlider.addEventListener('mouseenter', () => { if (sliderTimer) clearInterval(sliderTimer); });
        heroSlider.addEventListener('mouseleave', () => startSliderAutoplay());

        // Hỗ trợ vuốt ngang trên điện thoại cho banner
        let touchStartX = 0;
        heroSlider.addEventListener('touchstart', (e) => {
          touchStartX = e.changedTouches[0].screenX;
        }, { passive: true });
        heroSlider.addEventListener('touchend', (e) => {
          const diff = touchStartX - e.changedTouches[0].screenX;
          if (Math.abs(diff) > 40) {
            goToSlide(diff > 0 ? currentSlide + 1 : currentSlide - 1);
          }
        }, { passive: true });

        // Drawer Mobile & Giỏ hàng
        document.getElementById('mobileMenuOpenBtn').addEventListener('click', openMobileMenu);
        document.getElementById('mobileMenuCloseBtn').addEventListener('click', closeMobileMenu);
        document.getElementById('mobileMenuOverlay').addEventListener('click', closeMobileMenu);

        document.getElementById('cartOpenBtn').addEventListener('click', openCartDrawer);
        document.getElementById('cartCloseBtn').addEventListener('click', closeCartDrawer);
        document.getElementById('cartOverlay').addEventListener('click', closeCartDrawer);

        // Đóng modal khi bấm ra ngoài
        document.getElementById('detailModal').addEventListener('click', (e) => {
          if (e.target.id === 'detailModal') closeDetailModal();
        });

        // Gửi Form yêu cầu báo giá
        document.getElementById('quoteRequestForm').addEventListener('submit', (e) => {
          e.preventDefault();
          const name = document.getElementById('qName').value.trim();
          const phone = document.getElementById('qPhone').value.trim();
          if (!name || !phone) {
            showToast('Vui lòng nhập đầy đủ Họ tên và Số điện thoại.');
            return;
          }
          showToast(`Cảm ơn ${name}! Yêu cầu báo giá đã được gửi, chúng tôi sẽ liên hệ số ${phone} sớm nhất.`);
          e.target.reset();
        });
      } catch (error) {
        console.error('Lỗi khởi tạo trang web:', error);
      }
    });
  </script>
</body>
</html>
