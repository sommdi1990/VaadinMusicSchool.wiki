# 🎨 توسعه افزونه اختصاصی Vaadin

## 🚀 دمو Notification و Grid کاستوم در Vaadin

```java
Notification.show("این یک پیام آزمایشی برای Vaadin است!");
RefreshableGrid grid = new RefreshableGrid();
grid.reloadData(studentService.findAll());
```

## مقدمه

Vaadin امکان توسعه کامپوننت سفارشی، notification تعاملی و گسترش componentهای پایه را با Java فراهم می‌کند.

---

## مثال Notification اختصاصی

```java
Notification.show("کلاس جدید به شما اختصاص یافت.");
```

## توسعه Grid قابل ریفرش

```java
public class RefreshableGrid extends Grid<Student> {
  public void reloadData(List<Student> newData) {
    this.setItems(newData);
  }
}
// استفاده در صفحه
RefreshableGrid grid = new RefreshableGrid();
// بروزرسانی:
grid.reloadData(studentService.findAll());
```

## مدیریت تعامل رویداد

- مثال: بعد از رویداد ثبت‌نام جدید، جدول دانش‌آموزان به‌روزرسانی شود.

---
