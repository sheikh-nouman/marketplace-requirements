# Quick Reference Guide - Technology Stack & Decisions

## 🎯 Quick Decision Summary

| Component | Selected Option | Alternative Considered | Phase |
|-----------|----------------|----------------------|-------|
| **Frontend** | Next.js 14+ (App Router) | React, Vue.js | Phase 1 |
| **Backend** | Node.js + Express/Fastify | Python/Django, Go | Phase 1 |
| **Database** | PostgreSQL 15+ | MongoDB, MySQL | Phase 1 |
| **Cache** | Redis 7+ | Memcached | Phase 1 |
| **Auth** | JWT + Refresh Tokens | Session-based, OAuth | Phase 1 |
| **Hosting (Frontend)** | Vercel | AWS, DigitalOcean | Phase 1 |
| **Hosting (Backend)** | Railway/Render | AWS ECS, DigitalOcean | Phase 1 |
| **CDN** | Cloudflare | AWS CloudFront, Vercel Edge | Phase 1 |
| **Monitoring** | Sentry | Datadog, New Relic | Phase 1 |
| **Analytics** | Plausible + GA4 | Mixpanel, Amplitude | Phase 1 |
| **Logging** | Logtail → Loki | ELK Stack, Datadog | Phase 1→2 |
| **Version Control** | GitHub | GitLab, Bitbucket | Phase 1 |
| **CI/CD** | GitHub Actions | GitLab CI, Jenkins | Phase 1 |
| **ORM** | Prisma | TypeORM, Knex.js | Phase 1 |

---

## 📋 Technology Stack Cheat Sheet

### Frontend Stack
```yaml
Framework: Next.js 14+ (App Router)
Language: TypeScript
Styling: Tailwind CSS
State Management: Zustand
Server State: React Query
Forms: React Hook Form
Testing: Jest + React Testing Library + Playwright
```

### Backend Stack
```yaml
Runtime: Node.js 20+
Framework: Express.js / Fastify
Language: TypeScript
ORM: Prisma
Auth: JWT + Refresh Tokens
Job Queue: BullMQ
Validation: Zod / Joi
```

### Infrastructure Stack
```yaml
Frontend Hosting: Vercel
Backend Hosting: Railway / Render
Database: Managed PostgreSQL (Supabase/Railway)
Cache: Upstash Redis
CDN: Cloudflare
DNS: Cloudflare
```

### DevOps Stack
```yaml
Version Control: GitHub
CI/CD: GitHub Actions
Containerization: Docker + Docker Compose
Monitoring: Sentry
Logging: Logtail → Loki
Uptime: UptimeRobot
```

---

## 🔧 Development Commands

### Setup
```bash
# Clone repository
git clone <repo-url>

# Install dependencies
npm install

# Setup environment
cp .env.example .env
# Edit .env with your values

# Setup database
npm run db:migrate
npm run db:seed

# Start development
npm run dev              # Frontend
npm run dev:api          # Backend
npm run dev:db           # Database (Docker)
npm run dev:redis        # Redis (Docker)
```

### Common Tasks
```bash
# Code Quality
npm run lint             # Run ESLint
npm run format           # Format with Prettier
npm run type-check       # TypeScript check

# Testing
npm run test             # Run tests
npm run test:watch       # Watch mode
npm run test:e2e         # E2E tests
npm run test:coverage    # Coverage report

# Database
npm run db:migrate       # Run migrations
npm run db:generate      # Generate Prisma client
npm run db:studio        # Open Prisma Studio

# Build
npm run build            # Build for production
npm run start            # Start production server
```

---

## 🌐 Environment Variables

### Frontend (.env.local)
```env
NEXT_PUBLIC_API_URL=https://api.example.com
NEXT_PUBLIC_APP_ENV=development
NEXT_PUBLIC_SENTRY_DSN=...
NEXT_PUBLIC_GA_ID=...
NEXT_PUBLIC_PLAUSIBLE_DOMAIN=...
```

### Backend (.env)
```env
# Server
NODE_ENV=development
PORT=3001
API_URL=http://localhost:3001

# Database
DATABASE_URL=postgresql://user:password@localhost:5432/dbname

# Redis
REDIS_URL=redis://localhost:6379

# JWT
JWT_SECRET=your-secret-key
JWT_REFRESH_SECRET=your-refresh-secret
JWT_EXPIRES_IN=15m
JWT_REFRESH_EXPIRES_IN=7d

# Storage
STORAGE_TYPE=s3
AWS_ACCESS_KEY_ID=...
AWS_SECRET_ACCESS_KEY=...
AWS_REGION=...
S3_BUCKET_NAME=...

# Email (future)
SMTP_HOST=...
SMTP_PORT=...
SMTP_USER=...
SMTP_PASS=...

# Sentry
SENTRY_DSN=...
SENTRY_ENVIRONMENT=development

# Logging
LOG_LEVEL=debug
LOGTAIL_TOKEN=...
```

---

## 📊 Monitoring & Observability

### Key Metrics to Monitor
- **Application Performance**
  - Response time (p50, p95, p99)
  - Request rate (RPS)
  - Error rate
  - API endpoint performance

- **Infrastructure**
  - CPU usage
  - Memory usage
  - Disk I/O
  - Network traffic

- **Database**
  - Query performance
  - Connection pool usage
  - Slow queries
  - Database size

- **Business Metrics**
  - User registrations
  - Product views
  - Inquiry submissions (B2B)
  - Cart additions (B2C)

### Alert Thresholds
```yaml
Critical:
  - Error rate > 5%
  - Response time p95 > 2s
  - Database connections > 80%
  - CPU > 90%

Warning:
  - Error rate > 1%
  - Response time p95 > 1s
  - Database connections > 60%
  - CPU > 70%
```

---

## 🚀 Deployment Checklist

### Pre-Deployment
- [ ] All tests passing
- [ ] Code review approved
- [ ] Environment variables set
- [ ] Database migrations tested
- [ ] Performance tested
- [ ] Security audit completed

### Deployment Steps
1. Merge to `main` branch
2. CI/CD pipeline runs automatically
3. Deploy to staging first
4. Smoke tests on staging
5. Manual approval for production
6. Deploy to production
7. Verify health checks
8. Monitor for issues

### Post-Deployment
- [ ] Verify critical endpoints
- [ ] Check error logs
- [ ] Monitor metrics dashboard
- [ ] Test user flows
- [ ] Check CDN cache

---

## 🔐 Security Checklist

### Application Security
- [ ] HTTPS enforced (TLS 1.3)
- [ ] CORS configured correctly
- [ ] Rate limiting enabled
- [ ] Input validation on all endpoints
- [ ] SQL injection prevention (parameterized queries)
- [ ] XSS prevention (React auto-escaping)
- [ ] CSRF protection
- [ ] Secure headers (Helmet.js)

### Authentication Security
- [ ] Passwords hashed (bcrypt/Argon2)
- [ ] JWT tokens in HttpOnly cookies
- [ ] Refresh token rotation
- [ ] Account lockout after failed attempts
- [ ] Password strength requirements

### Infrastructure Security
- [ ] Secrets in environment variables (not code)
- [ ] Database backups enabled
- [ ] Firewall rules configured
- [ ] WAF enabled (Cloudflare)
- [ ] Regular dependency updates

---

## 📈 Scaling Triggers

### When to Scale Horizontally
- **CPU**: Consistently > 70%
- **Memory**: Consistently > 80%
- **Response Time**: p95 > 1s
- **Error Rate**: > 1%

### When to Add Read Replicas
- **Read/Write Ratio**: > 5:1
- **Database CPU**: > 70%
- **Slow Query Log**: Frequent slow queries

### When to Add Caching Layer
- **Repeated Queries**: Same queries executed frequently
- **Database Load**: High read load
- **Response Time**: Can be improved with cache

---

## 🐛 Common Issues & Solutions

### Issue: High Database Connections
**Solution:**
- Check connection pool size
- Implement connection pooling
- Add read replicas if read-heavy
- Optimize queries

### Issue: Slow API Response
**Solution:**
- Add caching layer
- Optimize database queries
- Add indexes
- Use CDN for static assets
- Implement response compression

### Issue: Memory Leaks
**Solution:**
- Profile memory usage
- Check for unclosed connections
- Review event listeners
- Implement proper cleanup
- Use memory monitoring tools

### Issue: High Error Rate
**Solution:**
- Check Sentry for error details
- Review recent deployments
- Check external service status
- Review database logs
- Implement circuit breakers

---

## 📚 Useful Resources

### Documentation
- [Next.js Docs](https://nextjs.org/docs)
- [Prisma Docs](https://www.prisma.io/docs)
- [PostgreSQL Docs](https://www.postgresql.org/docs/)
- [Redis Docs](https://redis.io/documentation)
- [Sentry Docs](https://docs.sentry.io/)

### Tools
- [Vercel Dashboard](https://vercel.com/dashboard)
- [Railway Dashboard](https://railway.app/dashboard)
- [Sentry Dashboard](https://sentry.io/)
- [Cloudflare Dashboard](https://dash.cloudflare.com/)
- [GitHub Actions](https://github.com/features/actions)

---

**Last Updated:** 2024  
**Maintained By:** Development Team



