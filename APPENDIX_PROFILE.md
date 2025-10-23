# 🔬 راهنمای پروفایلینگ و عیب‌یابی پیشرفته اپلیکیشن

## 🚀 دمو عملی پروفایلینگ JVM (Java Flight Recorder)

```bash
java -XX:StartFlightRecording=duration=30s,filename=recording.jfr -jar target/music-school-management-1.0.0.jar
jmc recording.jfr
```

- فایل خروجی را با JDK Mission Control یا JProfiler بررسی کنید.

## نکته‌های ویژه این پروژه

- پروفایل روی محیط staging قبل از انتشار نهایی انجام شود.
- مچینگ stacktraceهای سنگین با eventهای کلاس خاص (مثلاً StudentService) کمک به رفع مشکل performance می‌کند.

---
