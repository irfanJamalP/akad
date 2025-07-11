# Lovebook Application

CodeIgniter-based web application for book management system.

## Features
- Book catalog management
- Shopping cart functionality
- User authentication
- Order management
- Dashboard analytics
- Excel import/export

## Tech Stack
- PHP 7.4+
- CodeIgniter 3.x
- MySQL Database
- Bootstrap CSS
- Highcharts for analytics

## Local Development

1. Clone the repository:
```bash
git clone https://github.com/irfanJamalP/akad.git
cd akad
```

2. Install dependencies:
```bash
composer install
npm install
```

3. Configure environment:
```bash
cp .env.example .env
# Edit .env with your database credentials
```

4. Start local server:
```bash
npm run dev
# or
php -S localhost:8000 index.php
```

## Deployment to Vercel

### Prerequisites
- GitHub account
- Vercel account
- Database hosting (recommended: PlanetScale, Railway, or Amazon RDS)

### Steps

1. **Setup Database:**
   - Create a MySQL database on your preferred hosting service
   - Import your database schema and data
   - Note down the connection credentials

2. **Deploy to Vercel:**
   - Fork or push this repository to GitHub
   - Connect your GitHub repository to Vercel
   - Add environment variables in Vercel dashboard:
     ```
     CI_ENV=production
     DB_HOSTNAME=your-db-host
     DB_USERNAME=your-db-username
     DB_PASSWORD=your-db-password
     DB_DATABASE=your-db-name
     DB_PORT=3306
     ```

3. **Configure Database Connection:**
   - Update `application/config/database.php` to use environment variables
   - Ensure your database is accessible from Vercel's IP ranges

### Environment Variables for Vercel

Set these in your Vercel dashboard:

| Variable | Description |
|----------|-------------|
| `CI_ENV` | Set to `production` |
| `DB_HOSTNAME` | Database host |
| `DB_USERNAME` | Database username |
| `DB_PASSWORD` | Database password |
| `DB_DATABASE` | Database name |
| `DB_PORT` | Database port (usually 3306) |

## File Structure

```
├── application/           # CodeIgniter application files
│   ├── controllers/      # Controllers
│   ├── models/          # Models
│   ├── views/           # Views
│   └── config/          # Configuration files
├── assets/              # Static assets (CSS, JS, images)
├── system/              # CodeIgniter system files
├── uploads/             # User uploaded files
├── vendor/              # Composer dependencies
├── index.php           # Entry point
├── vercel.json         # Vercel configuration
└── .htaccess           # Apache rewrite rules
```

## License

MIT License
