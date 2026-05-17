# دليل تنظيف الصور قبل النشر

## 1. الهدف

يوضح هذا الدليل كيفية تجهيز screenshots آمنة لمشروع GitHub بدون كشف تفاصيل تشغيلية أو أمنية من البيئة الفعلية.

## 2. الصور المطلوبة للمشروع

| الصورة | الغرض |
|---|---|
| `fortigate-syslog-settings.png` | إثبات إعداد Syslog على FortiGate |
| `wazuh-syslog-listener.png` | إثبات أن Wazuh يستمع على UDP/514 |
| `wazuh-fortigate-events.png` | إثبات وصول أحداث FortiGate إلى Wazuh |
| `fortigate-dashboard-overview.png` | عرض Dashboard النهائي |

## 3. معلومات يجب إخفاؤها

قبل رفع أي صورة، يجب إخفاء:

- عناوين IP الحقيقية.
- أسماء الأجهزة والـ hostnames.
- أسماء المستخدمين.
- Serial numbers.
- أسماء المؤسسة أو الشعارات غير المعتمدة للنشر.
- أي domains أو URLs داخلية.
- أي alerts تحتوي على payloads أو بيانات تشغيلية حساسة.
- أي بيانات مرضى أو موظفين.

## 4. طريقة التسمية

توضع الصور داخل:

```text
assets/screenshots/
```

ويتم استخدام أسماء واضحة:

```text
assets/screenshots/fortigate-syslog-settings.png
assets/screenshots/wazuh-syslog-listener.png
assets/screenshots/wazuh-fortigate-events.png
assets/screenshots/fortigate-dashboard-overview.png
```

## 5. قاعدة النشر

إذا لم تكن الصورة نظيفة بالكامل، لا يتم نشرها. يمكن استخدام صورة مقصوصة أو مموهة بدلاً من الصورة الكاملة.

