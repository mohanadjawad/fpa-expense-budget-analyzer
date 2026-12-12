# Expense Budget vs. Actuals Analyzer — 100% Offline, No Internet Required

**FP&A tool for expense accounts: budget vs. actual expenses, rolling forecasts (3+9 / 6+6 / 9+3), invoice-level over-budget tracking and next-year budget proposals — in a single HTML file that runs entirely in your browser, with no internet, no installation and no server.**

![100% Offline](https://img.shields.io/badge/100%25-Offline-2ea44f) ![No install](https://img.shields.io/badge/install-none-blue) ![Single file](https://img.shields.io/badge/single%20HTML%20file-~1.45%20MB-informational) ![Languages](https://img.shields.io/badge/UI-English%20%7C%20العربية-orange) ![Scope](https://img.shields.io/badge/scope-expenses%20only-yellow)

### ⬇️ [Download the tool (single file)](https://github.com/mohanadjawad/fpa-expense-budget-analyzer/releases/latest/download/FPA_Budget_And_GL_Analyzer.html) · ▶️ [Live demo](https://mohanadjawad.github.io/fpa-expense-budget-analyzer/)

The live demo runs entirely in your browser, exactly like the downloaded file: any file you upload is processed on your own device and is never sent to a server. For daily or confidential use, download the single HTML file and run it offline.

> **Scope: expense (OPEX) accounts only.** Spending above budget is treated as an unfavorable overrun and spending below budget as a saving. Do not use it for revenue accounts, where exceeding budget is favorable and results would read in reverse.

[العربية ↓](#بالعربية)

![Budget performance dashboard](docs/screenshots/tab-overview.png)

---

## Why offline?

- **Your financial data never leaves your computer.** Files are read and processed inside the browser's memory. Nothing is uploaded, nothing is sent anywhere.
- **Works on locked-down corporate laptops and air-gapped machines.** No Python, no Node.js, no database, no admin rights. The Excel engine ([SheetJS Community Edition](https://sheetjs.com) v0.20.3) is embedded in the file, so reading `.xlsx`/`.xls`/`.csv` and exporting multi-sheet Excel reports work without a connection.
- **Easy to share.** Email it, put it on a USB stick or a shared drive — it is one file.

## Quick start

1. [Download `FPA_Budget_And_GL_Analyzer.html`](https://github.com/mohanadjawad/fpa-expense-budget-analyzer/releases/latest/download/FPA_Budget_And_GL_Analyzer.html) from the [latest release](https://github.com/mohanadjawad/fpa-expense-budget-analyzer/releases/latest) (or clone this repository).
2. Double-click it. It opens in Chrome, Edge, Firefox or Safari on Windows, macOS or Linux.
3. It opens on the **Dashboard** with sample data. When you are ready, open **Import Data** and follow the three steps on screen: import your budget, import your actual expenses, review the results. Ready-made templates are available on the same tab, and the files in [`samples/`](samples) can be uploaded directly.

The interface starts in **English**; switch to **Arabic** (full right-to-left layout) with the language button at any time.

## What it does

| Tab | Purpose |
|---|---|
| **Import Data** | Import an expense budget (monthly columns or one annual total) and actual expenses (a full General Ledger with dates and invoice numbers, or a monthly summary). Automatic column matching for English and Arabic headers. |
| **Dashboard** | Budget performance on one page: YTD budget, YTD actual, YTD variance, full-year forecast (EAC) and budget available after commitments; monthly spend vs budget; YTD variance by account; a budget-to-forecast bridge; budget use by department; and the material variances table. Filter by period and department, and show amounts in units, thousands, millions or billions. Each chart can be copied as an image or saved as PNG. |
| **OPEX approvals / CAPEX approvals** | Purchase request (PR) budget control **before** spend becomes actual: enter department, region, budget line, amount and description; the tool shows what is available on the line and the budget controller approves or rejects (with comment). Approval queue, PR register, availability by line, utilization by department and requests by region. Excel import/export of PRs. |
| **Account Summary** | Per account: original budget, actual spend, open commitments (POs), net available budget, **year-to-date (YTD) variance**, **estimate at completion (EAC)**, materiality flags, variance classification and explanatory notes. |
| **Rolling Forecasts** | Original budget and 3+9 / 6+6 / 9+3 forecasts, with closed months locked to actuals, auto-fill helpers (run-rate, prior 3-month trend) and **approve & freeze** of a forecast version. |
| **Monthly Overruns** | Month cards and a chronological invoice list showing the **first invoice that broke each monthly budget** and every invoice after it. |
| **Over-Budget Invoices** | One row per over-budget invoice with both the monthly and the full-year cumulative excess **up to the invoice date**, plus analytical review indicators. |
| **Next Year Budget** | Proposal per account from four methods (smart planning, 9+3 forecast, annualized run-rate, original budget) plus a growth factor, with automatic exclusion of one-off expenses and clearly labelled manual overrides. |

![Account summary with YTD and EAC](docs/screenshots/tab-dashboard.png)

## Key calculations

| Measure | Formula |
|---|---|
| Net available budget | Benchmark budget − (actual spend + open commitments) |
| YTD variance | Actual spend Jan → last closed month − budget for the same months |
| EAC (estimate at completion) | Actual spend for closed months + remaining months of the latest forecast (9+3 / 6+6 / 3+9) |
| Monthly breach up to invoice date | Cumulative spend in the month up to the invoice − monthly budget |
| Annual breach up to invoice date | Cumulative spend in the year up to the invoice − full-year budget |
| Materiality | Amount **and** % thresholds; applied to full-year overruns and to YTD variances in **both** directions (overspend and underspend) |

The **last closed month** is detected automatically from the data and can be pinned manually (for example when early invoices for October arrive while September is still being closed).

## Controls and audit trail

- **Import controls:** control totals (count and total amount) on every import; invalid dates/amounts and rows from other years are reported instead of being silently changed; day/month vs. month/day dates detected per file; debit/credit columns supported; duplicate budget rows for the same account are summed.
- **Analytical review indicators:** possible duplicate entries, invoices split within 3 days, month-end concentration, missing reference numbers.
- **Approve & freeze** forecast versions so late postings cannot change an approved forecast.
- **Change log:** every import and manual change (commitments, notes, budget/forecast cells, overrides, closed month, materiality) is recorded with timestamp, old and new value, saved with the project and exported as its own Excel sheet.

## Purchase request (PR) approvals

Two pages, **OPEX approvals** and **CAPEX approvals**, add budget control to the analysis:

| Item | Rule |
|---|---|
| Available on a line | Control budget − actual spend − open POs (OPEX) − approved PRs not yet invoiced |
| Pending PRs | Shown as a pipeline; they do not reserve budget until approved |
| Status flow | Pending → Approved (committed) → Invoiced; or Rejected / Cancelled (released) |
| Over budget | The requester must give a justification; approval is recorded as an exception and needs a comment |
| Segregation of duties | Warning (and a required comment) when the signatory has the requester's name |
| Possible duplicates | Warning when a pending/approved PR on the same line has the same amount within 7 days |
| Audit trail | Each PR keeps its decision history (who, when, comment, availability at the time), chained with a checksum so edits made outside the tool are flagged |

- **OPEX** lines are the budget accounts already loaded in the tool; the control budget can be the original budget or a 3+9 / 6+6 / 9+3 forecast.
- **CAPEX** lines are defined separately (add on screen or import from Excel) and do not affect the OPEX analytics.
- **Excel import** of PRs with English or Arabic headers: every imported PR enters as Pending, with control totals and a list of rejected rows (unknown line, invalid amount, duplicate PR number).
- **Excel export:** PR register, availability by line (OPEX and CAPEX) and the approval audit trail.
- PR data is saved automatically in the browser (localStorage) and inside **Save Project**.

## Excel export

The full report opens on an **interactive dashboard sheet**: pick the month and the department from two dropdown cells and the key figures, the top-10 variance table and two native Excel charts (monthly spend vs budget, YTD variance by account) recalculate with live formulas. Material variances are highlighted with conditional formatting, and amounts are shown in K, M or B to match the size of the budget.

After the dashboard come six detail sheets: account summary, rolling forecasts, next-year proposal, monthly breaches, annual & monthly over-budget invoices, and change log (plus a hidden `Data` sheet that feeds the dashboard). Sheet names, headers and all generated text follow the selected language (Arabic workbooks open right-to-left). Projects can be saved and reopened as `.json` files.

![Excel dashboard sheet](docs/screenshots/excel-dashboard.png)

## Large files

Tested with a General Ledger of **100,000 lines** and amounts in the billions: a full refresh takes about 2 seconds and the full Excel report about 10 seconds on a standard laptop. Long invoice tables show 500 rows at a time with a **Show more** button; totals always cover every row.

![Over-budget invoices](docs/screenshots/tab-annual-invoices.png)

![Rolling forecasts](docs/screenshots/tab-reforecast.png)

## Repository layout

```
FPA_Budget_And_GL_Analyzer.html   The application (single, self-contained file)
index.html                        Redirect to the application (for GitHub Pages / web hosting)
samples/                          Sample budget and General Ledger CSV files
docs/                             Full documentation (Arabic) and screenshots
```

Full documentation, including the hosting/deployment guide: [`docs/FPA_System_Documentation_And_Cloud_Guide.md`](docs/FPA_System_Documentation_And_Cloud_Guide.md).

## Tech

HTML5, CSS3 and vanilla JavaScript — no framework, no build step, no backend. Excel/CSV reading and writing by the embedded SheetJS Community Edition.

## Limitations

- Expense accounts only (no revenue sign convention).
- Calendar fiscal year (January–December), one year per file.
- Single-user tool: data is saved automatically in the browser (localStorage) and restored when the file is reopened on the same computer and browser. That copy is not a backup: a reminder asks for a **Save Project** backup file when there are changes and the last backup is older than one day. Very large General Ledgers can exceed the browser's storage; the tool then says so and the backup file is the way to keep the work.

## License

[MIT](LICENSE). Includes SheetJS Community Edition v0.20.3, © SheetJS LLC, licensed under the [Apache License 2.0](https://github.com/SheetJS/sheetjs/blob/master/LICENSE).

---

<div dir="rtl">

## بالعربية

### نظام مقارنة ميزانية المصروفات بالمصروفات الفعلية — يعمل 100% بدون إنترنت

أداة تخطيط وتحليل مالي (FP&A) **لحسابات المصروفات فقط**: مقارنة ميزانية المصروفات بالمصروفات الفعلية والالتزامات، التوقعات المرحلية (3+9 / 6+6 / 9+3)، تحديد الفواتير المسببة للتجاوز شهرياً وسنوياً حتى تاريخ كل فاتورة، ومقترح ميزانية السنة القادمة.

- **ملف واحد يعمل بالكامل داخل المتصفح بدون إنترنت:** لا يحتاج تنصيب أي برنامج ولا صلاحيات مسؤول ولا خادم، ومكتبة Excel مضمّنة داخله.
- **بياناتك المالية لا تغادر جهازك:** لا يتم رفع أو إرسال أي ملف أو رقم.
- **طريقة التشغيل:** [حمّل ملف الأداة](https://github.com/mohanadjawad/fpa-expense-budget-analyzer/releases/latest/download/FPA_Budget_And_GL_Analyzer.html) وافتحه بنقرة مزدوجة. الواجهة تبدأ بالإنجليزية ويمكن التحويل إلى العربية من زر اللغة.
- **تجربة مباشرة من المتصفح:** [افتح الأداة أونلاين](https://mohanadjawad.github.io/fpa-expense-budget-analyzer/) — تعمل بنفس الطريقة داخل متصفحك، وأي ملف ترفعه يُعالج على جهازك ولا يُرسل لأي خادم.
- **أهم الخصائص:** لوحة مؤشرات لأداء الميزانية مع رسوم بيانية وفلاتر للفترة والقسم، مقارنة YTD، التوقع الكامل للسنة (EAC)، حد الأهمية النسبية بالاتجاهين، اعتماد وتجميد نسخ التوقعات، مؤشرات الفحص التحليلي (القيود المكررة، تجزئة الفواتير، تركز نهاية الشهر، القيود بدون مرجع)، سجل كامل للتعديلات، وتقرير Excel بلغة الواجهة يبدأ بلوحة مؤشرات تفاعلية (قائمتان للشهر والقسم، معادلات ورسوم Excel أصلية) تليها 6 أوراق تفصيلية.
- **الملفات الكبيرة:** تمت تجربتها على سجل أستاذ عام من 100,000 سطر ومبالغ بالمليارات: التحديث الكامل حوالي ثانيتين وتصدير التقرير حوالي 10 ثوانٍ.
- **موافقات طلبات الشراء (PR):** صفحتان «موافقات OPEX» و«موافقات CAPEX»: يُدخل القسم الطالب والمنطقة وبند الموازنة والمبلغ والوصف، فتعرض الأداة المتاح على البند (الموازنة − الفعلي − أوامر الشراء القائمة − الطلبات المعتمدة غير المفوترة)، ثم يوقّع مراقب الموازنة بالموافقة أو الرفض قبل أن يصبح المصروف فعلياً. تشمل: قائمة انتظار التوقيع، سجل الطلبات وحالاتها، مبرر إلزامي عند التجاوز، تنبيه فصل المهام والطلبات المكررة، سجل قرارات مقاوم للتعديل، واستيراد وتصدير Excel.
- **الحفظ:** كل البيانات والتعديلات تُحفظ تلقائياً في المتصفح وتُسترجع عند فتح الملف مرة أخرى على نفس الجهاز والمتصفح، مع تذكير بحفظ نسخة احتياطية («حفظ المشروع») عند وجود تعديلات ومرور يوم على آخر نسخة.
- **النطاق:** حسابات المصروفات فقط؛ لا تُستخدم لحسابات الإيرادات (بنود CAPEX في صفحة الموافقات مستقلة عن التحليلات).

الوثيقة الكاملة بالعربية: [`docs/FPA_System_Documentation_And_Cloud_Guide.md`](docs/FPA_System_Documentation_And_Cloud_Guide.md)

</div>
