# Quick Start: Integrazione PomodoroLogger + SiYuan

**Per studenti che usano SiYuan per le note e vogliono integrarlo con PomodoroLogger**

---

## 🎯 Cosa puoi fare con l'integrazione

### 1. **Tracciamento Automatico del Tempo**
Stai studiando "Capitolo 5 - Derivate" in SiYuan → PomodoroLogger traccia automaticamente il tempo su quella card

### 2. **Task Sincronizzate**
Crei una task in SiYuan → appare automaticamente nel Kanban di PomodoroLogger

### 3. **Statistiche in SiYuan**
Ogni sera ricevi automaticamente un report del tempo studiato nel tuo Daily Note

### 4. **Dashboard di Studio**
Visualizza grafici e metriche direttamente in SiYuan

---

## 🚀 Setup Veloce (15 minuti)

### Prerequisiti

- ✅ PomodoroLogger installato
- ✅ SiYuan installato e in esecuzione
- ✅ Node.js per compilare il codice

### Step 1: Ottieni il Token API di SiYuan

1. Apri SiYuan
2. Vai in **Settings** (Impostazioni)
3. Clicca su **About**
4. Copia il **API Token**
5. Annotalo (lo userai tra poco)

### Step 2: Implementa l'integrazione

**Opzione A: Usa il branch già pronto** (quando disponibile)

```bash
git checkout feature/siyuan-integration
npm install
npm run build
npm start
```

**Opzione B: Implementa seguendo la guida**

Vedi [SIYUAN_INTEGRATION_PROPOSAL.md](./SIYUAN_INTEGRATION_PROPOSAL.md) per l'implementazione completa.

### Step 3: Configura PomodoroLogger

1. Apri PomodoroLogger
2. Vai in **Settings** (Impostazioni)
3. Clicca sulla tab **SiYuan** (nuova)
4. Inserisci il **Token API** che hai copiato
5. Clicca **Test Connessione**
6. Se vedi ✅ **Connesso**, sei pronto!

### Step 4: Configura le tue preferenze

**Auto-Tracking:**
- ✅ Abilita "Traccia automaticamente documenti SiYuan"
- ✅ Abilita "Crea automaticamente card per nuovi documenti" (opzionale)

**Export Statistiche:**
- ✅ Abilita "Esporta statistiche automaticamente"
- ⏰ Imposta orario (es: 20:00)
- 📄 Seleziona documento SiYuan target per le statistiche

**Salva** le impostazioni.

---

## 📖 Esempi d'Uso

### Esempio 1: Studio con Auto-Tracking

**Workflow:**
1. Apri documento SiYuan "Algebra - Capitolo 3"
2. PomodoroLogger rileva automaticamente il documento
3. Ti chiede: "Vuoi creare una card per questo documento?"
4. Clicca **Sì**
5. Avvia il timer Pomodoro (25 min)
6. Studia concentrato
7. Timer finisce → il tempo è automaticamente registrato sulla card "Algebra - Capitolo 3"

**Risultato:** Tempo tracciato senza sforzo! 🎉

---

### Esempio 2: Importa Task da SiYuan

**In SiYuan, crea un documento "Piano di Studio":**

```markdown
# Piano di Studio per Esame

## Matematica

* [ ] Studiare derivate
  {: custom-pomodoro-board="Studio" custom-estimated-pomodoros="3"}
* [ ] Fare esercizi integrali
  {: custom-pomodoro-board="Studio" custom-estimated-pomodoros="2"}

## Fisica

* [ ] Ripasso meccanica
  {: custom-pomodoro-board="Studio" custom-estimated-pomodoros="4"}
```

**In PomodoroLogger:**
1. Vai alla board "Studio"
2. Clicca **Sync from SiYuan**
3. Le 3 task vengono importate automaticamente!

Ogni task mostra:
- Titolo
- Pomodori stimati
- Collegamento al blocco SiYuan

---

### Esempio 3: Dashboard di Studio in SiYuan

**Crea un documento "Dashboard Studio" in SiYuan:**

```markdown
# 📊 Dashboard Studio

Ultimo aggiornamento: {timestamp}

## Questa Settimana

{: custom-pomodoro-chart="week"}

## Obiettivi

- [ ] 25 Pomodori di Matematica (completati: 18/25) ✅ 72%
- [ ] 15 Pomodori di Fisica (completati: 10/15) ⚡ 67%
- [ ] 10 Pomodori di Programmazione (completati: 12/10) 🎉 120%

## Top 5 Documenti Studiati

1. Algebra Lineare - Capitolo 5 (8 Pomodori, 3.33h)
2. Fisica - Termodinamica (6 Pomodori, 2.50h)
3. Programmazione - React Hooks (5 Pomodori, 2.08h)
4. Storia - Rinascimento (4 Pomodori, 1.67h)
5. Inglese - Grammatica (3 Pomodori, 1.25h)

## Streak

🔥 **12 giorni** di studio consecutivi!
```

Questo dashboard si **aggiorna automaticamente** ogni sera!

---

## 🔧 Funzionalità Principali

### ✅ Già Implementate (dopo sviluppo)

1. **Connessione API SiYuan**
   - Test connessione
   - List notebooks
   - Ricerca documenti

2. **Collegamento Documenti**
   - Link manuale documento → card
   - Icona SiYuan nelle card collegate

3. **Settings UI**
   - Configurazione token
   - Preferenze auto-tracking
   - Impostazioni export

### 🚧 In Sviluppo (Roadmap)

4. **Auto-Tracking** (Milestone 3)
   - Rilevamento automatico documenti SiYuan
   - Matching intelligente documento → card
   - Creazione automatica card

5. **Export Statistiche** (Milestone 4)
   - Export manuale
   - Export schedulato automatico
   - Template markdown personalizzabili

6. **Sync Bidirezionale** (Milestone 5)
   - Import task da SiYuan
   - Sync stato checkbox
   - Real-time updates via WebSocket

---

## 🎨 Workflow Consigliati

### Per Studenti Universitari

**Setup:**
- Board "Matematica", "Fisica", "Chimica", etc.
- Un notebook SiYuan per ogni materia
- Daily notes in SiYuan per review giornaliero

**Workflow giornaliero:**
1. Mattina: apri Daily Note, vedi statistiche ieri
2. Decidi cosa studiare oggi
3. Apri documento in SiYuan
4. Auto-tracking traccia il tempo
5. Sera: review automatico esportato in Daily Note

### Per Autodidatti

**Setup:**
- Board per progetto (es: "Imparare React", "Corso Machine Learning")
- Documenti SiYuan con note e codice
- Dashboard settimanale per monitorare progressi

**Workflow settimanale:**
1. Domenica: pianifica obiettivi settimana (X Pomodori per argomento)
2. Durante settimana: studia e lascia che PomodoroLogger tracci
3. Dashboard mostra progressi in tempo reale
4. Venerdì: review settimanale con statistiche dettagliate

### Per Preparazione Esami

**Setup:**
- Board "Esame [Nome]"
- Liste: "Da Studiare", "In Corso", "Fatto"
- Documento SiYuan "Piano di Studio Esame"

**Workflow:**
1. Crea piano di studio dettagliato in SiYuan con task
2. Import task in PomodoroLogger
3. Ogni argomento = 1 card con Pomodori stimati
4. Studia e completa Pomodori
5. Vedi progressi in tempo reale
6. Quando task → Done, checkbox si spunta in SiYuan

---

## 🔌 API Reference (per sviluppatori)

Se vuoi estendere l'integrazione o creare script custom:

### Esporre API PomodoroLogger

```typescript
// Esempio: endpoint per ottenere statistiche
app.get('/api/stats', async (req, res) => {
    const { timeframe } = req.query; // 'day' | 'week' | 'month'
    const stats = await getStats(timeframe);
    res.json(stats);
});
```

### Chiamare da script esterno

```bash
# Ottieni statistiche settimanali
curl http://localhost:POMODORO_PORT/api/stats?timeframe=week
```

### Usare in script Python

```python
import requests
import json

# Ottieni dati PomodoroLogger
response = requests.get('http://localhost:POMODORO_PORT/api/stats?timeframe=week')
stats = response.json()

# Processa dati
for board in stats['boards']:
    print(f"{board['name']}: {board['pomodoros']} Pomodori")
```

---

## 🛠️ Troubleshooting

### ❌ "Connessione fallita"

**Causa:** SiYuan non è in esecuzione o API non abilitata

**Soluzione:**
1. Verifica che SiYuan sia aperto
2. Verifica URL: `http://127.0.0.1:6806` (default)
3. Controlla che il token sia corretto
4. Prova a riavviare SiYuan

### ❌ "Documento non rilevato"

**Causa:** Window title non corrisponde al pattern

**Soluzione:**
1. Verifica che il titolo finestra sia "NomeDocumento - SiYuan"
2. Controlla impostazioni auto-tracking
3. Prova collegamento manuale documento → card

### ❌ "Export fallito"

**Causa:** Documento target non esiste o non hai permessi

**Soluzione:**
1. Verifica che il documento ID sia corretto
2. Controlla permessi sul notebook
3. Prova export manuale prima di configurare automatico

---

## 📚 Risorse

- **Proposta Completa:** [SIYUAN_INTEGRATION_PROPOSAL.md](./SIYUAN_INTEGRATION_PROPOSAL.md)
- **API SiYuan:** [https://github.com/siyuan-note/siyuan/blob/master/API.md](https://github.com/siyuan-note/siyuan/blob/master/API.md)
- **Architettura PomodoroLogger:** Vedi sezione "Explore" nella proposta
- **Security Audit:** [SECURITY_AUDIT.md](./SECURITY_AUDIT.md)

---

## 🤝 Contribuire

Vuoi aiutare a sviluppare questa integrazione?

1. **Fork il repository**
2. **Crea branch** per la funzionalità che vuoi implementare
3. **Segui la roadmap** in [SIYUAN_INTEGRATION_PROPOSAL.md](./SIYUAN_INTEGRATION_PROPOSAL.md)
4. **Testa** accuratamente
5. **Apri Pull Request**

**Priorità correnti:**
- [ ] Milestone 1: Setup Base
- [ ] Milestone 2: Collegamento Documenti
- [ ] Milestone 3: Auto-Tracking

---

## 💬 Feedback

Hai suggerimenti? Problemi? Idee?

- Apri un **Issue** su GitHub
- Contatta lo sviluppatore
- Contribuisci al codice!

---

**Buono studio! 📖🍅**
