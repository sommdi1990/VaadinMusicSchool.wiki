# 🟦🟩 دیپلوی Blue/Green و مانیتورینگ Production

## مقدمه

در محیط‌های بحرانی، Blue/Green Deployment یک تکنیک برای به‌روز‌رسانی بدون Downtime و بازگشت سریع نسخه قبلی است.

---

## اجرای Blue/Green در این پروژه

۱. راه‌اندازی دو محیط مجزا blue و green
۲. تست health مسیر جدید:

```bash
curl http://blue.musicschool.local/music-school/actuator/health
```

۳. سوییچ ترافیک توسط load balancer یا k8s ingress

## 🚀 دمو health check و rollback Blue/Green

```bash
curl http://blue.musicschool.local/music-school/actuator/health
kubectl rollout undo deployment musicschool-app
```

## مانیتورینگ و بازگشت سریع

- با سلامت سرویس جدید، DNS یا ingress به green تغییر یابد.
- revert فوری با یک دستور:

```bash
kubectl rollout undo deployment musicschool-app
```

---
