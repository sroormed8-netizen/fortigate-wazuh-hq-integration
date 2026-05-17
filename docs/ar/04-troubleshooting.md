# استكشاف الأخطاء

## 1. Wazuh لا يستمع على UDP/514

التحقق:

```bash
sudo ss -ulnp | grep 514
```

إذا لم تظهر خدمة `wazuh-remoted`، يتم التحقق من وجود `<remote>` داخل:

```bash
sudo nano /var/ossec/etc/ossec.conf
```

ثم:

```bash
sudo systemctl restart wazuh-manager
```

## 2. الحزم لا تصل إلى Wazuh

التحقق:

```bash
sudo tcpdump -i any port 514 -nn -c 50
```

إذا لم تظهر حزم، تتم مراجعة:

- إعداد FortiGate Syslog.
- سياسة الجدار الناري التي تسمح بالوصول إلى `<WAZUH_SERVER_IP>:514`.
- المسار الشبكي بين FortiGate و Wazuh.

## 3. `archives.log` غير موجود

يتم تفعيل:

```xml
<logall>yes</logall>
<logall_json>yes</logall_json>
```

ثم:

```bash
sudo systemctl restart wazuh-manager
sudo ls -la /var/ossec/logs/archives/
```

## 4. خطأ `set threat enable`

بعض إصدارات FortiOS لا تدعم هذا الأمر كـ parameter مستقل. في FortiOS 7.6 يتم استخدام:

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

## 5. `show log syslogd filter` لا يعرض كل القيم

FortiOS قد يعرض فقط القيم التي تختلف عن الإعدادات الافتراضية. إذا تم قبول الأوامر بدون خطأ، فهذا لا يعني بالضرورة أن الإعداد لم يحفظ.

## 6. Dashboard يظهر فارغاً

يتم التحقق من:

- اختيار الفترة الزمنية المناسبة في أعلى Dashboard.
- وجود Index Pattern باسم `wazuh-alerts-*`.
- استخدام فلتر صحيح مثل `data.devname: <FORTIGATE_HOSTNAME>`.
- وصول الأحداث إلى `archives.log`.


