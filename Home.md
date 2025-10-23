---
![Music School Logo](https://your-domain.com/logo.png)
# Music School Management System Documentation
---

## 🎉 خوش‌آمدید

به مستندات سامانه مدیریت آموزشگاه موسیقی خوش آمدید. این سامانه با معماری مدرن (Spring Boot, Vaadin, Docker,
CockroachDB)، قابلیت اتصال پیشرفته به ردیس (کش و session)، مهاجرت دیتابیس با Flyway، سامانه ایمیل ماک توسعه و مانیتورینگ
سطح بالا پیاده‌سازی شده است. امنیت کاربران و داده‌ها مبتنی بر سیاست‌های Spring Security و کنترل نقش و session است (در
محیط Docker به طور پیش‌فرض غیرفعال اما برای تولید فعال می‌گردد).

# 📚 Documentation Index

Welcome to the Music School Management System documentation! This index will help you find the information you need quickly.

## 🚀 Getting Started

### Quick Start
- **[QUICK_START.md](QUICK_START.md)**: Get started in 5 minutes
- **[README.md](../README.md)**: Main project documentation
- **[PROJECT_SUMMARY.md](../PROJECT_SUMMARY.md)**: Comprehensive project overview

### 🔐 Default Credentials

- **Admin**: `admin` / `admin@musicschool.com` / `admin123`
- **Instructor**: `instructor1` / `instructor1@musicschool.com` / `admin123`
- **Student**: `student1` / `student1@musicschool.com` / `admin123`

### 🌐 Access URLs

- **Application**: http://localhost:8080/music-school/
- **Database Admin**: http://localhost:8081
- **Grafana**: http://localhost:3000 (admin/admin)
- **Prometheus**: http://localhost:9090
- **Mock Email Server**: http://localhost:3001

### Build & Development
- **[BUILD_SCRIPTS.md](BUILD_SCRIPTS.md)**: Detailed build scripts documentation
- **[DEPLOYMENT.md](DEPLOYMENT.md)**: Complete deployment guide
- **[ARCHITECTURE.md](ARCHITECTURE.md)**: Architecture overview

## 📖 Detailed Documentation

### Architecture & Design
- **[ARCHITECTURE.md](ARCHITECTURE.md)**: System architecture and design patterns
- **[API.md](API.md)**: REST API documentation
- **[PROJECT_SUMMARY.md](../PROJECT_SUMMARY.md)**: Complete project summary

### Deployment & Operations
- **[DEPLOYMENT.md](DEPLOYMENT.md)**: Deployment guide with cloud options
- **[BUILD_SCRIPTS.md](BUILD_SCRIPTS.md)**: Build scripts and automation
- **[QUICK_START.md](QUICK_START.md)**: Quick start guide

### Development
- **[BUILD_SCRIPTS.md](BUILD_SCRIPTS.md)**: Build process and automation
- **[QUICK_START.md](QUICK_START.md)**: Development workflow
- **[README.md](../README.md)**: Development setup

## 🛠️ Build Scripts

### Available Scripts
- **`build.sh`**: Complete build with tests and Docker preparation
- **`quick-build.sh`**: Fast development build without tests

### Documentation
- **[BUILD_SCRIPTS.md](BUILD_SCRIPTS.md)**: Comprehensive build scripts documentation
- **[QUICK_START.md](QUICK_START.md)**: Quick start with build scripts
- **[DEPLOYMENT.md](DEPLOYMENT.md)**: Production deployment

## 🐳 Docker & Deployment

### Docker Support
- **[DEPLOYMENT.md](DEPLOYMENT.md)**: Docker deployment guide
- **[README.md](../README.md)**: Docker Compose setup
- **[QUICK_START.md](QUICK_START.md)**: Docker quick start

### Cloud Deployment
- **[DEPLOYMENT.md](DEPLOYMENT.md)**: AWS, GCP, Azure deployment
- **[README.md](../README.md)**: Cloud configuration
- **[PROJECT_SUMMARY.md](../PROJECT_SUMMARY.md)**: Infrastructure overview

## 📊 Monitoring & Observability

### Monitoring Setup
- **[DEPLOYMENT.md](DEPLOYMENT.md)**: Prometheus and Grafana setup
- **[README.md](../README.md)**: Monitoring configuration
- **[PROJECT_SUMMARY.md](../PROJECT_SUMMARY.md)**: Monitoring features

### Health Checks
- **[QUICK_START.md](QUICK_START.md)**: Health check endpoints
- **[API.md](API.md)**: Monitoring API endpoints
- **[README.md](../README.md)**: Health check configuration

## 🔒 Security

### Security Features
- **[README.md](../README.md)**: Security overview
- **[PROJECT_SUMMARY.md](../PROJECT_SUMMARY.md)**: Security features
- **[DEPLOYMENT.md](DEPLOYMENT.md)**: Security configuration

### Authentication & Authorization
- **[ARCHITECTURE.md](ARCHITECTURE.md)**: Security architecture
- **[API.md](API.md)**: Security API endpoints
- **[README.md](../README.md)**: Authentication setup

## 🧪 Testing

### Test Strategy
- **[PROJECT_SUMMARY.md](../PROJECT_SUMMARY.md)**: Testing strategy
- **[BUILD_SCRIPTS.md](BUILD_SCRIPTS.md)**: Test execution
- **[QUICK_START.md](QUICK_START.md)**: Testing workflow

### Test Configuration
- **[README.md](../README.md)**: Test setup
- **[DEPLOYMENT.md](DEPLOYMENT.md)**: Test environment
- **[BUILD_SCRIPTS.md](BUILD_SCRIPTS.md)**: Test automation

## 📈 Performance

### Performance Optimization
- **[PROJECT_SUMMARY.md](../PROJECT_SUMMARY.md)**: Performance features
- **[ARCHITECTURE.md](ARCHITECTURE.md)**: Performance architecture
- **[DEPLOYMENT.md](DEPLOYMENT.md)**: Performance tuning

### Monitoring
- **[DEPLOYMENT.md](DEPLOYMENT.md)**: Performance monitoring
- **[README.md](../README.md)**: Metrics collection
- **[QUICK_START.md](QUICK_START.md)**: Performance checks

## 🎯 Use Cases

### Music School Management
- **[PROJECT_SUMMARY.md](../PROJECT_SUMMARY.md)**: Core features
- **[README.md](../README.md)**: Feature overview
- **[ARCHITECTURE.md](ARCHITECTURE.md)**: Business logic

### Student Management
- **[API.md](API.md)**: Student API endpoints
- **[PROJECT_SUMMARY.md](../PROJECT_SUMMARY.md)**: Student features
- **[README.md](../README.md)**: Student management

### Course Management
- **[API.md](API.md)**: Course API endpoints
- **[PROJECT_SUMMARY.md](../PROJECT_SUMMARY.md)**: Course features
- **[README.md](../README.md)**: Course management

## 🔧 Configuration

### Application Configuration
- **[README.md](../README.md)**: Configuration overview
- **[DEPLOYMENT.md](DEPLOYMENT.md)**: Environment configuration
- **[QUICK_START.md](QUICK_START.md)**: Configuration setup

### Database Configuration
- **[DEPLOYMENT.md](DEPLOYMENT.md)**: Database setup
- **[README.md](../README.md)**: Database configuration
- **[ARCHITECTURE.md](ARCHITECTURE.md)**: Database architecture

## 📚 Additional Resources

### Project Files
- **[README.md](../README.md)**: Main project documentation
- **[PROJECT_SUMMARY.md](../PROJECT_SUMMARY.md)**: Complete project summary
- **[CHANGELOG.md](../CHANGELOG.md)**: Version history and changes

### Code Documentation
- **JavaDoc**: Inline code documentation
- **Comments**: Code comments and explanations
- **Configuration**: Configuration file documentation

## 🆘 Support & Troubleshooting

### Common Issues
- **[QUICK_START.md](QUICK_START.md)**: Troubleshooting guide
- **[BUILD_SCRIPTS.md](BUILD_SCRIPTS.md)**: Build issues
- **[DEPLOYMENT.md](DEPLOYMENT.md)**: Deployment issues

### Getting Help
- **GitHub Issues**: Create issues for bugs and feature requests
- **Documentation**: Check relevant documentation sections
- **Community**: Join discussions and ask questions

---

## 📝 Documentation Standards

### Writing Guidelines
- **Clear and Concise**: Write clearly and avoid jargon
- **Examples**: Include practical examples and code snippets
- **Structure**: Use consistent formatting and structure
- **Links**: Cross-reference related documentation

### Maintenance
- **Updates**: Keep documentation up to date with code changes
- **Reviews**: Regular documentation reviews and improvements
- **Feedback**: Incorporate user feedback and suggestions

---

🎵 Built with ❤️ by the Music School Team | Powered by Java 21, Spring Boot, Vaadin, Docker, CockroachDB
آخرین به‌روزرسانی: مهر ۱۴۰۴
---

## جدول مقایسه فنی ابزارهای اصلی در پروژه

| ابزار      | نحوه استفاده در این پروژه          | تفاوت با پروژه معمول جاوا/اسپرینگ                                        |
|------------|------------------------------------|--------------------------------------------------------------------------|
| Redis      | کش دیتا، سشن، rate-limiting        | پروژه‌های عادی بیشتر با حافظه JVM؛ تضمین scale فقط با Redis              |
| Flyway     | مدیریت نسخه و upgrade دیتابیس      | پروژه‌های عادی schema را روی کد مدیریت می‌کنند؛ خطر تصادف کمتر با Flyway |
| Mock Email | تست و مشاهده ایمیل‌های واقعی خروجی | در معمول، ایمیل یا send نمی‌شود یا به صندوق اصلی می‌رود                  |
| Security   | نقش‌بندی دقیق route و view و API   | پروژه‌های عادی معمولاً role-based ساده یا سطحی دارند                     |
