# Splunk Enterprise Admin

[🌐 English version](README.md)

نوت بوك مذاكرة لشهادة **Splunk Enterprise Certified Administrator**: شرح مفصّل بالعربي مع المصطلحات التقنية بالإنجليزية زي ما بتظهر في الامتحان، ورسومات توضيحية، وأمثلة عملية، ولاب لكل فصل، وأسئلة تدريبية بإجابات مشروحة، وفخاخ الامتحان. النسخة الإنجليزية الكاملة في [`README.md`](README.md) ومجلد [`chapters/`](chapters/).

## إزاي تذاكر منها

- كل فصل ملف مستقل في مجلد [`chapters-ar/`](chapters-ar/)، مرتب بترتيب مواضيع الامتحان (exam blueprint).
- ابدأ بالشرح والرسمة، بعدين الأمثلة، وطبّق اللاب بإيدك على هوم لاب قبل ما تحل الأسئلة.
- الأسئلة إجاباتها مخفية في قسم قابل للطي — حل الأول، وبعدين افتح الإجابة واقرأ الشرح حتى لو إجابتك صح.
- الرسومات بصيغة [Mermaid](https://mermaid.js.org/) وبتظهر مرسومة على GitHub على طول من غير ملفات صور.
- أتقل 3 مواضيع في الامتحان (10% لكل واحد): **Indexes** و**Distributed Search** و**Forwarder Management** — اديهم وقت زيادة.

## الفصول

| # | الفصل | Chapter | وزن الامتحان |
| --- | --- | --- | --- |
| 1 | [أساسيات إدارة Splunk والمكونات](chapters-ar/01-admin-basics.md) | Splunk Admin Basics | 5% |
| 2 | [إدارة التراخيص وحجم البيانات](chapters-ar/02-license-management.md) | License Management | 5% |
| 3 | [ملفات الإعدادات والأسبقية (Precedence)](chapters-ar/03-configuration-files.md) | Splunk Configuration Files | 5% |
| 4 | [الـ Indexes والـ Buckets والـ Retention](chapters-ar/04-indexes.md) | Splunk Indexes | 10% |
| 5 | [المستخدمين والـ Roles والصلاحيات](chapters-ar/05-user-management.md) | Splunk User Management | 5% |
| 6 | [المصادقة: LDAP وSAML وMFA](chapters-ar/06-authentication-management.md) | Splunk Authentication Management | 5% |
| 7 | [إدخال البيانات وأنواع الـ Forwarders](chapters-ar/07-getting-data-in.md) | Getting Data In | 5% |
| 8 | [البحث الموزع وSearch Head Clustering](chapters-ar/08-distributed-search.md) | Distributed Search | 10% |
| 9 | [مراحل معالجة البيانات الثلاثة](chapters-ar/09-getting-data-in-staging.md) | Getting Data In – Staging | 5% |
| 10 | [إعداد الـ Forwarders والـ outputs.conf](chapters-ar/10-configuring-forwarders.md) | Configuring Forwarders | 5% |
| 11 | [إدارة الـ Forwarders بالـ Deployment Server](chapters-ar/11-forwarder-management.md) | Forwarder Management | 10% |
| 12 | [مراقبة الملفات والمجلدات](chapters-ar/12-monitor-inputs.md) | Monitor Inputs | 5% |
| 13 | [مدخلات الشبكة والسكربتات](chapters-ar/13-network-scripted-inputs.md) | Network and Scripted Inputs | 5% |
| 14 | [المدخلات بدون Agent: WMI وHEC](chapters-ar/14-agentless-inputs.md) | Agentless Inputs | 5% |
| 15 | [ضبط أداء المدخلات والـ Queues](chapters-ar/15-fine-tuning-inputs.md) | Fine Tuning Inputs | 5% |
| 16 | [مرحلة الـ Parsing: تقطيع الأحداث والوقت](chapters-ar/16-parsing-phase.md) | Parsing Phase and Data | 5% |
| 17 | [تعديل البيانات الخام: Masking وFiltering وRouting](chapters-ar/17-manipulating-raw-data.md) | Manipulating Raw Data | 5% |

## ملحوظات

- الشرح والأمثلة والأسئلة مكتوبة خصيصًا للنوت بوك دي، ومبنية على مفاهيم التوثيق الرسمي لـ Splunk، والمصادر الرسمية مربوطة تحت كل فصل.
- شهادة **Splunk Core Certified Power User** متطلب سابق قبل حجز امتحان الـ Administrator.
