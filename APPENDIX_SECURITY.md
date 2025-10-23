# 🔒 امنیت پیشرفته JWT/OAuth2

## مقدمه

برای سیستم‌هایی که مصرف‌کننده موبایل یا API دارند، JWT (JSON Web Token) مکانیزم auth ساده، بدون state و مقاومی فراهم
می‌کند، در حالی که session-based مناسب Web UI است. OAuth2 استاندارد صنعت برای delegation و third-party login است.

---

## 🚀 دمو عملی JWT

```java
// دمو تولید توکن JWT
String jwt = jwtProvider.createToken("admin", List.of("ROLE_ADMIN"));
System.out.println(jwt);
```

درخواست API با توکن:

```
Authorization: Bearer <jwt>
```

## مثال عملی با Spring Boot JWT

- صدور توکن:

```java
String token = jwtProvider.createToken(username, roles);
```

- فیلتر بررسی توکن:

```java
// JwtAuthenticationFilter نمونه
String jwt = resolveToken(request);
if (jwtProvider.validateToken(jwt)) setAuthentication(...);
```

## توصیه عملی

- API موبایل همیشه از JWT استفاده کند.
- رمز توکن در env نگهداری شود.
- توکن refresh/persist حتماً ایمن باشد.

---
