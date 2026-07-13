# API-Based Online Assignment & Test Management System

## 🔗 Project Setup

### GitHub Repository
- **Remote:** https://github.com/Dhiakil-24/API-Based-Online-Assignment-Test-Management-System.git

### Supabase Configuration
- **Project URL:** https://itbgmrnbaeuxrxlolvrk.supabase.co
- **Project Ref:** `itbgmrnbaeuxrxlolvrk`

### Environment Variables
Copy `.env.example` to `.env` and fill in your Supabase keys:

```bash
SUPABASE_URL=https://itbgmrnbaeuxrxlolvrk.supabase.co
SUPABASE_ANON_KEY=your-anon-key
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key
```

### Supabase CLI Setup

1. **Login to Supabase CLI** (requires a Personal Access Token from https://supabase.com/dashboard/account/tokens):
   ```bash
   npx supabase login
   ```

2. **Link project** (already initialized):
   ```bash
   npx supabase link --project-ref itbgmrnbaeuxrxlolvrk
   ```

3. **Pull remote schema:**
   ```bash
   npx supabase db pull
   ```

4. **Push local migrations:**
   ```bash
   npx supabase db push
   ```

## 📋 License
MIT License
