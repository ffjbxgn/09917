# Deploy su GitHub + Netlify

## 1. Crea repository su GitHub

Vai su https://github.com/new e crea un nuovo repository:
- **Nome**: `media-voti` (o come preferisci)
- **Pubblico/Privato**: a tua scelta
- **NON** inizializzare con README, .gitignore o licenza (li abbiamo già)

## 2. Collega e push

```bash
cd /home/harry/Documents/Open\ C

# Sostituisci TUO_USERNAME con il tuo username GitHub
git remote add origin https://github.com/TUO_USERNAME/media-voti.git
git branch -M main
git push -u origin main
```

## 3. Deploy su Netlify

### Opzione A: Da dashboard Netlify (consigliato)
1. Vai su https://app.netlify.com
2. Click **"Add new site"** → **"Import an existing project"**
3. Seleziona **GitHub** → autorizza se richiesto
4. Scegli il repo `media-voti`
5. Configurazione build:
   - **Build command**: (lascia vuoto)
   - **Publish directory**: `.` (punto = root)
6. Click **"Deploy site"**

### Opzione B: CLI Netlify
```bash
npm install -g netlify-cli
netlify login
netlify init
# Segui le istruzioni, scegli "Use existing project" o crea nuovo
netlify deploy --prod --dir=.
```

## 4. Il banner "Nuova versione" apparirà SOLO su Netlify

Il codice rileva automaticamente:
```javascript
const IS_NETLIFY = location.hostname.endsWith('.netlify.app') || location.hostname === 'media-voti.netlify.app';
```

Quindi:
- ✅ `https://tuo-sito.netlify.app` → **Banner ATTIVO**
- ✅ `https://media-voti.netlify.app` (dominio personalizzato) → **Banner ATTIVO**
- ❌ `https://tuo-username.github.io/media-voti` (GitHub Pages) → **Banner NASCOSTO**
- ❌ `http://localhost:8080` (locale) → **Banner NASCOSTO**
- ❌ `file:///home/.../index.html` (file locale) → **Banner NASCOSTO**

## 5. Aggiornamenti futuri

```bash
cd /home/harry/Documents/Open\ C
# Modifica i file...
git add .
git commit -m "Descrizione cambiamenti"
git push
```

Netlify farà **auto-deploy** ad ogni push su `main`. Gli utenti vedranno il banner "🔄 Nuova versione disponibile" alla prossima visita.

## 6. Dominio personalizzato (opzionale)

In Netlify: **Site settings** → **Domain management** → **Add custom domain**
Es: `media-voti.tuodominio.com` → il banner funzionerà perché Netlify serve comunque da `.netlify.app` dietro le quinte.

## File inclusi nel repo

```
media-voti/
├── index.html      # App completa (~67KB)
├── sw.js           # Service Worker
├── manifest.json   # PWA manifest
├── icons/
│   ├── icon-192.png   # 16KB
│   ├── icon-512.png   # 60KB
│   ├── icon-192.svg   # Source vettoriale
│   └── icon-512.svg   # Source vettoriale
├── CHANGES.md      # Changelog completo
├── DEPLOY.md       # Questo file
└── .gitignore
```

## Verifica post-deploy

1. Apri `https://tuo-sito.netlify.app`
2. Verifica che funzioni offline (DevTools → Application → Service Workers → Offline)
3. Installa come PWA (menu browser → "Installa app" / "Aggiungi a Home")
4. Fai un backup → scarica file → ripristina in un'altra scheda
5. Cambia tema/colori → ricarica → persistono
6. Il banner appare solo se c'è un vero aggiornamento SW