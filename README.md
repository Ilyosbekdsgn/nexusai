# NEXUS AI — Marketing Intelligence Panel

O'zbekiston biznesi uchun 9 ta AI agent parallel ishlaydigan marketing panel.

## Deploy qilish (5 daqiqa)

### 1. GitHub ga push
```bash
git init
git add .
git commit -m "init"
git remote add origin https://github.com/SIZNING_USERNAME/nexus-ai-panel.git
git push -u origin main
```

### 2. Vercel ga ulash
1. [vercel.com](https://vercel.com) → GitHub bilan login
2. "Add New Project" → nexus-ai-panel reponi tanlang
3. Deploy bosing

### 3. Environment Variable qo'shish
Vercel dashboard → Project → Settings → Environment Variables:
```
GROQ_API_KEY = gsk_xxxxxxxxxxxxxxxx
```
Save → Redeploy

### Groq API kalit olish (bepul)
[console.groq.com/keys](https://console.groq.com/keys) → Login → Create API Key
