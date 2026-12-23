<p align="center"><img src="icon.png" width="72" alt="Node logo" /></p>

<h1 align="center">Node — all features · كل الميزات</h1>

<p align="center">Version 2.14.0 · <a href="#english">English</a> · <a href="#بالعربية">العربية</a></p>

<p align="center"><img src="docs/screenshots/overview.jpg" width="820" alt="Node Overview, Graphite theme, light mode: greeting, weather, day progress, four key numbers, priorities and the schedule with a now line" /></p>

---

<a id="english"></a>

## English

### Contents

[Overview](#overview) · [Tasks](#tasks) · [Calendar](#calendar) · [Habits](#habits) · [Reminders](#reminders) · [Expenses](#expenses) · [Health](#health) · [Jobs](#jobs) · [Notebook](#notebook) · [Focus timer](#focus-timer) · [Assistant](#assistant-ctrl--k) · [Navigation](#navigation-and-layout) · [Appearance](#appearance) · [Effects](#effects) · [Desktop app](#desktop-app) · [Your data](#your-data) · [Languages](#languages-and-accessibility)

### Overview

- **Weekly review:** a summary of the last seven days across tasks, habits, spending, health, reminders and bills, which can be saved as a notebook page.

<img src="docs/screenshots/overview-dark.jpg" width="640" alt="Overview in dark mode" />

- **Greeting with your name** and a one-line summary of the day ("Today: 1 left to do · 2 on your calendar").
- **Weather** next to the date: your city, the sky outside and the temperature. Click it to change the city.
- **Today's progress:** one ring for tasks + habits done today, with a breakdown.
- **Four key numbers** that appear nowhere else on the page: **safe to spend per day** for the rest of the month, **focus today** (time logged on habits + focus sessions), **calories left** and **next up** (the next timed event, reminder or interview today). A number is left out when you hide its page.
- **A "now" marker:** a small orange dot before the date and a line in the schedule and today's reminders between what's past and what's next.
- **Cards:** today's priorities, schedule, today's reminders, *Did you know?*, budget and spending by category, habits check-in, health snapshot, job pipeline and quick notes.
- **Did you know?** A new general-knowledge fact each time you open the app (technology, space, science, history, geography, nature, the human body, language), with arrows for more. Works offline.
- **Customize it:** hide anything (weather, progress, quick actions, numbers strip, any card), drag cards into your own order and make each one narrow, wide or a full row. A live preview shows the result.

<img src="docs/screenshots/customize.jpg" width="640" alt="Customize the Overview dialog with a layout preview" />

### Tasks

- Add, edit and delete with **undo**; priority, category, due date and description.
- **Repeat** (2.14) daily, weekly or monthly: ticking a task off adds the next one.
- **Postpone** (2.14) to tomorrow or in a week, with Undo.
- A ticked task slides to its new place (2.17); the Undo message waits while the pointer is on it.
- Filters and search; tasks are **grouped by day** with a done / total count; older days fold away.
- "All done" state when the list is empty.

<img src="docs/screenshots/tasks-dark.jpg" width="640" alt="Tasks page in dark mode" />

### Calendar

- Month grid with a per-day agenda; time, location and notes per event.
- **Bills on their due days** (2.14), with *Mark paid* for the current one.
- **Google Calendar / Outlook subscriptions** through a private iCal link (desktop app): recurring events, time zones and exceptions handled, shown read-only in their own colour.

<img src="docs/screenshots/calendar.jpg" width="640" alt="Calendar month view with today's events" />

### Habits

- Daily check-in, current and best streak.
- **A whole year at a glance:** a heatmap per habit, darker on days you spent more time; today is ringed in orange; switch years.
- **Keyboard friendly:** Tab to the map, arrows move between days (← → a week), Home / End jump to 1 January / today, Enter edits the day.
- **Time per habit:** +15 m, +30 m, +1 h or exact minutes, for any day; totals per habit and year.
- A colour, description and resource links (a course, a playlist) for each habit.
- Finished focus-timer sessions can count toward a habit.
- **Pause or archive a habit** (2.13): pause it for a week, two weeks, a month or three months and it comes back by itself, or archive it until you bring it back. It leaves the Overview, the sidebar badge, the desktop widget, the weekly review and the focus timer, and keeps its whole history under *Paused and archived*.

<img src="docs/screenshots/habits.jpg" width="640" alt="Habits page with year heatmaps" />

### Reminders

- **Recurring reminders with a notification at their time:** every day, every few days ("water the plants every 3 days") or on chosen weekdays ("call grandma on Friday and Monday").
- Today's reminders sit on the Overview and the Reminders page with a big tick; see the last 7 times (done or missed) and the next date.
- Pause and resume, edit, delete with undo; a note and a colour per reminder.
- If the app was closed at the reminder's time, it notifies as soon as it opens.

<img src="docs/screenshots/reminders-dark.jpg" width="640" alt="Reminders page: today's reminders and all reminders" />

### Expenses

- **Bills & subscriptions:** weekly, monthly or yearly bills with what is due or overdue, the monthly cost and what is left to pay this month. *Mark paid* ticks the due date and logs the expense.

- Monthly budget, spending by category, browse months, trend chart, daily average and month-end projection, comparison with last month.
- **A limit per category** (2.14): optional; its bar turns amber near the limit and red over it.
- **CSV export** that opens correctly in Excel (UTF-8).

<img src="docs/screenshots/expenses.jpg" width="640" alt="Expenses page" />

### Health

- **Daily check-in:** hours slept, mood and energy for the day, with a 7-day average.

- **Food diary** per meal with calories and macros per food, servings, recent foods, copy yesterday's meal; calories from macros (4/4/9).
- **Personal calorie budget** from sex, age, height, weight, activity and weekly pace (Mifflin-St Jeor).
- **Exercise log** with calories from MET values: remaining = budget − food + exercise.
- Macro rings, 7-day chart, weekly under / over, weight trend with goal line and projected goal date, water.

<img src="docs/screenshots/health-dark.jpg" width="640" alt="Health page" />

### Jobs

- Kanban board (Wishlist → Applied → Interviewing → Offer / Rejected) with drag and drop (mouse, touch, keyboard).
- Requirements, posting link, interview date and time with a reminder 15 minutes before.

<img src="docs/screenshots/jobs.jpg" width="640" alt="Job applications board" />

### Notebook

- **Template gallery** (2.13): 17 templates in four groups, each with a preview of its layout and a search box. Personal: daily journal, weekly plan, goals, trip planner, recipe, checklist. Work: meeting notes, one-on-one, project brief, status report, decision record. Study: Cornell lecture notes, book notes, exam prep. Documents: formal letter, memo, résumé. They use the notebook's tables, callouts, columns and toggles, the way Notion and Word templates do, and come in English, Arabic and Hebrew. Dated templates get today's date in the title.

- Rich pages: headings, bold / italic / underline / highlight, lists and checklists, quotes, code, dividers; **/** opens the block menu.
- **Named links**, **images** (paste, drag, copy out, drag to the desktop or WhatsApp), **attached files** up to 25 MB (PDF viewer, video, audio, text in the page).
- **Drawing pen** over the page: pen, highlighter, eraser, colours and sizes, undo / redo.
- **Sources** section per page; plain, lined, grid or dotted paper with text on the lines.
- Full screen (Esc exits), page list on the left, right or hidden, customisable toolbar, **export a page as PDF**, Markdown download, pin, search, duplicate.
- Arabic and English in the same page: each paragraph follows its own direction.

<img src="docs/screenshots/template-gallery.jpg" width="640" alt="Template gallery: search, group filters and template cards that preview each page's layout" />

<img src="docs/screenshots/notebook-dark.jpg" width="640" alt="Notebook page" />

### Focus timer

- Focus / short break / long break, presets or any length up to 240 minutes, +5 minutes.
- **A chime when time is up** (2.16) at the end of a session or a break; switch it off in the timer window.
- Breaks start automatically, sessions counted per day; an in-app bubble and an always-on-top mini timer while the app is minimised (desktop).

### Assistant (Ctrl + K)

- Type a sentence in Arabic or English (the assistant reads these two languages, also when the app is in Hebrew) — "صرفت 25 شيكل على قهوة", "add task call the bank tomorrow" — and see exactly what will be created before pressing Enter.
- **Search** (2.14) across notebook pages, tasks, your events and job applications; Enter opens the item.
- Also opens pages and settings, switches language or theme, exports data. Rule-based and on-device; voice input in Chrome / Edge.

### Navigation and layout

- **Collapsible sidebar:** shrink it to icons (Ctrl + \ or the panel button) so the open page gets the room; labels appear beside the icons on hover.
- **Your own menu:** reorder pages, move them between the Daily and Life groups, hide pages you don't use.
- Phones: a bottom tab bar (your first four pages + More), a floating create button and dialogs as bottom sheets you can pull down to close (2.17).
- First run: a short welcome that explains the app, asks your name and city, then lets you start fresh, import a backup, restore an automatic backup or try sample data.

<img src="docs/screenshots/welcome.jpg" width="640" alt="Welcome screen on first run" />

### Appearance

- **Five themes, each a whole look** (colours, shapes, buttons, Arabic + Latin fonts): Classic, Sand, Tonal, Soft (One UI) and Flat. Light and dark mode.
- **Fine-tune:** six colour palettes (Forest & Gold, Sand, Node Indigo, Azure & Navy, Graphite, Ocean Depths) and **10 fonts** (default: Geist for English and numbers + Vazirmatn for Arabic; Heebo for Hebrew in every font), three text sizes, a *Reduce animations* switch.
- **Ocean Depths** (2.13): deep navy, teal and seafoam. **Node Indigo** now pairs its indigo with a warm apricot accent instead of cyan.
- Serif headings in the Sand theme: EB Garamond, Noto Naskh Arabic for Arabic.
- **Settings** in one large window with the sections listed on the side.

<img src="docs/screenshots/settings-dark.jpg" width="640" alt="Settings window" />

### Effects

- **Background art:** aurora, mesh, waves, contours, grid or dots in your theme's colours; still or animated; soft to bold. Pauses while typing, in dialogs and when the window is hidden.
- **See-through window** (Windows 11): Mica or Acrylic with three levels; cards become frosted panes.
- **Hover:** off, subtle or rich (clickable cards lift, rows grow a bar, buttons step and press).
- **Mouse pointer:** system, arrow or circle in your theme colour, two sizes.

### Desktop app

- Windows installer with **automatic updates**.
- **Desktop widgets:** notes, tasks, calendar, focus timer and habits as small windows that stay in sync with the app; pin any of them on top.
- **Start with Windows** (opens minimised).
- **Stays next to the clock** (2.16): closing the window keeps the app running in the tray, so reminders and the focus timer carry on. Quit from the tray icon, or turn this off in *Settings → Widgets*.
- **Right-click menu** in the app: cut, copy, paste, paste as plain text, select all, undo / redo; open or copy links; copy images; search Google for the selected text.

### Your data

- **Everything stays on your device.** No account, no server, no tracking.
- Notebook pages, images and files are kept in IndexedDB (2.14), apart from the small store used by the rest of the data.
- **Automatic backups** (15 s after launch, then every 20 minutes when something changed) and a backup before every import, reset or restore. Restore any of them from Settings → Data & backups.
- **JSON export / import** to move between devices; notebook images and files included.
- Unreadable data is set aside, never thrown away; storage problems show a warning.
- Only optional online features: weather (Open-Meteo, the city you pick) and calendar subscriptions (the link you add).

### Languages and accessibility

- **Three languages:** English, Arabic and Hebrew (2.13). Arabic and Hebrew lay the whole app out right to left. Pick one from the globe button at the bottom of the sidebar, the phone's *More* sheet or the command palette. Numbers always use Latin digits.
- Hebrew covers the whole interface, notifications, the right-click menu, notebook templates and the *Did you know?* facts. Sample data and the assistant's commands stay in English or Arabic.
- Keyboard navigation, focus rings, screen-reader labels, 44 px touch targets, respects *reduce motion*.

---

<a id="بالعربية"></a>

<div dir="rtl">

## بالعربية

### المحتويات

[النظرة العامة](#النظرة-العامة) · [المهام](#المهام) · [التقويم](#التقويم) · [العادات](#العادات) · [التذكيرات](#التذكيرات) · [المصروفات](#المصروفات) · [الصحة](#الصحة) · [الوظائف](#الوظائف) · [الدفتر](#الدفتر) · [مؤقت التركيز](#مؤقت-التركيز) · [المساعد](#المساعد-ctrl--k) · [القائمة والتنقل](#القائمة-والتنقل) · [المظهر](#المظهر) · [المؤثرات](#المؤثرات) · [تطبيق سطح المكتب](#تطبيق-سطح-المكتب) · [بياناتك](#بياناتك)

### النظرة العامة

- **ترحيب باسمك** وملخص ليومك في سطر واحد.
- **الطقس** بجانب التاريخ: اسم مدينتك وحالة الطقس ودرجة الحرارة، واضغط عليه لتغيير المدينة.
- **تقدّم اليوم:** حلقة واحدة للمهام والعادات المنجزة.
- **أربعة أرقام لا تتكرر في الصفحة:** المتاح للصرف يوميًا حتى آخر الشهر، وقت التركيز اليوم، السعرات المتبقية، والموعد القادم (موعد أو تذكير أو مقابلة). يُخفى الرقم إذا أخفيت صفحته.
- **علامة «الآن»:** نقطة برتقالية صغيرة قبل التاريخ، وخط في الجدول وتذكيرات اليوم بين ما مضى وما هو قادم.
- **البطاقات:** أولويات اليوم، جدول المواعيد، تذكيرات اليوم، «هل تعلم؟»، الميزانية، العادات، الصحة، مسار التوظيف، والملاحظات السريعة.
- **هل تعلم؟** معلومة عامة جديدة كل مرة تفتح التطبيق (تقنية، فضاء، علوم، تاريخ، جغرافيا، طبيعة، جسم الإنسان، لغة)، وتعمل بدون إنترنت.
- **خصّصها كما تحب:** أخفِ أي شيء، رتّب البطاقات بالسحب، واجعل كل بطاقة ضيقة أو عريضة أو بعرض السطر، مع معاينة مباشرة.

### المهام

- إضافة وتعديل وحذف مع **تراجع**، أولوية وتصنيف وتاريخ استحقاق ووصف.
- **تكرار المهمة** (2.14) يوميًا أو أسبوعيًا أو شهريًا، وإنجازها يضيف التالية.
- **تأجيلها** (2.14) إلى الغد أو بعد أسبوع، مع تراجع.
- بحث وفلاتر، والمهام **مجمّعة حسب اليوم** مع عدد المنجز من الكل.

### التقويم

- شبكة شهرية مع مواعيد كل يوم، الوقت والمكان والملاحظات.
- **الفواتير تظهر في يوم استحقاقها** (2.14)، مع زر «تم الدفع» للاستحقاق الحالي.
- **ربط تقويم Google أو Outlook** برابط iCal خاص (تطبيق سطح المكتب)، مع المواعيد المتكررة والمناطق الزمنية.

### العادات

- تسجيل يومي وسلسلة الإنجاز الحالية والأفضل.
- **السنة كاملة في نظرة:** خريطة حرارية لكل عادة، أغمق في الأيام التي قضيت فيها وقتًا أطول، واليوم محاط بالبرتقالي.
- **من لوحة المفاتيح:** Tab للوصول إلى الخريطة، والأسهم للتنقل بين الأيام، وHome / End لأول السنة واليوم، وEnter لتعديل اليوم.
- **الوقت لكل عادة** لأي يوم، مع المجموع لكل عادة وكل سنة، ولون ووصف وروابط لكل عادة.
- جلسات مؤقت التركيز يمكن أن تُحسب لعادة.
- **تأجيل العادة أو أرشفتها** (2.13): أجّلها أسبوعًا أو أسبوعين أو شهرًا أو ثلاثة أشهر فتعود وحدها، أو أرشفها حتى تعيدها بنفسك. تختفي من الصفحة الرئيسية والقائمة والأداة والمراجعة الأسبوعية، ويبقى سجلّها كاملًا.

### التذكيرات

- **تذكيرات دورية مع إشعار في موعدها:** كل يوم، أو كل عدة أيام (مثل سقي النباتات كل 3 أيام)، أو أيام محددة (مثل الاتصال بالجدة يومي الجمعة والاثنين).
- تذكيرات اليوم تظهر في النظرة العامة وصفحة التذكيرات مع زر «تم»، وترى آخر 7 مرات والموعد القادم.
- إيقاف مؤقت واستئناف وتعديل وحذف مع تراجع، وملاحظة ولون لكل تذكير.
- إذا كان التطبيق مغلقًا وقت التذكير، يظهر الإشعار فور فتحه.

### المصروفات

- ميزانية شهرية، الصرف حسب التصنيف، التنقل بين الأشهر، رسم الاتجاه، المعدل اليومي وتوقع نهاية الشهر، والمقارنة مع الشهر السابق.
- **تصدير CSV** يفتح بشكل صحيح في Excel.
- **حد لكل تصنيف** (2.14) اختياري، يتحول شريطه للأصفر قرب الحد وللأحمر عند تجاوزه.

### الصحة

- **يوميات الطعام** لكل وجبة بالسعرات والعناصر الغذائية.
- **ميزانية سعرات شخصية** من الجنس والعمر والطول والوزن والنشاط والهدف الأسبوعي.
- **سجل الرياضة** بالسعرات المحروقة، حلقات العناصر، رسم 7 أيام، الوزن مع خط الهدف وتاريخ الوصول المتوقع، والماء.

### الوظائف

- لوحة كانبان (قائمة الرغبات ← تم التقديم ← مقابلة ← عرض / مرفوض) بالسحب والإفلات.
- المتطلبات ورابط الإعلان وموعد المقابلة مع تذكير قبلها بربع ساعة.

### الدفتر

- **معرض القوالب** (2.13): 17 قالبًا في أربع مجموعات (شخصي، عمل، دراسة، مستندات) مع معاينة لشكل كل صفحة وبحث، منها اليوميات والأهداف ومخطط الرحلة والوصفة واجتماع ولقاء فردي وتقرير حالة وسجل قرار وملاحظات كورنيل والتحضير للامتحان والرسالة الرسمية والمذكرة والسيرة الذاتية، بالعربية والإنجليزية والعبرية.
- صفحات منسّقة: عناوين، تنسيق النص، قوائم ومهام، اقتباس، كود، وفواصل؛ اكتب **/** لقائمة العناصر.
- **روابط بنص تختاره**، **صور** (لصق وسحب ونسخ وسحبها لسطح المكتب أو الواتساب)، و**ملفات مرفقة** حتى 25 ميغابايت.
- **قلم للرسم** فوق الصفحة مع ممحاة وألوان وأحجام.
- قسم **المصادر**، وورق سادة أو مسطّر أو مربعات أو نقاط والكتابة على السطور.
- ملء الشاشة، قائمة الصفحات يمين أو يسار أو مخفية، شريط أدوات قابل للتخصيص، و**تصدير الصفحة PDF**.

### مؤقت التركيز

- تركيز واستراحة قصيرة وطويلة بأي مدة حتى 240 دقيقة، واستراحات تبدأ تلقائيًا.
- فقاعة داخل التطبيق ومؤقت صغير فوق كل النوافذ عند تصغير التطبيق.

### المساعد (Ctrl + K)

- اكتب جملة بالعربي أو الإنجليزي، مثل «صرفت 25 شيكل على قهوة»، وترى بالضبط ما سيُضاف قبل الضغط على Enter. يعمل على جهازك بدون ذكاء اصطناعي سحابي.
- **البحث** (2.14) في صفحات الدفتر والمهام والمواعيد وطلبات التوظيف، وEnter يفتح العنصر.

### القائمة والتنقل

- **طيّ الشريط الجانبي** إلى أيقونات فقط (Ctrl + \) لتأخذ الصفحة مساحة أكبر.
- **قائمتك أنت:** رتّب الصفحات، انقلها بين «يومي» و«حياتي»، وأخفِ ما لا تستخدمه.
- عند أول تشغيل: تعريف قصير بالتطبيق، ثم اسمك ومدينتك، ثم تختار البدء من جديد أو استيراد نسخة أو بيانات تجريبية.

### المظهر

- خمسة ثيمات، كل واحد شكل كامل بألوانه وأشكاله وخطوطه العربية والإنجليزية: الكلاسيكي، الرملي (عناوين بخط النسخ)، النغمي (Material)، الناعم (One UI) والمسطّح. وضع فاتح وداكن.
- تخصيص اختياري: ست باقات ألوان (منها «أعماق المحيط» الجديدة) و10 خطوط (الافتراضي Vazirmatn للعربية وGeist للإنجليزية والأرقام)، وثلاثة أحجام للنص.
- **الإعدادات** في نافذة واحدة كبيرة والأقسام على الجانب.

### المؤثرات

- خلفيات فنية بألوان الثيم، نافذة شفافة (ويندوز 11)، تأثيرات عند المرور بالماوس، ومؤشر ماوس بلون الثيم. كلها اختيارية.

### تطبيق سطح المكتب

- مثبّت ويندوز مع **تحديث تلقائي**.
- **ودجت على سطح المكتب:** الملاحظات، المهام، التقويم، المؤقت، والعادات، متزامنة مع التطبيق.
- التشغيل مع ويندوز، و**قائمة الزر الأيمن**: قص، نسخ، لصق، تحديد الكل، تراجع، فتح الروابط ونسخها، نسخ الصور، والبحث في Google.

### بياناتك

- **كل شيء على جهازك فقط.** بدون حساب وبدون خادم.
- صفحات الدفتر وصوره وملفاته محفوظة في IndexedDB (2.14)، منفصلة عن المساحة الصغيرة التي تستخدمها بقية البيانات.
- **نسخ احتياطية تلقائية** ونسخة قبل كل استيراد أو استعادة، والاستعادة من الإعدادات.
- تصدير واستيراد ملف JSON للنقل بين الأجهزة، والصور والملفات معه.
- الميزات الوحيدة التي تتصل بالإنترنت اختيارية: الطقس (للمدينة التي تختارها) وربط التقويم.

### اللغات

- **ثلاث لغات:** العربية والإنجليزية والعبرية (2.13)، من زر الكرة الأرضية أسفل القائمة الجانبية. العربية والعبرية من اليمين لليسار، والأرقام دائمًا بالأرقام اللاتينية.

</div>

---

<p align="center">© 2026 Omar Aqel · عمر عقل</p>
