# 📊 توسعه داشبورد سفارشی Grafana

## مقدمه

برای داشتن نمای دقیق‌تر از رفتار اپ و کاربران، بهتر است متریک‌های سفارشی در JVM تعریف و در Grafana دیده و مانیتور شوند.

---

## 🚀 دمو متریک سفارشی Prometheus/Grafana

```java
@Autowired MeterRegistry registry;
@PostConstruct
public void registerCustomMetric() {
    registry.gauge("students.active.demo", studentService, s -> s.findAll().size());
}
```

#### مشاهده متریک در CLI:

```bash
curl http://localhost:8080/music-school/actuator/prometheus | grep students_active
```

## افزودن متریک جدید در جاوا با Micrometer

```java
@Autowired MeterRegistry registry;
public void trackActive() {
  registry.gauge("students.active", studentService::activeCount);
}
```

## پیکربندی datasource در Grafana

- URL: `http://musicschool-app:8080/music-school/actuator/prometheus`

## افزودن متریک به پنل داشبورد

- در پنل Grafana متریک `students_active` را جست‌وجو و visualization مناسب مانند Gauge یا Line اضافه کنید.

---
