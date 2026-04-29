<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>مسار تصحيح النظام المحاسبي — Oncx Pro</title>
<link href="https://fonts.googleapis.com/css2?family=Cairo:wght@300;400;600;700;900&family=Tajawal:wght@300;400;500;700;800&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #0a0f1e;
    --surface: #111827;
    --surface2: #1a2235;
    --accent: #00d4aa;
    --accent2: #0ea5e9;
    --accent3: #f59e0b;
    --accent4: #a78bfa;
    --danger: #ef4444;
    --text: #e2e8f0;
    --text-muted: #94a3b8;
    --border: rgba(255,255,255,0.07);
    --glow: 0 0 40px rgba(0,212,170,0.15);
  }
  * { margin: 0; padding: 0; box-sizing: border-box; }
  body { font-family: 'Cairo', sans-serif; background: var(--bg); color: var(--text); min-height: 100vh; overflow-x: hidden; }
  body::before { content: ''; position: fixed; inset: 0; background-image: linear-gradient(rgba(0,212,170,0.03) 1px, transparent 1px), linear-gradient(90deg, rgba(0,212,170,0.03) 1px, transparent 1px); background-size: 50px 50px; pointer-events: none; z-index: 0; }
  .blob { position: fixed; border-radius: 50%; filter: blur(120px); opacity: 0.12; pointer-events: none; z-index: 0; }
  .blob-1 { width: 600px; height: 600px; background: #00d4aa; top: -200px; right: -200px; }
  .blob-2 { width: 500px; height: 500px; background: #0ea5e9; bottom: 100px; left: -200px; }
  .blob-3 { width: 300px; height: 300px; background: #a78bfa; top: 50%; left: 50%; }
  .container { max-width: 1100px; margin: 0 auto; padding: 0 24px; position: relative; z-index: 1; }
  header { padding: 60px 24px 40px; text-align: center; position: relative; z-index: 1; }
  .badge { display: inline-block; background: rgba(0,212,170,0.1); border: 1px solid rgba(0,212,170,0.3); color: var(--accent); font-size: 12px; font-weight: 700; letter-spacing: 3px; padding: 6px 18px; border-radius: 100px; margin-bottom: 24px; text-transform: uppercase; }
  h1 { font-family: 'Tajawal', sans-serif; font-size: clamp(28px, 5vw, 52px); font-weight: 800; line-height: 1.2; margin-bottom: 16px; }
  h1 span { background: linear-gradient(135deg, var(--accent), var(--accent2)); -webkit-background-clip: text; -webkit-text-fill-color: transparent; background-clip: text; }
  .subtitle { color: var(--text-muted); font-size: 16px; max-width: 600px; margin: 0 auto 40px; line-height: 1.8; }
  .stats-bar { display: grid; grid-template-columns: repeat(4, 1fr); gap: 16px; margin-bottom: 60px; }
  .stat-card { background: var(--surface); border: 1px solid var(--border); border-radius: 16px; padding: 20px; text-align: center; position: relative; overflow: hidden; animation: fadeUp 0.6s ease both; }
  .stat-card::before { content: ''; position: absolute; top: 0; left: 0; right: 0; height: 2px; }
  .stat-card:nth-child(1)::before { background: var(--accent); }
  .stat-card:nth-child(2)::before { background: var(--accent2); }
  .stat-card:nth-child(3)::before { background: var(--accent3); }
  .stat-card:nth-child(4)::before { background: var(--accent4); }
  .stat-number { font-size: 32px; font-weight: 900; font-family: 'Tajawal', sans-serif; line-height: 1; margin-bottom: 6px; }
  .stat-card:nth-child(1) .stat-number { color: var(--accent); }
  .stat-card:nth-child(2) .stat-number { color: var(--accent2); }
  .stat-card:nth-child(3) .stat-number { color: var(--accent3); }
  .stat-card:nth-child(4) .stat-number { color: var(--accent4); }
  .stat-label { font-size: 12px; color: var(--text-muted); font-weight: 600; letter-spacing: 1px; }
  .warning-box { background: rgba(239,68,68,0.08); border: 1px solid rgba(239,68,68,0.25); border-radius: 16px; padding: 20px 24px; margin-bottom: 50px; display: flex; align-items: flex-start; gap: 16px; animation: fadeUp 0.6s 0.2s ease both; }
  .warning-icon { font-size: 24px; flex-shrink: 0; margin-top: 2px; }
  .warning-title { color: #f87171; font-weight: 700; font-size: 15px; margin-bottom: 6px; }
  .warning-text { color: var(--text-muted); font-size: 13px; line-height: 1.8; }
  .section-title { display: flex; align-items: center; gap: 14px; margin-bottom: 28px; }
  .section-title h2 { font-family: 'Tajawal', sans-serif; font-size: 22px; font-weight: 700; }
  .section-line { flex: 1; height: 1px; background: var(--border); }
  .timeline { position: relative; padding-right: 20px; }
  .timeline::before { content: ''; position: absolute; right: 0; top: 24px; bottom: 24px; width: 2px; background: linear-gradient(to bottom, var(--accent), var(--accent2), var(--accent4), transparent); opacity: 0.3; }
  .phase { position: relative; margin-bottom: 32px; animation: fadeUp 0.6s ease both; }
  .phase:nth-child(1) { animation-delay: 0.1s; }
  .phase:nth-child(2) { animation-delay: 0.2s; }
  .phase:nth-child(3) { animation-delay: 0.3s; }
  .phase:nth-child(4) { animation-delay: 0.4s; }
  .phase:nth-child(5) { animation-delay: 0.5s; }
  .phase:nth-child(6) { animation-delay: 0.6s; }
  .phase:nth-child(7) { animation-delay: 0.7s; }
  .phase::before { content: ''; position: absolute; right: -27px; top: 28px; width: 14px; height: 14px; border-radius: 50%; border: 2px solid var(--bg); z-index: 2; }
  .phase[data-color="green"]::before  { background: var(--accent); box-shadow: 0 0 12px var(--accent); }
  .phase[data-color="blue"]::before   { background: var(--accent2); box-shadow: 0 0 12px var(--accent2); }
  .phase[data-color="amber"]::before  { background: var(--accent3); box-shadow: 0 0 12px var(--accent3); }
  .phase[data-color="purple"]::before { background: var(--accent4); box-shadow: 0 0 12px var(--accent4); }
  .phase[data-color="red"]::before    { background: var(--danger);  box-shadow: 0 0 12px var(--danger); }
  .phase[data-color="cyan"]::before   { background: #22d3ee; box-shadow: 0 0 12px #22d3ee; }
  .phase[data-color="pink"]::before   { background: #f472b6; box-shadow: 0 0 12px #f472b6; }
  .phase-card { background: var(--surface); border: 1px solid var(--border); border-radius: 20px; overflow: hidden; transition: transform 0.3s ease, box-shadow 0.3s ease; cursor: default; }
  .phase-card:hover { transform: translateX(-4px); box-shadow: 0 20px 60px rgba(0,0,0,0.3); }
  .phase-header { padding: 20px 24px; display: flex; align-items: center; gap: 16px; cursor: pointer; user-select: none; }
  .phase-num { width: 46px; height: 46px; border-radius: 12px; display: flex; align-items: center; justify-content: center; font-size: 18px; font-weight: 900; font-family: 'Tajawal', sans-serif; flex-shrink: 0; }
  .phase[data-color="green"] .phase-num  { background: rgba(0,212,170,0.15); color: var(--accent); }
  .phase[data-color="blue"] .phase-num   { background: rgba(14,165,233,0.15); color: var(--accent2); }
  .phase[data-color="amber"] .phase-num  { background: rgba(245,158,11,0.15); color: var(--accent3); }
  .phase[data-color="purple"] .phase-num { background: rgba(167,139,250,0.15); color: var(--accent4); }
  .phase[data-color="red"] .phase-num    { background: rgba(239,68,68,0.15); color: var(--danger); }
  .phase[data-color="cyan"] .phase-num   { background: rgba(34,211,238,0.15); color: #22d3ee; }
  .phase[data-color="pink"] .phase-num   { background: rgba(244,114,182,0.15); color: #f472b6; }
  .phase-meta { flex: 1; }
  .phase-title { font-family: 'Tajawal', sans-serif; font-size: 17px; font-weight: 700; margin-bottom: 4px; }
  .phase-subtitle { font-size: 12px; color: var(--text-muted); display: flex; align-items: center; gap: 8px; flex-wrap: wrap; }
  .tag { background: rgba(255,255,255,0.06); border: 1px solid rgba(255,255,255,0.1); border-radius: 100px; padding: 2px 10px; font-size: 11px; font-weight: 600; }
  .phase[data-color="green"] .tag  { border-color: rgba(0,212,170,0.3); color: var(--accent); }
  .phase[data-color="blue"] .tag   { border-color: rgba(14,165,233,0.3); color: var(--accent2); }
  .phase[data-color="amber"] .tag  { border-color: rgba(245,158,11,0.3); color: var(--accent3); }
  .phase[data-color="purple"] .tag { border-color: rgba(167,139,250,0.3); color: var(--accent4); }
  .phase[data-color="red"] .tag    { border-color: rgba(239,68,68,0.3); color: var(--danger); }
  .phase[data-color="cyan"] .tag   { border-color: rgba(34,211,238,0.3); color: #22d3ee; }
  .phase[data-color="pink"] .tag   { border-color: rgba(244,114,182,0.3); color: #f472b6; }
  .toggle-btn { width: 32px; height: 32px; border-radius: 8px; background: rgba(255,255,255,0.05); border: 1px solid var(--border); display: flex; align-items: center; justify-content: center; color: var(--text-muted); transition: all 0.2s; flex-shrink: 0; font-size: 14px; }
  .phase-card:hover .toggle-btn { background: rgba(255,255,255,0.1); color: var(--text); }
  .phase-body { padding: 0 24px; max-height: 0; overflow: hidden; transition: max-height 0.4s ease, padding 0.3s ease; }
  .phase-body.open { max-height: 800px; padding: 0 24px 24px; }
  .divider { height: 1px; background: var(--border); margin-bottom: 20px; }
  .tasks-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(220px, 1fr)); gap: 10px; margin-bottom: 16px; }
  .task-item { display: flex; align-items: flex-start; gap: 10px; background: var(--surface2); border-radius: 10px; padding: 12px 14px; font-size: 13px; line-height: 1.6; border: 1px solid var(--border); }
  .task-dot { width: 6px; height: 6px; border-radius: 50%; flex-shrink: 0; margin-top: 6px; }
  .phase[data-color="green"] .task-dot  { background: var(--accent); }
  .phase[data-color="blue"] .task-dot   { background: var(--accent2); }
  .phase[data-color="amber"] .task-dot  { background: var(--accent3); }
  .phase[data-color="purple"] .task-dot { background: var(--accent4); }
  .phase[data-color="red"] .task-dot    { background: var(--danger); }
  .phase[data-color="cyan"] .task-dot   { background: #22d3ee; }
  .phase[data-color="pink"] .task-dot   { background: #f472b6; }
  .phase-note { background: rgba(255,255,255,0.04); border-right: 3px solid; border-radius: 8px; padding: 12px 16px; font-size: 12px; color: var(--text-muted); line-height: 1.7; margin-top: 8px; }
  .phase[data-color="green"] .phase-note  { border-color: var(--accent); }
  .phase[data-color="blue"] .phase-note   { border-color: var(--accent2); }
  .phase[data-color="amber"] .phase-note  { border-color: var(--accent3); }
  .phase[data-color="purple"] .phase-note { border-color: var(--accent4); }
  .phase[data-color="red"] .phase-note    { border-color: var(--danger); }
  .phase[data-color="cyan"] .phase-note   { border-color: #22d3ee; }
  .phase[data-color="pink"] .phase-note   { border-color: #f472b6; }
  .schedule-section { margin-top: 60px; margin-bottom: 60px; }
  .weeks-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 16px; }
  .week-card { background: var(--surface); border: 1px solid var(--border); border-radius: 16px; padding: 20px; position: relative; overflow: hidden; animation: fadeUp 0.6s ease both; }
  .week-card::after { content: ''; position: absolute; bottom: 0; left: 0; right: 0; height: 3px; }
  .week-card:nth-child(1)::after { background: linear-gradient(90deg, var(--accent), var(--accent2)); }
  .week-card:nth-child(2)::after { background: linear-gradient(90deg, var(--accent2), var(--accent3)); }
  .week-card:nth-child(3)::after { background: linear-gradient(90deg, var(--accent3), var(--accent4)); }
  .week-card:nth-child(4)::after { background: linear-gradient(90deg, var(--accent4), #f472b6); }
  .week-num { font-size: 11px; font-weight: 700; letter-spacing: 2px; color: var(--text-muted); text-transform: uppercase; margin-bottom: 8px; }
  .week-title { font-family: 'Tajawal', sans-serif; font-size: 15px; font-weight: 700; margin-bottom: 12px; }
  .week-tasks { list-style: none; display: flex; flex-direction: column; gap: 6px; }
  .week-tasks li { font-size: 12px; color: var(--text-muted); display: flex; align-items: center; gap: 8px; }
  .week-tasks li::before { content: ''; width: 4px; height: 4px; border-radius: 50%; background: var(--text-muted); flex-shrink: 0; }
  .problems-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 14px; margin-bottom: 50px; animation: fadeUp 0.5s ease both; }
  .problem-card { background: var(--surface); border: 1px solid rgba(239,68,68,0.2); border-radius: 14px; padding: 16px 18px; display: flex; align-items: center; gap: 12px; }
  .problem-icon { width: 36px; height: 36px; border-radius: 10px; background: rgba(239,68,68,0.1); display: flex; align-items: center; justify-content: center; font-size: 18px; flex-shrink: 0; }
  .problem-text { font-size: 13px; color: var(--text-muted); line-height: 1.5; }
  .problem-text strong { display: block; color: var(--text); font-size: 13px; margin-bottom: 2px; }
  footer { border-top: 1px solid var(--border); padding: 30px 24px; text-align: center; color: var(--text-muted); font-size: 12px; position: relative; z-index: 1; }
  @keyframes fadeUp { from { opacity: 0; transform: translateY(20px); } to { opacity: 1; transform: translateY(0); } }
  @media (max-width: 768px) { .stats-bar { grid-template-columns: repeat(2, 1fr); } .weeks-grid { grid-template-columns: repeat(2, 1fr); } .problems-grid { grid-template-columns: 1fr; } .tasks-grid { grid-template-columns: 1fr; } }
  @media (max-width: 480px) { .stats-bar { grid-template-columns: 1fr 1fr; } .weeks-grid { grid-template-columns: 1fr; } }
</style>
</head>
<body>
<div class="blob blob-1"></div>
<div class="blob blob-2"></div>
<div class="blob blob-3"></div>
<header>
  <div class="badge">خطة العمل المحاسبية</div>
  <h1>مسار تصحيح<br><span>النظام المحاسبي Oncx Pro</span></h1>
  <p class="subtitle">خطة منهجية شاملة لمراجعة وتصحيح الأرصدة والمدخلات والحسابات في النظام المحاسبي، مقسّمة على ٧ مراحل خلال ٤ أسابيع</p>
</header>
<div class="container">
  <div class="stats-bar">
    <div class="stat-card"><div class="stat-number">٧</div><div class="stat-label">مراحل تنفيذية</div></div>
    <div class="stat-card"><div class="stat-number">٤</div><div class="stat-label">أسابيع عمل</div></div>
    <div class="stat-card"><div class="stat-number">٦</div><div class="stat-label">مشاكل محددة</div></div>
    <div class="stat-card"><div class="stat-number">٣٠+</div><div class="stat-label">مهمة تفصيلية</div></div>
  </div>
  <div class="warning-box">
    <div class="warning-icon">⚠️</div>
    <div>
      <div class="warning-title">تنبيه مهم قبل البدء</div>
      <div class="warning-text">يُوصى بتجميد الإدخالات الجديدة أو توثيقها جانباً حتى اكتمال مرحلة تصحيح الأرصدة الافتتاحية — لمنع تراكم أخطاء فوق أخطاء، وضمان دقة المراجعة.</div>
    </div>
  </div>
  <div class="section-title"><h2>🔍 المشاكل المرصودة</h2><div class="section-line"></div></div>
  <div class="problems-grid">
    <div class="problem-card"><div class="problem-icon">🏦</div><div class="problem-text"><strong>حسابات البنوك</strong>أرصدة غير مطابقة للكشوفات الرسمية</div></div>
    <div class="problem-card"><div class="problem-icon">💰</div><div class="problem-text"><strong>حسابات الصناديق</strong>أرصدة غير صحيحة وغير مجردة</div></div>
    <div class="problem-card"><div class="problem-icon">🏢</div><div class="problem-text"><strong>حسابات الموردين</strong>أرصدة مغايرة لكشوفاتهم الرسمية</div></div>
    <div class="problem-card"><div class="problem-icon">🏗️</div><div class="problem-text"><strong>الأصول الثابتة</strong>غير مضافة للنظام مع غياب الإهلاك</div></div>
    <div class="problem-card"><div class="problem-icon">💼</div><div class="problem-text"><strong>رأس المال</strong>لم يتم تكوين رأس المال الحقيقي</div></div>
    <div class="problem-card"><div class="problem-icon">📦</div><div class="problem-text"><strong>الأصناف</strong>أصناف مكررة وبدون باركود</div></div>
  </div>
  <div class="section-title"><h2>📋 المراحل التنفيذية</h2><div class="section-line"></div></div>
  <div class="timeline">
    <div class="phase" data-color="red">
      <div class="phase-card">
        <div class="phase-header" onclick="togglePhase(this)">
          <div class="phase-num">١</div>
          <div class="phase-meta"><div class="phase-title">التوقف والتحضير</div><div class="phase-subtitle"><span class="tag">أولوية قصوى</span><span>قبل أي تصحيح — الأساس الذي يُبنى عليه كل شيء</span></div></div>
          <div class="toggle-btn">▼</div>
        </div>
        <div class="phase-body">
          <div class="divider"></div>
          <div class="tasks-grid">
            <div class="task-item"><div class="task-dot"></div>تجميد الإدخالات الجديدة أو توثيقها جانباً</div>
            <div class="task-item"><div class="task-dot"></div>تصدير ميزان المراجعة الحالي كاملاً</div>
            <div class="task-item"><div class="task-dot"></div>تصدير كشف حساب كل بنك من النظام</div>
            <div class="task-item"><div class="task-dot"></div>تصدير كشف حساب كل مورد من النظام</div>
            <div class="task-item"><div class="task-dot"></div>تصدير كشف المخزون الحالي</div>
            <div class="task-item"><div class="task-dot"></div>جمع كشوفات البنوك الرسمية من 1/1</div>
            <div class="task-item"><div class="task-dot"></div>جمع كشوفات حسابات الموردين</div>
            <div class="task-item"><div class="task-dot"></div>جمع عقود الإيجار وكشوفات الرواتب</div>
            <div class="task-item"><div class="task-dot"></div>إعداد قائمة الأصول الثابتة الفعلية</div>
          </div>
          <div class="phase-note">📌 الهدف: الوصول إلى صورة كاملة عن الوضع الحالي قبل المساس بأي رقم في النظام</div>
        </div>
      </div>
    </div>
    <div class="phase" data-color="blue">
      <div class="phase-card">
        <div class="phase-header" onclick="togglePhase(this)">
          <div class="phase-num">٢</div>
          <div class="phase-meta"><div class="phase-title">تصحيح الأرصدة الافتتاحية</div><div class="phase-subtitle"><span class="tag">الأخطر والأهم</span><span>الأساس — كل شيء مبني عليه</span></div></div>
          <div class="toggle-btn">▼</div>
        </div>
        <div class="phase-body">
          <div class="divider"></div>
          <div class="tasks-grid">
            <div class="task-item"><div class="task-dot"></div>تصحيح رأس المال حسب القوائم السابقة أو اتفاقية الشركاء</div>
            <div class="task-item"><div class="task-dot"></div>مطابقة أرصدة البنوك مع كشف البنك بتاريخ 1/1</div>
            <div class="task-item"><div class="task-dot"></div>جرد فعلي للصناديق + مطابقة مع السجل</div>
            <div class="task-item"><div class="task-dot"></div>مطابقة أرصدة الموردين مع كشوفاتهم المعتمدة</div>
            <div class="task-item"><div class="task-dot"></div>إضافة الأصول الثابتة بقيمها الدفترية</div>
            <div class="task-item"><div class="task-dot"></div>إدخال الإهلاك المتراكم للأصول</div>
            <div class="task-item"><div class="task-dot"></div>مراجعة وتصحيح باقي الحسابات</div>
          </div>
          <div class="phase-note">⚖️ كل تصحيح = قيد معكوس للخطأ + قيد صحيح جديد، مع توثيق المبرر لكل قيد</div>
        </div>
      </div>
    </div>
    <div class="phase" data-color="amber">
      <div class="phase-card">
        <div class="phase-header" onclick="togglePhase(this)">
          <div class="phase-num">٣</div>
          <div class="phase-meta"><div class="phase-title">تصحيح دليل الحسابات</div><div class="phase-subtitle"><span class="tag">هيكلي</span><span>بنية النظام وتصنيف الحسابات</span></div></div>
          <div class="toggle-btn">▼</div>
        </div>
        <div class="phase-body">
          <div class="divider"></div>
          <div class="tasks-grid">
            <div class="task-item"><div class="task-dot"></div>مراجعة الحسابات المكررة أو الخاطئة التصنيف</div>
            <div class="task-item"><div class="task-dot"></div>تصحيح مستوى الحسابات (رئيسي / فرعي / تحليلي)</div>
            <div class="task-item"><div class="task-dot"></div>ربط الحسابات الصحيحة بمراكز التكلفة</div>
            <div class="task-item"><div class="task-dot"></div>إيقاف الحسابات غير المستخدمة أو الخاطئة</div>
            <div class="task-item"><div class="task-dot"></div>التحقق من تسلسل الأكواد ومنطقها</div>
          </div>
          <div class="phase-note">🔧 يُنصح بمراجعة الدليل قبل إدخال أي قيود جديدة لضمان الترحيل الصحيح</div>
        </div>
      </div>
    </div>
    <div class="phase" data-color="green">
      <div class="phase-card">
        <div class="phase-header" onclick="togglePhase(this)">
          <div class="phase-num">٤</div>
          <div class="phase-meta"><div class="phase-title">مراجعة إدخالات السنة الحالية</div><div class="phase-subtitle"><span class="tag">مراجعة شاملة</span><span>من بداية السنة حتى اليوم</span></div></div>
          <div class="toggle-btn">▼</div>
        </div>
        <div class="phase-body">
          <div class="divider"></div>
          <div class="tasks-grid">
            <div class="task-item"><div class="task-dot"></div>مطابقة كل حركة بنكية مع قيدها في النظام</div>
            <div class="task-item"><div class="task-dot"></div>مطابقة فواتير الموردين مع القيود المسجلة</div>
            <div class="task-item"><div class="task-dot"></div>مراجعة قيود المشتريات والمبيعات</div>
            <div class="task-item"><div class="task-dot"></div>رصد العمليات غير المسجلة</div>
            <div class="task-item"><div class="task-dot"></div>إدخال العمليات الناقصة بتواريخها الصحيحة</div>
            <div class="task-item"><div class="task-dot"></div>تصحيح القيود الخاطئة إن وجدت</div>
          </div>
          <div class="phase-note">📊 تصبح هذه المراجعة ممكنة بدقة فقط بعد الانتهاء من تصحيح الأرصدة الافتتاحية</div>
        </div>
      </div>
    </div>
    <div class="phase" data-color="purple">
      <div class="phase-card">
        <div class="phase-header" onclick="togglePhase(this)">
          <div class="phase-num">٥</div>
          <div class="phase-meta"><div class="phase-title">قيود الاستحقاقات</div><div class="phase-subtitle"><span class="tag">الموظفون والمؤجرون</span><span>التزامات دورية منتظمة</span></div></div>
          <div class="toggle-btn">▼</div>
        </div>
        <div class="phase-body">
          <div class="divider"></div>
          <div class="tasks-grid">
            <div class="task-item"><div class="task-dot"></div>مراجعة كشف الرواتب شهراً بشهر</div>
            <div class="task-item"><div class="task-dot"></div>قيود الراتب الأساسي والبدلات</div>
            <div class="task-item"><div class="task-dot"></div>قيود الاستقطاعات والتأمينات</div>
            <div class="task-item"><div class="task-dot"></div>قيود مستحقات نهاية الخدمة</div>
            <div class="task-item"><div class="task-dot"></div>رواتب لم تُسجَّل — رصدها وإدخالها</div>
            <div class="task-item"><div class="task-dot"></div>مراجعة عقود الإيجار وشروطها</div>
            <div class="task-item"><div class="task-dot"></div>قيود الاستحقاق الشهري/الفصلي للإيجارات</div>
            <div class="task-item"><div class="task-dot"></div>تسوية الدفعات المقدمة أو المتأخرة</div>
          </div>
        </div>
      </div>
    </div>
    <div class="phase" data-color="cyan">
      <div class="phase-card">
        <div class="phase-header" onclick="togglePhase(this)">
          <div class="phase-num">٦</div>
          <div class="phase-meta"><div class="phase-title">مراجعة الأصناف والمخزون</div><div class="phase-subtitle"><span class="tag">تنظيف البيانات</span><span>دمج التكرار وتصحيح الأكواد</span></div></div>
          <div class="toggle-btn">▼</div>
        </div>
        <div class="phase-body">
          <div class="divider"></div>
          <div class="tasks-grid">
            <div class="task-item"><div class="task-dot"></div>استخراج تقرير الأصناف الكامل من النظام</div>
            <div class="task-item"><div class="task-dot"></div>تحديد الأصناف المكررة (بالاسم أو الكود)</div>
            <div class="task-item"><div class="task-dot"></div>إيقاف الصنف الزائد لكل تكرار</div>
            <div class="task-item"><div class="task-dot"></div>دمج رصيد الصنف المكرر في الصنف المعتمد</div>
            <div class="task-item"><div class="task-dot"></div>مراجعة وحدات القياس لكل صنف</div>
            <div class="task-item"><div class="task-dot"></div>مراجعة وتوحيد أسعار التكلفة والبيع</div>
          </div>
          <div class="phase-note">🔄 يجب الانتهاء من هذه المرحلة قبل البدء بالباركود لضمان عدم وجود تكرار</div>
        </div>
      </div>
    </div>
    <div class="phase" data-color="pink">
      <div class="phase-card">
        <div class="phase-header" onclick="togglePhase(this)">
          <div class="phase-num">٧</div>
          <div class="phase-meta"><div class="phase-title">إضافة الباركود وإغلاق المراجعة</div><div class="phase-subtitle"><span class="tag">المرحلة الأخيرة</span><span>تطبيق الباركود والمراجعة النهائية</span></div></div>
          <div class="toggle-btn">▼</div>
        </div>
        <div class="phase-body">
          <div class="divider"></div>
          <div class="tasks-grid">
            <div class="task-item"><div class="task-dot"></div>تحديد منهجية الترقيم (تلقائي أم يدوي)</div>
            <div class="task-item"><div class="task-dot"></div>ربط كل صنف بباركود فريد</div>
            <div class="task-item"><div class="task-dot"></div>طباعة واختبار الباركود</div>
            <div class="task-item"><div class="task-dot"></div>التحقق من قراءة الباركود في النقاط</div>
            <div class="task-item"><div class="task-dot"></div>مراجعة نهائية لميزان المراجعة</div>
            <div class="task-item"><div class="task-dot"></div>إعداد تقرير ختامي بما تم تصحيحه</div>
          </div>
          <div class="phase-note">✅ بعد اعتماد الباركود يمكن استئناف الإدخالات الطبيعية بشكل كامل</div>
        </div>
      </div>
    </div>
  </div>
  <div class="schedule-section">
    <div class="section-title"><h2>🗓️ الجدول الزمني المقترح</h2><div class="section-line"></div></div>
    <div class="weeks-grid">
      <div class="week-card"><div class="week-num">الأسبوع الأول</div><div class="week-title">التحضير + الأرصدة الافتتاحية</div><ul class="week-tasks"><li>تجميع المستندات</li><li>تصدير تقارير النظام</li><li>تصحيح البنوك والموردين</li><li>تكوين رأس المال</li><li>إدخال الأصول الثابتة</li></ul></div>
      <div class="week-card"><div class="week-num">الأسبوع الثاني</div><div class="week-title">دليل الحسابات + مراجعة السنة</div><ul class="week-tasks"><li>تصحيح دليل الحسابات</li><li>مطابقة حركات البنوك</li><li>مطابقة فواتير الموردين</li><li>إدخال العمليات الناقصة</li></ul></div>
      <div class="week-card"><div class="week-num">الأسبوع الثالث</div><div class="week-title">الاستحقاقات + تدقيق المدخلات</div><ul class="week-tasks"><li>قيود الرواتب الشهرية</li><li>قيود الإيجارات</li><li>مستحقات نهاية الخدمة</li><li>تدقيق المبيعات والمشتريات</li></ul></div>
      <div class="week-card"><div class="week-num">الأسبوع الرابع</div><div class="week-title">الأصناف + الباركود + الإغلاق</div><ul class="week-tasks"><li>مراجعة ودمج الأصناف</li><li>تطبيق الباركود</li><li>اختبار وطباعة الباركود</li><li>مراجعة نهائية وإغلاق</li></ul></div>
    </div>
  </div>
</div>
<footer><p>تم إعداد هذا المسار بناءً على المعطيات المقدمة — <strong>Oncx Pro Accounting System Review Plan</strong></p></footer>
<script>
  function togglePhase(header) {
    const body = header.nextElementSibling;
    const btn = header.querySelector('.toggle-btn');
    if (body.classList.contains('open')) { body.classList.remove('open'); btn.textContent = '▼'; }
    else { body.classList.add('open'); btn.textContent = '▲'; }
  }
  document.addEventListener('DOMContentLoaded', () => { const first = document.querySelector('.phase-header'); if (first) togglePhase(first); });
</script>
</body>
</html>
