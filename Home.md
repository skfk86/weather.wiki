<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>سياسة الخصوصية — طقس السودان</title>
<link href="https://fonts.googleapis.com/css2?family=Cairo:wght@300;400;600;700;900&family=DM+Sans:wght@300;400;500;600&display=swap" rel="stylesheet">
<style>
  :root {
    --bg-primary: #111111;
    --bg-secondary: #1c1c1c;
    --bg-card: #2a2a2a;
    --text-primary: #ffffff;
    --text-secondary: #d1d5db;
    --text-muted: #9ca3af;
    --accent: #f59e0b;
    --accent-light: #fbbf24;
    --border: rgba(255,255,255,0.1);
    --shadow: 0 4px 24px rgba(0,0,0,0.5);
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  body {
    font-family: 'Cairo', 'DM Sans', sans-serif;
    background: #111111;
    color: var(--text-primary);
    min-height: 100vh;
    line-height: 1.8;
  }

  /* ── Hero Header ── */
  .hero {
    background: linear-gradient(180deg, #1a6fc4 0%, #111111 100%);
    padding: 60px 24px 80px;
    text-align: center;
    position: relative;
    overflow: hidden;
  }

  .hero::before {
    content: '';
    position: absolute;
    inset: 0;
    background: radial-gradient(ellipse 80% 60% at 50% 0%, rgba(245,158,11,0.12) 0%, transparent 70%);
  }

  .hero-icon {
    font-size: 3.5rem;
    margin-bottom: 16px;
    display: block;
    animation: float 4s ease-in-out infinite;
  }

  @keyframes float {
    0%, 100% { transform: translateY(0); }
    50% { transform: translateY(-8px); }
  }

  .hero h1 {
    font-size: clamp(1.6rem, 5vw, 2.4rem);
    font-weight: 900;
    color: #fff;
    margin-bottom: 8px;
    position: relative;
  }

  .hero h1 span {
    color: var(--accent);
  }

  .hero .subtitle {
    color: rgba(255,255,255,0.65);
    font-size: 0.9rem;
    font-weight: 400;
  }

  .hero .date-badge {
    display: inline-block;
    margin-top: 16px;
    background: rgba(245,158,11,0.15);
    border: 1px solid rgba(245,158,11,0.35);
    color: var(--accent-light);
    padding: 5px 16px;
    border-radius: 50px;
    font-size: 0.8rem;
    font-weight: 600;
  }

  /* ── Container ── */
  .container {
    max-width: 760px;
    margin: 0 auto;
    padding: 0 20px 80px;
  }

  /* ── Section Cards ── */
  .section-card {
    background: var(--bg-card);
    border: 1px solid var(--border);
    border-radius: 20px;
    padding: 28px 24px;
    margin-bottom: 16px;
    position: relative;
    overflow: hidden;
    animation: fadeUp 0.5s ease both;
  }

  .section-card::before {
    content: '';
    position: absolute;
    top: 0; right: 0;
    width: 80px; height: 80px;
    background: radial-gradient(circle, rgba(245,158,11,0.07) 0%, transparent 70%);
    border-radius: 50%;
  }

  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(20px); }
    to   { opacity: 1; transform: translateY(0); }
  }

  .section-card:nth-child(1) { animation-delay: 0.05s; }
  .section-card:nth-child(2) { animation-delay: 0.10s; }
  .section-card:nth-child(3) { animation-delay: 0.15s; }
  .section-card:nth-child(4) { animation-delay: 0.20s; }
  .section-card:nth-child(5) { animation-delay: 0.25s; }
  .section-card:nth-child(6) { animation-delay: 0.30s; }
  .section-card:nth-child(7) { animation-delay: 0.35s; }
  .section-card:nth-child(8) { animation-delay: 0.40s; }

  .section-header {
    display: flex;
    align-items: center;
    gap: 12px;
    margin-bottom: 18px;
  }

  .section-icon {
    width: 42px;
    height: 42px;
    border-radius: 12px;
    background: rgba(245,158,11,0.15);
    border: 1px solid rgba(245,158,11,0.25);
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 1.2rem;
    flex-shrink: 0;
  }

  .section-title {
    font-size: 1.05rem;
    font-weight: 800;
    color: var(--text-primary);
  }

  .section-body {
    color: var(--text-secondary);
    font-size: 0.92rem;
    line-height: 1.9;
  }

  .section-body p { margin-bottom: 10px; }
  .section-body p:last-child { margin-bottom: 0; }

  /* ── Sub-items ── */
  .info-list {
    list-style: none;
    margin-top: 12px;
  }

  .info-list li {
    display: flex;
    align-items: flex-start;
    gap: 10px;
    padding: 9px 0;
    border-bottom: 1px solid rgba(255,255,255,0.05);
    font-size: 0.9rem;
    color: var(--text-secondary);
  }

  .info-list li:last-child { border-bottom: none; }

  .info-list li::before {
    content: '◆';
    color: var(--accent);
    font-size: 0.55rem;
    margin-top: 6px;
    flex-shrink: 0;
  }

  /* ── Table ── */
  .privacy-table {
    width: 100%;
    border-collapse: collapse;
    margin-top: 14px;
    font-size: 0.88rem;
  }

  .privacy-table th {
    background: rgba(245,158,11,0.12);
    color: var(--accent-light);
    font-weight: 700;
    padding: 10px 14px;
    text-align: right;
    border-bottom: 1px solid rgba(245,158,11,0.2);
  }

  .privacy-table td {
    padding: 10px 14px;
    color: var(--text-secondary);
    border-bottom: 1px solid rgba(255,255,255,0.05);
    vertical-align: top;
  }

  .privacy-table tr:last-child td { border-bottom: none; }

  .privacy-table tr:hover td {
    background: rgba(255,255,255,0.03);
  }

  .tag {
    display: inline-block;
    background: rgba(59,130,246,0.15);
    border: 1px solid rgba(59,130,246,0.3);
    color: #93c5fd;
    padding: 2px 10px;
    border-radius: 50px;
    font-size: 0.78rem;
    font-weight: 600;
  }

  /* ── Rights Grid ── */
  .rights-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 10px;
    margin-top: 14px;
  }

  @media (max-width: 480px) {
    .rights-grid { grid-template-columns: 1fr; }
  }

  .right-item {
    background: rgba(255,255,255,0.04);
    border: 1px solid rgba(255,255,255,0.07);
    border-radius: 12px;
    padding: 14px;
    display: flex;
    align-items: flex-start;
    gap: 10px;
  }

  .right-item .ri-icon {
    font-size: 1.3rem;
    flex-shrink: 0;
  }

  .right-item .ri-text {
    font-size: 0.85rem;
    color: var(--text-secondary);
    line-height: 1.6;
  }

  .right-item .ri-title {
    font-weight: 700;
    color: var(--text-primary);
    font-size: 0.88rem;
    margin-bottom: 2px;
  }

  /* ── Contact Card ── */
  .contact-card {
    background: linear-gradient(135deg, rgba(245,158,11,0.12) 0%, rgba(26,111,196,0.12) 100%);
    border: 1px solid rgba(245,158,11,0.25);
    border-radius: 20px;
    padding: 28px 24px;
    text-align: center;
    margin-bottom: 16px;
    animation: fadeUp 0.5s ease 0.45s both;
  }

  .contact-card .contact-icon { font-size: 2.5rem; margin-bottom: 12px; display: block; }

  .contact-card h3 {
    font-size: 1.1rem;
    font-weight: 800;
    margin-bottom: 8px;
  }

  .contact-card p {
    color: var(--text-secondary);
    font-size: 0.9rem;
    margin-bottom: 16px;
  }

  .email-btn {
    display: inline-block;
    background: var(--accent);
    color: #111;
    font-family: 'Cairo', sans-serif;
    font-weight: 800;
    font-size: 0.92rem;
    padding: 12px 28px;
    border-radius: 50px;
    text-decoration: none;
    transition: background 0.2s, transform 0.2s;
  }

  .email-btn:hover {
    background: var(--accent-light);
    transform: translateY(-2px);
  }

  /* ── Highlight Box ── */
  .highlight-box {
    background: rgba(34,197,94,0.08);
    border: 1px solid rgba(34,197,94,0.2);
    border-radius: 12px;
    padding: 14px 16px;
    margin-top: 14px;
    font-size: 0.88rem;
    color: #86efac;
    display: flex;
    gap: 10px;
    align-items: flex-start;
  }

  .highlight-box .hb-icon { flex-shrink: 0; font-size: 1.1rem; }

  /* ── Footer ── */
  footer {
    text-align: center;
    padding: 24px;
    color: var(--text-muted);
    font-size: 0.8rem;
    border-top: 1px solid var(--border);
  }

  footer strong { color: var(--accent); }

  /* ── Section divider label ── */
  .divider-label {
    display: flex;
    align-items: center;
    gap: 12px;
    margin: 28px 0 16px;
    color: var(--text-muted);
    font-size: 0.75rem;
    font-weight: 600;
    text-transform: uppercase;
    letter-spacing: 0.08em;
  }

  .divider-label::before,
  .divider-label::after {
    content: '';
    flex: 1;
    height: 1px;
    background: var(--border);
  }
</style>
</head>
<body>

<!-- Hero -->
<div class="hero">
  <span class="hero-icon">🌤️</span>
  <h1>سياسة <span>الخصوصية</span></h1>
  <p class="subtitle">تطبيق طقس السودان — Sudan Weather</p>
  <span class="date-badge">آخر تحديث: مارس 2026</span>
</div>

<div class="container">

  <!-- مقدمة -->
  <div class="section-card">
    <div class="section-header">
      <div class="section-icon">👋</div>
      <div class="section-title">مقدمة</div>
    </div>
    <div class="section-body">
      <p>مرحباً بك في تطبيق <strong>طقس السودان</strong>. نحن نحترم خصوصيتك ونلتزم بحماية بياناتك الشخصية.</p>
      <p>توضح هذه السياسة كيفية جمع معلوماتك واستخدامها وحمايتها عند استخدام التطبيق. باستخدامك للتطبيق، فإنك توافق على الشروط الواردة في هذه الوثيقة.</p>
    </div>
  </div>

  <div class="divider-label">المعلومات التي نجمعها</div>

  <!-- بيانات الحساب -->
  <div class="section-card">
    <div class="section-header">
      <div class="section-icon">👤</div>
      <div class="section-title">بيانات الحساب</div>
    </div>
    <div class="section-body">
      <p>عند إنشاء حساب في التطبيق، نجمع:</p>
      <ul class="info-list">
        <li>عنوان البريد الإلكتروني</li>
        <li>كلمة المرور — مشفرة ومؤمنة بالكامل عبر Firebase Authentication</li>
        <li>تاريخ إنشاء الحساب ومعرّف المستخدم الفريد</li>
      </ul>
    </div>
  </div>

  <!-- الموقع الجغرافي -->
  <div class="section-card">
    <div class="section-header">
      <div class="section-icon">📍</div>
      <div class="section-title">بيانات الموقع الجغرافي</div>
    </div>
    <div class="section-body">
      <p>نطلب إذن الوصول إلى موقعك الجغرافي لتقديم توقعات الطقس الدقيقة لمدينتك.</p>
      <div class="highlight-box">
        <span class="hb-icon">🔒</span>
        <span>لا يتم تخزين بيانات موقعك الجغرافي على خوادمنا بشكل دائم. يمكنك إلغاء هذا الإذن في أي وقت من إعدادات الجهاز.</span>
      </div>
    </div>
  </div>

  <!-- بيانات الاستخدام -->
  <div class="section-card">
    <div class="section-header">
      <div class="section-icon">📊</div>
      <div class="section-title">بيانات الاستخدام والتخزين المحلي</div>
    </div>
    <div class="section-body">
      <p>يستخدم التطبيق التخزين المحلي (localStorage) على جهازك لحفظ:</p>
      <ul class="info-list">
        <li>تفضيلات العرض — الثيم الفاتح أو الداكن</li>
        <li>المدن المفضلة لديك</li>
        <li>بيانات الطقس المؤقتة (Cache) لتحسين الأداء وتقليل استهلاك الإنترنت</li>
        <li>معدل استخدام ميزة الذكاء الاصطناعي (مجهول الهوية)</li>
      </ul>
    </div>
  </div>

  <!-- الدفع -->
  <div class="section-card">
    <div class="section-header">
      <div class="section-icon">💳</div>
      <div class="section-title">بيانات الاشتراك والدفع</div>
    </div>
    <div class="section-body">
      <p>تتم معالجة المدفوعات عبر <strong style="color: var(--accent-light);">OxaPay</strong> — وهو طرف ثالث مستقل ومرخّص.</p>
      <div class="highlight-box">
        <span class="hb-icon">✅</span>
        <span>لا نقوم بتخزين بيانات بطاقتك المصرفية أو أي معلومات دفع خاصة بك على خوادمنا.</span>
      </div>
    </div>
  </div>

  <div class="divider-label">كيف نستخدم بياناتك</div>

  <!-- الاستخدام -->
  <div class="section-card">
    <div class="section-header">
      <div class="section-icon">⚙️</div>
      <div class="section-title">أغراض الاستخدام</div>
    </div>
    <div class="section-body">
      <ul class="info-list">
        <li>تقديم توقعات الطقس الدقيقة للمدن السودانية</li>
        <li>تشغيل ميزة الوصف الذكي المدعومة بالذكاء الاصطناعي</li>
        <li>إدارة اشتراكك وتفعيل الميزات المدفوعة</li>
        <li>تحسين أداء التطبيق وتجربة المستخدم</li>
        <li>التواصل معك بشأن التحديثات أو المشكلات التقنية</li>
      </ul>
    </div>
  </div>

  <div class="divider-label">الأطراف الثالثة</div>

  <!-- مشاركة البيانات -->
  <div class="section-card">
    <div class="section-header">
      <div class="section-icon">🔗</div>
      <div class="section-title">مشاركة البيانات مع أطراف ثالثة</div>
    </div>
    <div class="section-body">
      <p>لا نبيع بياناتك الشخصية لأي طرف ثالث. نشارك البيانات فقط مع الخدمات الضرورية التالية:</p>
      <table class="privacy-table">
        <thead>
          <tr>
            <th>الخدمة</th>
            <th>الغرض</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td><span class="tag">Firebase (Google)</span></td>
            <td>المصادقة وتخزين بيانات الحساب</td>
          </tr>
          <tr>
            <td><span class="tag">Open-Meteo</span></td>
            <td>بيانات الطقس والتوقعات</td>
          </tr>
          <tr>
            <td><span class="tag">OxaPay</span></td>
            <td>معالجة المدفوعات والاشتراكات</td>
          </tr>
          <tr>
            <td><span class="tag">Anthropic Claude</span></td>
            <td>توليد الوصف الذكي للطقس</td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>

  <div class="divider-label">حقوقك وأمانك</div>

  <!-- الأمان -->
  <div class="section-card">
    <div class="section-header">
      <div class="section-icon">🛡️</div>
      <div class="section-title">أمان البيانات</div>
    </div>
    <div class="section-body">
      <ul class="info-list">
        <li>تشفير جميع الاتصالات عبر HTTPS</li>
        <li>استخدام Firebase Authentication المعتمد من Google</li>
        <li>عدم تخزين كلمات المرور بأي صيغة نصية قابلة للقراءة</li>
        <li>عزل بيانات كل مستخدم بشكل مستقل في قاعدة البيانات</li>
      </ul>
    </div>
  </div>

  <!-- حقوق المستخدم -->
  <div class="section-card">
    <div class="section-header">
      <div class="section-icon">⚖️</div>
      <div class="section-title">حقوقك</div>
    </div>
    <div class="section-body">
      <p>يحق لك في أي وقت ممارسة الحقوق التالية:</p>
      <div class="rights-grid">
        <div class="right-item">
          <span class="ri-icon">👁️</span>
          <div>
            <div class="ri-title">الاطلاع</div>
            <div class="ri-text">عرض بياناتك الشخصية المخزنة لدينا</div>
          </div>
        </div>
        <div class="right-item">
          <span class="ri-icon">✏️</span>
          <div>
            <div class="ri-title">التصحيح</div>
            <div class="ri-text">تصحيح أي معلومات غير دقيقة</div>
          </div>
        </div>
        <div class="right-item">
          <span class="ri-icon">🗑️</span>
          <div>
            <div class="ri-title">الحذف الكامل</div>
            <div class="ri-text">حذف حسابك وكل بياناتك من الإعدادات</div>
          </div>
        </div>
        <div class="right-item">
          <span class="ri-icon">🚫</span>
          <div>
            <div class="ri-title">سحب الموافقة</div>
            <div class="ri-text">إلغاء إذن الموقع من إعدادات الجهاز</div>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- الأطفال -->
  <div class="section-card">
    <div class="section-header">
      <div class="section-icon">👶</div>
      <div class="section-title">خصوصية الأطفال</div>
    </div>
    <div class="section-body">
      <p>تطبيقنا غير موجه للأطفال دون سن <strong>13 عاماً</strong>. لا نجمع عن قصد أي معلومات شخصية من الأطفال. إذا علمنا بجمع معلومات من طفل دون هذه السن، سنقوم بحذفها فوراً.</p>
    </div>
  </div>

  <!-- التغييرات -->
  <div class="section-card">
    <div class="section-header">
      <div class="section-icon">🔄</div>
      <div class="section-title">التغييرات على هذه السياسة</div>
    </div>
    <div class="section-body">
      <p>قد نقوم بتحديث سياسة الخصوصية من وقت لآخر. سيتم إشعارك بأي تغييرات جوهرية عبر إشعار داخل التطبيق أو عبر البريد الإلكتروني المسجل.</p>
      <p>استمرارك في استخدام التطبيق بعد نشر التغييرات يُعدّ موافقةً على السياسة المحدّثة.</p>
    </div>
  </div>

  <!-- التواصل -->
  <div class="contact-card">
    <span class="contact-icon">✉️</span>
    <h3>تواصل معنا</h3>
    <p>لأي استفسار أو طلب يتعلق بخصوصيتك، نحن هنا للمساعدة</p>
    <a href="mailto:ly2666257@gmail.com" class="email-btn">ly2666257@gmail.com</a>
  </div>

</div>

<footer>
  <p>جميع الحقوق محفوظة &copy; 2026 — <strong>طقس السودان</strong></p>
  <p style="margin-top:6px; font-size:0.75rem;">سياسة الخصوصية سارية اعتباراً من مارس 2026</p>
</footer>

</body>
</html>
 to the weather wiki!