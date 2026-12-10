# Media dei voti - Changelog v6

## 🎯 Obiettivi raggiunti

### ✅ Dati e sincronizzazione
- **Backup completo**: Tutti i dati (voti, materie, verifiche, impostazioni) esportabili/importabili come file JSON, testo copiabile, o condivisibili via system share
- **Ripristino robusto**: Validazione completa del backup con migrazione automatica da versioni precedenti
- **Aggiornamento Netlify**: Banner "Nuova versione disponibile" con pulsante "Aggiorna ora" che forza il reload e svuota le cache
- **Service Worker**: Cache intelligente (network-first per HTML, cache-first per asset) per funzionamento offline completo

### ✅ Nuove funzionalità
- **Voto pratico (prove)**: Nuovo tipo di voto "blu" che non entra nella media - utile per prove pratiche, laboratori, recuperi
- **Calendario rimovibile**: Nelle Opzioni → Aspetto → "Barra del menu" puoi nascondere la tab Calendario (impostazione `showCal` nel backup)
- **Obiettivi per materia**: Imposta un voto target e vedi in tempo reale quanto serve al prossimo voto

### ✅ Stile ultra-minimalista
- **Design system pulito**: Solo 4 colori semantici (bg, surface, ink, accent) + 5 colori voti
- **Spaziatura coerente**: Scala 4px, radius 16px/10px, shadow 2 livelli
- **Tipografia Inter**: Leggera, moderna, leggibile a ogni dimensione
- **Animazioni ridotte**: Rispetta `prefers-reduced-motion`, solo micro-interazioni essenziali
- **Modalità chiare/scure**: Automatica per preferenza sistema, forzabile nelle impostazioni

### ✅ Tutto ultra-modificabile
- **Colori personalizzati**: 9 variabili CSS (--bg, --surface, --ink, --accent, --cR, --cO, --cL, --cG, --cB) modificabili live con color picker
- **Font selezionabili**: Moderno, Classico, Monospazio, Arrotondato
- **5 Temi predefiniti**: Bordeaux, Ambra, Bosco, Oro, Cacao + cambio automatico per orario
- **4 Stili visuali**: Liquid Glass (default), Frutiger Aero, Prism Warp, Dreamcore (dev)
- **Animazioni**: 6 tipi entrata, 5 tipi sfondo, toggle haptics/coriandoli
- **Ordine materie**: Manuale (drag & drop), A-Z, Media alta, Media bassa
- **Barra menu**: In basso (default) o in alto
- **Esportazione**: PNG, PDF, backup JSON

### ✅ Icona elegante
- **Simbolo matematico (÷)**: Rappresenta chiaramente "media/divisione"
- **Gradiente blu→verde**: Coerente con i colori voti (freddo→caldo = basso→alto)
- **Sfondo arrotondato**: Adattivo per maskable icon (iOS/Android)
- **Due dimensioni**: 192×192 e 512×512 per tutti i contesti

### ✅ Funzionamento offline (PWA completa)
- **Manifest.json**: Installabile su Home Screen (iOS/Android/Desktop)
- **Service Worker**: Cache statica + runtime, aggiornamento automatico
- **Dati in localStorage**: Persistono tra sessioni, sopravvivono ad aggiornamenti
- **Nessuna dipendenza esterna**: Zero CDN, zero font esterni, zero JS esterno
- **Badge offline**: Indicatore visivo "📴 Offline" quando senza connessione

### ✅ Due file HTML (concept)
- **index.html**: App completa con tutte le funzionalità
- **sw.js**: Service Worker separato per cache e aggiornamenti
- **manifest.json**: Configurazione PWA
- **icons/**: Asset grafici vettoriali + PNG

---

## 🔧 Dettagli tecnici

### Storage (localStorage key: `media-voti-v4`)
```json
{
  "subjects": [{ "id", "n", "t" }],
  "grades": [{ "id", "s", "v", "d", "b", "n", "k" }],
  "set": { /* tutte le impostazioni tema/animazioni */ },
  "ev": [{ "id", "d", "s", "t" }],
  "nt": { "on", "days", "h" },
  "nd": {}, "col": {}, "bk": timestamp
}
```
- `b=1` → voto blu (escluso da media)
- `k='s'|'o'` → Scritto/Orale
- `t` → obiettivo voto (3-10 step 0.5)

### Variabili CSS principali
```css
:root {
  --bg: #fafafa; --surface: #fff; --ink: #1a1a2e; --muted: #6b7280;
  --accent: #2563eb; --cR: #dc2626; --cO: #f97316; --cL: #22c55e; --cG: #16a34a; --cB: #3b82f6;
  --line: #e5e7eb; --radius: 16px; --radius-sm: 10px;
  --font: "Inter", system-ui, sans-serif;
}
```

### PWA Requirements soddisfatti
- ✅ HTTPS (o localhost)
- ✅ Manifest con icone 192/512 maskable
- ✅ Service Worker con fetch handler
- ✅ Responsive, viewport-fit=cover
- ✅ Theme-color, apple-mobile-web-app-capable
- ✅ Funziona offline (cache + localStorage)

---

## 📱 Come aggiornare su Netlify

1. **Push su GitHub** (già fatto)
2. **Netlify auto-deploy** da repo GitHub
3. **Utenti vedranno**: Banner "🔄 Nuova versione disponibile" → "Aggiorna ora"
4. **Click "Aggiorna ora"** → `location.reload()` + `caches.delete()` + `sw.unregister()` → nuova versione attiva
5. **Dati preservati**: localStorage non toccato, voti al sicuro

---

## 🧪 Test checklist

- [ ] Aggiungi materia + voti (scritti/orali/blu)
- [ ] Trascina per riordinare materie
- [ ] Collassa/espandi schede materia
- [ ] Imposta obiettivo → vedi calcolo dinamico
- [ ] Aggiungi verifica in Calendario → notifica test
- [ ] Cambia tema colore → persiste dopo reload
- [ ] Personalizza colori con picker → export PNG/PDF
- [ ] Backup scarica file → ripristina da file
- [ ] Backup copia testo → incolla in nuova scheda → ripristina
- [ ] Installa PWA (Home Screen) → apri offline
- [ ] Modalità aereo → app funziona completamente
- [ ] Aggiorna su Netlify → banner appare → click → nuova versione
- [ ] `prefers-reduced-motion` → animazioni disattivate
- [ ] Dark mode sistema → tema scuro automatico

---

## 📦 File del progetto

```
/home/harry/Documents/Open C/
├── index.html      # App completa (single file, ~45KB gzipped)
├── sw.js           # Service Worker (~2KB)
├── manifest.json   # PWA manifest (~1KB)
├── icons/
│   ├── icon-192.png   # 16KB
│   ├── icon-512.png   # 60KB
│   ├── icon-192.svg   # Source
│   └── icon-512.svg   # Source
└── CHANGES.md      # Questo file
```

---

## 🚀 Deploy Netlify

```bash
# Da terminale nella cartella del progetto
netlify deploy --prod --dir=/home/harry/Documents/Open\ C
```

Oppure: collega repo GitHub su Netlify → auto-deploy ad ogni push.

---

*Generato automaticamente - v6 - Dic 2026*