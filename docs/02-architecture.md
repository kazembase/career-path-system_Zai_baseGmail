<div dir="rtl">

# معماری حرفه‌ای فاز واقعی — سامانه مسیر پیشرفت شغلی

> تحویل‌دادنی ۲ — نسخه توافق‌شده با کارفرما. این سند مرجع کامل معماری است؛ خلاصه آن در [سند انتقال زمینه، بخش ۵](01-context-handoff.md) آمده است. همه داده‌ها نمونه هستند تا اکسل‌های واقعی کارفرما ارائه شود.

## ۱) اصل بنیادین

**اکسل = منبع داده بیرونی.** سیستم هرگز مستقیم از اکسل نمی‌خواند و به آن نمی‌نویسد. همه ورود داده از طریق ETL با تایید انسانی انجام می‌شود. برای هر فایل، «شناسنامه منبع» (مالک، دوره به‌روزرسانی، نسخه قالب) ثبت می‌شود.

## ۲) جریان ETL (۸ مرحله)

| مرحله | شرح |
| --- | --- |
| ۱. Landing | آپلود + متادیتا + hash |
| ۲. Parse | staging؛ همه ستون‌ها رشته‌ای |
| ۳. Map | پیکربندی نگاشت نسخه‌دار، نه کد سخت |
| ۴. Validate | قوانین ردیف‌به‌ردیف، گزارش خطا |
| ۵. Diff | درج / ویرایش / بدون‌تغییر / حذف |
| ۶. Approve | تایید کارشناس HR |
| ۷. Commit | تراکنشی + Audit |
| ۸. Report | خروجی اکسل ردیف‌های مشکل‌دار |

## ۳) نمونه پیکربندی نگاشت (نگاشت = داده، نه کد)

```json
{
  "source": "PERSONNEL_LIST", "templateVersion": 3,
  "sheet": "لیست پرسنل", "headerRow": 2, "keys": ["person_code"],
  "fields": [
    {"excel": "کد پرسنلی", "target": "person_code", "type": "string", "required": true},
    {"excel": "تاریخ استخدام", "target": "hire_date", "type": "jalali_date"},
    {"excel": "شغل", "target": "job_title", "type": "lookup",
     "lookup": {"entity": "job", "by": "title", "aliasTable": "job_alias"}}
  ],
  "validations": [
    {"rule": "required", "fields": ["person_code"]},
    {"rule": "unique_key"},
    {"rule": "lookup_exists", "field": "job_title", "onFail": "quarantine"}
  ]
}
```

## ۴) مشکلات واقعی اکسل و راه‌حل‌ها

| مشکل | راه‌حل |
| --- | --- |
| عدم تطابق نام افراد | کلید اتصال همیشه کد پرسنلی + جدول alias برای عنوان شغل‌ها |
| تاریخ شمسی با فرمت‌های مختلف | پارسر جلالی متمرکز |
| تغییر ساختار ستون‌ها | templateVersion و هشدار drift |
| ردیف تکراری / سلول ادغام‌شده | اعتبارسنجی در staging |
| حذف پرسنل از فایل | «غیرفعال‌سازی» با تایید جداگانه؛ هرگز Delete |
| اکسل خراب در اجرای زمان‌بندی‌شده | Hangfire/Cron + گزارش + Retry؛ commit خودکار برای داده حساس ممنوع |

## ۵) معماری اجرا: Modular Monolith

ماژول‌ها:

- **HR Core** — پرسنل، احکام، چارت، مشاغل
- **Classification** — خانواده شغلی، گرید، شرح شغل
- **Learning** — دوره‌ها و گذراندن دوره‌ها
- **Performance** — دوره‌های ارزیابی و نمرات
- **Career Engine** — محاسباتی (ارزیابی واجد شرایطی، مسیر)
- **Workflow** — گردش‌کار درخواست و تایید
- **Integration (ETL)** — ورود داده از اکسل
- **Reporting/BI** — گزارش‌ها و داشبوردها

> میکروسرویس در فاز اول ضدالگو است.

## ۶) اسکیمای SQL هسته (نسخه نهایی توافق‌شده)

```sql
CREATE TABLE person (
  id BIGINT IDENTITY PRIMARY KEY,
  person_code NVARCHAR(20) NOT NULL UNIQUE,
  national_id VARBINARY(256),
  first_name NVARCHAR(100), last_name NVARCHAR(100),
  birth_date DATE, hire_date DATE,
  status TINYINT NOT NULL DEFAULT 1,
  updated_at DATETIME2, updated_by BIGINT
);
CREATE TABLE grade_system_version (id INT PRIMARY KEY, title NVARCHAR(200), valid_from DATE NOT NULL, valid_to DATE NULL);
CREATE TABLE grade (id INT IDENTITY PRIMARY KEY, system_version_id INT REFERENCES grade_system_version(id), code NVARCHAR(10), rank INT, title NVARCHAR(200), job_group NVARCHAR(50), salary_factor DECIMAL(6,3));
CREATE TABLE job (id BIGINT IDENTITY PRIMARY KEY, family_id BIGINT REFERENCES job_family(id), code NVARCHAR(20) UNIQUE, title NVARCHAR(200), is_managerial BIT);
CREATE TABLE job_grade_map (job_id BIGINT, grade_id INT, valid_from DATE, valid_to DATE, PRIMARY KEY(job_id, grade_id, valid_from));
CREATE TABLE job_description_version (id BIGINT IDENTITY PRIMARY KEY, job_id BIGINT, valid_from DATE, content NVARCHAR(MAX), file_url NVARCHAR(500));
CREATE TABLE org_chart_version (id INT IDENTITY PRIMARY KEY, valid_from DATE, valid_to DATE);
CREATE TABLE position (id BIGINT IDENTITY PRIMARY KEY, chart_version_id INT REFERENCES org_chart_version(id), parent_id BIGINT NULL REFERENCES position(id), job_id BIGINT REFERENCES job(id), code NVARCHAR(20), title NVARCHAR(200), headcount INT);
CREATE TABLE decree (
  id BIGINT IDENTITY PRIMARY KEY,
  person_id BIGINT REFERENCES person(id),
  decree_type TINYINT,          -- 1 استخدام، 2 انتصاب، 3 ارتقا، 4 انتقال، 5 تغییر ضریب/گروه، 6 ترک خدمت
  position_id BIGINT NULL, job_id BIGINT NULL,
  grade_id INT NULL, salary DECIMAL(18,0) NULL,
  effective_date DATE NOT NULL,
  decree_no NVARCHAR(50), document_url NVARCHAR(500),
  approved_by BIGINT, created_at DATETIME2 DEFAULT SYSUTCDATETIME(),
  reversed_by BIGINT NULL
);
CREATE TABLE promotion_rule (id BIGINT IDENTITY PRIMARY KEY, from_job_id BIGINT, to_job_id BIGINT, track NVARCHAR(50), requirements NVARCHAR(MAX), valid_from DATE, valid_to DATE NULL);
CREATE TABLE promotion_request (id BIGINT IDENTITY PRIMARY KEY, person_id BIGINT, rule_id BIGINT, status NVARCHAR(20), submitted_at DATETIME2, decided_at DATETIME2);
CREATE TABLE workflow_task (id BIGINT IDENTITY PRIMARY KEY, request_id BIGINT, step NVARCHAR(50), assignee_role NVARCHAR(50), status NVARCHAR(20), comment NVARCHAR(500), acted_at DATETIME2);

CREATE VIEW vw_person_current_state AS
SELECT p.id, p.person_code, d.job_id, d.grade_id, d.salary,
       d.effective_date AS current_job_since,
       DATEDIFF(MONTH, d.effective_date, GETDATE()) AS months_in_job
FROM person p
OUTER APPLY (SELECT TOP 1 * FROM decree
             WHERE person_id = p.id AND decree_type IN (1,2,3,4,5)
               AND effective_date <= GETDATE()
             ORDER BY effective_date DESC, id DESC) d;
```

## ۷) حلقه بسته ارتقا

ارزیابی واجد شرایطی (Career Engine) ← ثبت درخواست (Workflow: سرپرست ← کمیته ← مدیر HR) ← تایید ← صدور پیش‌نویس «حکم ارتقا» + الصاق اسکن ← ثبت Decree جدید ← وضعیت/سابقه/گرید/حقوق به‌صورت خودکار از احکام استنتاج می‌شود.

- قوانین ارتقا هم valid_from/valid_to دارند.
- موتور ارزیابی باید Pure Function و با Snapshot Test (Fixture پرسنل + احکام ← eligible یا خیر) تست شود — حساسیت حقوقی.

## ۸) امنیت و نقش‌ها

- **RBAC** با نقش‌های: کارمند / سرپرست / کارشناس HR / کمیته شایستگی / مدیر سیستم
- احراز هویت سازمانی (LDAP/AD یا OIDC)
- Audit Log کامل
- جدول decree با سیاست Append-Only
- اسناد احکام (PDF اسکن) در Document Vault با کنترل دسترسی و hash
- رمزنگاری PII (کد ملی، حقوق) و ماسک بر اساس نقش

## ۹) پشته فناوری (دو گزینه)

| لایه | گزینه A (تیم .NET) | گزینه B (متن‌باز) |
| --- | --- | --- |
| بک‌اند | ASP.NET Core 8 Modular Monolith | Laravel / Django |
| بانک اطلاعاتی | SQL Server | PostgreSQL |
| زمان‌بندی / صف | Hangfire | Celery / Queue |
| کار با اکسل | ClosedXML / EPPlus | SheetJS / openpyxl |
| فرانت‌اند | React / Blazor RTL | React RTL |
| احراز هویت | LDAP/AD | Keycloak / OIDC |
| BI | Power BI | Metabase |
| استقرار | On-prem IIS / Docker | Docker |

## ۱۰) نقشه راه

| فاز | محتوا | مدت تقریبی |
| --- | --- | --- |
| ۰ | کشف داده / پروفایل اکسل‌ها | ۲–۳ هفته |
| ۱ | هسته DB + موتور import با staging/validation/diff/تایید | ۶–۸ هفته |
| ۲ | پرتال کارمند فقط‌خواندنی از داده import‌شده | ۴ هفته |
| ۳ | گردش‌کار ارتقا و صدور حکم | ۶ هفته |
| ۴ | ماژول آموزش و عملکرد | ۶ هفته |
| ۵ | تحلیل، داشبورد جانشین‌پروری | ۴ هفته |

> منطق فازبندی: فاز ۲ فقط‌خواندنی (read-only) است و ارزش را قبل از تغییر هر روال سازمانی نشان می‌دهد.

## ۱۱) ریسک‌ها

- **کیفیت داده اکسل** — فاز ۰ جدی گرفته شود؛ کد پرسنلی باید یکتا و پایدار باشد
- **مالکیت داده نامشخص** — Data Owner نامدار تعیین شود
- **خزش دامنه** — مرز پروژه روی «مسیر شغلی» قفل شود
- **قوانین ارتقای شفاهی** — قبل از کدنویسی، سند مصوب با HR تهیه شود
- **بایگانی اسکن احکام** — داکیومنت ولت از روز اول

</div>
