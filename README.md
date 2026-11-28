# Mokhtasar.
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
    <title>مُختصَر — المساعد التمريضي للفرز الذكي وتوجيه المسار العلاجي</title>
    <style>
        /* متغيرات الألوان الطبية الهادئة والتصميم السريع الخالي من الاعتماديات الخارجية */
        :root {
            --bg-page: #f4f7f9;
            --bg-card: #ffffff;
            --bg-subtle: #f8fafc;
            --text-main: #0f172a;
            --text-muted: #475569;
            --border-color: #e2e8f0;
            --primary: #0d9488;
            --primary-dark: #0f766e;
            --primary-light: #f0fdfa;
            --green-bg: #ecfdf5;
            --green-border: #10b981;
            --green-text: #065f46;
            --yellow-bg: #fffbeb;
            --yellow-border: #f59e0b;
            --yellow-text: #92400e;
            --red-bg: #fef2f2;
            --red-border: #ef4444;
            --red-text: #991b1b;
            --radius-lg: 18px;
            --radius-md: 12px;
            --shadow-sm: 0 2px 8px rgba(15, 23, 42, 0.05);
            --shadow-md: 0 6px 20px rgba(15, 23, 42, 0.08);
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            -webkit-tap-highlight-color: transparent;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, "SF Pro Arabic", "Segoe UI", Tahoma, Arial, sans-serif;
            background-color: var(--bg-page);
            color: var(--text-main);
            line-height: 1.6;
            padding-bottom: 40px;
        }

        /* الترويسة وشريط العرض السريع */
        header {
            background: linear-gradient(135deg, #0f766e 0%, #0d9488 100%);
            color: #ffffff;
            padding: 20px 16px 24px;
            border-bottom-left-radius: 24px;
            border-bottom-right-radius: 24px;
            box-shadow: var(--shadow-md);
        }

        .container {
            max-width: 860px;
            margin: 0 auto;
            padding: 0 14px;
        }

        .header-top {
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 12px;
            margin-bottom: 14px;
        }

        .brand {
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .brand-icon {
            width: 44px;
            height: 44px;
            background: rgba(255, 255, 255, 0.18);
            border-radius: 14px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 22px;
            font-weight: bold;
        }

        .brand h1 {
            font-size: 1.65rem;
            font-weight: 800;
            letter-spacing: -0.5px;
        }

        .brand p {
            font-size: 0.85rem;
            opacity: 0.92;
        }

        /* أزرار سيناريوهات العرض للجنة التحكيم */
        .demo-bar {
            background: rgba(255, 255, 255, 0.14);
            padding: 10px 12px;
            border-radius: var(--radius-md);
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            gap: 8px;
        }

        .demo-label {
            font-size: 0.82rem;
            font-weight: 700;
            margin-left: 4px;
        }

        .demo-btn {
            border: none;
            padding: 7px 12px;
            border-radius: 999px;
            font-size: 0.8rem;
            font-weight: 700;
            cursor: pointer;
            font-family: inherit;
            transition: transform 0.12s ease;
        }

        .demo-btn:active { transform: scale(0.96); }
        .demo-green { background: #d1fae5; color: #065f46; }
        .demo-yellow { background: #fef3c7; color: #92400e; }
        .demo-red { background: #fee2e2; color: #991b1b; }

        /* البطاقات والأقسام */
        .card {
            background: var(--bg-card);
            border-radius: var(--radius-lg);
            padding: 20px;
            margin-top: 16px;
            border: 1px solid var(--border-color);
            box-shadow: var(--shadow-sm);
        }

        .section-title {
            font-size: 1.15rem;
            font-weight: 800;
            color: var(--text-main);
            margin-bottom: 14px;
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .badge-step {
            background: var(--primary-light);
            color: var(--primary-dark);
            width: 28px;
            height: 28px;
            border-radius: 8px;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            font-size: 0.9rem;
            font-weight: 800;
        }

        /* الشبكات المتجاوبة */
        .grid-2 {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
            gap: 12px;
        }

        .grid-3 {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(170px, 1fr));
            gap: 10px;
        }

        label.field-label {
            display: block;
            font-size: 0.88rem;
            font-weight: 700;
            color: var(--text-muted);
            margin-bottom: 6px;
        }

        input[type="number"], select, textarea {
            width: 100%;
            padding: 11px 13px;
            border: 1.5px solid var(--border-color);
            border-radius: var(--radius-md);
            font-size: 1rem;
            font-family: inherit;
            color: var(--text-main);
            background: var(--bg-subtle);
            outline: none;
        }

        input:focus, select:focus, textarea:focus {
            border-color: var(--primary);
            background: #ffffff;
        }

        /* أزرار الاختيار (Chips & Checkboxes) */
        .chip-group {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
        }

        .chip-item {
            position: relative;
            cursor: pointer;
            user-select: none;
        }

        .chip-item input {
            position: absolute;
            opacity: 0;
            pointer-events: none;
        }

        .chip-box {
            display: inline-flex;
            align-items: center;
            gap: 6px;
            padding: 9px 14px;
            border-radius: 12px;
            border: 1.5px solid var(--border-color);
            background: var(--bg-subtle);
            font-size: 0.9rem;
            font-weight: 600;
            color: var(--text-main);
            transition: all 0.15s ease;
        }

        .chip-item input:checked + .chip-box {
            background: var(--primary-light);
            border-color: var(--primary);
            color: var(--primary-dark);
            font-weight: 700;
        }

        .chip-item.red-flag input:checked + .chip-box {
            background: var(--red-bg);
            border-color: var(--red-border);
            color: var(--red-text);
        }

        .flag-tag {
            font-size: 0.72rem;
            background: #fee2e2;
            color: #b91c1c;
            padding: 2px 6px;
            border-radius: 6px;
            font-weight: 700;
        }

        /* مجموعات الأعراض */
        .symptom-category {
            margin-bottom: 16px;
            padding-bottom: 14px;
            border-bottom: 1px dashed var(--border-color);
        }

        .symptom-category:last-child {
            margin-bottom: 0;
            padding-bottom: 0;
            border-bottom: none;
        }

        .cat-header {
            font-size: 0.95rem;
            font-weight: 800;
            color: var(--primary-dark);
            margin-bottom: 10px;
        }

        .temp-box {
            margin-top: 10px;
            padding: 12px;
            background: #fff7ed;
            border: 1px solid #fed7aa;
            border-radius: var(--radius-md);
            display: none;
            align-items: center;
            gap: 12px;
            flex-wrap: wrap;
        }

        .temp-box.visible {
            display: flex;
        }

        /* الأزرار الرئيسية */
        .btn-primary {
            width: 100%;
            background: var(--primary);
            color: #ffffff;
            border: none;
            padding: 15px 20px;
            border-radius: 14px;
            font-size: 1.1rem;
            font-weight: 800;
            cursor: pointer;
            font-family: inherit;
            margin-top: 18px;
            box-shadow: 0 4px 12px rgba(13, 148, 136, 0.25);
        }

        .btn-primary:active {
            transform: scale(0.99);
            background: var(--primary-dark);
        }

        .btn-secondary {
            background: #f1f5f9;
            color: var(--text-main);
            border: 1px solid var(--border-color);
            padding: 10px 14px;
            border-radius: 10px;
            font-size: 0.88rem;
            font-weight: 700;
            cursor: pointer;
            font-family: inherit;
        }

        /* منطقة النتائج */
        #results-section {
            display: none;
        }

        .triage-banner {
            padding: 20px;
            border-radius: var(--radius-lg);
            border: 2px solid;
            margin-bottom: 16px;
        }

        .triage-green {
            background: var(--green-bg);
            border-color: var(--green-border);
            color: var(--green-text);
        }

        .triage-yellow {
            background: var(--yellow-bg);
            border-color: var(--yellow-border);
            color: var(--yellow-text);
        }

        .triage-red {
            background: var(--red-bg);
            border-color: var(--red-border);
            color: var(--red-text);
        }

        .triage-badge {
            display: inline-block;
            padding: 4px 12px;
            border-radius: 999px;
            font-size: 0.82rem;
            font-weight: 800;
            background: rgba(255, 255, 255, 0.85);
            margin-bottom: 8px;
        }

        .triage-banner h2 {
            font-size: 1.35rem;
            font-weight: 800;
            margin-bottom: 6px;
        }

        /* بطاقات الأدوية والجرعات */
        .med-card {
            background: var(--bg-subtle);
            border: 1.5px solid #cbd5e1;
            border-right: 5px solid var(--primary);
            border-radius: var(--radius-md);
            padding: 14px 16px;
            margin-bottom: 12px;
        }

        .med-title {
            font-size: 1.02rem;
            font-weight: 800;
            color: var(--text-main);
            margin-bottom: 4px;
        }

        .med-brands {
            font-size: 0.88rem;
            color: var(--primary-dark);
            font-weight: 700;
            margin-bottom: 8px;
        }

        .med-dose {
            background: #ffffff;
            padding: 10px 12px;
            border-radius: 10px;
            border: 1px solid var(--border-color);
            font-size: 0.92rem;
            font-weight: 700;
            color: #0f172a;
            margin-bottom: 6px;
        }

        .med-note {
            font-size: 0.83rem;
            color: var(--text-muted);
        }

        .safety-alert {
            background: #fff1f2;
            border: 1px solid #fecdd3;
            color: #9f1239;
            padding: 11px 14px;
            border-radius: 10px;
            font-size: 0.86rem;
            font-weight: 700;
            margin-bottom: 10px;
        }

        .disclaimer-box {
            background: #f1f5f9;
            border-radius: 10px;
            padding: 10px 12px;
            font-size: 0.82rem;
            color: var(--text-muted);
            margin-top: 10px;
        }

        /* جدول المتابعة والمنبه */
        .schedule-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 12px 14px;
            background: var(--bg-subtle);
            border: 1px solid var(--border-color);
            border-radius: 12px;
            margin-bottom: 8px;
            gap: 10px;
        }

        .schedule-time {
            background: var(--primary);
            color: #ffffff;
            font-weight: 800;
            padding: 6px 12px;
            border-radius: 10px;
            font-size: 0.92rem;
            white-space: nowrap;
        }

        .timer-controls {
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            gap: 10px;
            margin-top: 14px;
            padding: 14px;
            background: var(--primary-light);
            border-radius: 14px;
            border: 1px solid #99f6e4;
        }

        .countdown-display {
            font-size: 1.25rem;
            font-weight: 800;
            color: var(--primary-dark);
            font-variant-numeric: tabular-nums;
            margin-left: auto;
        }

        /* أزرار الخرائط */
        .map-actions {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
            gap: 12px;
            margin-top: 12px;
        }

        .map-btn {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
            text-decoration: none;
            padding: 14px 16px;
            border-radius: 12px;
            font-weight: 800;
            font-size: 0.95rem;
            text-align: center;
        }

        .map-google {
            background: #2563eb;
            color: #ffffff;
        }

        .map-apple {
            background: #1e293b;
            color: #ffffff;
        }

        /* بطاقة الملخص السريري للطبيب */
        .clinical-card {
            background: #ffffff;
            border: 2px solid #0f172a;
            border-radius: 16px;
            padding: 18px;
        }

        .clinical-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 2px solid #e2e8f0;
            padding-bottom: 10px;
            margin-bottom: 12px;
            flex-wrap: wrap;
            gap: 8px;
        }

        .clinical-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
            gap: 10px;
            margin-bottom: 12px;
        }

        .clinical-cell {
            background: #f8fafc;
            padding: 10px;
            border-radius: 10px;
            border: 1px solid #e2e8f0;
        }

        .clinical-cell span {
            display: block;
            font-size: 0.78rem;
            color: var(--text-muted);
        }

        .clinical-cell strong {
            font-size: 0.96rem;
            color: var(--text-main);
        }

        /* وضع التكبير بملء الشاشة للطبيب */
        .clinical-card.fullscreen-mode {
            position: fixed;
            inset: 0;
            z-index: 9999;
            border-radius: 0;
            border: none;
            overflow-y: auto;
            padding: 24px;
            background: #ffffff;
        }

        .clinical-card.fullscreen-mode .clinical-cell strong {
            font-size: 1.2rem;
        }

        /* شريط إشعار خفيف (بديل alert) */
        #toast {
            position: fixed;
            bottom: 20px;
            left: 50%;
            transform: translateX(-50%);
            background: #0f172a;
            color: #ffffff;
            padding: 12px 20px;
            border-radius: 999px;
            font-size: 0.9rem;
            font-weight: 700;
            box-shadow: var(--shadow-md);
            z-index: 10000;
            display: none;
        }
    </style>
</head>
<body>

    <header>
        <div class="container">
            <div class="header-top">
                <div class="brand">
                    <div class="brand-icon">🩺</div>
                    <div>
                        <h1>مُختصَر</h1>
                        <p>مساعد الفرز الصحي الذكي وملخص الحالة السريري</p>
                    </div>
                </div>
            </div>

            <!-- أزرار تعبئة سريعة للعرض أمام لجنة التحكيم -->
            <div class="demo-bar">
                <span class="demo-label">تجربة سريعة للعرض:</span>
                <button type="button" class="demo-btn demo-green" onclick="applyDemo('green')">🟢 حالة منزلية (زكام وحرارة خفيفة)</button>
                <button type="button" class="demo-btn demo-yellow" onclick="applyDemo('yellow')">🟡 مركز صحي (حرارة مرتفعة ومزمن)</button>
                <button type="button" class="demo-btn demo-red" onclick="applyDemo('red')">🔴 طوارئ (علامة خطورة)</button>
            </div>
        </div>
    </header>

    <main class="container">
        <!-- القسم 1: بيانات المريض الأساسية -->
        <section class="card">
            <h2 class="section-title"><span class="badge-step">1</span> بيانات المريض الأساسية</h2>
            
            <div class="grid-2" style="margin-bottom: 14px;">
                <div>
                    <label class="field-label" for="ageGroup">الفئة العمرية</label>
                    <select id="ageGroup" onchange="syncAgeDefaults()">
                        <option value="adult" selected>مراهق / بالغ (12 سنة فأكثر)</option>
                        <option value="child">طفل (1 – 11 سنة)</option>
                        <option value="infant">رضيع (أقل من سنة)</option>
                    </select>
                </div>
                <div>
                    <label class="field-label" for="exactAge">العمر الدقيق (بالسنوات أو بالأشهر للرضيع)</label>
                    <input type="number" id="exactAge" min="0" max="120" step="0.5" value="28" placeholder="مثال: 28">
                </div>
            </div>

            <div class="grid-2" style="margin-bottom: 16px;">
                <div>
                    <label class="field-label" for="weight">الوزن (كيلوجرام) — لحساب الجرعة</label>
                    <input type="number" id="weight" min="2" max="250" step="0.5" value="72" placeholder="مثال: 72">
                </div>
                <div>
                    <label class="field-label" for="height">الطول (سنتيمتر)</label>
                    <input type="number" id="height" min="40" max="230" value="174" placeholder="مثال: 174">
                </div>
            </div>

            <div style="margin-bottom: 16px;">
                <label class="field-label">الأمراض المزمنة (تؤثر في فلتر الأمان الدوائي ومستوى الخطورة)</label>
                <div class="chip-group" id="chronic-group">
                    <label class="chip-item"><input type="checkbox" value="none" checked onchange="handleExclusiveChip(this, 'chronic-group')"><span class="chip-box">لا يوجد</span></label>
                    <label class="chip-item"><input type="checkbox" value="diabetes" onchange="handleNormalChip(this, 'chronic-group')"><span class="chip-box">السكري</span></label>
                    <label class="chip-item"><input type="checkbox" value="hypertension" onchange="handleNormalChip(this, 'chronic-group')"><span class="chip-box">ارتفاع ضغط الدم</span></label>
                    <label class="chip-item"><input type="checkbox" value="asthma" onchange="handleNormalChip(this, 'chronic-group')"><span class="chip-box">الربو</span></label>
                    <label class="chip-item"><input type="checkbox" value="liver_kidney" onchange="handleNormalChip(this, 'chronic-group')"><span class="chip-box">أمراض الكلى / الكبد</span></label>
                </div>
            </div>

            <div>
                <label class="field-label">حساسية الأدوية</label>
                <div class="chip-group" id="allergy-group">
                    <label class="chip-item"><input type="checkbox" value="none" checked onchange="handleExclusiveChip(this, 'allergy-group')"><span class="chip-box">لا يوجد</span></label>
                    <label class="chip-item"><input type="checkbox" value="paracetamol" onchange="handleNormalChip(this, 'allergy-group')"><span class="chip-box">حساسية باراسيتامول (فيفادول/أدول)</span></label>
                    <label class="chip-item"><input type="checkbox" value="nsaids" onchange="handleNormalChip(this, 'allergy-group')"><span class="chip-box">حساسية مسكنات / مضادات التهاب</span></label>
                </div>
            </div>
        </section>

        <!-- القسم 2: قائمة الأعراض الموسعة والمصنفة إلى 5 مجموعات -->
        <section class="card">
            <h2 class="section-title"><span class="badge-step">2</span> الأعراض الحالية (اختر كل ما ينطبق)</h2>

            <!-- المجموعة 1: عامة وحرارية -->
            <div class="symptom-category">
                <div class="cat-header">1. أعراض عامة وحرارية</div>
                <div class="chip-group">
                    <label class="chip-item"><input type="checkbox" id="sym-fever" value="ارتفاع الحرارة" onchange="toggleTempInput()"><span class="chip-box">ارتفاع الحرارة</span></label>
                    <label class="chip-item"><input type="checkbox" class="sym-check" value="قشعريرة"><span class="chip-box">قشعريرة</span></label>
                    <label class="chip-item"><input type="checkbox" class="sym-check" value="إرهاق وخمول"><span class="chip-box">إرهاق</span></label>
                    <label class="chip-item"><input type="checkbox" class="sym-check" value="آلام الجسم"><span class="chip-box">آلام الجسم</span></label>
                </div>
                <div class="temp-box" id="temp-box">
                    <label for="temperature" style="font-weight:700; font-size:0.9rem; color:#9a3412;">درجة الحرارة المقاسة (°C):</label>
                    <input type="number" id="temperature" step="0.1" min="35" max="42" value="37.8" style="max-width: 130px;">
                    <span style="font-size:0.82rem; color:#9a3412;">(38.5°C فأعلى تتطلب تقييم مركز صحي، و40°C طوارئ)</span>
                </div>
            </div>

            <!-- المجموعة 2: تنفسية وحلق -->
            <div class="symptom-category">
                <div class="cat-header">2. أعراض تنفسية وحلق</div>
                <div class="chip-group">
                    <label class="chip-item"><input type="checkbox" class="sym-check" id="sym-runny" value="سيلان الأنف/عطاس (زكام)"><span class="chip-box">سيلان الأنف / عطاس (زكام)</span></label>
                    <label class="chip-item"><input type="checkbox" class="sym-check" id="sym-congestion" value="احتقان/انسداد الأنف"><span class="chip-box">احتقان / انسداد الأنف</span></label>
                    <label class="chip-item"><input type="checkbox" class="sym-check" id="sym-throat" value="ألم الحلق"><span class="chip-box">ألم الحلق</span></label>
                    <label class="chip-item"><input type="checkbox" class="sym-check" id="sym-dry-cough" value="كحة جافة"><span class="chip-box">كحة جافة</span></label>
                    <label class="chip-item"><input type="checkbox" class="sym-check" id="sym-wet-cough" value="كحة ببلغم"><span class="chip-box">كحة ببلغم</span></label>
                    <label class="chip-item red-flag"><input type="checkbox" class="sym-check red-symptom" value="ضيق تنفس"><span class="chip-box">ضيق تنفس <span class="flag-tag">علامة خطورة</span></span></label>
                </div>
            </div>

            <!-- المجموعة 3: عصبية -->
            <div class="symptom-category">
                <div class="cat-header">3. أعراض عصبية</div>
                <div class="chip-group">
                    <label class="chip-item"><input type="checkbox" class="sym-check" id="sym-headache" value="صداع"><span class="chip-box">صداع</span></label>
                    <label class="chip-item"><input type="checkbox" class="sym-check" value="دوخة"><span class="chip-box">دوخة</span></label>
                    <label class="chip-item red-flag"><input type="checkbox" class="sym-check red-symptom" value="تشوش ذهني/نعاس شديد"><span class="chip-box">تشوش ذهني / نعاس شديد <span class="flag-tag">علامة خطورة</span></span></label>
                </div>
            </div>

            <!-- المجموعة 4: هضمية -->
            <div class="symptom-category">
                <div class="cat-header">4. أعراض هضمية</div>
                <div class="chip-group">
                    <label class="chip-item"><input type="checkbox" class="sym-check" value="غثيان"><span class="chip-box">غثيان</span></label>
                    <label class="chip-item"><input type="checkbox" class="sym-check" id="sym-vomit" value="قيء متكرر"><span class="chip-box">قيء متكرر</span></label>
                    <label class="chip-item"><input type="checkbox" class="sym-check" id="sym-diarrhea" value="إسهال"><span class="chip-box">إسهال</span></label>
                    <label class="chip-item"><input type="checkbox" class="sym-check" value="ألم بطن"><span class="chip-box">ألم بطن</span></label>
                </div>
            </div>

            <!-- المجموعة 5: صدرية وقلبية -->
            <div class="symptom-category">
                <div class="cat-header">5. أعراض صدرية وقلبية</div>
                <div class="chip-group">
                    <label class="chip-item red-flag"><input type="checkbox" class="sym-check red-symptom" value="ألم أو ضغط في الصدر"><span class="chip-box">ألم أو ضغط في الصدر <span class="flag-tag">علامة خطورة</span></span></label>
                    <label class="chip-item red-flag"><input type="checkbox" class="sym-check red-symptom" value="خفقان شديد"><span class="chip-box">خفقان شديد <span class="flag-tag">علامة خطورة</span></span></label>
                </div>
            </div>

            <div style="margin-top: 14px;">
                <label class="field-label" for="notes">ملاحظات إضافية للطبيب (مدة الأعراض، أدوية أُخذت مسبقاً...)</label>
                <textarea id="notes" rows="2" placeholder="مثال: بدأت الأعراض منذ يومين وتزداد ليلاً..."></textarea>
            </div>

            <button type="button" class="btn-primary" onclick="evaluateTriage()">تقييم الحالة وإظهار التوجيه والملخص</button>
        </section>

        <!-- القسم 3: نتائج الفرز والخطوات العملية -->
        <section id="results-section">
            <!-- شارة نتيجة الفرز (أخضر / أصفر / أحمر) -->
            <div id="triage-banner" class="triage-banner">
                <span class="triage-badge" id="triage-badge-text"></span>
                <h2 id="triage-title"></h2>
                <p id="triage-desc"></p>
            </div>

            <!-- التوصيات العلاجية المنزلية الذكية (تظهر للحالة الخضراء) -->
            <div class="card" id="home-care-card" style="display: none;">
                <h3 class="section-title"><span class="badge-step">💊</span> التوصيات العلاجية المنزلية والجرعات المحسوبة</h3>
                <div id="safety-alerts-container"></div>
                <div id="medications-container"></div>
                <div class="disclaimer-box">
                    <strong>تنبيه سلامة دوائية:</strong> الجرعات والمقترحات أعلاه استرشادية ومبنية على الوزن والعمر المسجلين لتخفيف الأعراض البسيطة. يُرجى مراجعة الصيدلي أو الطبيب وقراءة النشرة الدوائية قبل الاستخدام.
                </div>
            </div>

            <!-- جدول المتابعة بالساعة الفعلية والمنبه الصوتي -->
            <div class="card" id="schedule-card" style="display: none;">
                <h3 class="section-title"><span class="badge-step">⏰</span> جدول المتابعة بالساعة الفعلية والتنبيه</h3>
                <p style="font-size:0.88rem; color:var(--text-muted); margin-bottom:12px;">تمت جدولة المواعيد تلقائياً بناءً على ساعتك الحالية (<strong id="current-clock-text"></strong>):</p>
                <div id="schedule-list"></div>

                <div class="timer-controls">
                    <div>
                        <div style="font-size:0.8rem; color:var(--primary-dark); font-weight:700;">مؤقت التذكير بإعادة القياس (4 ساعات):</div>
                        <div class="countdown-display" id="countdown-text">04:00:00</div>
                    </div>
                    <div style="display:flex; gap:8px; flex-wrap:wrap; margin-right:auto;">
                        <button type="button" class="btn-secondary" id="timer-toggle-btn" onclick="toggleTimer()">▶️ تشغيل المؤقت</button>
                        <button type="button" class="btn-secondary" onclick="playAlarmTone()">🔔 تجربة صوت التنبيه</button>
                        <button type="button" class="btn-secondary" onclick="downloadCalendarICS()">📅 حفظ بالتقويم (.ics)</button>
                    </div>
                </div>
            </div>

            <!-- التوجيه للخرائط (تظهر للحالة الصفراء والحمراء) -->
            <div class="card" id="maps-card" style="display: none;">
                <h3 class="section-title"><span class="badge-step">📍</span> التوجيه المباشر لأقرب منشأة صحية</h3>
                <p id="maps-subtitle" style="font-size:0.92rem; color:var(--text-muted);"></p>
                <div class="map-actions">
                    <a id="google-maps-link" class="map-btn map-google" href="#" target="_blank" rel="noopener noreferrer">🗺️ فتح في خرائط جوجل (Google Maps)</a>
                    <a id="apple-maps-link" class="map-btn map-apple" href="#" target="_blank" rel="noopener noreferrer">🧭 فتح في خرائط أبل (Apple Maps)</a>
                </div>
            </div>

            <!-- بطاقة الملخص السريري للطبيب -->
            <div class="card">
                <div style="display:flex; justify-content:space-between; align-items:center; flex-wrap:wrap; gap:10px; margin-bottom:12px;">
                    <h3 class="section-title" style="margin-bottom:0;"><span class="badge-step">📋</span> بطاقة الملخص السريري الجاهزة للطبيب</h3>
                    <div style="display:flex; gap:8px; flex-wrap:wrap;">
                        <button type="button" class="btn-secondary" onclick="toggleFullscreenSummary()">🔍 تكبير بملء الشاشة</button>
                        <button type="button" class="btn-secondary" onclick="copyClinicalSummary()">📋 نسخ الملخص</button>
                    </div>
                </div>

                <div class="clinical-card" id="clinical-card">
                    <div class="clinical-header">
                        <div>
                            <strong style="font-size:1.1rem;">بطاقة فرز أولي — مُختصَر</strong>
                            <div style="font-size:0.8rem; color:var(--text-muted);" id="summary-timestamp"></div>
                        </div>
                        <div style="display:flex; align-items:center; gap:8px;">
                            <span id="summary-level-pill" style="padding:5px 12px; border-radius:999px; font-weight:800; font-size:0.85rem;"></span>
                            <button type="button" class="btn-secondary" id="close-fullscreen-btn" style="display:none;" onclick="toggleFullscreenSummary()">✕ إغلاق التكبير</button>
                        </div>
                    </div>

                    <div class="clinical-grid">
                        <div class="clinical-cell"><span>الفئة والعمر</span><strong id="sum-age">—</strong></div>
                        <div class="clinical-cell"><span>الوزن والطول</span><strong id="sum-body">—</strong></div>
                        <div class="clinical-cell"><span>درجة الحرارة</span><strong id="sum-temp">—</strong></div>
                        <div class="clinical-cell"><span>الأمراض المزمنة</span><strong id="sum-chronic">—</strong></div>
                        <div class="clinical-cell"><span>حساسية الأدوية</span><strong id="sum-allergy">—</strong></div>
                    </div>

                    <div class="clinical-cell" style="margin-bottom:10px;">
                        <span>الأعراض المسجلة</span>
                        <strong id="sum-symptoms">—</strong>
                    </div>

                    <div class="clinical-cell" style="margin-bottom:10px;">
                        <span>التوصية المنزلية / الإجراء المتخذ</span>
                        <strong id="sum-plan">—</strong>
                    </div>

                    <div class="clinical-cell">
                        <span>ملاحظات المريض</span>
                        <strong id="sum-notes">لا توجد ملاحظات إضافية</strong>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <div id="toast"></div>

    <script>
        // متغيرات المؤقت الصوتي والبيانات
        let timerInterval = null;
        let remainingSeconds = 4 * 3600;
        let nextCheckDate = null;
        let latestSummaryText = "";

        // إشعار مرئي خفيف بدون استخدام alert()
        function showToast(msg) {
            const toast = document.getElementById("toast");
            toast.textContent = msg;
            toast.style.display = "block";
            clearTimeout(window.toastTimeout);
            window.toastTimeout = setTimeout(() => { toast.style.display = "none"; }, 2800);
        }

        // تحديث القيم الافتراضية عند تغيير الفئة العمرية
        function syncAgeDefaults() {
            const group = document.getElementById("ageGroup").value;
            const ageInput = document.getElementById("exactAge");
            const weightInput = document.getElementById("weight");
            const heightInput = document.getElementById("height");

            if (group === "infant") {
                ageInput.value = 0.7; // 8 أشهر تقريباً
                weightInput.value = 8.5;
                heightInput.value = 70;
            } else if (group === "child") {
                ageInput.value = 5;
                weightInput.value = 18;
                heightInput.value = 110;
            } else {
                ageInput.value = 28;
                weightInput.value = 72;
                heightInput.value = 174;
            }
        }

        // إدارة أزرار الاختيار الحصرية ("لا يوجد" مقابل الخيارات الأخرى)
        function handleExclusiveChip(el, groupId) {
            if (el.checked) {
                document.querySelectorAll(`#${groupId} input[type="checkbox"]`).forEach(cb => {
                    if (cb !== el) cb.checked = false;
                });
            } else {
                el.checked = true;
            }
        }

        function handleNormalChip(el, groupId) {
            const noneCb = document.querySelector(`#${groupId} input[value="none"]`);
            if (el.checked && noneCb) {
                noneCb.checked = false;
            }
            const anyChecked = Array.from(document.querySelectorAll(`#${groupId} input[type="checkbox"]`)).some(cb => cb.checked);
            if (!anyChecked && noneCb) {
                noneCb.checked = true;
            }
        }

        // إظهار/إخفاء حقل درجة الحرارة
        function toggleTempInput() {
            const isChecked = document.getElementById("sym-fever").checked;
            const box = document.getElementById("temp-box");
            box.classList.toggle("visible", isChecked);
        }

        // تعبئة سريعة لسيناريوهات العرض أمام لجنة التحكيم
        function applyDemo(type) {
            // إعادة ضبط الكل أولاً
            document.querySelectorAll('input[type="checkbox"]').forEach(cb => cb.checked = false);
            document.querySelector('#chronic-group input[value="none"]').checked = true;
            document.querySelector('#allergy-group input[value="none"]').checked = true;
            document.getElementById("temp-box").classList.remove("visible");

            if (type === "green") {
                document.getElementById("ageGroup").value = "child";
                document.getElementById("exactAge").value = 5;
                document.getElementById("weight").value = 18;
                document.getElementById("height").value = 110;
                document.getElementById("sym-fever").checked = true;
                toggleTempInput();
                document.getElementById("temperature").value = 37.9;
                document.getElementById("sym-runny").checked = true;
                document.getElementById("sym-throat").checked = true;
                document.getElementById("notes").value = "بدأت الأعراض اليوم صباحاً مع نشاط جيد للطفل.";
            } else if (type === "yellow") {
                document.getElementById("ageGroup").value = "adult";
                document.getElementById("exactAge").value = 46;
                document.getElementById("weight").value = 82;
                document.getElementById("height").value = 172;
                document.querySelector('#chronic-group input[value="none"]').checked = false;
                document.querySelector('#chronic-group input[value="hypertension"]').checked = true;
                document.querySelector('#chronic-group input[value="diabetes"]').checked = true;
                document.getElementById("sym-fever").checked = true;
                toggleTempInput();
                document.getElementById("temperature").value = 38.8;
                document.getElementById("sym-wet-cough").checked = true;
                document.getElementById("notes").value = "الحرارة مستمرة منذ يومين ولم تنخفض بشكل كامل.";
            } else if (type === "red") {
                document.getElementById("ageGroup").value = "adult";
                document.getElementById("exactAge").value = 58;
                document.getElementById("weight").value = 85;
                document.getElementById("height").value = 170;
                document.querySelector('.red-symptom[value="ألم أو ضغط في الصدر"]').checked = true;
                document.querySelector('.red-symptom[value="ضيق تنفس"]').checked = true;
                document.getElementById("notes").value = "شعور بثقل مفاجئ في الصدر مع صعوبة بالتنفس منذ 20 دقيقة.";
            }

            evaluateTriage();
            showToast("تم تطبيق السيناريو وتحديث التقييم فوراً");
        }

        // تنسيق الساعة والدقيقة بالعربية
        function formatArabicTime(dateObj) {
            return dateObj.toLocaleTimeString("ar-SA", { hour: "2-digit", minute: "2-digit", hour12: true });
        }

        // محرك التقييم الرئيسي وبناء الخطة العلاجية
        function evaluateTriage() {
            const ageGroup = document.getElementById("ageGroup").value;
            const exactAge = parseFloat(document.getElementById("exactAge").value) || 0;
            const weight = parseFloat(document.getElementById("weight").value) || 0;
            const height = parseFloat(document.getElementById("height").value) || 0;
            const hasFever = document.getElementById("sym-fever").checked;
            const temp = hasFever ? (parseFloat(document.getElementById("temperature").value) || 37.0) : 37.0;
            const notes = document.getElementById("notes").value.trim();

            // جمع الأمراض المزمنة والحساسية
            const chronicValues = Array.from(document.querySelectorAll('#chronic-group input:checked')).map(c => c.value);
            const chronicLabels = Array.from(document.querySelectorAll('#chronic-group input:checked')).map(c => c.nextElementSibling.textContent.trim());
            const allergyValues = Array.from(document.querySelectorAll('#allergy-group input:checked')).map(c => c.value);
            const allergyLabels = Array.from(document.querySelectorAll('#allergy-group input:checked')).map(c => c.nextElementSibling.textContent.trim());

            // جمع الأعراض
            let symptoms = [];
            if (hasFever) symptoms.push(`ارتفاع الحرارة (${temp}°C)`);
            document.querySelectorAll(".sym-check:checked").forEach(cb => {
                symptoms.push(cb.value);
            });

            if (symptoms.length === 0) {
                showToast("يرجى اختيار عرض واحد على الأقل لتقييم الحالة");
                return;
            }

            // فحص علامات الخطورة (Red Flags)
            const hasRedSymptom = document.querySelectorAll(".red-symptom:checked").length > 0;
            const isInfantWithFever = (ageGroup === "infant" && hasFever && temp >= 38.0);
            const isHighFeverEmergency = (hasFever && temp >= 40.0);

            // فحص الحالات المتوسطة (Yellow - مركز صحي)
            const hasModerateFever = (hasFever && temp >= 38.5);
            const hasRepeatedVomitOrDiarrhea = document.getElementById("sym-vomit").checked && document.getElementById("sym-diarrhea").checked;
            const hasChronicWithFever = (!chronicValues.includes("none") && hasFever && temp >= 38.0);

            let level = "green";
            let levelText = "🟢 مسار الرعاية المنزلية";
            let title = "الحالة مستقرة ومناسبة للرعاية المنزلية والمتابعة";
            let desc = "لا توجد علامات خطورة تستدعي التوجه للمستشفى حالياً. اتبع الخطة العلاجية وجدول المتابعة أدناه لتخفيف الأعراض وتجنب عدوى المستشفيات.";
            let pillStyle = "background:#d1fae5; color:#065f46;";

            if (hasRedSymptom || isInfantWithFever || isHighFeverEmergency) {
                level = "red";
                levelText = "🔴 مسار الطوارئ الفورية";
                title = "توجه فوراً إلى أقرب قسم طوارئ أو اتصل بالإسعاف (997)";
                desc = "تم رصد علامة خطورة تستدعي تقييماً طبياً عاجلاً في قسم الطوارئ. لا تنتظر في المنزل واعرض بطاقة الملخص أدناه فور وصولك.";
                pillStyle = "background:#fee2e2; color:#991b1b;";
            } else if (hasModerateFever || hasRepeatedVomitOrDiarrhea || hasChronicWithFever) {
                level = "yellow";
                levelText = "🟡 مسار مركز الرعاية الصحية الأولية";
                title = "يُنصح بمراجعة أقرب مركز رعاية صحية أولية";
                desc = "الأعراض أو درجة الحرارة تستدعي فحص الطبيب في المركز الصحي لتأكيد التشخيص ووصف العلاج المناسب دون الحاجة لازدحام الطوارئ.";
                pillStyle = "background:#fef3c7; color:#92400e;";
            }

            // تحديث شارة النتيجة
            const banner = document.getElementById("triage-banner");
            banner.className = `triage-banner triage-${level}`;
            document.getElementById("triage-badge-text").textContent = levelText;
            document.getElementById("triage-title").textContent = title;
            document.getElementById("triage-desc").textContent = desc;

            // إظهار الأقسام المناسبة حسب النتيجة
            const homeCard = document.getElementById("home-care-card");
            const scheduleCard = document.getElementById("schedule-card");
            const mapsCard = document.getElementById("maps-card");

            let planSummaryForDoctor = "";

            if (level === "green") {
                homeCard.style.display = "block";
                scheduleCard.style.display = "block";
                mapsCard.style.display = "none";

                const medResult = buildSmartMedications({
                    ageGroup, exactAge, weight, hasFever, temp,
                    chronicValues, allergyValues
                });
                planSummaryForDoctor = medResult.summaryText;
                buildRealTimeSchedule(medResult.firstAction);
            } else {
                homeCard.style.display = "none";
                scheduleCard.style.display = "none";
                mapsCard.style.display = "block";

                const query = level === "red" ? "طوارئ مستشفى" : "مركز رعاية صحية أولية";
                document.getElementById("maps-subtitle").textContent = level === "red"
                    ? "افتح الخريطة فوراً للتوجه إلى أقرب قسم طوارئ مستشفى من موقعك الحالي:"
                    : "افتح الخريطة للتوجه إلى أقرب مركز رعاية صحية أولية من موقعك الحالي:";
                document.getElementById("google-maps-link").href = `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(query)}`;
                document.getElementById("apple-maps-link").href = `https://maps.apple.com/?q=${encodeURIComponent(query)}`;
                planSummaryForDoctor = level === "red" ? "توجيه فوري لقسم الطوارئ" : "توجيه لمراجعة مركز الرعاية الصحية الأولية";
            }

            // تعبئة بطاقة الملخص السريري للطبيب
            const now = new Date();
            const groupNames = { infant: "رضيع", child: "طفل", adult: "مراهق/بالغ" };
            document.getElementById("summary-timestamp").textContent = `تاريخ التقييم: ${now.toLocaleDateString("ar-SA")} — الساعة ${formatArabicTime(now)}`;
            const pill = document.getElementById("summary-level-pill");
            pill.textContent = levelText;
            pill.style.cssText = `padding:5px 12px; border-radius:999px; font-weight:800; font-size:0.85rem; ${pillStyle}`;

            document.getElementById("sum-age").textContent = `${groupNames[ageGroup]} (${exactAge} سنة)`;
            document.getElementById("sum-body").textContent = `${weight} كجم / ${height} سم`;
            document.getElementById("sum-temp").textContent = hasFever ? `${temp}°C (مرتفعة)` : "طبيعية (~37°C)";
            document.getElementById("sum-chronic").textContent = chronicLabels.join("، ");
            document.getElementById("sum-allergy").textContent = allergyLabels.join("، ");
            document.getElementById("sum-symptoms").textContent = symptoms.join("، ");
            document.getElementById("sum-plan").textContent = planSummaryForDoctor;
            document.getElementById("sum-notes").textContent = notes || "لا توجد ملاحظات إضافية";

            latestSummaryText = `📋 بطاقة فرز أولي — مُختصَر\n` +
                `• المستوى: ${levelText}\n` +
                `• المريض: ${groupNames[ageGroup]} (${exactAge} سنة) | الوزن: ${weight} كجم | الطول: ${height} سم\n` +
                `• الحرارة: ${hasFever ? temp + "°C" : "طبيعية"}\n` +
                `• الأعراض: ${symptoms.join("، ")}\n` +
                `• الأمراض المزمنة: ${chronicLabels.join("، ")}\n` +
                `• الحساسية: ${allergyLabels.join("، ")}\n` +
                `• التوجيه: ${planSummaryForDoctor}\n` +
                `• ملاحظات: ${notes || "لا يوجد"}`;

            const resultsEl = document.getElementById("results-section");
            resultsEl.style.display = "block";
            resultsEl.scrollIntoView({ behavior: "smooth", block: "start" });
        }

        // محرك التوصيات العلاجية المنزلية الذكية مع فلتر السلامة التلقائي
        function buildSmartMedications(data) {
            const medsContainer = document.getElementById("medications-container");
            const alertsContainer = document.getElementById("safety-alerts-container");
            medsContainer.innerHTML = "";
            alertsContainer.innerHTML = "";

            let cardsHTML = "";
            let alertsHTML = "";
            let summaryItems = [];

            const hasHeadache = document.getElementById("sym-headache").checked;
            const hasThroat = document.getElementById("sym-throat").checked;
            const hasRunny = document.getElementById("sym-runny").checked;
            const hasCongestion = document.getElementById("sym-congestion").checked;
            const hasDryCough = document.getElementById("sym-dry-cough").checked;
            const hasWetCough = document.getElementById("sym-wet-cough").checked;

            const hasParacetamolAllergy = data.allergyValues.includes("paracetamol");
            const hasLiverKidney = data.chronicValues.includes("liver_kidney");
            const hasHypertension = data.chronicValues.includes("hypertension");

            // 1. خافض الحرارة ومسكن الألم: باراسيتامول (فيفادول، أدول، بنادول)
            if (data.hasFever || hasHeadache || hasThroat) {
                if (hasParacetamolAllergy || hasLiverKidney) {
                    alertsHTML += `<div class="safety-alert">⚠️ تنبيه فلتر السلامة: تم استبعاد الباراسيتامول (فيفادول / أدول / بنادول) تلقائياً بسبب تسجيل ${hasParacetamolAllergy ? "حساسية من الباراسيتامول" : "مشاكل في الكبد أو الكلى"}. يُرجى استشارة الصيدلي أو الطبيب لبديل آمن.</div>`;
                } else {
                    let doseText = "";
                    if (data.ageGroup === "adult" && data.weight >= 45) {
                        const mg = data.weight >= 60 ? "500 إلى 1000 ملجم (حبة إلى حبتين عيار 500 ملجم)" : "500 ملجم (حبة واحدة عيار 500 ملجم)";
                        doseText = `الجرعة المحسوبة: ${mg} كل 6 ساعات عند اللزوم (بحد أقصى 4 جرعات خلال 24 ساعة).`;
                    } else {
                        // حساب جرعة الأطفال والرضع: 15 ملجم لكل كجم لكل جرعة
                        const doseMg = Math.min(Math.round(data.weight * 15), 500);
                        const ml120 = ((doseMg / 120) * 5).toFixed(1);
                        const ml250 = ((doseMg / 250) * 5).toFixed(1);
                        doseText = `الجرعة المحسوبة لوزن ${data.weight} كجم (${doseMg} ملجم): ${ml120} مل من شراب تركيز (120مج/5مل) — أو ${ml250} مل من شراب تركيز (250مج/5مل) كل 6 ساعات عند الحاجة.`;
                    }
                    cardsHTML += `
                        <div class="med-card">
                            <div class="med-title">1. خافض حرارة ومسكن للألم: باراسيتامول (Paracetamol)</div>
                            <div class="med-brands">أمثلة مألوفة: فيفادول (Fevadol) • أدول (Adol) • بنادول (Panadol)</div>
                            <div class="med-dose">${doseText}</div>
                            <div class="med-note">تجنب الجمع بين أكثر من دواء يحتوي على الباراسيتامول في نفس الوقت.</div>
                        </div>`;
                    summaryItems.push("باراسيتامول محسوب بالوزن");
                }
            }

            // 2. سيلان الأنف والعطاس (الزكام)
            if (hasRunny) {
                if (data.ageGroup === "infant" || data.exactAge < 2) {
                    cardsHTML += `
                        <div class="med-card">
                            <div class="med-title">2. لعلاج الزكام وسيلان الأنف للرضع وصغار الأطفال</div>
                            <div class="med-brands">أمثلة مألوفة: أوتريفين بيبي سالين (Otrivin Baby Saline) • نورمارين نقط/بخاخ محلول ملحي</div>
                            <div class="med-dose">الجرعة: 1 إلى 2 نقطة أو بخة في كل فتحة أنف قبل الرضاعة والنوم لتنظيف المجاري التنفسية بأمان.</div>
                            <div class="med-note">تم استبعاد مضادات الهيستامين الفموية تلقائياً لأن العمر أقل من سنتين.</div>
                        </div>`;
                    summaryItems.push("محلول ملحي للأنف");
                } else {
                    const antiDose = data.ageGroup === "child"
                        ? "5 مل (شراب أطفال) أو 5 ملجم مرة واحدة يومياً بعد استشارة الصيدلي."
                        : "حبة واحدة (10 ملجم) مرة واحدة يومياً.";
                    cardsHTML += `
                        <div class="med-card">
                            <div class="med-title">2. لعلاج سيلان الأنف والعطاس (الزكام): مضاد هيستامين غير مسبب للنعاس</div>
                            <div class="med-brands">أمثلة مألوفة: لوراتادين / كلاريتين (Clarityne) • سيتريزين / زيرتك (Zyrtec)</div>
                            <div class="med-dose">الجرعة الاسترشادية: ${antiDose}</div>
                            <div class="med-note">يمكن دعمه ببخاخ محلول ملحي للأنف لترطيب الممرات الأنفية.</div>
                        </div>`;
                    summaryItems.push("مضاد هيستامين للزكام");
                }
            }

            // 3. احتقان وانسداد الأنف
            if (hasCongestion) {
                if (hasHypertension) {
                    alertsHTML += `<div class="safety-alert">⚠️ تنبيه فلتر السلامة لمرضى الضغط: تم استبعاد مزيلات الاحتقان الفموية (مثل حبوب الزكام المحتوية على سودوإيفيدرين) لأنها قد ترفع ضغط الدم، والاكتفاء بالمحلول الملحي الآمن.</div>`;
                }
                cardsHTML += `
                    <div class="med-card">
                        <div class="med-title">3. لتخفيف احتقان وانسداد الأنف: بخاخ محلول ملحي + بخار دافئ</div>
                        <div class="med-brands">أمثلة مألوفة: نورمارين (Normarin) • فيزيومير (Physiomer) • أوتريفين سالين</div>
                        <div class="med-dose">الاستخدام: 2 بخة في كل فتحة أنف 3–4 مرات يومياً، مع استنشاق بخار ماء دافئ لمدة 10 دقائق.</div>
                        <div class="med-note">آمن تماماً ولا يسبب جفافاً أو ارتفاعاً في ضغط الدم.</div>
                    </div>`;
                summaryItems.push("بخاخ محلول ملحي للاحتقان");
            }

            // 4. ألم الحلق
            if (hasThroat) {
                if (data.ageGroup === "infant" || data.exactAge < 6) {
                    cardsHTML += `
                        <div class="med-card">
                            <div class="med-title">4. لتلطيف ألم الحلق للأطفال الصغار</div>
                            <div class="med-brands">سوائل دافئة متكررة (ماء دافئ، شوربة خفيفة، أو يانسون دافئ للأطفال فوق سنة)</div>
                            <div class="med-dose">ملاحظة أمان: تم استبعاد أقراص الاستحلاب الصلبة تلقائياً للأطفال دون 6 سنوات لتجنب خطر الاختناق.</div>
                        </div>`;
                } else {
                    cardsHTML += `
                        <div class="med-card">
                            <div class="med-title">4. لتخفيف ألم واحتقان الحلق: أقراص استحلاب ملطفة + غرغرة</div>
                            <div class="med-brands">أمثلة مألوفة: ستربسلز (Strepsils) • غرغرة ماء دافئ ونصف ملعقة صغيرة ملح</div>
                            <div class="med-dose">الجرعة: قرص استحلاب يذوب ببطء في الفم كل 3 ساعات عند اللزوم (بحد أقصى 8 أقراص يومياً) مع الغرغرة 3 مرات يومياً.</div>
                        </div>`;
                }
                summaryItems.push("ملطفات الحلق والغرغرة");
            }

            // 5. الكحة (جافة أو ببلغم)
            if (hasWetCough) {
                cardsHTML += `
                    <div class="med-card">
                        <div class="med-title">5. للكحة المصحوبة ببلغم: مقشّع / مذيب للبلغم</div>
                        <div class="med-brands">أمثلة مألوفة: موكوسولفان (Mucosolvan) • بروسبان (Prospan — خلاصة أوراق اللبلاب)</div>
                        <div class="med-dose">${data.ageGroup === "adult" ? "الجرعة: 5 إلى 10 مل شراب (أو قرص) 3 مرات يومياً مع الإكثار من شرب الماء." : "الجرعة: شراب أطفال حسب العمر (2.5 إلى 5 مل مرتين إلى 3 مرات يومياً بعد مراجعة الصيدلي)."}</div>
                        <div class="med-note">شرب الماء الدافئ يساعد على تفكيك البلغم وتسهيل خروجه.</div>
                    </div>`;
                summaryItems.push("مذيب للبلغم");
            }

            if (hasDryCough) {
                if (data.ageGroup === "infant" || data.exactAge < 1) {
                    alertsHTML += `<div class="safety-alert">⚠️ تنبيه فلتر السلامة للرضع: تم منع العسل الطبيعي وأدوية السعال تلقائياً لأن عمر الطفل أقل من سنة واحدة (لتجنب التسمم السجقي الرضيعي). يُكتفى بترطيب جو الغرفة والسوائل المناسبة لعمره.</div>`;
                } else {
                    cardsHTML += `
                        <div class="med-card">
                            <div class="med-title">5. لتهدئة الكحة الجافة: ملطّف طبيعي / عشبي</div>
                            <div class="med-brands">أمثلة مألوفة: ملعقة صغيرة عسل طبيعي دافئ • شراب بروسبان العشبي</div>
                            <div class="med-dose">الاستخدام: ملعقة صغيرة من العسل الطبيعي قبل النوم أو عند تهيج الكحة (للأطفال فوق سنة والبالغين).</div>
                            <div class="med-note">${data.chronicValues.includes("diabetes") ? "تنبيه لمرضى السكري: يُفضّل استخدام ملطف خالٍ من السكر بدلاً من العسل." : "يساعد على تغليف الحلق وتقليل نوبات السعال الليلية."}</div>
                        </div>`;
                    summaryItems.push("ملطف للكحة الجافة");
                }
            }

            if (!cardsHTML) {
                cardsHTML = `<div class="med-card"><div class="med-title">رعاية داعمة بدون أدوية محددة</div><div class="med-note">الأعراض المسجلة بسيطة وتستجيب للراحة، شرب السوائل الدافئة، ومراقبة الحرارة.</div></div>`;
            }

            alertsContainer.innerHTML = alertsHTML;
            medsContainer.innerHTML = cardsHTML;

            return {
                summaryText: summaryItems.length ? `رعاية منزلية (${summaryItems.join(" + ")})` : "رعاية منزلية داعمة",
                firstAction: summaryItems.length ? `تناول الجرعة الأولى من (${summaryItems[0]}) مع كوب ماء` : "شرب كوب ماء دافئ وأخذ قسط من الراحة"
            };
        }

        // بناء جدول المتابعة بالساعة والدقيقة الفعلية للمستخدم
        function buildRealTimeSchedule(firstActionText) {
            const now = new Date();
            const after2h = new Date(now.getTime() + 2 * 3600 * 1000);
            const after4h = new Date(now.getTime() + 4 * 3600 * 1000);
            const after6h = new Date(now.getTime() + 6 * 3600 * 1000);
            nextCheckDate = after4h;

            document.getElementById("current-clock-text").textContent = formatArabicTime(now);

            const items = [
                { time: formatArabicTime(now), title: "الآن — البدء بالخطة العلاجية", desc: firstActionText },
                { time: formatArabicTime(after2h), title: "بعد ساعتين — الترطيب والسوائل", desc: "شرب كوب ماء أو سوائل دافئة لتعويض الجسم ومنع الجفاف." },
                { time: formatArabicTime(after4h), title: "بعد 4 ساعات — إعادة قياس الحرارة", desc: "أعد قياس درجة الحرارة؛ إذا ارتفعت فوق 38.5°C توجه لأقرب مركز صحي." },
                { time: formatArabicTime(after6h), title: "بعد 6 ساعات — الجرعة التالية (عند اللزوم فقط)", desc: "إذا استمرت الحرارة أو الألم يمكنك أخذ الجرعة التالية." }
            ];

            document.getElementById("schedule-list").innerHTML = items.map(item => `
                <div class="schedule-item">
                    <div>
                        <div style="font-weight:800; font-size:0.94rem;">${item.title}</div>
                        <div style="font-size:0.83rem; color:var(--text-muted);">${item.desc}</div>
                    </div>
                    <div class="schedule-time">${item.time}</div>
                </div>
            `).join("");

            // إعادة ضبط المؤقت إلى 4 ساعات
            clearInterval(timerInterval);
            timerInterval = null;
            remainingSeconds = 4 * 3600;
            updateCountdownDisplay();
            document.getElementById("timer-toggle-btn").textContent = "▶️ تشغيل المؤقت";
        }

        function updateCountdownDisplay() {
            const hrs = String(Math.floor(remainingSeconds / 3600)).padStart(2, "0");
            const mins = String(Math.floor((remainingSeconds % 3600) / 60)).padStart(2, "0");
            const secs = String(remainingSeconds % 60).padStart(2, "0");
            document.getElementById("countdown-text").textContent = `${hrs}:${mins}:${secs}`;
        }

        function toggleTimer() {
            const btn = document.getElementById("timer-toggle-btn");
            if (timerInterval) {
                clearInterval(timerInterval);
                timerInterval = null;
                btn.textContent = "▶️ استئناف المؤقت";
                showToast("تم إيقاف مؤقت التذكير مؤقتاً");
            } else {
                btn.textContent = "⏸️ إيقاف مؤقت";
                showToast("تم تشغيل مؤقت المتابعة (4 ساعات)");
                timerInterval = setInterval(() => {
                    if (remainingSeconds > 0) {
                        remainingSeconds--;
                        updateCountdownDisplay();
                    } else {
                        clearInterval(timerInterval);
                        timerInterval = null;
                        btn.textContent = "▶️ تشغيل المؤقت";
                        playAlarmTone();
                        showToast("⏰ حان الآن موعد إعادة قياس درجة الحرارة!");
                    }
                }, 1000);
            }
        }

        // توليد نغمة تنبيه خفيفة باستخدام Web Audio API بدون أي ملفات صوتية خارجية
        function playAlarmTone() {
            try {
                const AudioCtx = window.AudioContext || window.webkitAudioContext;
                const ctx = new AudioCtx();
                const notes = [523.25, 659.25, 783.99]; // C5, E5, G5
                notes.forEach((freq, idx) => {
                    const osc = ctx.createOscillator();
                    const gain = ctx.createGain();
                    osc.type = "sine";
                    osc.frequency.value = freq;
                    gain.gain.setValueAtTime(0.18, ctx.currentTime + idx * 0.22);
                    gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + idx * 0.22 + 0.45);
                    osc.connect(gain);
                    gain.connect(ctx.destination);
                    osc.start(ctx.currentTime + idx * 0.22);
                    osc.stop(ctx.currentTime + idx * 0.22 + 0.45);
                });
                showToast("🔔 تم تشغيل نغمة التنبيه الصوتي");
            } catch (e) {
                showToast("🔔 تنبيه: حان موعد المتابعة");
            }
        }

        // تنزيل ملف التقويم (.ics) لإضافة المنبه إلى تقويم الآيباد والآيفون
        function downloadCalendarICS() {
            const target = nextCheckDate || new Date(Date.now() + 4 * 3600 * 1000);
            const end = new Date(target.getTime() + 15 * 60 * 1000);
            const formatICS = (d) => d.toISOString().replace(/[-:]/g, "").split(".")[0] + "Z";

            const icsContent = [
                "BEGIN:VCALENDAR",
                "VERSION:2.0",
                "PRODID:-//Mokhtasar Health//AR",
                "BEGIN:VEVENT",
                `DTSTART:${formatICS(target)}`,
                `DTEND:${formatICS(end)}`,
                "SUMMARY:مُختصَر — موعد إعادة قياس درجة الحرارة",
                "DESCRIPTION:تذكير من تطبيق مُختصَر لإعادة قياس الحرارة وتقييم الأعراض.",
                "BEGIN:VALARM",
                "TRIGGER:-PT0M",
                "ACTION:DISPLAY",
                "DESCRIPTION:حان موعد إعادة قياس درجة الحرارة",
                "END:VALARM",
                "END:VEVENT",
                "END:VCALENDAR"
            ].join("\r\n");

            const blob = new Blob([icsContent], { type: "text/calendar;charset=utf-8" });
            const link = document.createElement("a");
            link.href = URL.createObjectURL(blob);
            link.download = "mokhtasar-reminder.ics";
            document.body.appendChild(link);
            link.click();
            document.body.removeChild(link);
            showToast("📅 تم تجهيز موعد التقويم والمنبّه");
        }

        // تكبير بطاقة الملخص بملء الشاشة لعرضها للطبيب
        function toggleFullscreenSummary() {
            const card = document.getElementById("clinical-card");
            const closeBtn = document.getElementById("close-fullscreen-btn");
            const isFull = card.classList.toggle("fullscreen-mode");
            closeBtn.style.display = isFull ? "inline-block" : "none";
        }

        // نسخ نص الملخص السريري (متوافق مع سفاري والآيباد)
        function copyClinicalSummary() {
            if (!latestSummaryText) return;
            const textarea = document.createElement("textarea");
            textarea.value = latestSummaryText;
            document.body.appendChild(textarea);
            textarea.select();
            document.execCommand("copy");
            document.body.removeChild(textarea);
            showToast("📋 تم نسخ بطاقة الملخص السريري بنجاح");
        }
    </script>
</body>
</html>
