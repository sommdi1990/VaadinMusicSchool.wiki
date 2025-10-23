# 💾 پشتیبان‌گیری و بازیابی دیتابیس (CockroachDB Backup & Restore)

## مقدمه

Backup گیری منظم از بانک اطلاعاتی، حیاتی‌ترین اصل نگهداری اپلیکیشن‌های سازمانی است. CockroachDB ابزارهای CLI و
Docker-friendly برای export/import داده دارد.

---

## 🚀 دمو Backup/Restore دیتابیس CockroachDB

```bash
# بکاپ‌گیری تستی
$ docker exec musicschool-db cockroach dump musicschool > backup.sql
# ریستور آزمایشی
$ cat backup.sql | docker exec -i musicschool-db cockroach sql --database=musicschool
# بررسی دیتا
$ docker exec -it musicschool-db cockroach sql --database=musicschool --execute="SELECT count(*) FROM students;"
```

## نمونه اسکریپت بکاپ در محیط Docker

```bash
docker exec musicschool-db cockroach dump musicschool > backup-$(date +%F).sql
```

## نمونه ریستور (بازیابی) بکاپ

```bash
cat backup-YYYY-MM-DD.sql | docker exec -i musicschool-db cockroach sql --database=musicschool
```

## توصیه‌های عملیاتی

- قبل از هر deploy/upgrade حتماً backup تهیه شود.
- تست بازیابی بکاپ در محیط staging انجام شود.

---
