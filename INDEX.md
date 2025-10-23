---
![Music School Logo](https://your-domain.com/logo.png)
# Music School Management System Documentation
---

این نسخه مستندات با جدیدترین معماری شامل Redis (کش و سشن)، مهاجرت بانک با Flyway، ایمیل ماک، امنیت لایه‌بندی‌شده، و
مانیتورینگ حرفه‌ای تطبیق یافته و کاملاً به‌روزرسانی شده است.

---
🎵 Built with ❤️ by the Music School Team | Powered by Java 21, Spring Boot, Vaadin, Docker, CockroachDB
آخرین به‌روزرسانی: مهر ۱۴۰۴
---

## مثال‌های پیشرفته تست/DevOps

```bash
# کنترل cache و پاکسازی پس از تغییر جداول
redis-cli -h redis -p 6379 flushall
# کنترل صحت مهاجرت دیتابیس
curl http://localhost:8080/music-school/actuator/health
# پاک‌سازی ایمیل‌های تستی
curl -X DELETE http://mock-email-server:3000/api/emails
# ورود به Grafana و Prometheus
# http://localhost:3000 (Grafana)
# http://localhost:9090 (Prometheus)
```

---

## 📕 مباحث تکمیلی و پیشرفته (Advanced Appendix)

### 1. صف و پیام‌رسانی (RabbitMQ)

- ارسال پیام غیرهمزمان هنگام ثبت‌نام یا خرید:

```java
rabbitTemplate.convertAndSend("registerQueue", studentId);
// مصرف پیام
@RabbitListener(queues = "registerQueue")
public void handleRegistration(Long studentId) { /*...*/ }
```

### 2. پشتیبان‌گیری دیتابیس (CockroachDB)

- تهیه نسخه پشتیبان:

```bash
docker exec musicschool-db cockroach dump musicschool > backup-$(date +%F).sql
```

- بازگردانی بکاپ:

```bash
cat backup-YYYY-MM-DD.sql | docker exec -i musicschool-db cockroach sql --database=musicschool
```

### 3. امنیت پیشرفته با JWT / OAuth2

- مناسب برای API موبایل (بدون session):

```java
String token = jwtProvider.createToken(username, roles);
// بررسی توکن: JwtAuthenticationFilter در Spring Security
```

### 4. داشبورد اختصاصی Grafana

- ساخت متریک اختصاصی:

```java
meterRegistry.gauge("students.active", studentService::activeCount);
```

- افزودن در Dashboard: متریک `students_active`

### 5. افزونه اختصاصی Vaadin

- Notification سفارشی:

```java
Notification.show("کلاس جدید به شما اختصاص یافت.");
```

- Grid با قابلیت ریفرش:

```java
public class RefreshableGrid extends Grid<Student> { /* ... */ }
```

### 6. راهکار Cloud Native / کلاسترینگ

- استقرار روی Kubernetes با helm chart:

```bash
helm install musicschool ./charts/musicschool
```

### 7. دیپلوی Blue/Green

- استقرار دو نسخه، تست health روی مسیر جدید و سوییچ ترافیک.

### 8. پروفایلینگ و عیب‌یابی JVM

- نمونه:

```bash
java -XX:StartFlightRecording=duration=60s,filename=recording.jfr -jar target/music-school-management-1.0.0.jar
```

---

## 📚 فهرست پیوست‌های تخصصی (Appendix Directory)

- [صف و پیام‌رسانی RabbitMQ/Kafka](APPENDIX_MESSAGING.md)
- [بکاپ و بازیابی دیتابیس CockroachDB](APPENDIX_BACKUP.md)
- [امنیت API و JWT/OAuth2](APPENDIX_SECURITY.md)
- [داشبورد سفارشی Grafana](APPENDIX_GRAFANA.md)
- [افزونه و توسعه Vaadin](APPENDIX_VAADIN.md)
- [استقرار ابری و Kubernetes](APPENDIX_CLOUD.md)
- [Blue/Green Deployment و healthcheck](APPENDIX_DEPLOY.md)
- [راهنمای پروفایلینگ اپلیکیشن Java](APPENDIX_PROFILE.md)
