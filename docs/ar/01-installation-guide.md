# دليل تنفيذ ربط FortiGate مع Wazuh

## 1. الهدف

يوضح هذا الدليل خطوات ربط جدار FortiGate في المقر الرئيسي مع منصة Wazuh SIEM لاستقبال وتحليل سجلات الجدار الناري عبر Syslog.

يركز هذا الإصدار على جدار ناري واحد فقط في المقر الرئيسي ضمن نفس البنية التحتية. لا يشمل هذا الدليل ربط جدران نارية في مواقع أخرى.

## 2. البنية المعتمدة

| العنصر | القيمة |
|---|---|
| Wazuh Server | `192.168.88.70` |
| Wazuh Network Gateway | `192.168.88.1` |
| FortiGate Network Gateway | `172.16.16.254` |
| البروتوكول | UDP Syslog |
| المنفذ | `514` |
| Facility | `local7` |
| FortiGate Hostname | `ALFA_EDGE_FW` |

## 3. المتطلبات

- صلاحية إدارية على Wazuh Server.
- صلاحية إدارية على FortiGate.
- التأكد من أن FortiGate يستطيع الوصول إلى `192.168.88.70` على UDP/514.
- التأكد من أن سياسات الجدار الناري تسمح بإرسال Syslog إلى Wazuh.

## 4. إعداد Wazuh Server

يتم فتح ملف إعداد Wazuh:

```bash
sudo nano /var/ossec/etc/ossec.conf
```

تتم إضافة الكتلة التالية داخل `<ossec_config>`:

```xml
<remote>
  <connection>syslog</connection>
  <port>514</port>
  <protocol>udp</protocol>
  <allowed-ips>192.168.88.1/32</allowed-ips>
</remote>
```

> ملاحظة: `allowed-ips` هنا يستخدم عنوان الواجهة التي تظهر منها رسائل FortiGate عند وصولها إلى Wazuh. في البيئة الحالية ظهرت الحزم من `192.168.88.1`.

> توضيح: `192.168.88.1` هو Gateway الخاص بشبكة Wazuh Server، بينما `172.16.16.254` هو FortiGate Gateway المسؤول عن الـ routing داخل الشبكة.

## 5. تفعيل Archive Logging

داخل نفس الملف، يتم ضبط القيم التالية:

```xml
<logall>yes</logall>
<logall_json>yes</logall_json>
```

ثم يعاد تشغيل Wazuh:

```bash
sudo systemctl restart wazuh-manager
```

يتم التحقق من أن Wazuh يستمع على UDP/514:

```bash
sudo ss -ulnp | grep 514
```

النتيجة المتوقعة:

```text
udp  UNCONN  0  0  0.0.0.0:514  0.0.0.0:*  users:(("wazuh-remoted",pid=XXXXX))
```

## 6. إعداد FortiGate

يتم تنفيذ الإعداد التالي من CLI:

```text
config log syslogd setting
    set status enable
    set server "192.168.88.70"
    set port 514
    set mode udp
    set facility local7
    set format default
end
```

إعداد فلتر Syslog المتوافق مع FortiOS 7.6:

```text
config log syslogd filter
    set severity information
    set forward-traffic enable
    set local-traffic enable
    set anomaly enable
    set multicast-traffic disable
    set voip disable
    set sniffer-traffic disable
    set ztna-traffic enable
end
```

يتم ضبط hostname لتسهيل التمييز داخل Wazuh:

```text
config system global
    set hostname ALFA_EDGE_FW
end
```

## 7. تفعيل تسجيل السياسات

يتم التحقق من سياسات FortiGate:

```text
show firewall policy | grep logtraffic
```

يجب أن تظهر السياسات المهمة بالقيمة:

```text
set logtraffic all
```

إذا احتاجت سياسة محددة إلى تعديل:

```text
config firewall policy
    edit <policy_id>
    set logtraffic all
    set logtraffic-start enable
    next
end
```

## 8. التحقق من الاتصال

من Wazuh Server:

```bash
sudo tcpdump -i any port 514 -nn -c 50
```

النتيجة المتوقعة هي ظهور حزم Syslog قادمة إلى `192.168.88.70:514`.

للتحقق من السجلات:

```bash
sudo tail -f /var/ossec/logs/archives/archives.log
```

يجب ظهور أحداث تحتوي على:

```text
devname="ALFA_EDGE_FW"
type=traffic
```
