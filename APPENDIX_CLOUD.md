# ☁️ استقرار ابری و کلاسترینگ (Cloud Native & Kubernetes)

## 🚀 دمو استقرار ابری (Helm/Kubernetes)

```bash
helm upgrade --install musicschool ./charts/musicschool
kubectl get pods -l app=musicschool
```

## مقدمه

استقرار اپلیکیشن‌های enterprise در محیط ابری، تضمین مقیاس‌پذیری و پایداری بیشتر را به ارمغان می‌آورد. بهترین راه،
استفاده از container orchestration است.

---

## مثال اجرای Helm chart

```bash
helm install musicschool ./charts/musicschool
```

## جمع‌آوری لاگ (Logging Aggregation)

- پیشنهاد برای ارسال لاگ اپ به ELK Stack یا سرویس cloud logging

## نکته‌های ویژه پروژه

- پیکربندی configMap/secrets در kubernetes (برای پسوردها و env)
- healthcheck و autoscaling با HPA yaml

---
