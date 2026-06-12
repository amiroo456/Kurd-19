<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
	    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    <link href="https://cdn.jsdelivr.net/gh/rastikerdar/vazirmatn@v33.003/font/webfonts/Vazirmatn-font-face.woff2" rel="stylesheet" type="text/css" />
    <link rel="stylesheet" href="style.css">
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css">

    <title>Amir Kurd</title>
    <style>
        :root {
            --primary-color: #FF0000; /* بنفش */
            --secondary-color: #002BFF; /* صورتی */
            --background-color: #000000;
            --text-color: #000000;
            --card-background: #FFFFFF;
			--contact-color: #00A40E; /* سبز برای تماس */
			--accent-color: #FF8C00; /* نارنجی برای خدمات */
            --border-color: #000000;
			 --sidebar-width: 320px;
      --primary: #6366f1;
      --primary-hover: #4f46e5;
      --bg: linear-gradient(135deg, #dbeafe, #ede9fe);
      --sidebar-bg: rgba(15, 23, 42, 0.72);
      --sidebar-hover: rgba(255, 255, 255, 0.12);
      --text: #ffffff;
      --overlay: rgba(2, 6, 23, 0.42);
      --glass-border: rgba(255, 255, 255, 0.16);
        }

        body {
            font-family: 'Vazirmatn', sans-serif;
            margin: 100;
            padding: 0;
            background-color: var(--background-color);
            color: var(--text-color);
            line-height: 1.5;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 1px;
        }

        h1, h2, h3 {
            color: var(--primary-color);
            text-align: center;
            margin-bottom: 10px;
        }

        section {
            background-color: var(--card-background);
            margin-bottom: 10px;
            padding: 20px;
            border-radius: 8px;
            box-shadow: 0 2px 5px rgba(255,0,236,0.10);
        }

        /* Header */
        header {
            background-color: var(--primary-color);
            color: #000000;
            padding: 15px 0;
            text-align: center;
            box-shadow: 0 2px 5px rgba(255,0,4,0.20);
        }

        header h1 {
            color: #FFFFFF;
            margin: 1;
        }

        /* Portfolio */
        .portfolio-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 10px;
        }

        .portfolio-item {
            background-color: var(--card-background);
            border: 2px solid var(--border-color);
            border-radius: 8px;
            overflow: hidden;
            text-align: center;
            box-shadow: 0 2px 5px rgba(0,0,0,0.10);
            transition: transform 0.3s ease, box-shadow 0.3s ease;
        }

        .portfolio-item:hover {
            transform: translateY(-5px);
            box-shadow: 0 8px 15px rgba(0, 0, 0, 0.15);
        }

        .portfolio-item img {
            width: 100%;
            height: 200px; /* Fixed height for images */
            object-fit: cover; /* Ensures images cover the area without distortion */
        }
		
		.portfolio-item-content {
            padding: 20px;
        }

        .portfolio-item-content h4 {
            margin-top: 10;
            color: var(--secondary-color);
        }

        /* About Me */
        .about-me-content {
            text-align: center; /* Center align text initially */
        }

        .about-me-content p {
            max-width: 800px; /* Limit width for readability */
            margin: 20px auto; /* Center the paragraph block */
            text-align: justify; /* Justify text for a cleaner look */
        }

        /* Work History */
        .work-history ol {
            list-style-type: decimal;
            padding-right: 40px;
            max-width: 800px;
            margin: 20px auto;
            text-align: right;
        }

        .work-history li {
            margin-bottom: 15px;
        }

        /* Interests */
        .interests ul {
            list-style-type: disc;
            padding-right: 40px;
            max-width: 800px;
            margin: 20px auto;
            text-align: right;
        }

        .interests li {
            margin-bottom: 8px;
        }

        /* Short Bio */
        .short-bio {
            text-align: center;
            font-style: italic;
            color: #555;
            margin-top: 30px;
            padding: 15px;
            border-left: 3px solid var(--primary-color);
            border-right: 3px solid var(--secondary-color);
            background-color: #f9f9f9;
            border-radius: 5px;
            max-width: 700px;
            margin-left: auto;
            margin-right: auto;
        }

        /* Footer */
        footer {
            text-align: center;
            margin-top: 40px;
            padding: 20px;
            background-color: var(--primary-color);
            color: white;
            font-size: 14px;
        }
/* Responsive Design */
        @media (max-width: 768px) {
            .container {
                padding: 15px;
            }
            .music-player audio {
                width: 100%;
            }
            .player-controls button {
                padding: 8px 12px;
                font-size: 12px;
            }
            .social-links li, .contact-links li {
                margin: 5px;
            }
            .social-links a, .contact-links a {
                font-size: 26px;
            }
            .contact-links a i {
                font-size: 20px;
            }
            .portfolio-grid, .services-grid {
                grid-template-columns: 1fr;
            }
            h2 {
                font-size: 24px;
            }
        }

        @media (max-width: 480px) {
            .player-controls button {
                display: block;
                width: calc(50% - 10px);
                margin: 5px auto;
            }
            .social-links a, .contact-links a {
                font-size: 22px;
            }
            .contact-links a i {
                font-size: 18px;
            }
            .datetime {
                font-size: 16px;
            }
            h2 {
                font-size: 22px;
            }
        }
		 /* Contact Section */
    .contact-list {
        list-style: none;
        padding: 0;
    }
    .contact-item {
        display: flex;
        align-items: center;
        gap: 10px;
        margin-bottom: 15px;
        background: var(--light-color);
        padding: 12px 18px;
        border-radius: 8px;
        border-left: 5px solid var(--contact-color);
        transition: box-shadow 0.3s ease;
    }
     .contact-item:hover {
        box-shadow: 0 2px 10px rgba(0,0,0,0.1);
    }
    .contact-item i {
        font-size: 24px;
        color: var(--contact-color);
        width: 30px; /* برای هم‌ترازی */
        text-align: center;
    }
    .contact-item a {
        text-decoration: none;
        color: var(--dark-color);
        font-weight: 500;
    }
     .contact-item a:hover {
        color: var(--contact-color);
    }
		.services-grid, .social-list {
            grid-template-columns: 1fr; /* تک ستونه در موبایل */
        }
         .service-item, .contact-item {
             border-left-width: 3px;
         }
    /* Services Section */
    .services-grid {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
        gap: 20px;
    }
    .service-item {
        background: var(--light-color);
        padding: 20px;
        border-radius: 10px;
        text-align: center;
        border-left: 5px solid var(--accent-color);
        transition: transform 0.3s ease, box-shadow 0.3s ease;
    }
     .service-item:hover {
        transform: translateY(-5px);
        box-shadow: 0 4px 15px rgba(0,0,0,0.1);
    }
    .service-item i {
        font-size: 36px;
        color: var(--accent-color);
        margin-bottom: 15px;
    }
    .service-item h3 {
        margin-top: 0;
        color: var(--accent-color);
        font-size: 18px;
    }
		/* دکمه همبرگری */
    .menu-btn {
      position: fixed;
      top: 18px;
      right: 18px;
      width: 52px;
      height: 52px;
      border: none;
      border-radius: 16px;
      background: linear-gradient(135deg, #6366f1, #a855f7);
      box-shadow: 0 8px 22px rgba(99, 102, 241, 0.35);
      cursor: pointer;
      z-index: 1003;
      display: flex;
      align-items: center;
      justify-content: center;
      transition: transform 0.25s ease, box-shadow 0.25s ease;
      backdrop-filter: blur(8px);
    }

    .menu-btn:hover {
      transform: scale(1.06);
      box-shadow: 0 10px 28px rgba(99, 102, 241, 0.45);
    }

    .hamburger {
      width: 22px;
      height: 16px;
      position: relative;
    }

    .hamburger span {
      position: absolute;
      left: 0;
      width: 100%;
      height: 2.8px;
      background: white;
      border-radius: 2px;
      transition: all 0.35s ease;
    }

    .hamburger span:nth-child(1) { top: 0; }
    .hamburger span:nth-child(2) { top: 6.5px; }
    .hamburger span:nth-child(3) { top: 13px; }

    .menu-btn.open .hamburger span:nth-child(1) {
      transform: rotate(45deg);
      top: 6.5px;
    }

    .menu-btn.open .hamburger span:nth-child(2) {
      opacity: 0;
    }

    .menu-btn.open .hamburger span:nth-child(3) {
      transform: rotate(-45deg);
      top: 6.5px;
    }

    /* Overlay */
    .overlay {
      position: fixed;
      inset: 0;
      background: var(--overlay);
      opacity: 0;
      visibility: hidden;
      transition: opacity 0.3s ease, visibility 0.3s ease;
      z-index: 1001;
      backdrop-filter: blur(4px);
    }

    .overlay.show {
      opacity: 1;
      visibility: visible;
    }

    /* Sidebar */
    .sidebar {
      position: fixed;
      top: 0;
      right: -100%;
      width: min(var(--sidebar-width), 90vw);
      height: 100%;
      background: var(--sidebar-bg);
      color: var(--text);
      padding-top: 78px;
      transition: right 0.35s ease;
      z-index: 1002;
      box-shadow: -10px 0 28px rgba(0, 0, 0, 0.28);
      overflow-y: auto;
      border-top-left-radius: 24px;
      border-bottom-left-radius: 24px;
      border: 1px solid var(--glass-border);
      backdrop-filter: blur(20px);
      -webkit-backdrop-filter: blur(20px);
    }

    .sidebar.open {
      right: 0;
    }

    .sidebar-header {
      position: absolute;
      top: 0;
      right: 0;
      left: 0;
      height: 68px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 0 16px;
      border-bottom: 1px solid rgba(255,255,255,0.08);
      background: rgba(255,255,255,0.04);
    }

    .sidebar-header h2 {
      margin: 0;
      font-size: 18px;
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .close-btn {
      background: transparent;
      color: white;
      border: none;
      font-size: 30px;
      cursor: pointer;
      line-height: 1;
    }

    .section-title {
      margin: 18px 20px 8px;
      font-size: 12px;
      color: rgba(255,255,255,0.62);
      text-transform: uppercase;
      letter-spacing: 1px;
    }
.sidebar a, .submenu-toggle {
      display: flex;
      align-items: center;
      gap: 12px;
      color: white;
      text-decoration: none;
      padding: 15px 18px;
      margin: 8px 12px;
      border-radius: 14px;
      transition: background 0.25s ease, transform 0.25s ease;
      font-size: 16px;
      cursor: pointer;
      user-select: none;
    }

    .sidebar a:hover, .submenu-toggle:hover {
      background: var(--sidebar-hover);
      transform: translateX(-5px);
    }

    .sidebar i {
      width: 22px;
      text-align: center;
    }

    .arrow {
      margin-right: auto;
      transition: transform 0.3s ease;
      opacity: 0.9;
    }

    .submenu-toggle.open .arrow {
      transform: rotate(180deg);
    }

    /* زیرمنوی سطح اول */
    .submenu {
      max-height: 0;
      overflow: hidden;
      transition: max-height 0.4s ease;
      margin: 0 12px;
    }

    .submenu.open {
      max-height: 500px;
    }

    .submenu a, .submenu .submenu-toggle {
      margin: 6px 0;
      padding-right: 42px;
      font-size: 15px;
      background: rgba(255,255,255,0.05);
    }

    .submenu a:hover, .submenu .submenu-toggle:hover {
      background: rgba(255,255,255,0.14);
    }

    /* زیرمنوی سطح دوم */
    .submenu-level-2 {
      max-height: 0;
      overflow: hidden;
      transition: max-height 0.4s ease;
      margin: 0 0 0 0;
    }

    .submenu-level-2.open {
      max-height: 400px;
    }

    .submenu-level-2 a {
      padding-right: 64px;
      background: rgba(255,255,255,0.03);
    }

    .submenu-level-2 a:hover {
      background: rgba(255,255,255,0.12);
    }

    .content {
      padding: 120px 20px 20px;
      text-align: center;
    }

    .content h1 {
      margin-bottom: 10px;
    }

    .content p {
      color: #334155;
      max-width: 720px;
      margin: 0 auto;
      line-height: 1.9;
    }

    @media (max-width: 600px) {
      .menu-btn {
        top: 14px;
        right: 14px;
        width: 48px;
        height: 48px;
      }

      .sidebar {
        width: 90vw;
      }

      .sidebar a, .submenu-toggle {
        font-size: 15px;
        padding: 14px 16px;
      }

      .submenu a, .submenu .submenu-toggle {
        padding-right: 38px;
      }

      .submenu-level-2 a {
        padding-right: 56px;
      }
    }
    </style>
</head>
<body>

    <header>
		<button class="menu-btn" id="menuBtn" onclick="toggleMenu()">
    <div class="hamburger">
      <span></span>
      <span></span>
      <span></span>
    </div>
  </button>
        <div class="container">
            <h1>نام سازنده سایت</h1>
            <p>طراح و توسعه‌دهنده | متخصص شبکه‌های اجتماعی</p>
        </div>
    </header>
<div id="overlay" class="overlay" onclick="closeMenu()"></div>

  <aside id="sidebar" class="sidebar">
    <div class="sidebar-header">
      <h2><i class="fa-solid fa-layer-group"></i>منوی سایت</h2>
      <button class="close-btn" onclick="closeMenu()">×</button>
    </div>

    <div class="section-title">اصلی</div>
    <a href="#"><i class="fa-solid fa-house"></i> خانه</a>
    <a href="#"><i class="fa-solid fa-circle-info"></i> درباره ما</a>

    <div class="submenu-toggle" onclick="toggleSubmenu(this)">
      <i class="fa-solid fa-sitemap"></i>
      <span>خدمات</span>
      <span class="arrow"><i class="fa-solid fa-chevron-down"></i></span>
    </div>

    <div class="submenu">
      <a href="#"><i class="fa-solid fa-pen-ruler"></i> طراحی سایت</a>
      <a href="#"><i class="fa-solid fa-mobile-screen-button"></i> اپلیکیشن موبایل</a>

      <div class="submenu-toggle" onclick="toggleNestedSubmenu(this)">
        <i class="fa-solid fa-wand-magic-sparkles"></i>
        <span>دیگر خدمات</span>
        <span class="arrow"><i class="fa-solid fa-chevron-down"></i></span>
      </div>

      <div class="submenu-level-2">
        <a href="#"><i class="fa-solid fa-chart-line"></i> سئو</a>
        <a href="#"><i class="fa-solid fa-bullhorn"></i> تبلیغات</a>
        <a href="#"><i class="fa-solid fa-palette"></i> طراحی گرافیک</a>
      </div>
    </div>
<div class="section-title">کاربری</div>
    <a href="#"><i class="fa-solid fa-user"></i> پروفایل</a>
    <a href="#"><i class="fa-solid fa-gear"></i> تنظیمات</a>
    <a href="#"><i class="fa-solid fa-headset"></i> پشتیبانی</a>

    <div class="section-title">سایر</div>
    <a href="#"><i class="fa-solid fa-envelope"></i> تماس با ما</a>
    <a href="#"><i class="fa-solid fa-right-from-bracket"></i> خروج</a>
  </aside>
    <section id="about">
        <div class="container">
            <h2>درباره من</h2>
            <div class="about-me-content">
                <p>
                    اینجا توضیحات طولانی در مورد شما، تخصص‌ها، تجربیات و اهدافتان قرار می‌گیرد.
                    به عنوان مثال: من یک طراح و توسعه‌دهنده وب با سابقه‌ای درخشان در ایجاد رابط‌های کاربری جذاب و کاربرپسند هستم.
                    تخصص اصلی من در طراحی و پیاده‌سازی وب‌سایت‌های ریسپانسیو و مدرن است که تجربه کاربری فوق‌العاده‌ای را برای کاربران در دستگاه‌های مختلف فراهم می‌کند.
                    علاقه زیادی به یادگیری تکنولوژی‌های جدید و به‌کارگیری آن‌ها در پروژه‌های خلاقانه دارم.
                    هدف من کمک به کسب‌وکارها برای داشتن حضوری قوی و موثر در دنیای دیجیتال از طریق طراحی وب‌سایت‌های حرفه‌ای و بهینه است.
                    همچنین، در زمینه مدیریت و ارتقاء صفحات شبکه‌های اجتماعی تخصص دارم و می‌توانم به شما در دستیابی به اهدافتان در این فضا کمک کنم.
                </p>
                <div class="short-bio">
                    <p>
                        "خلاقیت، دقت و تعهد، سه ستون اصلی در رویکرد من به طراحی و توسعه وب."
                    </p>
                </div>
            </div>
        </div>
    </section>

    <!-- بخش خدمات شبکه های اجتماعی -->
    <section id="services-section">
        <h2>خدمات شبکه‌های اجتماعی</h2>
        <div class="services-grid">
            <div class="service-item">
                <i class="fas fa-chart-line"></i>
                <h3>افزایش فالوور</h3>
                <p>افزایش تضمینی فالوور واقعی و هدفمند برای پیج شما.</p>
</div>
            <div class="service-item">
                <i class="fas fa-heart"></i>
                <h3>افزایش لایک</h3>
                <p>افزایش طبیعی و سریع لایک پست‌های شما در شبکه‌های مختلف.</p>
            </div>
            <div class="service-item">
                <i class="fas fa-eye"></i>
                <h3>افزایش ویو (بازدید)</h3>
                <p>بالا بردن بازدید استوری، پست و ویدئو برای دیده شدن بیشتر.</p>
            </div>
            <div class="service-item">
                <i class="fas fa-users"></i>
                <h3>افزایش ممبر (عضو)</h3>
                <p>جذب ممبر واقعی و فعال برای کانال‌ها و گروه‌های تلگرام و روبیکا.</p>
            </div>
             <div class="service-item">
                <i class="fas fa-thumbs-up"></i>
                <h3>خدمات دیگر</h3>
                <p>ارائه تمامی خدمات مورد نیاز شما در شبکه‌های اجتماعی.</p>
            </div>
        </div>
    </section>

    <section id="portfolio">
        <div class="container">
            <h2>نمونه کارها</h2>
            <div class="portfolio-grid">
                <div class="portfolio-item">
                    <img alt="نمونه کار 1">
                    <div class="portfolio-item-content">
                        <h4>پروژه وب‌سایت فروشگاهی</h4>
                        <p>طراحی و توسعه یک فروشگاه آنلاین ریسپانسیو.</p>
                        <a href="#" class="btn">مشاهده جزئیات</a>
                    </div>
                </div>
                <div class="portfolio-item">
                    <img alt="نمونه کار 2">
                    <div class="portfolio-item-content">
                        <h4>اپلیکیشن موبایل</h4>
                        <p>طراحی رابط کاربری اپلیکیشن رزرو هتل.</p>
                        <a href="#" class="btn">مشاهده جزئیات</a>
                    </div>
                </div>
                <div class="portfolio-item">
                    <img alt="نمونه کار 3">
                    <div class="portfolio-item-content">
                        <h4>طراحی لوگو</h4>
                        <p>طراحی هویت بصری برای یک استارتاپ جدید.</p>
                        <a href="#" class="btn">مشاهده جزئیات</a>
                    </div>
                </div>
                <!-- Add more portfolio items as needed -->
            </div>
        </div>
    </section>

    <section id="contact-section">
        <h2>راه‌های ارتباطی</h2>
        <ul class="contact-list">
            <li class="contact-item">
                <i class="fab fa-telegram"></i>
                <a href="#" target="_blank">پیام به مدیر در تلگرام</a>
            </li>
             <li class="contact-item">
                <i class="fab fa-telegram"></i>
                <a href="#" target="_blank">ربات پشتیبانی تلگرام</a>
            </li>
            <li class="contact-item">
                <i class="fab fa-whatsapp"></i>
                <a href="#" target="_blank">پیام به مدیر در واتساپ</a>
            </li>
            <li class="contact-item">
                <i class="fab fa-telegram-plane"></i> <!-- آیکون روبیکا در Font Awesome نیست، از تلگرام استفاده شده -->
                <a href="#" target="_blank">پیام به مدیر در روبیکا</a>
            </li>
             <li class="contact-item">
                <i class="fab fa-telegram-plane"></i>
                <a href="#" target="_blank">ربات اطلاع‌رسانی روبیکا</a>
            </li>
            <li class="contact-item">
                <i class="fas fa-comment-dots"></i>
                <a href="#">چت آنلاین (در صورت فعال بودن)</a>
            </li>
             <li class="contact-item">
                <i class="fab fa-telegram"></i>
                <a href="#" target="_blank">کانال تلگرام ما</a>
            </li>
             <li class="contact-item">
                <i class="fab fa-telegram-plane"></i>
                <a href="#" target="_blank">کانال روبیکا ما</a>
            </li>
        </ul>
    </section>

    <section id="work-history">
        <div class="container">
            <h2>سابقه کاری در فضای مجازی</h2>
            <ol>
                <li><strong>سال 1398-1400:</strong> مدیریت صفحات اینستاگرام برای چندین برند پوشاک، افزایش 50% فالوور و 30% تعامل.</li>
                <li><strong>سال 1399-1401:</strong> اجرای کمپین‌های تبلیغاتی در تلگرام برای فروشگاه‌های آنلاین، دستیابی به نرخ تبدیل بالا.</li>
                <li><strong>سال 1400-تاکنون:</strong> مشاوره و تولید محتوا برای صفحات روبیکا و سروش کسب‌وکارهای نوپا.</li>
                <li><strong>سال 1401-تاکنون:</strong> توسعه و مدیریت ربات‌های تلگرامی برای اتوماسیون فرآیندهای پشتیبانی مشتریان.</li>
                <!-- Add more work history items -->
            </ol>
        </div>
    </section>

    <section id="interests">
        <div class="container">
            <h2>علاقه‌مندی‌های من</h2>
            <ul>
                <li>مطالعه آخرین مقالات و ترندهای طراحی وب و UI/UX.</li>
                <li>یادگیری زبان‌های برنامه‌نویسی جدید و فریم‌ورک‌های مرتبط.</li>
                <li>عکاسی و ویرایش عکس.</li>
                <li>موسیقی و آشنایی با سبک‌های مختلف.</li>
                <li>تجربه کاربری در اپلیکیشن‌ها و وب‌سایت‌های مختلف.</li>
                <li>گرافیک و تصویرسازی دیجیتال.</li>
                <!-- Add more interests -->
            </ul>
        </div>
    </section>

    <section id="contact">
        <div class="container">
            <h2>راه‌های ارتباطی</h2>
            <ul class="contact-links">
                <li><a href="https://rubika.ir/YOUR_PROFILE" target="_blank"><i class="fas fa-comment-dots"></i> پیوی روبیکا</a></li>
                <li><a href="https://t.me/YOUR_USERNAME" target="_blank"><i class="fab fa-telegram"></i> پیوی تلگرام</a></li>
                <li><a href="https://splus.ir/YOUR_PROFILE" target="_blank"><i class="fas fa-comment-dots"></i> پیوی سروش</a></li>
                <li><a href="https://chatzi.ir/YOUR_PROFILE" target="_blank"><i class="fas fa-comment-alt"></i> چت‌زی</a></li>
                <li><a href="https://t.me/YOUR_BOT_USERNAME" target="_blank"><i class="fab fa-telegram-plane"></i> ربات تلگرام</a></li>
                <li><a href="https://rubika.ir/YOUR_BOT_USERNAME" target="_blank"><i class="fab fa-rocketchat"></i> ربات روبیکا</a></li>
                <li><a href="mailto:YOUR_EMAIL@example.com" target="_blank"><i class="fas fa-envelope"></i> ایمیل</a></li>
            </ul>
        </div>
    </section>

    <footer>
        <div class="container">
            <p>&copy; 2025-2026 | EF Kurd 19</p>
        </div>
    </footer>
<script>

        // Smooth scrolling for internal links (optional)
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                document.querySelector(this.getAttribute('href')).scrollIntoView({
                    behavior: 'smooth'
                });
            });
        });
	const sidebar = document.getElementById("sidebar");
    const overlay = document.getElementById("overlay");
    const menuBtn = document.getElementById("menuBtn");

    function toggleMenu() {
      sidebar.classList.toggle("open");
      overlay.classList.toggle("show");
      menuBtn.classList.toggle("open");
    }

    function closeMenu() {
      sidebar.classList.remove("open");
      overlay.classList.remove("show");
      menuBtn.classList.remove("open");
    }

    function toggleSubmenu(el) {
      const submenu = el.nextElementSibling;
      submenu.classList.toggle("open");
      el.classList.toggle("open");
    }

    function toggleNestedSubmenu(el) {
      const nested = el.nextElementSibling;
      nested.classList.toggle("open");
      el.classList.toggle("open");
    }

    document.addEventListener("keydown", function(e) {
      if (e.key === "Escape") closeMenu();
    });
    </script>

</body>
</html>
