<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ATLAS: ارائه</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Vazirmatn:wght@300;400;500;700&display=swap" rel="stylesheet">
    <style>
        /* --- Color Palette --- */
        :root {
            --bg-dark: #0D1117;
            --bg-medium: #161B22;
            --border-color: #30363D;
            --text-primary: #E6EDF3;
            --text-secondary: #8B949E;
            --accent-gold: #C9B037;
            --accent-blue: #1A3A6D;
            --accent-blue-light: #388BFD;
        }

        body {
            font-family: 'Vazirmatn', sans-serif;
            background-color: var(--bg-dark);
            color: var(--text-primary);
            margin: 0;
            padding: 0;
            overflow: hidden;
        }
        .slide {
            width: 100vw;
            height: 100vh;
            display: none;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            padding: 5vw;
            box-sizing: border-box;
            text-align: center;
            position: absolute;
            top: 0;
            left: 0;
            opacity: 0;
            transition: opacity 0.7s ease-in-out;
            background: radial-gradient(circle at top left, rgba(26, 58, 109, 0.1), transparent 40%),
                        radial-gradient(circle at bottom right, rgba(201, 176, 55, 0.05), transparent 30%);
        }
        .slide.active {
            display: flex;
            opacity: 1;
            z-index: 1;
        }
        .slide-content {
            max-width: 950px;
            width: 100%;
        }
        h1 {
            font-size: 4rem;
            font-weight: 700;
            margin-bottom: 0.5rem;
            color: #ffffff;
            text-shadow: 0 0 15px rgba(201, 176, 55, 0.3);
        }
        h2 {
            font-size: 1.75rem;
            font-weight: 300;
            margin-bottom: 2rem;
            color: var(--text-secondary);
        }
        h3 {
            font-size: 2.5rem;
            font-weight: 500;
            margin-bottom: 3rem;
            border-bottom: 2px solid var(--accent-gold);
            padding-bottom: 1rem;
            display: inline-block;
            color: #ffffff;
        }
        p, li {
            font-size: 1.25rem;
            line-height: 1.9;
            font-weight: 300;
            color: var(--text-primary);
        }
        ul {
            list-style-type: none;
            padding: 0;
            text-align: right;
            display: inline-block;
            max-width: 100%;
        }
        li {
            padding-right: 2rem;
            position: relative;
            margin-bottom: 1.25rem;
        }
        li::before {
            content: '◆';
            position: absolute;
            right: 0;
            color: var(--accent-gold);
            font-size: 1rem;
            line-height: 1.8;
        }
        .slide-footer {
            position: absolute;
            bottom: 2rem;
            left: 0;
            right: 0;
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 0 2.5rem;
            font-size: 0.9rem;
            color: var(--text-secondary);
        }
        .nav-button {
            position: fixed;
            top: 50%;
            transform: translateY(-50%);
            background-color: rgba(33, 38, 45, 0.4);
            border: 1px solid var(--border-color);
            color: var(--text-secondary);
            cursor: pointer;
            border-radius: 50%;
            z-index: 10;
            transition: all 0.3s ease;
            width: 50px;
            height: 50px;
            display: flex;
            justify-content: center;
            align-items: center;
        }
        .nav-button:hover {
            background-color: rgba(48, 54, 61, 0.7);
            border-color: var(--accent-gold);
            color: var(--accent-gold);
            transform: translateY(-50%) scale(1.1);
        }
        #prev-btn { left: 2.5rem; }
        #next-btn { right: 2.5rem; }
        .icon-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
            gap: 2.5rem;
            margin-top: 3rem;
        }
        .icon-item {
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 1rem;
        }
        .icon-item svg {
            width: 48px;
            height: 48px;
            color: var(--accent-gold);
            opacity: 0.9;
        }
        .diagram {
            border: 1px solid var(--border-color);
            background-color: var(--bg-medium);
            padding: 2rem;
            border-radius: 0.75rem;
            font-family: monospace;
            text-align: left;
            direction: ltr;
        }
        .diagram-box {
            background-color: #21262d;
            border: 1px solid var(--border-color);
            color: var(--text-primary);
            padding: 1rem;
            border-radius: 0.5rem;
            margin-bottom: 1rem;
            text-align: center;
            transition: all 0.3s ease;
        }
        .diagram-box:hover {
            border-color: var(--accent-gold);
            box-shadow: 0 0 15px rgba(201, 176, 55, 0.2);
        }
        .diagram-arrow {
            text-align: center;
            color: var(--text-secondary);
            font-size: 1.5rem;
            margin-bottom: 1rem;
        }
        .code-block {
            background-color: var(--bg-medium);
            color: var(--text-primary);
            padding: 1.5rem;
            border-radius: 0.5rem;
            text-align: left;
            direction: ltr;
            font-family: monospace;
            white-space: pre-wrap;
            width: 100%;
            max-width: 800px;
            border: 1px solid var(--border-color);
        }
        .table-container {
            width: 100%;
            overflow-x: auto;
            border: 1px solid var(--border-color);
            border-radius: 0.5rem;
        }
        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 0;
        }
        th, td {
            border: 1px solid var(--border-color);
            padding: 1rem;
            text-align: right;
        }
        th {
            background-color: #21262d;
            font-weight: 500;
            color: #ffffff;
        }
        .highlight-blue {
            color: var(--accent-blue-light);
        }
        .highlight-gold {
            color: var(--accent-gold);
        }
        .accent-box {
            padding: 1.5rem;
            background-color: var(--bg-medium);
            border: 1px solid var(--border-color);
            border-left: 5px solid var(--accent-gold);
            border-radius: 0.5rem;
            text-align: right;
            transition: all 0.3s ease;
        }
         .accent-box:hover {
            border-color: var(--accent-gold);
            transform: translateY(-2px);
         }
        .accent-box h4 {
            font-size: 1.1rem;
            font-weight: 500;
            margin-bottom: 0.5rem;
        }
         .accent-box p {
            font-size: 1rem;
            color: var(--text-secondary);
         }
    </style>
</head>
<body>

    <!-- Slide 1: Cover -->
    <div class="slide active">
        <div class="slide-content">
            <h1 class="text-7xl">ATLAS</h1>
            <h2 class="text-2xl">ابزار استراتژی‌سازی هوشمند و چندلایه</h2>
            <p class="text-xl text-gray-400 mt-4 tracking-widest">AI-DRIVEN TACTICAL LAYERED ANALYTICS SYSTEM</p>
        </div>
        <div class="slide-footer">
            <span>شرکت PORSIT</span>
            <span class="page-number">1 / 44</span>
        </div>
    </div>

    <!-- Slide 2: Vision Statement -->
    <div class="slide">
        <div class="slide-content">
            <h3>Vision Statement: هدف کلان ابزار ATLAS</h3>
            <p>هدف ATLAS، توانمندسازی مدیران برای مواجهه با دنیای پیچیده و غیرخطی است. با استفاده از AI Agents و داده‌های زنده، تصمیم‌گیری‌ها به سمت هوشمندی و پیش‌بینی دقیق‌تر هدایت می‌شوند.</p>
            <div class="icon-grid mt-12">
                <div class="icon-item">
                    <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M5 12s2.545-5 7-5c4.454 0 7 5 7 5s-2.546 5-7 5c-4.455 0-7-5-7-5z"/><path d="M12 13a1 1 0 1 0 0-2 1 1 0 0 0 0 2z"/><path d="M22 12c0 4.418-4.03 8-9 8s-9-3.582-9-8 4.03-8 9-8 9 3.582 9 8z"/></svg>
                    <span>تحلیل گذشته</span>
                </div>
                <div class="icon-item">
                    <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 6v6h-6"/><path d="M3 12a9 9 0 0 1 15-6.7L21 3"/><path d="M3 18v-6h6"/><path d="M21 12a9 9 0 0 1-15 6.7L3 21"/></svg>
                    <span>واکنش لحظه‌ای</span>
                </div>
                <div class="icon-item">
                    <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="m9 18 6-6-6-6"/></svg>
                    <span>طراحی آینده</span>
                </div>
            </div>
        </div>
        <div class="slide-footer"><span>چشم‌انداز</span><span class="page-number">2 / 44</span></div>
    </div>

    <!-- Slide 3: Problems -->
    <div class="slide">
        <div class="slide-content">
            <h3>چالش‌های رایج در تصمیم‌گیری‌های استراتژیک</h3>
            <div class="grid md:grid-cols-2 gap-8 text-right">
                <div>
                    <h4 class="text-xl font-bold mb-4 highlight-blue">چالش‌ها:</h4>
                    <ul>
                        <li>تصمیمات فردمحور، غیرقابل تکرار و شهودی</li>
                        <li>نبود فهم مشترک از سناریوها در تیم‌ها</li>
                        <li>فاصله زیاد بین داده و تصمیم</li>
                        <li>عدم شبیه‌سازی قبل از اجرا</li>
                        <li>عدم اتصال روایت برند به مسیر اجرایی</li>
                    </ul>
                </div>
                <div>
                    <h4 class="text-xl font-bold mb-4 highlight-gold">راه حل ATLAS:</h4>
                    <ul>
                        <li>ماژول‌های شبیه‌سازی سناریو</li>
                        <li>سیستم پشتیبانی تصمیم‌گیری Real-time</li>
                        <li>ترکیب Narrative + Protocol</li>
                        <li>ایجاد روایات تصمیم‌گیری قابل اتکا</li>
                    </ul>
                </div>
            </div>
        </div>
        <div class="slide-footer"><span>مسئله</span><span class="page-number">3 / 44</span></div>
    </div>
    
    <!-- Slide 4: Design Philosophy -->
    <div class="slide">
        <div class="slide-content">
            <h3>فلسفه طراحی ATLAS</h3>
            <p>ATLAS یک سیستم هوشمند، تطبیقی و چندلایه است که به مدیران ارشد کمک می‌کند تا تصمیمات استراتژیک را با دقت و پیش‌بینی انجام دهند.</p>
            <div class="icon-grid mt-12">
                <div class="icon-item">
                    <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="m12 8-2 4 2 4 2-4-2-4z"/><path d="M12 2a10 10 0 1 0 10 10A10 10 0 0 0 12 2z"/></svg>
                    <span class="font-semibold">هوشمندی</span>
                    <p class="text-sm text-gray-400">هدایت تصمیمات با AI Agents و داده‌های زنده.</p>
                </div>
                <div class="icon-item">
                     <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 22c5.523 0 10-4.477 10-10S17.523 2 12 2 2 6.477 2 12s4.477 10 10 10z"/><path d="m9 12 2 2 4-4"/></svg>
                    <span class="font-semibold">تطبیق‌پذیری</span>
                    <p class="text-sm text-gray-400">ایجاد و ارزیابی سناریوهای مختلف برای وضعیت‌های متفاوت.</p>
                </div>
                <div class="icon-item">
                    <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M16 17h-4a2 2 0 0 1-2-2V7a2 2 0 0 1 2-2h4a2 2 0 0 1 2 2v8a2 2 0 0 1-2 2Z"/><path d="M4 17a2 2 0 0 1-2-2V7c0-1.1.9-2 2-2h2"/><path d="M22 7a2 2 0 0 0-2-2h-2"/></svg>
                    <span class="font-semibold">چندلایه بودن</span>
                    <p class="text-sm text-gray-400">تحلیل در سه سطح گذشته، حال و آینده برای تصمیم‌گیری جامع.</p>
                </div>
            </div>
        </div>
        <div class="slide-footer"><span>فلسفه طراحی</span><span class="page-number">4 / 44</span></div>
    </div>

    <!-- Slide 5: Conceptual Architecture -->
    <div class="slide">
        <div class="slide-content">
            <h3>معماری مفهومی ATLAS</h3>
            <div class="diagram">
                <div class="diagram-box" style="border-color: var(--accent-blue-light);">Cognitive Layer (هسته معنایی: AI Agents, تحلیل نیت)</div>
                <div class="diagram-arrow">↓</div>
                <div class="diagram-box" style="border-color: var(--accent-gold);">Simulation Layer (محیط شبیه‌سازی برای تست سناریوها)</div>
                <div class="diagram-arrow">↓</div>
                <div class="diagram-box">Temporal Engine (لایه زمانی برای پیش‌بینی و حافظه)</div>
                <div class="diagram-arrow">↓</div>
                <div class="diagram-box">Autonomous Agent Layer (پیشنهاد و بهبود سناریوها توسط AI Agents)</div>
            </div>
        </div>
        <div class="slide-footer"><span>معماری مفهومی</span><span class="page-number">5 / 44</span></div>
    </div>

    <!-- Slide 6: Main Modules -->
    <div class="slide">
        <div class="slide-content">
            <h3>ماژول‌های اصلی ATLAS</h3>
            <p>ATLAS شامل چهار ماژول اصلی است که به طور مستقل یا در هم تنیده عمل می‌کنند.</p>
            <div class="grid md:grid-cols-2 gap-6 mt-8">
                <div class="accent-box" style="border-left-color: var(--accent-blue-light);">
                    <h4 class="highlight-blue">Scenario Builder + Simulator</h4>
                    <p>طراحی و شبیه‌سازی سناریوهای استراتژیک.</p>
                </div>
                <div class="accent-box">
                    <h4 class="highlight-gold">Strategic Heatmap + Drift Monitor</h4>
                    <p>ردیابی و ارزیابی وضعیت و انحرافات استراتژیک.</p>
                </div>
                <div class="accent-box">
                    <h4 class="highlight-gold">AI Scenario Agents</h4>
                    <p>ایجنت‌های هوشمند برای تحلیل و پیشنهاد سناریوها.</p>
                </div>
                <div class="accent-box" style="border-left-color: var(--accent-blue-light);">
                    <h4 class="highlight-blue">Data Sync + API Layer</h4>
                    <p>همگام‌سازی داده‌ها و ارتباط با سیستم‌های خارجی.</p>
                </div>
            </div>
        </div>
        <div class="slide-footer"><span>ماژول‌ها</span><span class="page-number">6 / 44</span></div>
    </div>
    
    <!-- Slide 7: Scenario Builder + Simulator -->
    <div class="slide">
        <div class="slide-content">
            <h3>Scenario Builder + Simulator</h3>
            <p>این ماژول به طراحی، ساخت و شبیه‌سازی سناریوهای استراتژیک در یک محیط بصری و تعاملی کمک می‌کند.</p>
            <ul class="mt-8">
                <li><strong class="highlight-blue">Scenario Canvas:</strong> فریم‌ورک بصری برای ساخت مسیرهای استراتژیک.</li>
                <li><strong class="highlight-blue">Simulation Sandbox:</strong> محیط شبیه‌سازی برای بررسی سناریوها در شرایط مختلف.</li>
                <li><strong class="highlight-blue">Divergence Engine:</strong> تولید خودکار مسیرهای موازی با استفاده از LLM.</li>
            </ul>
        </div>
        <div class="slide-footer"><span>ماژول‌ها</span><span class="page-number">7 / 44</span></div>
    </div>

    <!-- Slide 8: Strategic Heatmap + Drift Monitor -->
    <div class="slide">
        <div class="slide-content">
            <h3>Strategic Heatmap + Drift Monitor</h3>
            <p>این ماژول به کاربران کمک می‌کند تا مسیرهای استراتژیک فعال و انحرافات آن‌ها را به صورت بصری شبیه‌سازی و بررسی کنند.</p>
            <ul class="mt-8">
                <li><strong class="highlight-gold">Heatmap استراتژیک:</strong> نمای تصویری از مسیرهای فعال و متوقف.</li>
                <li><strong class="highlight-gold">Relation Graph:</strong> نمایش ارتباط بین مسیرها و تصمیمات.</li>
                <li><strong class="highlight-gold">Conflict Detector:</strong> شناسایی تضادهای استراتژیک بین مسیرها.</li>
            </ul>
        </div>
        <div class="slide-footer"><span>ماژول‌ها</span><span class="page-number">8 / 44</span></div>
    </div>

    <!-- Slide 9: Distinctive Features -->
    <div class="slide">
        <div class="slide-content">
            <h3>ویژگی‌های متمایز ATLAS</h3>
            <div class="grid md:grid-cols-2 gap-6 mt-8 text-center">
                <div class="accent-box">Real-Time Strategic Heatmap</div>
                <div class="accent-box">Scenario Simulation Sandbox</div>
                <div class="accent-box">Story-to-Protocol Engine</div>
                <div class="accent-box">Strategy-as-Code</div>
            </div>
        </div>
        <div class="slide-footer"><span>ویژگی‌ها</span><span class="page-number">9 / 44</span></div>
    </div>

    <!-- Slide 10: Scenario Simulation Sandbox -->
    <div class="slide">
        <div class="slide-content">
            <h3>Scenario Simulation Sandbox</h3>
            <p>این قابلیت به کاربران امکان می‌دهد تا سناریوهای استراتژیک را پیش از اجرا در یک محیط امن و شبیه‌سازی‌شده آزمایش کنند.</p>
            <ul class="mt-8">
                <li><strong>ارزیابی احتمال موفقیت:</strong> تحلیل پیامدها و جلوگیری از ریسک‌های اجرایی.</li>
                <li><strong>شبیه‌سازی پویا:</strong> شبیه‌سازی رفتار بازار، تعاملات مصرف‌کننده، و تصمیمات داخلی.</li>
                <li><strong>محیط امن:</strong> تست ایده‌ها بدون تاثیر بر عملیات واقعی.</li>
            </ul>
        </div>
        <div class="slide-footer"><span>ویژگی‌ها</span><span class="page-number">10 / 44</span></div>
    </div>

    <!-- Slide 11: Real-Time Strategic Heatmap -->
    <div class="slide">
        <div class="slide-content">
            <h3>Real-Time Strategic Heatmap</h3>
            <p>نمای زنده و تصویری از وضعیت مسیرهای استراتژیک فعال و رهاشده که به مدیران امکان پیگیری و تصمیم‌گیری لحظه‌ای می‌دهد.</p>
            <ul class="mt-8">
                <li><strong>نمای زنده:</strong> نمایش مسیرهای فعال و متوقف شده در زمان واقعی.</li>
                <li><strong>اولویت‌بندی:</strong> رنگ‌بندی بر اساس اولویت‌ها و وضعیت سناریوها.</li>
                <li><strong>پشتیبانی از تصمیم:</strong> کمک به مدیران برای درک سریع وضعیت و اتخاذ تصمیمات بهتر.</li>
            </ul>
        </div>
        <div class="slide-footer"><span>ویژگی‌ها</span><span class="page-number">11 / 44</span></div>
    </div>

    <!-- Slide 12: Story-to-Protocol Engine -->
    <div class="slide">
        <div class="slide-content">
            <h3>Story-to-Protocol Engine</h3>
            <p>این موتور هوشمند، روایت‌ها و استراتژی‌های کلان برند را به پروتکل‌های اجرایی و ماژول‌های عملیاتی قابل کدگذاری تبدیل می‌کند.</p>
            <ul class="mt-8">
                <li><strong>ایجاد پیوستگی:</strong> اتصال مستقیم بین روایت برند و فرآیندهای اجرایی.</li>
                <li><strong>عملیاتی‌سازی استراتژی:</strong> تبدیل مفاهیم انتزاعی به تسک‌های قابل اجرا.</li>
                <li><strong>شفافیت:</strong> کدگذاری تصمیمات بر اساس روایت‌های اصلی برند.</li>
            </ul>
        </div>
        <div class="slide-footer"><span>ویژگی‌ها</span><span class="page-number">12 / 44</span></div>
    </div>

    <!-- Slide 13: Strategy-as-Code -->
    <div class="slide">
        <div class="slide-content">
            <h3>Strategy-as-Code</h3>
            <p>امکان ذخیره، نسخه‌بندی و بازنویسی استراتژی‌ها به‌صورت فایل‌های کد (YAML/JSON) برای شفافیت و یکپارچگی.</p>
            <div class="code-block mt-8">
                <pre><span style="color: var(--accent-blue-light);">strategy:</span>
  <span style="color: var(--text-secondary);">name:</span> "Market Expansion Q4"
  <span style="color: var(--text-secondary);">owner:</span> "Strategy Team"
  <span style="color: var(--text-secondary);">version:</span> 1.2
  <span style="color: var(--accent-blue-light);">paths:</span>
    - <span style="color: var(--text-secondary);">path:</span> "Launch in new region"
      <span style="color: var(--text-secondary);">status:</span> "<span style="color: var(--accent-gold);">active</span>"
      <span style="color: var(--text-secondary);">budget:</span> 500000
      <span style="color: var(--text-secondary);">dependencies:</span> ["legal_approval"]
    - <span style="color: var(--text-secondary);">path:</span> "Digital marketing campaign"
      <span style="color: var(--text-secondary);">status:</span> "pending"
      <span style="color: var(--text-secondary);">budget:</span> 250000
      <span style="color: var(--text-secondary);">dependencies:</span> ["launch_in_new_region"]
                </pre>
            </div>
        </div>
        <div class="slide-footer"><span>ویژگی‌ها</span><span class="page-number">13 / 44</span></div>
    </div>

    <!-- Slide 14: AI Models -->
    <div class="slide">
        <div class="slide-content">
            <h3>مدل‌های هوش مصنوعی پیشنهادی برای ATLAS</h3>
            <div class="table-container">
                <table>
                    <thead>
                        <tr>
                            <th>مدل</th>
                            <th>نمونه‌ها</th>
                            <th>کاربرد در ATLAS</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr>
                            <td class="highlight-gold">LLM</td>
                            <td>GPT-4o, Claude 3</td>
                            <td>تعاملات انسانی، سناریوسازی</td>
                        </tr>
                        <tr>
                            <td class="highlight-gold">LAM</td>
                            <td>ReAct, GPT-4o</td>
                            <td>ساخت سناریو، تصمیم‌سازی</td>
                        </tr>
                        <tr>
                            <td class="highlight-gold">MoE</td>
                            <td>Mixtral</td>
                            <td>تحلیل‌های تخصصی و چندگانه</td>
                        </tr>
                        <tr>
                            <td class="highlight-gold">MLM</td>
                            <td>MiniLM, DistilBERT</td>
                            <td>تحلیل معنایی، درک نیت</td>
                        </tr>
                        <tr>
                            <td class="highlight-gold">LCM</td>
                            <td>Claude 3</td>
                            <td>تحلیل پیچیده و استنتاج</td>
                        </tr>
                    </tbody>
                </table>
            </div>
        </div>
        <div class="slide-footer"><span>مدل‌های AI</span><span class="page-number">14 / 44</span></div>
    </div>

    <!-- Slide 15: LLM -->
    <div class="slide">
        <div class="slide-content">
            <h3>LLM – Large Language Model</h3>
            <p>مدل‌های زبانی بزرگ، هسته تعاملات و تولید محتوا در ATLAS هستند.</p>
            <ul class="mt-8">
                <li><strong>GPT-4o:</strong> ایده‌آل برای تعاملات انسانی روان و شبیه‌سازی سناریوهای پیچیده.</li>
                <li><strong>Claude 3:</strong> قدرتمند در سناریوسازی، تحلیل‌های عمیق و استنتاج‌های منطقی.</li>
                <li><strong>ویژگی‌ها:</strong> قدرت تولید متن دقیق، انعطاف‌پذیری بالا در تعامل با کاربر.</li>
            </ul>
        </div>
        <div class="slide-footer"><span>مدل‌های AI</span><span class="page-number">15 / 44</span></div>
    </div>

    <!-- Slide 16: LAM -->
    <div class="slide">
        <div class="slide-content">
            <h3>LAM – Language Action Model</h3>
            <p>این مدل‌ها زبان را به عمل تبدیل کرده و فرآیند تصمیم‌سازی را شبیه‌سازی می‌کنند.</p>
            <ul class="mt-8">
                <li><strong>فرآیند:</strong> Reason (استدلال) -> Act (عمل) -> Observe (مشاهده).</li>
                <li><strong>کاربرد:</strong> استفاده از ReAct برای شبیه‌سازی تصمیم‌گیری‌های عامل‌محور.</li>
                <li><strong>مزایا:</strong> تشخیص نیت‌ها، شکستن تسک‌های پیچیده به مراحل ساده‌تر، شبیه‌سازی تصمیمات.</li>
            </ul>
        </div>
        <div class="slide-footer"><span>مدل‌های AI</span><span class="page-number">16 / 44</span></div>
    </div>

    <!-- Slide 17: MoE -->
    <div class="slide">
        <div class="slide-content">
            <h3>MoE – Mixture of Experts</h3>
            <p>در این معماری، مدل‌های متخصص مختلف برای تحلیل‌های تخصصی و موازی به کار گرفته می‌شوند.</p>
            <ul class="mt-8">
                <li><strong>Mixtral:</strong> ترکیب بهینه تخصص‌ها برای شبیه‌سازی سناریوهای متعدد و پیچیده.</li>
                <li><strong>GShard:</strong> مقیاس‌پذیری بالا برای تحلیل‌های سنگین و پیچیده در سطح سازمانی.</li>
                <li><strong>مزایا:</strong> افزایش دقت و کارایی در تحلیل‌های چندوجهی با استفاده از خبره‌های متفاوت.</li>
            </ul>
        </div>
        <div class="slide-footer"><span>مدل‌های AI</span><span class="page-number">17 / 44</span></div>
    </div>
    
    <!-- Slide 18: AI-User Interactions -->
    <div class="slide">
        <div class="slide-content">
            <h3>تعاملات هوش مصنوعی با کاربر</h3>
            <p>ایجنت‌های هوشمند ATLAS برای تعامل موثر و شفاف با کاربر طراحی شده‌اند.</p>
            <div class="icon-grid mt-12">
                <div class="icon-item">
                    <p class="font-bold text-lg">Guided Autonomy</p>
                    <p class="text-sm text-gray-400">توانایی ایجنت‌ها در راهنمایی کاربر بدون تصمیم‌گیری نهایی.</p>
                </div>
                <div class="icon-item">
                    <p class="font-bold text-lg">Multi-Agent Collaboration</p>
                    <p class="text-sm text-gray-400">همکاری بین ایجنت‌ها برای تحلیل‌های پیچیده و جامع.</p>
                </div>
                <div class="icon-item">
                    <p class="font-bold text-lg">Explainable Reasoning</p>
                    <p class="text-sm text-gray-400">توضیح شفاف فرآیند تصمیم‌گیری ایجنت‌ها به کاربر.</p>
                </div>
            </div>
        </div>
        <div class="slide-footer"><span>تجربه کاربری</span><span class="page-number">18 / 44</span></div>
    </div>
    
    <!-- Slide 19: User-Oriented Dashboard -->
    <div class="slide">
        <div class="slide-content">
            <h3>User-Oriented Dashboard Layer</h3>
            <p>لایه داشبورد ATLAS با هدف ارائه یک تجربه کاربری ساده و قدرتمند برای مدیران و تصمیم‌گیران طراحی شده است.</p>
            <ul class="mt-8">
                <li><strong>تعامل بصری:</strong> قابلیت drag-and-drop برای ساخت سناریوها.</li>
                <li><strong>کنترل کامل:</strong> دکمه‌های active toggle برای فعال/غیرفعال کردن مسیرها.</li>
                <li><strong>تحلیل زمانی:</strong> تنظیمات زمانی برای مشاهده گذشته، حال و آینده استراتژی.</li>
            </ul>
        </div>
        <div class="slide-footer"><span>تجربه کاربری</span><span class="page-number">19 / 44</span></div>
    </div>

    <!-- Slide 20: Strategy-as-Code Export -->
    <div class="slide">
        <div class="slide-content">
            <h3>Strategy-as-Code Export Layer</h3>
            <p>این لایه به کاربران اجازه می‌دهد استراتژی‌های خود را به صورت کد (YAML/JSON) خروجی گرفته و با سیستم‌های دیگر به اشتراک بگذارند.</p>
             <div class="code-block mt-8">
                <pre>
{
  "strategy": {
    "name": "Global Expansion",
    "export_date": "2025-08-15",
    "integrations": ["Jira", "Notion"],
    "paths": [
      { "id": "P01", "status": "active" },
      { "id": "P02", "status": "on_hold" }
    ]
  }
}
                </pre>
            </div>
        </div>
        <div class="slide-footer"><span>تجربه کاربری</span><span class="page-number">20 / 44</span></div>
    </div>

    <!-- Slide 21: Business Model -->
    <div class="slide">
        <div class="slide-content">
            <h3>مدل کسب‌وکار ATLAS</h3>
            <p>ATLAS به‌عنوان یک پلتفرم SaaS برای تصمیم‌گیری‌های استراتژیک در اختیار کسب‌وکارها (هلدینگ‌ها، شرکت‌های متوسط و بزرگ) قرار می‌گیرد.</p>
            <div class="grid md:grid-cols-3 gap-6 mt-8 text-center">
                <div class="accent-box">
                    <h4 class="font-bold text-lg">SaaS عمومی</h4>
                    <p class="text-sm">ابری و آماده استفاده</p>
                </div>
                <div class="accent-box">
                    <h4 class="font-bold text-lg">سفارشی سازمانی</h4>
                    <p class="text-sm">خصوصی و یکپارچه</p>
                </div>
                <div class="accent-box">
                    <h4 class="font-bold text-lg">API-first</h4>
                    <p class="text-sm">برای توسعه‌دهندگان</p>
                </div>
            </div>
        </div>
        <div class="slide-footer"><span>مدل کسب‌وکار</span><span class="page-number">21 / 44</span></div>
    </div>

    <!-- Slide 22: Product Versions -->
    <div class="slide">
        <div class="slide-content">
            <h3>نسخه‌های محصول و لایه‌بندی</h3>
            <ul class="mt-8">
                <li><strong>نسخه SaaS عمومی:</strong> نصب سریع، مناسب برای SME، مشاوران و تیم‌های درون‌شرکتی.</li>
                <li><strong>نسخه سازمانی (Enterprise):</strong> قابل نصب روی Cloud Private یا On-Premise با دسترسی کامل به DSL، Agentها و مدل داده.</li>
                <li><strong>نسخه API-first:</strong> برای ادغام با نرم‌افزارهای خاص سازمانی مانند Jira، Notion و SAP.</li>
            </ul>
        </div>
        <div class="slide-footer"><span>مدل کسب‌وکار</span><span class="page-number">22 / 44</span></div>
    </div>

    <!-- Slide 23: B2B Sales Cycle -->
    <div class="slide">
        <div class="slide-content">
            <h3>چرخه فروش B2B</h3>
            <p>مسیرهای ورود به بازار B2B برای ATLAS بر اساس نیاز و بلوغ سازمان‌ها طراحی شده است.</p>
            <div class="icon-grid mt-12">
                <div class="icon-item">
                    <p class="font-bold text-lg">Consulting-Led Sales</p>
                    <p class="text-sm text-gray-400">معرفی ابزار در پروژه‌های مشاوره استراتژی.</p>
                </div>
                <div class="icon-item">
                    <p class="font-bold text-lg">Education-Led Sales</p>
                    <p class="text-sm text-gray-400">فروش به تیم‌ها با رویکرد آموزشی و کارگاهی.</p>
                </div>
                <div class="icon-item">
                    <p class="font-bold text-lg">API-first Adoption</p>
                    <p class="text-sm text-gray-400">ورود از طریق تیم‌های فنی و توسعه‌دهندگان سازمان.</p>
                </div>
            </div>
        </div>
        <div class="slide-footer"><span>استراتژی عرضه</span><span class="page-number">23 / 44</span></div>
    </div>

    <!-- Slide 24: Market Development Path -->
    <div class="slide">
        <div class="slide-content">
            <h3>مسیر توسعه بازار و توزیع</h3>
            <div class="diagram">
                <div class="diagram-box">فاز ۱: تیم‌های استراتژی در شرکت‌های متوسط</div>
                <div class="diagram-arrow">→</div>
                <div class="diagram-box">فاز ۲: مشاوران و آژانس‌های تخصصی</div>
                <div class="diagram-arrow">→</div>
                <div class="diagram-box">فاز ۳: هلدینگ‌های بزرگ و چندبخشی</div>
                <div class="diagram-arrow">→</div>
                <div class="diagram-box">فاز ۴: بازار جهانی (نسخه انگلیسی)</div>
            </div>
        </div>
        <div class="slide-footer"><span>استراتژی عرضه</span><span class="page-number">24 / 44</span></div>
    </div>

    <!-- Slide 25: Roadmap -->
    <div class="slide">
        <div class="slide-content">
            <h3>نقشه راه توسعه ATLAS</h3>
            <div class="diagram">
                <div class="diagram-box">فاز ۱: راه‌اندازی Scenario Builder و Dashboard</div>
                <div class="diagram-arrow">↓</div>
                <div class="diagram-box">فاز ۲: اتصال لایه زمانی و Narrative Engine</div>
                <div class="diagram-arrow">↓</div>
                <div class="diagram-box">فاز ۳: توسعه AI Agents و Simulation Module</div>
                <div class="diagram-arrow">↓</div>
                <div class="diagram-box">فاز ۴: ادغام با داده‌های زنده و اتصال APIها</div>
                 <div class="diagram-arrow">↓</div>
                <div class="diagram-box">فاز ۵: آماده‌سازی نسخه SaaS عمومی</div>
            </div>
        </div>
        <div class="slide-footer"><span>نقشه راه</span><span class="page-number">25 / 44</span></div>
    </div>
    
    <!-- Slide 26: Go-to-Market Strategy -->
    <div class="slide">
        <div class="slide-content">
            <h3>استراتژی عرضه و توسعه بازار</h3>
            <ul class="mt-8">
                <li><strong>استراتژی‌های ورود:</strong> تمرکز بر رویکردهای مشاورمحور، آموزش‌محور و API-first.</li>
                <li><strong>توسعه بازار جهانی:</strong> ارائه نسخه انگلیسی برای صنایع خاص مانند مالی، لجستیک و انرژی.</li>
                <li><strong>جامعه کاربری:</strong> ایجاد یک جامعه از استراتژیست‌ها و مدیران برای به اشتراک‌گذاری دانش.</li>
            </ul>
        </div>
        <div class="slide-footer"><span>استراتژی عرضه</span><span class="page-number">26 / 44</span></div>
    </div>

    <!-- Slide 27: Brand Philosophy -->
    <div class="slide">
        <div class="slide-content">
            <h3>فلسفه برند ATLAS</h3>
            <p>ATLAS به عنوان لایه ادراکی و شناختی برای تصمیم‌گیری مدیران عمل می‌کند. هویت برند ما بر سه اصل استوار است:</p>
            <div class="icon-grid mt-12">
                <div class="icon-item">
                    <p class="font-bold text-lg">عمق (Depth)</p>
                    <p class="text-sm text-gray-400">توانایی تحلیل لایه‌های پنهان مسائل.</p>
                </div>
                <div class="icon-item">
                    <p class="font-bold text-lg">وضوح (Clarity)</p>
                    <p class="text-sm text-gray-400">ارائه دید شفاف از آینده‌های ممکن.</p>
                </div>
                <div class="icon-item">
                    <p class="font-bold text-lg">قدرت (Cognitive Power)</p>
                    <p class="text-sm text-gray-400">افزایش ظرفیت تصمیم‌گیری انسان.</p>
                </div>
            </div>
        </div>
        <div class="slide-footer"><span>هویت برند</span><span class="page-number">27 / 44</span></div>
    </div>

    <!-- Slide 28: Consulting-Led Sales Strategy -->
    <div class="slide">
        <div class="slide-content">
            <h3>استراتژی فروش مشاورمحور</h3>
            <p>در این رویکرد، ATLAS به عنوان ابزاری قدرتمند در کنار خدمات مشاوره استراتژیک به سازمان‌ها معرفی می‌شود.</p>
            <ul class="mt-8">
                <li><strong>معرفی در پروژه‌ها:</strong> استفاده از ATLAS برای حل چالش‌های واقعی در پروژه‌های استراتژی.</li>
                <li><strong>توانمندسازی تیم‌ها:</strong> ارائه آموزش و مستندسازی برای تیم‌های تصمیم‌گیر سازمان.</li>
                <li><strong>ایجاد ارزش ملموس:</strong> نمایش بازگشت سرمایه از طریق بهبود تصمیمات استراتژیک.</li>
            </ul>
        </div>
        <div class="slide-footer"><span>استراتژی عرضه</span><span class="page-number">28 / 44</span></div>
    </div>
    
    <!-- Slide 29: Team Structure -->
    <div class="slide">
        <div class="slide-content">
            <h3>ساختار تیم ATLAS</h3>
            <p>تیم توسعه ATLAS باید ترکیبی از مهارت‌های فنی، طراحی و استراتژیک باشد.</p>
            <ul class="mt-8">
                <li><strong>تفکر سیستمی:</strong> درک عمیق از سیستم‌های پیچیده و فرآیندهای تصمیم‌گیری.</li>
                <li><strong>درک روایت و تصمیم:</strong> توانایی ترجمه روایت‌های استراتژیک به پروتکل‌های فنی.</li>
                <li><strong>طراحی انسان-ماشین:</strong> توانایی طراحی ابزارهایی که همکاری انسان و هوش مصنوعی را بهینه می‌کنند.</li>
            </ul>
        </div>
        <div class="slide-footer"><span>تیم</span><span class="page-number">29 / 44</span></div>
    </div>

    <!-- Slide 30: Product Team Map -->
    <div class="slide">
        <div class="slide-content">
            <h3>نقشه تیم محصول</h3>
            <p>همکاری بین‌رشته‌ای برای موفقیت ATLAS حیاتی است.</p>
            <div class="diagram">
                <div class="diagram-box">رهبر محصول</div>
                <div class="diagram-arrow">↓</div>
                <div class="grid grid-cols-3 gap-4">
                    <div class="diagram-box" style="border-color: var(--accent-blue-light);">تیم مهندسی (AI/Backend/Frontend)</div>
                    <div class="diagram-box" style="border-color: var(--accent-gold);">تیم طراحی (UX/UI/Research)</div>
                    <div class="diagram-box">تیم استراتژی (مشاوران/تحلیلگران)</div>
                </div>
            </div>
        </div>
        <div class="slide-footer"><span>تیم</span><span class="page-number">30 / 44</span></div>
    </div>

    <!-- Slide 31: Product Integration Map -->
    <div class="slide">
        <div class="slide-content">
            <h3>نقشه یکپارچه محصول (Product Integration Map)</h3>
            <p>ATLAS برای تعامل یکپارچه با اکوسیستم نرم‌افزاری سازمان‌ها طراحی شده است.</p>
            <div class="diagram">
                <div class="diagram-box bg-gray-700">ATLAS Core</div>
                <div class="diagram-arrow">↕</div>
                <div class="grid grid-cols-3 gap-4">
                    <div class="diagram-box">ERP Systems</div>
                    <div class="diagram-box">CRM Systems</div>
                    <div class="diagram-box">BI Tools</div>
                </div>
                <div class="diagram-arrow">↕</div>
                <div class="diagram-box bg-gray-700">External Data (Google Sheets, etc.)</div>
            </div>
        </div>
        <div class="slide-footer"><span>معماری</span><span class="page-number">31 / 44</span></div>
    </div>

    <!-- Slide 32: Technical Architecture -->
    <div class="slide">
        <div class="slide-content">
            <h3>معماری فنی ATLAS</h3>
            <p>معماری فنی ATLAS بر اساس اصول مقیاس‌پذیری، امنیت و انعطاف‌پذیری طراحی شده است.</p>
            <div class="diagram">
                <div class="diagram-box">User Interface (Web App)</div>
                <div class="diagram-arrow">↓ (API Gateway) ↓</div>
                <div class="grid grid-cols-2 gap-4">
                    <div class="diagram-box">Microservices (Scenario, Simulation, Agents)</div>
                    <div class="diagram-box">AI Model Layer (LLM, LAM, MoE)</div>
                </div>
                <div class="diagram-arrow">↓</div>
                <div class="diagram-box">Data Layer (Databases, Data Warehouse)</div>
            </div>
        </div>
        <div class="slide-footer"><span>معماری</span><span class="page-number">32 / 44</span></div>
    </div>

    <!-- Slide 33: Core Data Model -->
    <div class="slide">
        <div class="slide-content">
            <h3>مدل داده ATLAS (Core Data Model)</h3>
            <div class="table-container">
                <table>
                    <thead>
                        <tr>
                            <th>موجودیت</th>
                            <th>توضیح</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr>
                            <td>User</td>
                            <td>اطلاعات پایه کاربر و نقش‌ها (مدیر، تحلیلگر)</td>
                        </tr>
                        <tr>
                            <td>StrategyObject</td>
                            <td>مسیر تصمیم با متادیتای کامل (بودجه، وضعیت، مسئول)</td>
                        </tr>
                        <tr>
                            <td>Scenario</td>
                            <td>ترکیب شرایط، اقدامات و خروجی‌های پیش‌بینی‌شده</td>
                        </tr>
                        <tr>
                            <td>AgentInteraction</td>
                            <td>لاگ کامل تعاملات کاربر با ایجنت‌های هوشمند</td>
                        </tr>
                        <tr>
                            <td>DriftAlert</td>
                            <td>هشدار ثبت‌شده از انحراف یک مسیر استراتژیک</td>
                        </tr>
                    </tbody>
                </table>
            </div>
        </div>
        <div class="slide-footer"><span>معماری</span><span class="page-number">33 / 44</span></div>
    </div>

    <!-- Slide 34: Strategy-as-Code Export Layer -->
    <div class="slide">
        <div class="slide-content">
            <h3>Strategy-as-Code Export Layer</h3>
            <p>ذخیره و به اشتراک‌گذاری استراتژی‌ها به صورت کد برای شفافیت، نسخه‌بندی و ادغام با سیستم‌های دیگر.</p>
            <div class="code-block mt-8">
                <pre>
<span style="color: var(--accent-blue-light);">strategy_object:</span>
  <span style="color: var(--text-secondary);">id:</span> "SO-101"
  <span style="color: var(--text-secondary);">version:</span> "2.1"
  <span style="color: var(--text-secondary);">export_format:</span> "YAML"
  <span style="color: var(--text-secondary);">metadata:</span>
    <span style="color: var(--text-secondary);">owner:</span> "jane.doe@example.com"
    <span style="color: var(--text-secondary);">tags:</span> ["growth", "emea"]
  <span style="color: var(--accent-blue-light);">scenarios:</span>
    - <span style="color: var(--text-secondary);">scenario_id:</span> "SC-201"
      <span style="color: var(--text-secondary);">conditions:</span> { market_growth: ">5%" }
      <span style="color: var(--text-secondary);">outcome:</span> { revenue_increase: "15%" }
                </pre>
            </div>
        </div>
        <div class="slide-footer"><span>معماری</span><span class="page-number">34 / 44</span></div>
    </div>
    
    <!-- Slide 35: Team Structure -->
    <div class="slide">
        <div class="slide-content">
            <h3>ساختار تیم ATLAS</h3>
            <p>موفقیت ATLAS نیازمند تیمی بین‌رشته‌ای با توانایی‌های منحصر به فرد است.</p>
            <ul class="mt-8">
                <li><strong>تفکر سیستمی:</strong> توانایی دیدن تصویر کلان و ارتباطات بین اجزا.</li>
                <li><strong>تخصص بین‌رشته‌ای:</strong> ترکیب مهارت‌های مهندسی داده، طراحی UX، و مشاوره استراتژیک.</li>
                <li><strong>چالش‌های تیمی:</strong> مدیریت همکاری بین افراد با تخصص‌های مختلف برای طراحی و توسعه یک ابزار یکپارچه.</li>
            </ul>
        </div>
        <div class="slide-footer"><span>تیم</span><span class="page-number">35 / 44</span></div>
    </div>

    <!-- Slide 36: Product Team Map -->
    <div class="slide">
        <div class="slide-content">
            <h3>نقشه تیم محصول</h3>
            <p>چیدمان تیم محصول و همکاری‌های بین‌رشته‌ای برای طراحی، توسعه و پشتیبانی از ATLAS.</p>
            <div class="diagram">
                 <div class="diagram-box">رهبری محصول و استراتژی</div>
                <div class="diagram-arrow">↓</div>
                <div class="grid grid-cols-2 gap-4">
                    <div class="diagram-box">تیم توسعه (AI, Backend, Frontend, DevOps)</div>
                    <div class="diagram-box">تیم محصول (Design, Research, Analytics)</div>
                </div>
                 <div class="diagram-arrow">↓</div>
                 <div class="diagram-box">تیم‌های مشاوره‌ای و پشتیبانی مشتری</div>
            </div>
        </div>
        <div class="slide-footer"><span>تیم</span><span class="page-number">36 / 44</span></div>
    </div>

    <!-- Slide 37: Product Integration Map -->
    <div class="slide">
        <div class="slide-content">
            <h3>نقشه یکپارچه محصول</h3>
            <p>ادغام ATLAS با سیستم‌های دیگر برای ایجاد یک سیستم تصمیم‌گیری کامل در سازمان‌ها.</p>
             <div class="diagram">
                <div class="diagram-box bg-gray-700">ATLAS Platform</div>
                <div class="diagram-arrow">↕ (Bi-directional API) ↕</div>
                <div class="grid grid-cols-3 gap-4">
                    <div class="diagram-box">سیستم‌های ERP</div>
                    <div class="diagram-box">ابزارهای BI</div>
                    <div class="diagram-box">Data Streams زنده</div>
                </div>
            </div>
        </div>
        <div class="slide-footer"><span>آینده‌نگری</span><span class="page-number">37 / 44</span></div>
    </div>

    <!-- Slide 38: Future Vision -->
    <div class="slide">
        <div class="slide-content">
            <h3>آینده‌نگری و توسعه ATLAS</h3>
            <p>چشم‌انداز آینده ATLAS شامل قابلیت‌های پیشرفته برای پشتیبانی از تصمیم‌گیری‌های پیچیده‌تر است.</p>
            <ul class="mt-8">
                <li><strong>مدل‌های پیشرفته:</strong> برای بروزرسانی‌های استراتژیک زنده و خودکار.</li>
                <li><strong>پشتیبانی از چند ورودی:</strong> تحلیل داده‌های تصویری، صوتی و متنی به صورت همزمان.</li>
                <li><strong>اتصال عمیق:</strong> ادغام کامل با ERP/BI برای تصمیم‌سازی مبتنی بر عملیات واقعی.</li>
            </ul>
        </div>
        <div class="slide-footer"><span>آینده‌نگری</span><span class="page-number">38 / 44</span></div>
    </div>

    <!-- Slide 39: MVP Development -->
    <div class="slide">
        <div class="slide-content">
            <h3>توسعه و راه‌اندازی نسخه MVP</h3>
            <p>نسخه اولیه ATLAS با تمرکز بر ویژگی‌های ضروری و کاربردی در کوتاه‌ترین زمان ممکن توسعه می‌یابد.</p>
            <ul class="mt-8">
                <li><strong>ویژگی‌های کلیدی MVP:</strong> سناریوساز بصری، Simulation Sandbox ساده، و Dashboard Layer.</li>
                <li><strong>زمان‌بندی:</strong> هدف‌گذاری برای یک چرخه توسعه ۳ تا ۴ ماهه.</li>
                <li><strong>اهداف:</strong> آماده‌سازی محصول برای تست اولیه با گروهی از کاربران منتخب و دریافت بازخورد.</li>
            </ul>
        </div>
        <div class="slide-footer"><span>توسعه</span><span class="page-number">39 / 44</span></div>
    </div>

    <!-- Slide 40: Final Launch -->
    <div class="slide">
        <div class="slide-content">
            <h3>راه‌اندازی نسخه نهایی ATLAS</h3>
            <p>پس از MVP، نسخه نهایی با ویژگی‌ها و بهبودهای بیشتر بر اساس بازخورد کاربران در دسترس عموم قرار می‌گیرد.</p>
            <ul class="mt-8">
                <li><strong>ویژگی‌های نهایی:</strong> ادغام کامل با سیستم‌های ERP/BI، بهبود AI Agents، ماژول Foresight + Hindsight.</li>
                <li><strong>مراحل راه‌اندازی:</strong> ورود تدریجی به بازار، توسعه‌پذیری زیرساخت، و ایجاد تیم پشتیبانی مشتری.</li>
                <li><strong>اهداف پس از راه‌اندازی:</strong> گسترش کارکردها، توسعه مستمر، و پشتیبانی کامل از مشتریان سازمانی.</li>
            </ul>
        </div>
        <div class="slide-footer"><span>توسعه</span><span class="page-number">40 / 44</span></div>
    </div>

    <!-- Slide 41: Advanced Capabilities -->
    <div class="slide">
        <div class="slide-content">
            <h3>قابلیت‌های پیشرفته و توسعه ATLAS</h3>
            <p>ATLAS در نسخه‌های آینده با قابلیت‌های نوآورانه، مرزهای تصمیم‌گیری استراتژیک را جابجا خواهد کرد.</p>
            <ul class="mt-8">
                <li><strong>به‌روزرسانی‌های زنده استراتژی:</strong> استفاده از داده‌های real-time برای تغییر مسیرها به صورت خودکار.</li>
                <li><strong>پشتیبانی از ورودی‌های چندگانه:</strong> تحلیل همزمان صدا، تصویر و نمودار در کنار متن.</li>
                <li><strong>مدل‌های مبتنی بر Tokenization:</strong> استفاده از NFT برای مدیریت و مالکیت سناریوهای استراتژیک.</li>
            </ul>
        </div>
        <div class="slide-footer"><span>آینده‌نگری</span><span class="page-number">41 / 44</span></div>
    </div>

    <!-- Slide 42: Challenges & Solutions -->
    <div class="slide">
        <div class="slide-content">
            <h3>چالش‌ها و راه‌حل‌ها</h3>
            <div class="grid md:grid-cols-2 gap-8 text-right">
                <div>
                    <h4 class="text-xl font-bold mb-4 highlight-blue">چالش‌ها:</h4>
                    <ul>
                        <li>داده‌های ناقص یا نویزی</li>
                        <li>پیچیدگی ادغام با سیستم‌های Legacy</li>
                        <li>مقاومت فرهنگی در برابر تصمیم‌گیری مبتنی بر AI</li>
                        <li>تفسیرپذیری مدل‌های پیچیده</li>
                    </ul>
                </div>
                <div>
                    <h4 class="text-xl font-bold mb-4 highlight-gold">راه‌حل‌های ATLAS:</h4>
                    <ul>
                        <li>مدل‌های هوش مصنوعی مقاوم به خطا</li>
                        <li>لایه API انعطاف‌پذیر و مستندات کامل</li>
                        <li>طراحی انسان-محور و قابلیت Explainable AI</li>
                        <li>داشبوردهای بصری برای شفاف‌سازی</li>
                    </ul>
                </div>
            </div>
        </div>
        <div class="slide-footer"><span>آینده‌نگری</span><span class="page-number">42 / 44</span></div>
    </div>

    <!-- Slide 43: Future Innovations -->
    <div class="slide">
        <div class="slide-content">
            <h3>نوآوری‌های آینده ATLAS</h3>
            <p>ATLAS به طور مداوم با جدیدترین فناوری‌ها برای بهبود مدیریت استراتژی‌ها و تصمیمات تکامل خواهد یافت.</p>
            <ul class="mt-8">
                <li><strong>مدل‌های AI نسل جدید:</strong> برای شبیه‌سازی دقیق‌تر و پیش‌بینی‌های بلندمدت.</li>
                <li><strong>اتصال به فناوری‌های Web3:</strong> استفاده از بلاکچین برای ثبت شفاف و غیرقابل تغییر تصمیمات.</li>
                <li><strong>تحلیل‌های چندوجهی (Multi-modal):</strong> درک عمیق‌تر از محیط با تحلیل همزمان داده‌های تصویری و صوتی.</li>
            </ul>
        </div>
        <div class="slide-footer"><span>آینده‌نگری</span><span class="page-number">43 / 44</span></div>
    </div>

    <!-- Slide 44: Conclusion -->
    <div class="slide">
        <div class="slide-content">
            <h3>نتیجه‌گیری و تماس با ما</h3>
            <p>ATLAS ابزاری برای آینده تصمیم‌گیری استراتژیک است؛ سیستمی هوشمند برای شبیه‌سازی، تحلیل و طراحی آینده.</p>
            <div class="mt-12">
                <p class="text-xl">برای کسب اطلاعات بیشتر و همکاری، با ما در تماس باشید.</p>
                <p class="text-lg mt-4 highlight-gold tracking-wider">info@porsit.com</p>
                <p class="mt-8 text-2xl font-bold">متشکریم</p>
            </div>
        </div>
        <div class="slide-footer"><span>پایان</span><span class="page-number">44 / 44</span></div>
    </div>


    <!-- Navigation Buttons -->
    <button id="prev-btn" class="nav-button">
        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="m15 18-6-6 6-6"/></svg>
    </button>
    <button id="next-btn" class="nav-button">
        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="m9 18 6-6-6-6"/></svg>
    </button>

    <script>
        document.addEventListener('DOMContentLoaded', () => {
            const slides = document.querySelectorAll('.slide');
            const nextBtn = document.getElementById('next-btn');
            const prevBtn = document.getElementById('prev-btn');
            let currentSlide = 0;

            function showSlide(index) {
                slides.forEach((slide, i) => {
                    slide.classList.remove('active');
                });
                slides[index].classList.add('active');
            }

            function nextSlide() {
                currentSlide = (currentSlide + 1) % slides.length;
                showSlide(currentSlide);
            }

            function prevSlide() {
                currentSlide = (currentSlide - 1 + slides.length) % slides.length;
                showSlide(currentSlide);
            }

            nextBtn.addEventListener('click', nextSlide);
            prevBtn.addEventListener('click', prevSlide);

            document.addEventListener('keydown', (e) => {
                if (e.key === 'ArrowRight' || e.key === ' ' || e.key === 'ArrowDown') {
                    e.preventDefault();
                    nextSlide();
                } else if (e.key === 'ArrowLeft' || e.key === 'ArrowUp') {
                    e.preventDefault();
                    prevSlide();
                }
            });

            showSlide(currentSlide);
        });
    </script>

</body>
</html>
