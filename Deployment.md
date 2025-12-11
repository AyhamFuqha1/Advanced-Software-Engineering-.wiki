# Deployment

## Environment Requirements
- Node.js 16+ or 18+
- MySQL 8.0+
- PM2 (for process management, optional)
- Nginx (for reverse proxy, optional)

## Deployment Checklist
- [ ] All tests passing: `yarn test`
- [ ] Build successful: `yarn build`
- [ ] Environment variables configured
- [ ] Database migrations applied (TypeORM will handle this)
- [ ] SSL certificates obtained (for production)
- [ ] Domain configured
- [ ] Backup existing data (if updating)

# Database
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=momoali2003
DB_NAME=healthpal

# External APIs
# LibreTranslate API - can use public or self-hosted
LIBRETRANSLATE_URL=https://libretranslate.com
# disease.sh API - public, no key needed
DISEASE_API_BASE_URL=https://disease.sh/v3/covid-19

# Logging
LOG_LEVEL=warn
LOG_FILE=/var/log/healthpal/app.log