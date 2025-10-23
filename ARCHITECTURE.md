---
![Music School Logo](https://your-domain.com/logo.png)
# Music School Management System Documentation
---

🎵 Built with ❤️ by the Music School Team | Powered by Java 21, Spring Boot, Vaadin, Docker, CockroachDB
آخرین به‌روزرسانی: مهر ۱۴۰۴
---

## تحلیل عمیق ابزارها و معماری

### 🟢 Redis: کشینگ، سشن و ارتباط با داده‌های فرار

**کاربرد در این پروژه:**

- کاهش بار دیتابیس با کش موقت داده‌های پرتکرار مثل لیست دانش‌آموزان و نتایج جستجو.
- سشن استور مرکزی برای مدیریت session کاربران در محیط‌های scale (وقتی چند اپلیکیشن بالا باشد).
- راه‌اندازی کامل اتوماتیک در Docker و تست با مقادیر پیش‌فرض (localhost یا redis) با رمز عبور دلخواه.

**پیکربندی واقعی:**
تیکه مرتبط در application-docker.yml:

```yaml
spring:
  data:
    redis:
      host: redis
      port: 6379
      password: ${REDIS_PASSWORD:}
      timeout: 2000ms
```

**مثال عملی:**
کد زیر نمونه استفاده از RedisTemplate در یک Service برای کش لیست دانش‌آموزان است:

```java
@Autowired RedisTemplate<String, List<Student>> redisTemplate;
public List<Student> getCachedStudents() {
  List<Student> students = redisTemplate.opsForValue().get("students:list");
  if (students != null) return students;
  students = studentRepository.findAll();
  redisTemplate.opsForValue().set("students:list", students, 10, TimeUnit.MINUTES);
  return students;
}
```

---

### 🟡 Flyway: مدیریت و مهاجرت دیتابیس

**کاربرد در پروژه:**

- تضمین نسخه‌بندی و صحت اسکیمای CockroachDB روی همه محیط‌ها
- مستقل از اپلیکیشن، به عنوان یک سرویس dockerized اجرایی

**ساختار اسکریپت:**
تمامی migrationها مثل ایجاد جدول و اصلاحات در `src/main/resources/db/migration/` قرار دارند:

```sh
# اجرای دستی مهاجرت Flyway (اگر نیاز به Script جدا باشد)
docker-compose run vaadin_flyway_1
```

**مثال فایل مهاجرت:**

```sql
CREATE TABLE IF NOT EXISTS students (
  id SERIAL PRIMARY KEY,
  first_name VARCHAR(50) NOT NULL,
  last_name VARCHAR(50) NOT NULL,
  email VARCHAR(100),
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);
```

---

### 🔵 Security: امنیت چند‌لایه و سشن

**کاربرد در پروژه:**

- Spring Security برای بررسی احراز هویت و کنترل نقش (در حالت dev ممکن است موقت غیرفعال باشد، اما در prod و تمامی
  محیط‌های اصلی فعال است)
- ادغام با لایه UI Vaadin (Route-based restriction)
- جلوگیری از حملات CSRF و XSS

**پیکربندی:**
PublicSecurityConfig و VaadinSecurityConfig، هر دو بخش‌هایی از نحوه اعمال دسترسی را نشان می‌دهند. مثال:

```java
@Configuration
@EnableWebSecurity
public class PublicSecurityConfig {
 @Bean
 public SecurityFilterChain publicFilterChain(HttpSecurity http) throws Exception {
   http
    .authorizeHttpRequests(authz -> authz.anyRequest().permitAll())
    .csrf(csrf -> csrf.disable()); // فقط برای صفحه عمومی
   return http.build();
 }
}
```

**مثال عملی:**

```java
// برای محدود کردن دسترسی ویو فقط برای admin
@Route("/admin")
@Secured("ROLE_ADMIN")
public class AdminDashboard extends VerticalLayout { ... }
```

---

### 🟠 Mock Email Server: ماک ایمیل هوشمند

**کاربرد:**

- جایگزین سرور ایمیل واقعی در توسعه و تست.
- مشاهده، پاک‌کردن و مدیریت آسان ایمیل‌ها.

**مثال عملی:** ارسال ایمیل تستی از سرویس جاوا

```java
@Autowired JavaMailSender mailSender;
public void sendTestMail() {
  SimpleMailMessage msg = new SimpleMailMessage();
  msg.setTo("test@user.com");
  msg.setSubject("تست ایمیل");
  msg.setText("پیام تستی...");
  mailSender.send(msg);
  // خروجی این ایمیل در محیط mock-email-server نمایش داده می‌شود.
}
```

**برنامه کاربردی:**
در محیط docker (یا تست)، برنامه شما ایمیل را نمی‌فرستد بلکه خروجی به صورت زنده (پورت 3000) دیده می‌شود.
---

### 🟣 معماری روتینگ و لایه‌بندی View

- Vaadin Route/Navigation برای تعامل کامپوننت محور با secure routeها و history management استفاده می‌شود.
- Service‌های هر لایه (مثلاً StudentService) چندین Repository (JPA یا Redis) را مصرف می‌کند و خروجی به UI تزریق می‌شود.

**مثال عملی:**

```java
// صفحه داشبورد فقط برای استادان فعال (Active Instructor)
@Route("/instructor-dashboard")
@Secured("ROLE_INSTRUCTOR")
public class InstructorDashboard extends VerticalLayout {}
```

---
