# 📦 صف و پیام‌رسانی (Messaging & Queue)

## 🚀 دمو عملی ارسال و دریافت پیام با RabbitMQ

```java
// ارسال پیام تست (RabbitMQ)
@Autowired private RabbitTemplate rabbitTemplate;
public void sendTestMessage(Long studentId) {
    rabbitTemplate.convertAndSend("registerQueue", studentId);
}
@RabbitListener(queues = "registerQueue")
public void onReceive(Long id) {
    System.out.println("پیام دریافتی با آیدی: " + id);
}
```

#### CLI تست:

```bash
curl -X POST http://localhost:8080/music-school/api/test-messaging
```

## مقدمه

در پروژه‌های مدرن، پیام‌رسانی غیرهمزمان (asynchronous messaging) و صف (queue) نقش کلیدی در توزیع بار، resiliency و
decouple کردن سرویس‌ها دارد. RabbitMQ یا Kafka معمول‌ترین ابزارهای صنعت برای این کار هستند.

---

## معماری و کاربرد پروژه

در Music School می‌توان برای پیام‌رسانی خودکار رویدادها (مثلاً ثبت‌نام دانش‌آموز یا پرداخت) از RabbitMQ استفاده کرد تا
عملیات غیرهمزمان انجام گیرد.

### مثال کد جاوا با RabbitMQ

```java
rabbitTemplate.convertAndSend("eventQueue", eventObject);
@RabbitListener(queues = "eventQueue")
public void handleEvent(Event event) { /* ... */ }
```

### مثال docker-compose configuration

```yaml
rabbitmq:
  image: rabbitmq:3-management
  ports:
    - "5672:5672"
    - "15672:15672"
```

### تست ارسال/دریافت پیام

۱. ورود به RabbitMQ مدیریت: http://localhost:15672 (guest/guest)
۲. ارسال پیام تستی از جستجوگر یا curl

---
