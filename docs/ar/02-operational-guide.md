# الدليل التشغيلي

## 1. مسار البيانات

```text
FortiGate HQ
  -> UDP Syslog/514
  -> Wazuh Server <WAZUH_SERVER_IP>
  -> wazuh-remoted
  -> wazuh-analysisd
  -> OpenSearch index wazuh-alerts-*
  -> Wazuh Dashboard
```

## 2. أوامر التحقق اليومية

حالة Wazuh Manager:

```bash
sudo systemctl status wazuh-manager
```

التحقق من منفذ Syslog:

```bash
sudo ss -ulnp | grep 514
```

مراقبة وصول الحزم:

```bash
sudo tcpdump -i any port 514 -nn -c 20
```

مراجعة السجلات:

```bash
sudo tail -n 50 /var/ossec/logs/archives/archives.log
```

## 3. ملاحظة حول `tail -f`

الأمر التالي يستخدم للمراقبة اليدوية فقط:

```bash
sudo tail -f /var/ossec/logs/archives/archives.log
```

لا يجب تركه يعمل حتى يستمر Dashboard في عرض البيانات. عملية الاستقبال والتحليل تعمل في الخلفية طالما أن خدمة `wazuh-manager` تعمل.

## 4. الحقول المهمة في Wazuh

| الحقل | الاستخدام |
|---|---|
| `data.devname` | اسم FortiGate |
| `data.srcip` | عنوان المصدر |
| `data.dstip` | عنوان الوجهة |
| `data.dstport` | منفذ الوجهة |
| `data.action` | الإجراء مثل pass أو block |
| `data.app` | التطبيق |
| `data.apprisk` | مستوى خطورة التطبيق |
| `data.srccountry` | دولة المصدر |
| `data.dstcountry` | دولة الوجهة |

## 5. تفسير الدول

الحقل `data.dstcountry` يمثل الدولة التي يتصل بها المستخدمون أو الأنظمة، وليس موقع الجدار الناري.

ظهور دول مثل France أو United States أو Germany قد يكون طبيعياً عند استخدام خدمات Cloud أو SaaS. يجب مراجعة الدول غير المتوقعة بعد جمع بيانات كافية.


