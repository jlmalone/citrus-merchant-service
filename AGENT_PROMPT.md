# 🤖 Citrus Merchant Intelligence Service
**Time**: 6-8 hrs | **Tech**: Kotlin/Ktor + PostgreSQL | **Priority**: 🟡 MEDIUM

## Mission
Rich merchant database with logos, categories, normalization, and intelligence.

## Features
- Merchant database (name, address, category, logo URL)
- Merchant normalization ("Starbucks #1234" → "Starbucks")
- Logo fetching (Clearbit, Brandfetch APIs)
- Auto-categorization
- Merchant search/autocomplete
- Statistics (spend, frequency per merchant)
- Favorite merchants
- Location-based merchant search
- Merchant grouping (chains vs independents)

## Endpoints
- POST `/api/merchants` - Create
- GET `/api/merchants` - List with search
- GET `/api/merchants/:id` - Detail
- PUT `/api/merchants/:id` - Update
- POST `/api/merchants/:id/logo` - Fetch/update logo
- POST `/api/merchants/normalize` - Normalize name
- GET `/api/merchants/search?q=starbucks` - Autocomplete
- GET `/api/merchants/stats/:id` - Spending stats

## Success Criteria
- Merchant CRUD functional
- Normalization works ("McDonald's #123" → "McDonald's")
- Logo fetching from Clearbit/Brandfetch
- Search/autocomplete responsive
- Statistics accurate

## Done
```bash
cat > .claude-agent-completed << 'EOF'
✅ Merchant Service Complete
EOF
git add . && git commit -m "🍊 Merchant Service" && git push origin main
```
