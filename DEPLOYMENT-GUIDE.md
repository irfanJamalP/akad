# 🚀 Panduan Deploy Project Lovebook ke Vercel

## 📋 Prerequisites
1. Akun GitHub aktif
2. Akun Vercel aktif
3. Database hosting (MySQL) - Rekomendasi: PlanetScale, Railway, atau Amazon RDS

## 🔧 Langkah 1: Setup GitHub Repository

### 1.1 Upload ke GitHub
Karena ada permission issue, silakan lakukan langkah berikut:

1. **Buka GitHub.com** dan login
2. **Buat repository baru** atau gunakan repository existing: `https://github.com/irfanJamalP/akad.git`
3. **Upload files manually** jika tidak bisa push via command line:
   - Klik "uploading an existing file"
   - Drag & drop semua folder project
   - Atau gunakan GitHub Desktop untuk upload

### 1.2 Alternatif: Clone dan Copy
```bash
# Clone repository kosong
git clone https://github.com/irfanJamalP/akad.git
cd akad

# Copy semua files dari project lovebook ke folder akad
# Kemudian:
git add .
git commit -m "Initial commit with Vercel configuration"
git push origin main
```

## 🗄️ Langkah 2: Setup Database

### 2.1 Opsi A: PlanetScale (Recommended - Free Tier)
1. Daftar di https://planetscale.com/
2. Buat database baru
3. Import database dari backup yang ada di folder `databaseBackup/`
4. Catat connection string

### 2.2 Opsi B: Railway
1. Daftar di https://railway.app/
2. Deploy MySQL database
3. Import data dari backup
4. Catat connection details

### 2.3 Opsi C: Amazon RDS atau hosting lain
- Setup MySQL database
- Import backup SQL
- Catat connection parameters

## 🚀 Langkah 3: Deploy ke Vercel

### 3.1 Connect Repository
1. Login ke https://vercel.com/
2. Klik "New Project"
3. Import dari GitHub repository: `irfanJamalP/akad`
4. Vercel akan detect sebagai static site, tapi kita akan configure sebagai PHP

### 3.2 Configure Environment Variables
Di Vercel dashboard, masuk ke **Settings > Environment Variables** dan tambahkan:

```
CI_ENV=production
DB_HOSTNAME=your-database-host
DB_USERNAME=your-database-username
DB_PASSWORD=your-database-password
DB_DATABASE=your-database-name
DB_PORT=3306
```

### 3.3 Deploy Settings
Vercel akan otomatis deploy berdasarkan konfigurasi `vercel.json` yang sudah dibuat.

## 📁 File Yang Sudah Dibuat

### ✅ `vercel.json` - Konfigurasi Vercel
```json
{
  "version": 2,
  "functions": {
    "index.php": {
      "runtime": "vercel-php@0.7.1"
    },
    "api/*.php": {
      "runtime": "vercel-php@0.7.1"
    }
  },
  "routes": [
    {
      "src": "/(.*)",
      "dest": "/index.php"
    }
  ],
  "env": {
    "CI_ENV": "production"
  }
}
```

### ✅ `.htaccess` - Updated routing rules
### ✅ `package.json` - Updated dengan deployment scripts
### ✅ `.gitignore` - Ignore files yang tidak perlu
### ✅ `README.md` - Dokumentasi lengkap
### ✅ `.env.example` - Template environment variables
### ✅ `database.php` - Updated untuk support environment variables

## 🔍 Troubleshooting

### Database Connection Issues
- Pastikan database bisa diakses dari internet
- Check firewall rules
- Pastikan environment variables di Vercel sudah benar

### Vercel Build Issues
- Check build logs di Vercel dashboard
- Pastikan PHP version compatibility
- Check file permissions

### CodeIgniter Issues
- Pastikan base_url sudah di-set dengan benar
- Check .htaccess rules
- Pastikan semua dependencies ter-install

## 🎯 Post-Deployment

### Test Aplikasi
1. Buka URL Vercel yang di-generate
2. Test login/register functionality
3. Test database connections
4. Test file uploads (jika ada)

### Custom Domain (Optional)
1. Di Vercel dashboard, masuk ke Settings > Domains
2. Tambahkan custom domain
3. Update DNS records sesuai instruksi Vercel

## 📧 Support

Jika ada issues:
1. Check Vercel logs di dashboard
2. Check database connectivity
3. Pastikan environment variables sudah benar
4. Test lokal terlebih dahulu

---

**Note:** Project ini sudah dikonfigurasi untuk production deployment dengan:
- ✅ Vercel configuration
- ✅ Environment variables support
- ✅ Security headers
- ✅ Asset optimization
- ✅ Database configuration

Good luck dengan deployment! 🚀
