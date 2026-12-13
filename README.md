<!DOCTYPE html>
<html lang="bn">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SAM DARSHANA ON-LINE | Best Internet Service Provider in Darshana</title>
    <style>
        :root {
            --primary: #d81b60;
            --primary-dark: #4a0e2e;
            --accent: #10b981;
            --bg-light: #f8fafc;
            --text-dark: #1e293b;
            --text-muted: #64748b;
        }
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            scroll-behavior: smooth;
        }
        body {
            background-color: var(--bg-light);
            color: var(--text-dark);
            line-height: 1.6;
        }
        .top-bar {
            background: var(--primary-dark);
            color: #fff;
            padding: 8px 5%;
            font-size: 13px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 8px;
        }
        .top-bar a {
            color: #ffd1e3;
            text-decoration: none;
            margin-right: 10px;
            font-weight: 600;
        }
        .top-bar a:hover { color: #fff; }

        header {
            background: #ffffff;
            padding: 12px 5%;
            position: sticky;
            top: 0;
            z-index: 1000;
            display: flex;
            justify-content: space-between;
            align-items: center;
            box-shadow: 0 2px 12px rgba(0,0,0,0.08);
        }
        .brand {
            display: flex;
            align-items: center;
            gap: 10px;
            text-decoration: none;
        }
        .logo-badge {
            width: 42px;
            height: 42px;
            border-radius: 10px;
            background: linear-gradient(135deg, var(--primary), var(--primary-dark));
            color: #fff;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 800;
            font-size: 16px;
            letter-spacing: 0.5px;
            flex-shrink: 0;
        }
        .brand-text h1 {
            font-size: 17px;
            color: var(--primary-dark);
            line-height: 1.1;
            font-weight: 800;
        }
        .brand-text span {
            font-size: 11px;
            color: var(--primary);
            font-weight: 700;
            letter-spacing: 1.5px;
        }
        nav {
            display: flex;
            align-items: center;
            gap: 18px;
        }
        nav a {
            color: var(--text-dark);
            text-decoration: none;
            font-weight: 600;
            font-size: 15px;
            transition: 0.3s;
        }
        nav a:hover { color: var(--primary); }
        .btn-login {
            background: linear-gradient(135deg, var(--primary), var(--primary-dark));
            color: #fff !important;
            padding: 8px 14px;
            border-radius: 6px;
            font-size: 14px;
            white-space: nowrap;
        }
        .btn-login:hover { opacity: 0.92; }

        .hero {
            background: linear-gradient(135deg, var(--primary-dark) 0%, #880e4f 60%, var(--primary) 100%);
            color: white;
            text-align: center;
            padding: 60px 20px;
        }
        .hero-badges {
            display: inline-flex;
            gap: 8px;
            background: rgba(255,255,255,0.16);
            padding: 6px 14px;
            border-radius: 30px;
            font-size: 13px;
            margin-bottom: 16px;
            flex-wrap: wrap;
            justify-content: center;
        }
        .hero h2 {
            font-size: 32px;
            margin-bottom: 14px;
            line-height: 1.3;
        }
        .hero p {
            font-size: 16px;
            max-width: 700px;
            margin: 0 auto 26px;
            color: #fce7f3;
        }
        .btn-group {
            display: flex;
            justify-content: center;
            gap: 12px;
            flex-wrap: wrap;
        }
        .btn {
            padding: 12px 22px;
            border-radius: 8px;
            text-decoration: none;
            font-weight: 700;
            font-size: 15px;
            transition: 0.3s;
            cursor: pointer;
            border: none;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 6px;
        }
        .btn-white { background: #fff; color: var(--primary-dark); }
        .btn-white:hover { background: #fce7f3; }
        .btn-outline { border: 2px solid #fff; color: #fff; background: transparent; }
        .btn-outline:hover { background: #fff; color: var(--primary-dark); }

        section {
            padding: 50px 5%;
            max-width: 1200px;
            margin: auto;
        }
        .section-title {
            text-align: center;
            font-size: 28px;
            color: var(--primary-dark);
            margin-bottom: 8px;
        }
        .section-sub {
            text-align: center;
            color: var(--text-muted);
            margin-bottom: 32px;
            font-size: 15px;
        }

        .pkg-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
        }
        .pkg-card {
            background: #fff;
            border-radius: 14px;
            padding: 26px 20px;
            text-align: center;
            box-shadow: 0 5px 18px rgba(0,0,0,0.06);
            border: 1px solid #e2e8f0;
            transition: 0.3s;
            position: relative;
        }
        .pkg-card:hover {
            transform: translateY(-4px);
            border-color: var(--primary);
        }
        .pkg-card.popular { border: 2px solid var(--primary); }
        .badge-pop {
            background: var(--primary);
            color: #fff;
            font-size: 12px;
            padding: 3px 14px;
            border-radius: 20px;
            position: absolute;
            top: -12px;
            left: 50%;
            transform: translateX(-50%);
            font-weight: 700;
            white-space: nowrap;
        }
        .pkg-speed {
            font-size: 36px;
            font-weight: 800;
            color: var(--primary);
        }
        .pkg-speed span { font-size: 18px; color: var(--text-muted); }
        .pkg-price {
            font-size: 26px;
            font-weight: 800;
            color: var(--primary-dark);
            margin: 8px 0 16px;
        }
        .pkg-price small { font-size: 14px; font-weight: 500; color: var(--text-muted); }
        .pkg-list {
            list-style: none;
            text-align: left;
            margin-bottom: 20px;
            padding-left: 6px;
            font-size: 14px;
        }
        .pkg-list li { margin-bottom: 8px; }
        .pkg-list li::before {
            content: "✔ ";
            color: var(--accent);
            font-weight: bold;
            margin-right: 4px;
        }
        .btn-order {
            width: 100%;
            background: var(--primary-dark);
            color: #fff;
        }
        .btn-order:hover { background: var(--primary); }

        .feat-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
            gap: 14px;
        }
        .feat-item {
            background: #fff;
            padding: 16px;
            border-radius: 10px;
            display: flex;
            align-items: center;
            gap: 12px;
            box-shadow: 0 3px 10px rgba(0,0,0,0.04);
            border-left: 4px solid var(--primary);
            font-weight: 600;
            font-size: 15px;
        }

        .media-wrapper {
            background: #fff;
            border-radius: 16px;
            padding: 25px;
            box-shadow: 0 5px 20px rgba(0,0,0,0.06);
        }
        .media-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
            gap: 22px;
        }
        .media-col h3 {
            color: var(--primary-dark);
            margin-bottom: 14px;
            border-bottom: 2px solid #fce7f3;
            padding-bottom: 8px;
            font-size: 18px;
        }
        .server-links {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 10px;
        }
        .server-btn {
            background: #f1f5f9;
            color: var(--text-dark);
            padding: 12px 8px;
            border-radius: 8px;
            text-decoration: none;
            font-weight: 700;
            text-align: center;
            border: 1px solid #cbd5e1;
            transition: 0.3s;
            font-size: 14px;
        }
        .server-btn:hover {
            background: var(--primary);
            color: #fff;
            border-color: var(--primary);
        }
        .apk-box {
            margin-top: 20px;
            background: #fdf2f8;
            border: 1px dashed var(--primary);
            padding: 15px;
            border-radius: 10px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 12px;
        }

        .pay-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 20px;
        }
        .pay-card {
            background: #fff;
            padding: 24px;
            border-radius: 14px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.06);
            border-top: 5px solid #e2136e;
        }
        .pay-card.send-money { border-top-color: #f6921e; }
        .pay-card h3 { font-size: 20px; margin-bottom: 14px; color: #e2136e; }
        .pay-card.send-money h3 { color: #d97706; }
        .pay-steps { padding-left: 20px; }
        .pay-steps li { margin-bottom: 8px; font-size: 15px; }
        .copy-num {
            background: #f1f5f9;
            padding: 6px 12px;
            border-radius: 6px;
            font-weight: 800;
            display: inline-block;
            margin-top: 5px;
            color: var(--primary-dark);
            border: 1px solid #cbd5e1;
        }

        footer {
            background: var(--primary-dark);
            color: #f8fafc;
            padding: 40px 5% 25px;
            margin-top: 30px;
        }
        .footer-grid {
            max-width: 1200px;
            margin: auto;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
            gap: 28px;
            margin-bottom: 25px;
        }
        .footer-col h4 {
            font-size: 18px;
            margin-bottom: 12px;
            color: #f472b6;
        }
        .footer-col p, .footer-col a {
            color: #e2e8f0;
            text-decoration: none;
            display: block;
            margin-bottom: 8px;
            font-size: 14px;
        }
        .footer-col a:hover { color: #fff; }
        .social-links {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
            margin-top: 12px;
        }
        .social-links a {
            background: rgba(255,255,255,0.14);
            padding: 6px 12px;
            border-radius: 6px;
            font-size: 13px;
            font-weight: 600;
            display: inline-block;
            margin-bottom: 0;
        }
        .social-links a:hover { background: var(--primary); }
        .copyright {
            text-align: center;
            border-top: 1px solid rgba(255,255,255,0.15);
            padding-top: 18px;
            font-size: 13px;
            color: #cbd5e1;
        }

        .wa-float {
            position: fixed;
            bottom: 18px;
            right: 18px;
            background: #25d366;
            color: white;
            padding: 12px 18px;
            border-radius: 50px;
            text-decoration: none;
            font-weight: 700;
            font-size: 14px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.3);
            z-index: 1000;
        }
        .wa-float:hover { background: #1ebe5d; }

        @media (max-width: 768px) {
            nav a:not(.btn-login) { display: none; }
            .hero h2 { font-size: 25px; }
        }
    </style>
</head>
<body>

    <div class="top-bar">
        <div>📍 দর্শনা, চুয়াডাঙ্গা | <strong>(SHIPON) SAM DARSHANA ON-LINE</strong></div>
        <div>
            <a href="tel:+8801338113410">📞 01338-113410</a>
            <a href="tel:+8801617147243">📞 01617-147243</a>
            <a href="tel:+8809643887110">☎️ 09643-887110</a>
        </div>
    </div>

    <header>
        <a href="#" class="brand">
            <img src="logo.png" alt="SAM Logo" onerror="this.style.display='none'; document.getElementById('fallbackLogo').style.display='flex';">
            <div class="logo-badge" id="fallbackLogo" style="display:none;">SAM</div>
            <div class="brand-text">
                <h1>SAM DARSHANA</h1>
                <span>ON-LINE</span>
            </div>
        </a>
        <nav>
            <a href="#packages">প্যাকেজসমূহ</a>
            <a href="#features">সুবিধাসমূহ</a>
            <a href="#media">FTP ও লাইভ টিভি</a>
            <a href="#payment">বিল পেমেন্ট</a>
            <a href="https://selfcare.panmtech.com/customer/login" class="btn-login" target="_blank">🔐 ইউজার লগইন</a>
        </nav>
    </header>

    <div class="hero">
        <div class="hero-badges">
            <span>✅ BTRC অনুমোদিত</span>
            <span>•</span>
            <span>🚀 YouTube, Facebook &amp; BDIX Upto 100 Mbps</span>
            <span>•</span>
            <span>🌐 IPv6 Ready</span>
        </div>
        <h2>দর্শনার সেরা হাই-স্পিড ফাইবার অপটিক ইন্টারনেট</h2>
        <p>বাফারহীন 4K স্ট্রিমিং, লো-পিং গেমিং, লার্জেস্ট FTP সার্ভার এবং ২৪/৭ নিরবচ্ছিন্ন কাস্টমার সাপোর্ট—এখন সাশ্রয়ী মূল্যে আপনার ঘরে।</p>
        <div class="btn-group">
            <a href="#packages" class="btn btn-white">📦 প্যাকেজ দেখুন</a>
            <a href="https://selfcare.panmtech.com/customer/login" class="btn btn-outline" target="_blank">👤 কাস্টমার সেলফকেয়ার</a>
            <a href="https://chat.whatsapp.com/DOAmXxlqqoaLPpeQ6FXwA8?s=cl&p=a&iam=2" class="btn btn-outline" target="_blank">💬 ইউজার গ্রুপে যুক্ত হন</a>
        </div>
    </div>

    <section id="packages">
        <h2 class="section-title">মাসিক ইন্টারনেট প্যাকেজসমূহ</h2>
        <p class="section-sub">আপনার প্রয়োজন অনুযায়ী সেরা স্পিডের প্যাকেজটি বেছে নিন (সকল প্যাকেজে BDIX ও Facebook/YouTube বুস্ট সুবিধা)</p>

        <div class="pkg-grid">
            <div class="pkg-card">
                <div class="pkg-speed">25 <span>Mbps</span></div>
                <div class="pkg-price">৳৫০০ <small>/ প্রতি মাস</small></div>
                <ul class="pkg-list">
                    <li>আনলিমিটেড হাই-স্পিড ডাটা</li>
                    <li>YouTube ও Facebook বুস্ট</li>
                    <li>BDIX ও FTP সার্ভার সুবিধা</li>
                    <li>২৪/৭ কাস্টমার সাপোর্ট</li>
                </ul>
                <button class="btn btn-order" onclick="orderPack('25 Mbps - 500 Tk')">সংযোগ নিন</button>
            </div>

            <div class="pkg-card">
                <div class="pkg-speed">30 <span>Mbps</span></div>
                <div class="pkg-price">৳৫২৫ <small>/ প্রতি মাস</small></div>
                <ul class="pkg-list">
                    <li>আনলিমিটেড হাই-স্পিড ডাটা</li>
                    <li>ফুল HD ভিডিও স্ট্রিমিং</li>
                    <li>BDIX ও লাইভ টিভি সার্ভার</li>
                    <li>২৪/৭ কাস্টমার সাপোর্ট</li>
                </ul>
                <button class="btn btn-order" onclick="orderPack('30 Mbps - 525 Tk')">সংযোগ নিন</button>
            </div>

            <div class="pkg-card">
                <div class="pkg-speed">35 <span>Mbps</span></div>
                <div class="pkg-price">৳৬০০ <small>/ প্রতি মাস</small></div>
                <ul class="pkg-list">
                    <li>আনলিমিটেড হাই-স্পিড ডাটা</li>
                    <li>একাধিক ডিভাইস ব্যবহারের উপযোগী</li>
                    <li>ফাস্ট ডাউনলোড ও BDIX</li>
                    <li>২৪/৭ কাস্টমার সাপোর্ট</li>
                </ul>
                <button class="btn btn-order" onclick="orderPack('35 Mbps - 600 Tk')">সংযোগ নিন</button>
            </div>

            <div class="pkg-card popular">
                <span class="badge-pop">সেরা ভ্যালু প্যাক</span>
                <div class="pkg-speed">60 <span>Mbps</span></div>
                <div class="pkg-price">৳৭০০ <small>/ প্রতি মাস</small></div>
                <ul class="pkg-list">
                    <li>সুপারফাস্ট 60 Mbps স্পিড</li>
                    <li>4K ইউটিউব ও স্মুথ অনলাইন গেমিং</li>
                    <li>IPv6 ও লার্জেস্ট FTP এক্সেস</li>
                    <li>২৪/৭ কাস্টমার সাপোর্ট</li>
                </ul>
                <button class="btn btn-order" onclick="orderPack('60 Mbps - 700 Tk')">সংযোগ নিন</button>
            </div>

            <div class="pkg-card">
                <div class="pkg-speed">50 <span>Mbps</span></div>
                <div class="pkg-price">৳৮০০ <small>/ প্রতি মাস</small></div>
                <ul class="pkg-list">
                    <li>ডেডিকেটেড স্ট্যাবল ব্যান্ডউইথ</li>
                    <li>লো-পিং গেমিং এক্সপেরিয়েন্স</li>
                    <li>অপটিক্যাল ফাইবার FTTH সংযোগ</li>
                    <li>২৪/৭ কাস্টমার সাপোর্ট</li>
                </ul>
                <button class="btn btn-order" onclick="orderPack('50 Mbps - 800 Tk')">সংযোগ নিন</button>
            </div>

            <div class="pkg-card">
                <div class="pkg-speed">150 <span>Mbps</span></div>
                <div class="pkg-price">৳১২০০ <small>/ প্রতি মাস</small></div>
                <ul class="pkg-list">
                    <li>আল্ট্রা-ফাস্ট 150 Mbps স্পিড</li>
                    <li>হেভি ইউজার ও স্মার্ট হোমের জন্য সেরা</li>
                    <li>বাফারহীন লাইভ টিভি ও FTP</li>
                    <li>অগ্রাধিকার ভিত্তিক সাপোর্ট</li>
                </ul>
                <button class="btn btn-order" onclick="orderPack('150 Mbps - 1200 Tk')">সংযোগ নিন</button>
            </div>

            <div class="pkg-card">
                <div class="pkg-speed">150 <span>Mbps</span></div>
                <div class="pkg-price">৳২১০০ <small>/ প্রতি মাস</small></div>
                <ul class="pkg-list">
                    <li>প্রিমিয়াম কর্পোরেট/অফিস প্যাকেজ</li>
                    <li>পাবলিক IP ও অ্যাডভান্স মনিটরিং</li>
                    <li>সর্বোচ্চ আপটাইম গ্যারান্টি</li>
                    <li>২৪/৭ ডেডিকেটেড সাপোর্ট টিম</li>
                </ul>
                <button class="btn btn-order" onclick="orderPack('150 Mbps - 2100 Tk')">সংযোগ নিন</button>
            </div>
        </div>
    </section>

    <section id="features">
        <h2 class="section-title">কেন আমাদের ইন্টারনেট সেরা?</h2>
        <p class="section-sub">আধুনিক প্রযুক্তি ও দক্ষ সাপোর্ট টিমের মাধ্যমে আমরা নিশ্চিত করি নিরবচ্ছিন্ন সেবা</p>
        <div class="feat-grid">
            <div class="feat-item">🎧 24/7 Customer Support</div>
            <div class="feat-item">🔌 FTTH Fiber Connectivity</div>
            <div class="feat-item">👷 Big Support Team</div>
            <div class="feat-item">🎬 Connected with Largest FTP</div>
            <div class="feat-item">🎮 Excellent Gaming Experience</div>
            <div class="feat-item">🌐 Public IP &amp; IPv6 Support</div>
            <div class="feat-item">📊 Advance Network Monitoring</div>
            <div class="feat-item">⚡ Upto 100 Mbps BDIX &amp; Social</div>
        </div>
    </section>

    <section id="media">
        <div class="media-wrapper">
            <h2 class="section-title">ফ্রি FTP সার্ভার ও লাইভ টিভি</h2>
            <p class="section-sub">আমাদের 