---
![Music School Logo](https://your-domain.com/logo.png)
# Music School Management System Documentation
---

### 🟢 مروری بر نقش سرویس‌های کلیدی در Docker

- **ردیس (Redis):** نقش cache و session store دارد. تضمین سرعت بالا در ذخیره موقت داده‌ها و احراز هویت کاربران.
- **Flyway:** انجام مهاجرت دیتابیس، اجرای اتوماتیک تمامی اسکریپت‌ها و جلوگیری از عدم سازگاری اسکیما.
- **ماک ایمیل سرور:** برای محیط تست و توسعه تمام ایمیل‌های ارسالی را جمع‌آوری و از طریق صفحه وب مدیریتی نمایش می‌دهد،
  بدون ارسال واقعی به گیرنده.

### 📦 نکته فنی

- تنظیم همه سرویس‌های بالا در docker-compose و application-docker.yml انجام شده و می‌توان با تغییر متغیرهای محیطی،
  رفتارشان را کنترل کرد.

# Docker Setup and Database Migration Guide

This document describes the complete process of setting up the Music School Management System on Docker with CockroachDB
and Flyway migrations.

## Overview

The project uses Docker Compose to orchestrate the following services:

- **musicschool-app**: Spring Boot application with Vaadin frontend
- **musicschool-db**: CockroachDB database
- **vaadin_flyway_1**: Flyway for database migrations
- **musicschool-prometheus**: Monitoring
- **musicschool-grafana**: Monitoring dashboard

## Prerequisites

- Docker and Docker Compose installed
- Java 21 (for local development)
- Maven (for local development)

## Database Migration Process

### 1. Initial Database Schema Creation

Created comprehensive migration script `V1__init.sql` with all necessary tables:

```sql
-- Create tenant table
CREATE TABLE IF NOT EXISTS tenant (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    domain VARCHAR(100) UNIQUE,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- Create users table
CREATE TABLE IF NOT EXISTS users (
    id SERIAL PRIMARY KEY,
    username VARCHAR(50) UNIQUE NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    first_name VARCHAR(50),
    last_name VARCHAR(50),
    role VARCHAR(20) DEFAULT 'USER',
    is_active BOOLEAN DEFAULT true,
    tenant_id INTEGER REFERENCES tenant(id),
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- Create students table
CREATE TABLE IF NOT EXISTS students (
    id SERIAL PRIMARY KEY,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    email VARCHAR(100),
    phone VARCHAR(20),
    date_of_birth DATE,
    address TEXT,
    emergency_contact VARCHAR(100),
    emergency_phone VARCHAR(20),
    tenant_id INTEGER REFERENCES tenant(id),
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- Create instructors table
CREATE TABLE IF NOT EXISTS instructors (
    id SERIAL PRIMARY KEY,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    email VARCHAR(100),
    phone VARCHAR(20),
    specialization VARCHAR(100),
    hourly_rate DECIMAL(10,2),
    tenant_id INTEGER REFERENCES tenant(id),
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- Create courses table
CREATE TABLE IF NOT EXISTS courses (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    description TEXT,
    duration_minutes INTEGER,
    price DECIMAL(10,2),
    tenant_id INTEGER REFERENCES tenant(id),
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- Create enrollments table
CREATE TABLE IF NOT EXISTS enrollments (
    id SERIAL PRIMARY KEY,
    student_id INTEGER REFERENCES students(id),
    course_id INTEGER REFERENCES courses(id),
    enrollment_date DATE DEFAULT CURRENT_DATE,
    status VARCHAR(20) DEFAULT 'ACTIVE',
    tenant_id INTEGER REFERENCES tenant(id),
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- Create payments table
CREATE TABLE IF NOT EXISTS payments (
    id SERIAL PRIMARY KEY,
    student_id INTEGER REFERENCES students(id),
    amount DECIMAL(10,2) NOT NULL,
    payment_date DATE DEFAULT CURRENT_DATE,
    payment_method VARCHAR(20),
    status VARCHAR(20) DEFAULT 'PENDING',
    tenant_id INTEGER REFERENCES tenant(id),
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- Create schedules table
CREATE TABLE IF NOT EXISTS schedules (
    id SERIAL PRIMARY KEY,
    student_id INTEGER REFERENCES students(id),
    instructor_id INTEGER REFERENCES instructors(id),
    course_id INTEGER REFERENCES courses(id),
    start_time TIMESTAMP NOT NULL,
    end_time TIMESTAMP NOT NULL,
    room VARCHAR(50),
    status VARCHAR(20) DEFAULT 'SCHEDULED',
    tenant_id INTEGER REFERENCES tenant(id),
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- Create audit_logs table
CREATE TABLE IF NOT EXISTS audit_logs (
    id SERIAL PRIMARY KEY,
    entity_type VARCHAR(50) NOT NULL,
    entity_id INTEGER NOT NULL,
    action VARCHAR(20) NOT NULL,
    old_values TEXT,
    new_values TEXT,
    user_id INTEGER REFERENCES users(id),
    tenant_id INTEGER REFERENCES tenant(id),
    created_at TIMESTAMP DEFAULT NOW()
);

-- Create reports table
CREATE TABLE IF NOT EXISTS reports (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    description TEXT,
    type VARCHAR(20) NOT NULL,
    parameters TEXT,
    generated_at TIMESTAMP,
    file_path VARCHAR(500),
    file_size BIGINT,
    status VARCHAR(20) DEFAULT 'PENDING',
    created_by VARCHAR(255),
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

-- Create schedule_conflicts table
CREATE TABLE IF NOT EXISTS schedule_conflicts (
    id SERIAL PRIMARY KEY,
    schedule_id INTEGER REFERENCES schedules(id),
    conflict_type VARCHAR(20) NOT NULL,
    conflict_details TEXT,
    resolved BOOLEAN DEFAULT false,
    tenant_id INTEGER REFERENCES tenant(id),
    created_at TIMESTAMP DEFAULT NOW()
);
```

### 2. Entity Mapping Corrections

Fixed entity mappings to match database schema:

- **Tenant.java**: Changed `@Table(name = "tenants")` to `@Table(name = "tenant")`
- **Instructor.java**: Added missing `tenant` property and relationship
- **ScheduleRepository.java**: Fixed query methods with `@Query` annotations

### 3. Spring Security Compatibility Issues

Encountered compatibility issues between Vaadin and Spring Security:

**Problem**:
`java.lang.NoClassDefFoundError: org/springframework/security/web/servlet/util/matcher/PathPatternRequestMatcher`

**Solution**: Temporarily disabled Spring Security by:

1. Commenting out `spring-boot-starter-security` dependency in `pom.xml`
2. Removing Spring Security configuration from `application-docker.yml`
3. Commenting out security-related annotations in configuration classes
4. Excluding `SpringSecurityAutoConfiguration` in main application class

## Docker Configuration

### docker-compose.yml

Key configurations:

- **CockroachDB**: Port 26257 (database), Port 8081 (admin UI)
- **Application**: Port 8080
- **Flyway**: Runs migrations before application starts
- **Networks**: All services connected via `musicschool-network`

### application-docker.yml

```yaml
spring:
  datasource:
    url: jdbc:postgresql://cockroachdb:26257/musicschool?sslmode=disable
    username: ${DB_USERNAME:root}
    password: ${DB_PASSWORD:}
    driver-class-name: org.postgresql.Driver
    
  jpa:
    hibernate:
      ddl-auto: update
    show-sql: false
    properties:
      hibernate:
        dialect: org.hibernate.dialect.PostgreSQLDialect
        format_sql: true
        jdbc:
          time_zone: UTC
    open-in-view: false
    
  flyway:
    enabled: false  # Flyway runs as separate Docker service

server:
  port: 8080
  servlet:
    context-path: /music-school
```

## Running the Application

### 1. Start All Services

```bash
cd /home/soroush/java/Vaadin
docker-compose up --build -d
```

### 2. Check Service Status

```bash
docker-compose ps
```

Expected output:

```
musicschool-app          Up (healthy)    0.0.0.0:8080->8080/tcp
musicschool-db           Up (healthy)    0.0.0.0:26257->26257/tcp
musicschool-grafana       Up              0.0.0.0:3000->3000/tcp
musicschool-prometheus    Up              0.0.0.0:9090->9090/tcp
vaadin_flyway_1           Exit 0
```

### 3. Verify Application Health

```bash
curl http://localhost:8080/music-school/actuator/health
```

Expected response:

```json
{
  "status": "UP",
  "components": {
    "db": {"status": "UP"},
    "diskSpace": {"status": "UP"},
    "ping": {"status": "UP"}
  }
}
```

## Access Points

- **Application**: http://localhost:8080/music-school/
- **Database Admin**: http://localhost:8081/
- **Grafana**: http://localhost:3000/
- **Prometheus**: http://localhost:9090/

## Troubleshooting

### Common Issues

1. **Flyway Checksum Mismatch**
    - **Cause**: Migration files modified after being applied
    - **Solution**: Reset database by stopping containers and removing volumes
   ```bash
   docker-compose down -v
   docker-compose up --build -d
   ```

2. **Spring Security Compatibility**
    - **Cause**: Version conflicts between Vaadin and Spring Security
    - **Solution**: Temporarily disable Spring Security (as documented above)

3. **Entity Mapping Errors**
    - **Cause**: Mismatch between entity annotations and database schema
    - **Solution**: Ensure `@Table` annotations match actual table names

4. **Repository Query Errors**
    - **Cause**: Spring Data JPA misinterpreting method names
    - **Solution**: Use `@Query` annotations for complex queries

## Database Schema Notes

- All tables include `tenant_id` for multi-tenancy support
- Foreign key constraints properly defined
- Audit logging implemented for data changes
- Schedule conflict detection system in place
- Comprehensive reporting system with file storage

## Next Steps

1. **Re-enable Spring Security**: Once compatibility issues are resolved
2. **Add Redis**: For caching and session management
3. **Configure Email**: For notifications and password resets
4. **Add SSL/TLS**: For production deployment
5. **Implement Backup Strategy**: For database and file storage

## Monitoring

The setup includes comprehensive monitoring:

- **Prometheus**: Metrics collection
- **Grafana**: Visualization and dashboards
- **Health Checks**: Application and database status
- **Logs**: Centralized logging via Docker

## Performance Considerations

- Database connection pooling configured
- JPA second-level caching enabled
- Docker resource limits can be configured
- Monitoring helps identify bottlenecks

This setup provides a robust foundation for the Music School Management System with proper database migrations,
monitoring, and containerization.

## توضیح فنی اجرای Docker Compose و نقش سرویس‌های کلیدی

### سرویس Redis:

- راه‌اندازی دائم و مستقل روی نتورک docker با اتصال مستقیم به app و استفاده به عنوان session-caching store.
- مثال پیکربندی:

```yaml
  redis:
    image: redis:7
    ports:
      - "6379:6379"
```

### سرویس Flyway:

- بصورت جداگانه اجرا شده و تضمین می‌کند همیشه دیتابیس بروزرسانی شده قبل از start app باشد.
- مثال تست run:

```bash
docker-compose run vaadin_flyway_1
```

### سرویس Mock Email Server:

- دسترسی آسان روی پورت 3000، تست SMTP از طریق پورت 1025 برای توسعه frontend یا backend.
- مثال تست ارسال ایمیل از ترمینال:

```bash
echo "Subject: Test\n\nBody" | sendmail -S localhost:1025 test@fake.com
```

---

# 🧹 پاکسازی کش داکر و آزادسازی فضا

در طول توسعه یا استفاده مکرر از داکر، کش، ایمیج‌ها و منابعی جمع می‌شوند که ممکن است فضای زیادی اشغال کنند یا باعث کندی
Build شوند. برای پاکسازی و مدیریت این منابع از دستورات زیر استفاده کنید:

### ۱. پاکسازی کش Build

```bash
docker builder prune
```

برای حذف اتوماتیک و بدون سوال:

```bash
docker builder prune -f
```

---

### ۲. پاکسازی منابع غیرضروری

پاکسازی همه‌ی imageهای غیرضروری، کانتینرهای متوقف‌شده، نت‌ورک‌ها و کش‌های قدیمی:

```bash
docker system prune
```

برای حذف کامل (شامل volumeها و تمام imageهای بدون استفاده):

```bash
docker system prune -a --volumes
```

**هشدار:** این دستور ممکن است داده‌ی مهم ذخیره‌شده در volumeها را پاک کند. فقط در صورت اطمینان استفاده کنید.

---

### ۳. پاک کردن فقط imageهای بی‌استفاده

```bash
docker image prune
```

یا:

```bash
docker image prune -a
```

---

### ۴. حذف کانتینرهای متوقف‌شده

```bash
docker container prune
```

---

### ۵. حذف volumeهای بی‌استفاده

```bash
docker volume prune
```

---

## نکات مهم برای پاکسازی

- قبل از اجرای دستورات `system prune` یا `volume prune` مطمئن شوید که دیتا و ایمیج مهمی که نیاز دارید باقی بماند.
- با پاکسازی دوره‌ای این منابع می‌توانید فضای دیسک را آزاد و سرعت Build را افزایش دهید.
- برای مشاهده حجم اشغال‌شده:

```bash
docker system df
```

---

### 📝 English Summary

**To clear Docker cache and free disk space, use:**

- `docker builder prune` *(build cache)*
- `docker system prune -a --volumes` *(everything unnecessary, use with caution!)*
- `docker system df` *(to see disk usage)*

Always check which data you need before pruning volumes or images.
See [Docker Prune Docs](https://docs.docker.com/config/pruning/) for details.
