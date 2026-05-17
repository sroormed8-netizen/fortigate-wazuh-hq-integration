# إعداد Dashboard والتقارير

## 1. إنشاء Index Pattern

من Wazuh Dashboard:

```text
Dashboard Management -> Index Patterns -> Create index pattern
```

القيمة:

```text
wazuh-alerts-*
```

حقل الوقت:

```text
@timestamp
```

## 2. استيراد Dashboard

يتم استيراد الملف:

```text
dashboards/fortigate_dashboard.ndjson
```

من:

```text
Dashboard Management -> Saved Objects -> Import
```

عند ظهور تعارض:

```text
Automatically overwrite conflicts
```

## 3. Visualizations المقترحة

| الاسم | النوع | الهدف |
|---|---|---|
| FGT - Events Over Time | Line | حجم الأحداث عبر الوقت |
| FGT - Traffic by Action | Pie | توزيع pass/block/drop |
| FGT - Top Source IPs | Data Table | أكثر المصادر نشاطاً |
| FGT - Top Destination Ports | Bar | أكثر المنافذ استهدافاً |
| FGT - Top Applications | Data Table | أكثر التطبيقات ظهوراً |
| FGT - Traffic by Destination Country | Data Table | الدول الوجهة |
| FGT - Source Countries (Inbound) | Data Table | دول المصدر |

## 4. الفلتر العام

يوصى بإضافة فلتر عام على Dashboard:

```text
data.devname: <FORTIGATE_HOSTNAME>
```

## 5. التقارير

يمكن استخدام Reporting داخل Wazuh Dashboard لتصدير تقرير دوري من Dashboard بصيغة PDF أو CSV حسب الحاجة التشغيلية.

الحد الأدنى المقترح للتقرير الشهري:

- إجمالي أحداث FortiGate.
- أعلى مصادر داخلية نشاطاً.
- أعلى منافذ وجهة.
- أعلى تطبيقات حسب `data.app`.
- الدول الوجهة الأكثر ظهوراً.
- الأحداث المحجوبة أو عالية الخطورة.

## 6. الصور التوضيحية

يفضل إضافة screenshots للمشروع بعد تنظيفها من أي معلومات حساسة. المسار المقترح:

```text
assets/screenshots/
```

الصور المقترحة:

| الملف | الغرض |
|---|---|
| `fortigate-syslog-settings.png` | شاشة إعداد Syslog في FortiGate |
| `wazuh-syslog-listener.png` | التحقق من أن Wazuh يستمع على UDP/514 |
| `wazuh-fortigate-events.png` | ظهور أحداث FortiGate داخل Wazuh |
| `fortigate-dashboard-overview.png` | لوحة FortiGate النهائية |

قبل النشر يجب إخفاء العناوين، أسماء الأجهزة، أسماء المستخدمين، Serial Numbers، وأي بيانات حساسة.


