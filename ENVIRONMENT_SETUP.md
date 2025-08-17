# Hướng dẫn cấu hình môi trường

## Các biến môi trường cần thiết

Để chạy ứng dụng, bạn cần thiết lập các biến môi trường sau:

### Database Configuration
- `DB_PASSWORD`: Mật khẩu database Aiven

### Redis Configuration  
- `REDIS_PASSWORD`: Mật khẩu Redis

### Google OAuth Configuration
- `GOOGLE_CLIENT_ID`: Google OAuth Client ID
- `GOOGLE_CLIENT_SECRET`: Google OAuth Client Secret

### SMTP Configuration
- `SMTP_EMAIL`: Email SMTP
- `SMTP_PASSWORD`: Mật khẩu SMTP

### VNPay Configuration
- `VNPAY_TMN_CODE`: Mã TMN của VNPay
- `VNPAY_HASH_SECRET`: Hash Secret của VNPay

### Supabase Configuration
- `SUPABASE_SERVICE_ROLE_KEY`: Service Role Key của Supabase

## Cách thiết lập

### 1. Sử dụng biến môi trường hệ thống
```bash
# Windows
set DB_PASSWORD=your_password
set REDIS_PASSWORD=your_redis_password

# Linux/Mac
export DB_PASSWORD=your_password
export REDIS_PASSWORD=your_redis_password
```

### 2. Sử dụng file .env (Development)
Tạo file `.env` trong thư mục gốc với nội dung:
```
DB_PASSWORD=your_database_password_here
REDIS_PASSWORD=your_redis_password_here
GOOGLE_CLIENT_ID=your_google_client_id_here
GOOGLE_CLIENT_SECRET=your_google_client_secret_here
SMTP_EMAIL=your_smtp_email_here
SMTP_PASSWORD=your_smtp_password_here
VNPAY_TMN_CODE=your_vnpay_tmn_code_here
VNPAY_HASH_SECRET=your_vnpay_hash_secret_here
SUPABASE_SERVICE_ROLE_KEY=your_supabase_service_role_key_here
```

### 3. Sử dụng User Secrets (Development)
```bash
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "your_connection_string"
dotnet user-secrets set "ConnectionStrings:RedisConnection" "your_redis_connection"
```

## Lưu ý bảo mật
- KHÔNG commit file `.env` vào git
- KHÔNG commit mật khẩu vào code
- Sử dụng biến môi trường hoặc User Secrets
- File `.env.example` chỉ để tham khảo, không chứa mật khẩu thật 