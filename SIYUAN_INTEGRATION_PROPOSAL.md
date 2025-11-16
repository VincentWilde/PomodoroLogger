# Proposta di Integrazione PomodoroLogger + SiYuan

**Data:** 16 Novembre 2025
**Versione:** 1.0
**Autore:** Analisi tecnica per integrazione con SiYuan Note

---

## Indice

1. [Panoramica](#panoramica)
2. [Obiettivi dell'Integrazione](#obiettivi-dellintegrazione)
3. [Architettura Tecnica](#architettura-tecnica)
4. [Funzionalità Proposte](#funzionalità-proposte)
5. [Implementazione Dettagliata](#implementazione-dettagliata)
6. [Roadmap di Sviluppo](#roadmap-di-sviluppo)
7. [Esempi d'Uso](#esempi-duso)
8. [Considerazioni Tecniche](#considerazioni-tecniche)

---

## Panoramica

### Problema da Risolvere

Gli studenti che utilizzano **SiYuan** per organizzare note e conoscenze e **PomodoroLogger** per gestire il tempo hanno due sistemi separati:

- **SiYuan:** Note, documenti di studio, flashcard Anki embedded, obiettivi
- **PomodoroLogger:** Timer Pomodoro, Kanban board, statistiche tempo

**Mancanza:** Sincronizzazione tra attività pianificate e tempo effettivamente speso.

### Soluzione Proposta

Creare un'**integrazione bidirezionale offline-first** tra PomodoroLogger e SiYuan che permetta di:

1. ✅ **Collegare documenti SiYuan a task Kanban** in PomodoroLogger
2. ✅ **Tracciare automaticamente il tempo** speso su documenti SiYuan specifici
3. ✅ **Creare task** in PomodoroLogger direttamente da blocchi SiYuan
4. ✅ **Esportare statistiche Pomodoro** in documenti SiYuan per analisi
5. ✅ **Sincronizzare stato task** (To Do → In Progress → Done) tra i due sistemi
6. ✅ **Dashboard di studio** in SiYuan con metriche da PomodoroLogger

---

## Obiettivi dell'Integrazione

### Obiettivi Primari

1. **Tracciamento Automatico**
   - Quando studio un documento SiYuan, PomodoroLogger lo rileva automaticamente
   - Il tempo viene collegato alla card/board corretta

2. **Gestione Task Unificata**
   - Creo una task in SiYuan → appare in PomodoroLogger Kanban
   - Completo una Pomodoro → stato aggiornato in SiYuan

3. **Statistiche Centralizzate**
   - Esporto automaticamente statistiche di studio in SiYuan
   - Dashboard giornaliero/settimanale/mensile in SiYuan

4. **Offline-First**
   - Tutto funziona localmente (coerente con l'audit di sicurezza)
   - Nessun cloud, nessun server esterno
   - SiYuan API locale (localhost:6806)

### Obiettivi Secondari

5. **Supporto Anki**
   - Collegare sessioni Pomodoro a deck Anki specifici
   - Tracciare tempo speso su review flashcard

6. **Notifiche Intelligenti**
   - Promemoria da SiYuan quando è ora di studiare
   - Suggerimenti basati su obiettivi settimanali

---

## Architettura Tecnica

### Stack di Integrazione

```
┌─────────────────────────────────────────────────────────┐
│                   PomodoroLogger (Electron)             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │ Kanban Board │  │ Timer        │  │ Statistics   │  │
│  │ (NeDB)       │  │ (Pomodoro)   │  │ (History)    │  │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘  │
│         │                 │                 │          │
│         └─────────────────┴─────────────────┘          │
│                          │                             │
│                ┌─────────▼──────────┐                  │
│                │  SiYuan Connector  │ ← Nuovo Modulo   │
│                │  (IPC Handler)     │                  │
│                └─────────┬──────────┘                  │
└──────────────────────────┼──────────────────────────────┘
                           │ HTTP/WebSocket
                           │ localhost:6806
┌──────────────────────────▼──────────────────────────────┐
│                    SiYuan (Electron)                    │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │ Documents    │  │ Tasks        │  │ Attributes   │  │
│  │ (Markdown)   │  │ (Blocks)     │  │ (Custom)     │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  │
│                                                         │
│  API: http://127.0.0.1:6806                             │
│  Auth: Token (Settings → About)                         │
└─────────────────────────────────────────────────────────┘
```

### Componenti da Sviluppare

#### 1. **SiYuan Connector** (Main Process)

File: `/src/main/integrations/siyuan/SiYuanConnector.ts`

```typescript
class SiYuanConnector {
    private baseUrl = 'http://127.0.0.1:6806';
    private token: string;
    private enabled: boolean;

    // Connessione
    async connect(token: string): Promise<boolean>
    async testConnection(): Promise<boolean>

    // Notebook operations
    async listNotebooks(): Promise<Notebook[]>
    async getDocument(docId: string): Promise<Document>

    // Block operations
    async createTaskBlock(content: string, notebookId: string): Promise<string>
    async updateBlockAttribute(blockId: string, attrs: Record<string, any>): Promise<void>
    async getBlockAttributes(blockId: string): Promise<Record<string, any>>

    // Query
    async queryTaskBlocks(): Promise<Block[]>
    async searchDocumentsByTitle(title: string): Promise<Document[]>

    // Statistics export
    async exportPomodoroStats(data: PomodoroStats, docId: string): Promise<void>
}
```

#### 2. **Active Window Detector Extension** (Main Process)

File: `/src/main/monitor/siyuanDetector.ts`

```typescript
class SiYuanWindowDetector {
    // Rileva quando l'utente sta usando SiYuan
    detectActiveSiYuanDocument(windowTitle: string): {
        isSiYuan: boolean;
        documentTitle?: string;
        documentId?: string;
    }

    // Mappa il documento a una board/card
    async mapDocumentToCard(documentTitle: string): Promise<Card | null>
}
```

#### 3. **Sync Service** (Renderer Process)

File: `/src/renderer/integrations/siyuan/SiYuanSync.ts`

```typescript
class SiYuanSyncService {
    // Sync task da SiYuan a Kanban
    async syncTasksFromSiYuan(): Promise<void>

    // Export stats a SiYuan
    async exportStatsToSiYuan(boardId: string, targetDocId: string): Promise<void>

    // Bidirectional sync
    async syncCardToSiYuan(cardId: string): Promise<void>
    async syncSiYuanBlockToCard(blockId: string): Promise<void>
}
```

#### 4. **Settings UI** (Renderer Process)

File: `/src/renderer/components/Setting/SiYuanSettings.tsx`

```typescript
interface SiYuanSettingsProps {
    enabled: boolean;
    apiToken: string;
    syncInterval: number; // minuti
    autoTrackDocuments: boolean;
    defaultNotebook: string;
    statsDocumentId?: string;
}

const SiYuanSettings: React.FC = () => {
    // UI per configurare integrazione
    // - Enable/Disable
    // - API Token input
    // - Test connection button
    // - Select notebook per export stats
    // - Auto-tracking settings
}
```

---

## Funzionalità Proposte

### 📋 Funzionalità 1: Collegamento Documenti ↔ Task

**Caso d'uso:**
> Sto studiando "Algebra Lineare" in SiYuan. Voglio che il tempo speso sia tracciato nella card "Studio Matematica" nel mio Kanban.

**Implementazione:**

1. **UI in PomodoroLogger:**
   - Nella card Kanban, aggiungere campo "SiYuan Document ID"
   - Pulsante "Link SiYuan Document" apre dialog con ricerca documenti

2. **Database Schema:**
   ```typescript
   interface Card {
       // ... existing fields
       siyuanDocId?: string;          // ID documento collegato
       siyuanNotebookId?: string;     // Notebook di appartenenza
       siyuanAutoTrack?: boolean;     // Auto-tracking attivo
   }
   ```

3. **Behavior:**
   - Quando PomodoroLogger rileva finestra SiYuan con quel documento
   - Automaticamente associa il tempo alla card collegata
   - Icona SiYuan nella card per indicare collegamento

---

### 🤖 Funzionalità 2: Tracciamento Automatico

**Caso d'uso:**
> Apro il documento "Capitolo 5 - Derivate" in SiYuan. PomodoroLogger rileva automaticamente e suggerisce/crea una task.

**Implementazione:**

1. **Window Title Detection:**
   ```typescript
   // activeWinMonitor.ts - estensione
   const detectSiYuan = (window: ActiveWindow) => {
       // SiYuan window title format: "Document Title - SiYuan"
       const match = window.title.match(/^(.*) - SiYuan$/);
       if (match && window.owner.name.includes('SiYuan')) {
           return {
               isSiYuan: true,
               documentTitle: match[1]
           };
       }
       return { isSiYuan: false };
   };
   ```

2. **Smart Mapping:**
   - Cerca card esistente con `siyuanDocId` matching
   - Oppure cerca per similarità del titolo (fuzzy match)
   - Se non trovata: notifica utente e suggerisce creazione card

3. **Settings:**
   - `autoCreateCardFromSiYuanDoc`: true/false
   - `siyuanAutoTrackingEnabled`: true/false
   - `defaultBoardForSiYuanDocs`: board ID

---

### ➕ Funzionalità 3: Crea Task da SiYuan

**Caso d'uso:**
> In SiYuan scrivo una task list. Voglio esportarle nel Kanban di PomodoroLogger.

**Implementazione:**

#### Opzione A: Attributi Custom in SiYuan

```markdown
<!-- In SiYuan document -->
* [ ] Studiare capitolo 5
  {: custom-pomodoro-board="Studio" custom-pomodoro-list="To Do" custom-estimated-pomodoros="3"}
* [ ] Fare esercizi pagina 120
  {: custom-pomodoro-board="Studio" custom-estimated-pomodoros="2"}
```

**Sync Script:**
```typescript
// SiYuanSync.ts
async syncTasksFromSiYuan() {
    // 1. Query SiYuan per blocchi con attributo custom-pomodoro-board
    const sql = `
        SELECT * FROM blocks
        WHERE type = 't'
        AND attributes LIKE '%custom-pomodoro-board%'
    `;

    const blocks = await siyuanAPI.query(sql);

    // 2. Per ogni blocco, crea/aggiorna card in PomodoroLogger
    for (const block of blocks) {
        const attrs = await siyuanAPI.getBlockAttributes(block.id);
        const boardName = attrs['custom-pomodoro-board'];
        const listName = attrs['custom-pomodoro-list'] || 'To Do';

        // 3. Crea card se non esiste (usa block.id come riferimento)
        await this.createOrUpdateCard({
            title: block.content,
            boardName,
            listName,
            siyuanBlockId: block.id,
            estimatedPomodoros: attrs['custom-estimated-pomodoros']
        });
    }
}
```

#### Opzione B: Export Button in SiYuan Plugin

Sviluppare un plugin SiYuan che aggiunge pulsante "Export to PomodoroLogger":

```typescript
// SiYuan Plugin
plugin.addCommand({
    langKey: 'exportToPomodoroLogger',
    hotkey: '⌘⇧P',
    callback: async () => {
        const selectedBlocks = getSelectedBlocks();

        // Chiama API PomodoroLogger (via IPC locale)
        await fetch('http://127.0.0.1:POMODORO_PORT/api/import-tasks', {
            method: 'POST',
            body: JSON.stringify({
                tasks: selectedBlocks.map(b => ({
                    title: b.content,
                    content: b.markdown,
                    siyuanBlockId: b.id
                }))
            })
        });
    }
});
```

---

### 📊 Funzionalità 4: Export Statistiche a SiYuan

**Caso d'uso:**
> Ogni sera voglio vedere un report del tempo studiato, esportato automaticamente nel mio "Daily Note" di SiYuan.

**Implementazione:**

1. **Settings:**
   - `statsExportEnabled`: true/false
   - `statsExportTime`: "20:00" (orario export giornaliero)
   - `statsDocumentId`: ID del documento SiYuan target
   - `statsFormat`: "table" | "chart" | "both"

2. **Export Service:**
   ```typescript
   class StatisticsExporter {
       async exportDailyStats(date: Date) {
           // 1. Recupera statistiche da PomodoroLogger
           const stats = await this.getDailyStats(date);

           // 2. Formatta in Markdown per SiYuan
           const markdown = this.formatAsMarkdown(stats);

           // 3. Append al documento SiYuan
           await siyuanAPI.appendBlock({
               dataType: 'markdown',
               data: markdown,
               parentID: statsDocumentId
           });
       }

       formatAsMarkdown(stats: DailyStats): string {
           return `
## 📅 Studio del ${stats.date}

| Board | Pomodori | Tempo Totale | Efficienza |
|-------|----------|--------------|------------|
${stats.boards.map(b =>
    `| ${b.name} | ${b.pomodoros} | ${b.hours}h | ${b.efficiency}% |`
).join('\n')}

**Totale Pomodori:** ${stats.totalPomodoros}
**Tempo Totale:** ${stats.totalHours}h
**Applicazioni Più Usate:**
${stats.topApps.map((app, i) => `${i+1}. ${app.name} (${app.hours}h)`).join('\n')}

---
*Generato automaticamente da PomodoroLogger*
           `;
       }
   }
   ```

3. **Scheduled Task:**
   ```typescript
   // init.ts
   import schedule from 'node-schedule';

   if (settings.siyuan.statsExportEnabled) {
       // Ogni giorno alle 20:00
       schedule.scheduleJob('0 20 * * *', async () => {
           await statsExporter.exportDailyStats(new Date());
       });
   }
   ```

---

### 🔄 Funzionalità 5: Sincronizzazione Bidirezionale Task

**Caso d'uso:**
> Completo una task in SiYuan → si sposta automaticamente a "Done" in PomodoroLogger.
> Completo un Pomodoro in PomodoroLogger → checkbox si spunta in SiYuan.

**Implementazione:**

#### A. SiYuan → PomodoroLogger

```typescript
class SiYuanWatcher {
    private ws: WebSocket;

    async startWatching() {
        // SiYuan WebSocket API per change events
        this.ws = new WebSocket('ws://127.0.0.1:6806/ws');

        this.ws.on('message', (event) => {
            const data = JSON.parse(event);

            if (data.type === 'block-update') {
                this.handleBlockUpdate(data.blockId);
            }
        });
    }

    async handleBlockUpdate(blockId: string) {
        // 1. Ottieni attributi blocco aggiornato
        const attrs = await siyuanAPI.getBlockAttributes(blockId);

        // 2. Trova card corrispondente in PomodoroLogger
        const card = await findCardBySiYuanBlockId(blockId);

        if (!card) return;

        // 3. Aggiorna card
        if (attrs['checkbox-checked'] === 'true') {
            // Sposta card a "Done"
            await moveCardToList(card.id, 'done');
        }
    }
}
```

#### B. PomodoroLogger → SiYuan

```typescript
// Redux middleware per intercettare azioni
const siyuanSyncMiddleware = store => next => action => {
    const result = next(action);

    if (action.type === '[Card]MOVE_CARD') {
        const { cardId, toListId } = action.payload;
        const card = store.getState().cards[cardId];

        if (card.siyuanBlockId) {
            // Aggiorna stato in SiYuan
            siyuanSync.updateBlockCheckbox(
                card.siyuanBlockId,
                toListId === 'done'
            );
        }
    }

    return result;
};
```

---

### 📈 Funzionalità 6: Dashboard di Studio in SiYuan

**Caso d'uso:**
> Voglio un documento SiYuan "Dashboard Studio" che mostra grafici e metriche aggiornate in tempo reale.

**Implementazione:**

1. **Template Dashboard:**
   ```markdown
   # 📊 Dashboard Studio

   Ultimo aggiornamento: {timestamp}

   ## Questa Settimana

   {: custom-pomodoro-chart="week"}

   ## Obiettivi

   - [ ] 25 Pomodori di Matematica (completati: {math_pomodoros}/25)
   - [ ] 15 Pomodori di Fisica (completati: {physics_pomodoros}/15)
   - [ ] 10 Pomodori di Programmazione (completati: {cs_pomodoros}/10)

   ## Top 5 Documenti Studiati

   {: custom-pomodoro-top-docs="5"}

   ## Streak

   🔥 **{streak_days} giorni** di studio consecutivi!
   ```

2. **Chart Rendering:**

   SiYuan supporta widget custom. Possiamo creare un widget che:
   - Chiama API PomodoroLogger (localhost)
   - Genera grafici con Chart.js o ECharts
   - Embed nel documento SiYuan

   ```typescript
   // SiYuan Custom Widget
   class PomodoroChartWidget {
       async render(containerEl: HTMLElement, attrs: any) {
           const timeframe = attrs['custom-pomodoro-chart']; // 'week'

           // Fetch dati da PomodoroLogger
           const data = await fetch('http://127.0.0.1:POMODORO_PORT/api/stats', {
               method: 'POST',
               body: JSON.stringify({ timeframe })
           }).then(r => r.json());

           // Render chart
           const chart = echarts.init(containerEl);
           chart.setOption({
               title: { text: 'Pomodori questa settimana' },
               xAxis: { data: data.days },
               yAxis: {},
               series: [{
                   type: 'bar',
                   data: data.pomodoros
               }]
           });
       }
   }
   ```

---

## Implementazione Dettagliata

### Fase 1: Setup Connessione SiYuan

#### Step 1.1: Aggiungere Dipendenze

```bash
npm install axios ws
npm install --save-dev @types/ws
```

#### Step 1.2: Creare SiYuanConnector

**File: `/src/main/integrations/siyuan/SiYuanConnector.ts`**

```typescript
import axios, { AxiosInstance } from 'axios';

export interface SiYuanConfig {
    baseUrl: string;
    token: string;
    timeout?: number;
}

export interface SiYuanNotebook {
    id: string;
    name: string;
    icon: string;
    sort: number;
    closed: boolean;
}

export interface SiYuanBlock {
    id: string;
    type: string;
    content: string;
    markdown: string;
    parent_id: string;
}

export class SiYuanConnector {
    private client: AxiosInstance;
    private config: SiYuanConfig;

    constructor(config: SiYuanConfig) {
        this.config = config;
        this.client = axios.create({
            baseURL: config.baseUrl,
            timeout: config.timeout || 5000,
            headers: {
                'Authorization': `Token ${config.token}`,
                'Content-Type': 'application/json'
            }
        });
    }

    /**
     * Test connection to SiYuan API
     */
    async testConnection(): Promise<boolean> {
        try {
            const result = await this.listNotebooks();
            return result.length >= 0;
        } catch (error) {
            console.error('SiYuan connection failed:', error);
            return false;
        }
    }

    /**
     * List all notebooks
     */
    async listNotebooks(): Promise<SiYuanNotebook[]> {
        const response = await this.client.post('/api/notebook/lsNotebooks');
        if (response.data.code !== 0) {
            throw new Error(response.data.msg);
        }
        return response.data.data.notebooks;
    }

    /**
     * Create a task block in specified notebook
     */
    async createTaskBlock(params: {
        notebookId: string;
        parentId: string;
        content: string;
        attributes?: Record<string, string>;
    }): Promise<string> {
        // 1. Insert block
        const insertResponse = await this.client.post('/api/block/appendBlock', {
            dataType: 'markdown',
            data: `* [ ] ${params.content}`,
            parentID: params.parentId
        });

        if (insertResponse.data.code !== 0) {
            throw new Error(insertResponse.data.msg);
        }

        const blockId = insertResponse.data.data[0].doOperations[0].id;

        // 2. Set custom attributes if provided
        if (params.attributes) {
            await this.setBlockAttributes(blockId, params.attributes);
        }

        return blockId;
    }

    /**
     * Set custom attributes on a block
     */
    async setBlockAttributes(
        blockId: string,
        attributes: Record<string, string>
    ): Promise<void> {
        const response = await this.client.post('/api/attr/setBlockAttrs', {
            id: blockId,
            attrs: attributes
        });

        if (response.data.code !== 0) {
            throw new Error(response.data.msg);
        }
    }

    /**
     * Get block attributes
     */
    async getBlockAttributes(blockId: string): Promise<Record<string, string>> {
        const response = await this.client.post('/api/attr/getBlockAttrs', {
            id: blockId
        });

        if (response.data.code !== 0) {
            throw new Error(response.data.msg);
        }

        return response.data.data;
    }

    /**
     * Query blocks using SQL
     */
    async querySQL(sql: string): Promise<any[]> {
        const response = await this.client.post('/api/query/sql', {
            stmt: sql
        });

        if (response.data.code !== 0) {
            throw new Error(response.data.msg);
        }

        return response.data.data;
    }

    /**
     * Append markdown content to a document
     */
    async appendToDocument(docId: string, markdown: string): Promise<void> {
        const response = await this.client.post('/api/block/appendBlock', {
            dataType: 'markdown',
            data: markdown,
            parentID: docId
        });

        if (response.data.code !== 0) {
            throw new Error(response.data.msg);
        }
    }

    /**
     * Create a new document with markdown content
     */
    async createDocument(params: {
        notebookId: string;
        path: string;
        markdown: string;
    }): Promise<string> {
        const response = await this.client.post('/api/filetree/createDocWithMd', {
            notebook: params.notebookId,
            path: params.path,
            markdown: params.markdown
        });

        if (response.data.code !== 0) {
            throw new Error(response.data.msg);
        }

        return response.data.data;
    }

    /**
     * Search documents by title
     */
    async searchDocuments(query: string): Promise<SiYuanBlock[]> {
        const sql = `
            SELECT * FROM blocks
            WHERE type = 'd'
            AND content LIKE '%${query}%'
            LIMIT 20
        `;
        return this.querySQL(sql);
    }

    /**
     * Get tasks with custom pomodoro attributes
     */
    async getPomodoroTasks(): Promise<any[]> {
        const sql = `
            SELECT b.*, a.name as attr_name, a.value as attr_value
            FROM blocks b
            LEFT JOIN attributes a ON b.id = a.block_id
            WHERE b.type = 't'
            AND (
                a.name LIKE 'custom-pomodoro-%'
                OR a.name = 'custom-estimated-pomodoros'
            )
        `;
        return this.querySQL(sql);
    }
}
```

#### Step 1.3: Aggiungere IPC Handlers

**File: `/src/main/ipc/siyuanIpc.ts`**

```typescript
import { ipcMain } from 'electron';
import { SiYuanConnector } from '../integrations/siyuan/SiYuanConnector';

let connector: SiYuanConnector | null = null;

export function initializeSiYuanIpc() {
    // Connect to SiYuan
    ipcMain.handle('siyuan:connect', async (event, config) => {
        try {
            connector = new SiYuanConnector(config);
            const success = await connector.testConnection();
            return { success };
        } catch (error) {
            return { success: false, error: error.message };
        }
    });

    // List notebooks
    ipcMain.handle('siyuan:listNotebooks', async () => {
        if (!connector) throw new Error('Not connected to SiYuan');
        return await connector.listNotebooks();
    });

    // Create task
    ipcMain.handle('siyuan:createTask', async (event, params) => {
        if (!connector) throw new Error('Not connected to SiYuan');
        return await connector.createTaskBlock(params);
    });

    // Query tasks
    ipcMain.handle('siyuan:getPomodoroTasks', async () => {
        if (!connector) throw new Error('Not connected to SiYuan');
        return await connector.getPomodoroTasks();
    });

    // Export stats
    ipcMain.handle('siyuan:exportStats', async (event, params) => {
        if (!connector) throw new Error('Not connected to SiYuan');
        const { docId, markdown } = params;
        return await connector.appendToDocument(docId, markdown);
    });

    // Search documents
    ipcMain.handle('siyuan:searchDocuments', async (event, query) => {
        if (!connector) throw new Error('Not connected to SiYuan');
        return await connector.searchDocuments(query);
    });
}

// Call in main/init.ts
// import { initializeSiYuanIpc } from './ipc/siyuanIpc';
// app.on('ready', () => {
//     initializeSiYuanIpc();
// });
```

---

### Fase 2: Estendere Database Schema

#### Step 2.1: Aggiornare Card Interface

**File: `/src/renderer/components/Kanban/type.d.ts`**

```typescript
export interface Card {
    _id: string;
    title: string;
    content: string;
    sessionIds: string[];
    spentTimeInHour: {
        estimated: number;
        actual: number;
    };
    createdTime?: number;

    // ⬇️ Nuovi campi per integrazione SiYuan
    siyuan?: {
        blockId?: string;           // ID del blocco SiYuan collegato
        documentId?: string;        // ID del documento SiYuan
        notebookId?: string;        // ID del notebook SiYuan
        autoTrack?: boolean;        // Auto-tracking attivo
        lastSyncTime?: number;      // Timestamp ultimo sync
    };
}
```

#### Step 2.2: Aggiornare Settings Interface

**File: `/src/renderer/components/Timer/type.d.ts`**

```typescript
export interface Setting {
    // ... existing fields

    // ⬇️ Nuove impostazioni SiYuan
    siyuan?: {
        enabled: boolean;
        apiToken: string;
        baseUrl?: string;           // Default: http://127.0.0.1:6806

        // Auto-tracking
        autoTrackDocuments: boolean;
        autoCreateCards: boolean;
        defaultBoardId?: string;

        // Stats export
        statsExportEnabled: boolean;
        statsExportTime: string;    // HH:mm format
        statsDocumentId?: string;
        statsNotebookId?: string;
        statsFormat: 'table' | 'chart' | 'both';

        // Sync
        syncInterval: number;        // minuti
        bidirectionalSync: boolean;
        lastSyncTime?: number;
    };
}
```

---

### Fase 3: UI per Configurazione

#### Step 3.1: SiYuan Settings Panel

**File: `/src/renderer/components/Setting/SiYuanSettingsPanel.tsx`**

```typescript
import React, { useState, useEffect } from 'react';
import { Card, Switch, Input, Button, Select, TimePicker, message } from 'antd';
import { CheckCircleOutlined, CloseCircleOutlined } from '@ant-design/icons';

const { ipcRenderer } = window.require('electron');

export const SiYuanSettingsPanel: React.FC = () => {
    const [config, setConfig] = useState({
        enabled: false,
        apiToken: '',
        baseUrl: 'http://127.0.0.1:6806',
        autoTrackDocuments: true,
        autoCreateCards: false,
        statsExportEnabled: false,
        statsExportTime: '20:00',
        syncInterval: 5
    });

    const [connectionStatus, setConnectionStatus] = useState<'unknown' | 'connected' | 'error'>('unknown');
    const [notebooks, setNotebooks] = useState([]);

    const testConnection = async () => {
        try {
            const result = await ipcRenderer.invoke('siyuan:connect', {
                baseUrl: config.baseUrl,
                token: config.apiToken
            });

            if (result.success) {
                setConnectionStatus('connected');
                message.success('Connessione a SiYuan riuscita!');

                // Load notebooks
                const notebooks = await ipcRenderer.invoke('siyuan:listNotebooks');
                setNotebooks(notebooks);
            } else {
                setConnectionStatus('error');
                message.error('Connessione fallita: ' + result.error);
            }
        } catch (error) {
            setConnectionStatus('error');
            message.error('Errore di connessione: ' + error.message);
        }
    };

    return (
        <div style={{ padding: 24 }}>
            <h2>⚡ Integrazione SiYuan</h2>

            <Card title="Connessione" style={{ marginBottom: 16 }}>
                <div style={{ marginBottom: 16 }}>
                    <Switch
                        checked={config.enabled}
                        onChange={(enabled) => setConfig({ ...config, enabled })}
                    />
                    <span style={{ marginLeft: 8 }}>Abilita integrazione SiYuan</span>
                </div>

                <div style={{ marginBottom: 16 }}>
                    <label>Base URL:</label>
                    <Input
                        value={config.baseUrl}
                        onChange={(e) => setConfig({ ...config, baseUrl: e.target.value })}
                        placeholder="http://127.0.0.1:6806"
                        disabled={!config.enabled}
                    />
                </div>

                <div style={{ marginBottom: 16 }}>
                    <label>API Token:</label>
                    <Input.Password
                        value={config.apiToken}
                        onChange={(e) => setConfig({ ...config, apiToken: e.target.value })}
                        placeholder="Trova in SiYuan → Settings → About"
                        disabled={!config.enabled}
                    />
                </div>

                <Button
                    type="primary"
                    onClick={testConnection}
                    disabled={!config.enabled || !config.apiToken}
                    icon={connectionStatus === 'connected' ?
                        <CheckCircleOutlined /> :
                        <CloseCircleOutlined />
                    }
                >
                    Test Connessione
                </Button>

                {connectionStatus === 'connected' && (
                    <div style={{ marginTop: 8, color: 'green' }}>
                        ✅ Connesso a SiYuan
                    </div>
                )}
            </Card>

            <Card title="Auto-Tracking" style={{ marginBottom: 16 }}>
                <div style={{ marginBottom: 16 }}>
                    <Switch
                        checked={config.autoTrackDocuments}
                        onChange={(autoTrack) => setConfig({
                            ...config,
                            autoTrackDocuments: autoTrack
                        })}
                        disabled={!config.enabled}
                    />
                    <span style={{ marginLeft: 8 }}>
                        Traccia automaticamente documenti SiYuan
                    </span>
                    <div style={{ fontSize: 12, color: '#666', marginTop: 4 }}>
                        Quando apri un documento SiYuan, il tempo sarà collegato
                        automaticamente alla card corrispondente
                    </div>
                </div>

                <div>
                    <Switch
                        checked={config.autoCreateCards}
                        onChange={(autoCreate) => setConfig({
                            ...config,
                            autoCreateCards: autoCreate
                        })}
                        disabled={!config.enabled}
                    />
                    <span style={{ marginLeft: 8 }}>
                        Crea automaticamente card per nuovi documenti
                    </span>
                </div>
            </Card>

            <Card title="Export Statistiche" style={{ marginBottom: 16 }}>
                <div style={{ marginBottom: 16 }}>
                    <Switch
                        checked={config.statsExportEnabled}
                        onChange={(enabled) => setConfig({
                            ...config,
                            statsExportEnabled: enabled
                        })}
                        disabled={!config.enabled}
                    />
                    <span style={{ marginLeft: 8 }}>
                        Esporta statistiche automaticamente a SiYuan
                    </span>
                </div>

                <div style={{ marginBottom: 16 }}>
                    <label>Orario export giornaliero:</label>
                    <TimePicker
                        format="HH:mm"
                        disabled={!config.enabled || !config.statsExportEnabled}
                    />
                </div>

                <div>
                    <label>Documento target:</label>
                    <Select
                        placeholder="Seleziona documento SiYuan"
                        disabled={!config.enabled || !config.statsExportEnabled}
                        style={{ width: '100%' }}
                    >
                        {/* Populate with documents */}
                    </Select>
                </div>
            </Card>

            <Button type="primary" size="large">
                Salva Impostazioni
            </Button>
        </div>
    );
};
```

#### Step 3.2: Integrare nel Settings esistente

**File: `/src/renderer/components/Setting/Setting.tsx`**

```typescript
// Aggiungere tab "SiYuan"
import { SiYuanSettingsPanel } from './SiYuanSettingsPanel';

// Nel render:
<Tabs>
    {/* ... existing tabs */}
    <TabPane tab="⚡ SiYuan" key="siyuan">
        <SiYuanSettingsPanel />
    </TabPane>
</Tabs>
```

---

### Fase 4: Auto-Tracking Documenti SiYuan

#### Step 4.1: Estendere Active Window Monitor

**File: `/src/renderer/monitor/activeWinMonitor.ts`**

```typescript
// Aggiungere rilevamento SiYuan
const detectSiYuanDocument = (activeWin: ActiveWindow) => {
    // SiYuan window titles: "Document Title - SiYuan"
    const siyuanMatch = activeWin.title.match(/^(.*)\s+-\s+SiYuan$/);

    if (siyuanMatch && activeWin.owner.name.toLowerCase().includes('siyuan')) {
        return {
            isSiYuan: true,
            documentTitle: siyuanMatch[1].trim(),
            app: 'SiYuan'
        };
    }

    return { isSiYuan: false };
};

// Nel listener del monitor:
class Monitor {
    listener(e: any, data: ActiveWindow) {
        // ... existing code

        // ⬇️ Nuovo: rilevamento SiYuan
        const siyuanInfo = detectSiYuanDocument(data);

        if (siyuanInfo.isSiYuan && settings.siyuan?.autoTrackDocuments) {
            this.handleSiYuanDocument(siyuanInfo.documentTitle);
        }

        // ... rest of existing code
    }

    async handleSiYuanDocument(documentTitle: string) {
        // 1. Cerca card esistente collegata a questo documento
        const card = await this.findCardByDocument(documentTitle);

        if (card) {
            // 2. Se trovata, assicurati che sia la card attiva
            store.dispatch(setActiveCard(card._id));
        } else if (settings.siyuan?.autoCreateCards) {
            // 3. Se non trovata e auto-create abilitato, crea nuova card
            const newCard = await this.createCardFromSiYuanDocument(documentTitle);
            store.dispatch(setActiveCard(newCard._id));

            // Mostra notifica
            new Notification('Nuova card creata', {
                body: `Card "${documentTitle}" creata da documento SiYuan`
            });
        }
    }

    async findCardByDocument(title: string): Promise<Card | null> {
        const cards = Object.values(store.getState().cards);

        // Exact match on siyuan document title
        const exactMatch = cards.find(c =>
            c.siyuan?.documentId && c.title === title
        );

        if (exactMatch) return exactMatch;

        // Fuzzy match on title
        const fuzzyMatch = cards.find(c =>
            this.similarity(c.title, title) > 0.8
        );

        return fuzzyMatch || null;
    }

    async createCardFromSiYuanDocument(title: string): Promise<Card> {
        // Search SiYuan for document
        const docs = await ipcRenderer.invoke('siyuan:searchDocuments', title);

        const doc = docs[0]; // Take first match

        // Create card with SiYuan link
        const card = await cardActions.addCard(
            title,
            `Collegato a documento SiYuan: ${title}`,
            settings.siyuan.defaultBoardId,
            '',
            {
                siyuan: {
                    documentId: doc?.id,
                    autoTrack: true,
                    lastSyncTime: Date.now()
                }
            }
        );

        return card;
    }

    // Levenshtein distance for fuzzy matching
    similarity(s1: string, s2: string): number {
        // Implementation omitted for brevity
        // Use library like 'string-similarity'
    }
}
```

---

## Roadmap di Sviluppo

### Milestone 1: Setup Base (Settimana 1-2)

**Obiettivi:**
- ✅ Setup SiYuanConnector con API base
- ✅ IPC handlers per comunicazione
- ✅ Settings UI per configurazione
- ✅ Test connessione funzionante

**Deliverables:**
- Connessione funzionante a SiYuan API
- UI per inserire token e testare connessione
- Documentazione setup iniziale

---

### Milestone 2: Collegamento Documenti (Settimana 3-4)

**Obiettivi:**
- ✅ Estendere schema Card con campi SiYuan
- ✅ UI per collegare documento SiYuan a card
- ✅ Dialog di ricerca documenti
- ✅ Icona/badge per card collegate

**Deliverables:**
- Pulsante "Link SiYuan Document" nelle card
- Ricerca e selezione documenti
- Visualizzazione collegamento nella card

---

### Milestone 3: Auto-Tracking (Settimana 5-6)

**Obiettivi:**
- ✅ Rilevamento finestra SiYuan attiva
- ✅ Matching automatico documento → card
- ✅ Creazione automatica card (opzionale)
- ✅ Notifiche intelligenti

**Deliverables:**
- Auto-tracking funzionante
- Settings per configurare comportamento
- Fuzzy matching per miglior UX

---

### Milestone 4: Export Statistiche (Settimana 7-8)

**Obiettivi:**
- ✅ Export manuale statistiche
- ✅ Export automatico schedulato
- ✅ Formattazione Markdown per SiYuan
- ✅ Grafici/tabelle nelle note

**Deliverables:**
- Pulsante "Export to SiYuan" in Statistics
- Scheduled export notturno
- Template markdown configurabili

---

### Milestone 5: Sincronizzazione Bidirezionale (Settimana 9-10)

**Obiettivi:**
- ✅ Sync task da SiYuan a PomodoroLogger
- ✅ Sync stato card a SiYuan
- ✅ WebSocket per real-time updates
- ✅ Conflict resolution

**Deliverables:**
- Import task da SiYuan
- Checkbox sync bidirezionale
- Gestione conflitti

---

### Milestone 6: Dashboard & Polish (Settimana 11-12)

**Obiettivi:**
- ✅ Dashboard SiYuan con widget
- ✅ Grafici interattivi
- ✅ Testing completo
- ✅ Documentazione utente

**Deliverables:**
- Template dashboard completo
- Widget custom per SiYuan
- User guide e FAQ

---

## Esempi d'Uso

### Scenario 1: Studente di Matematica

**Setup:**
1. In SiYuan ho un notebook "Matematica" con documenti:
   - "Algebra Lineare - Capitolo 1"
   - "Algebra Lineare - Capitolo 2"
   - "Calcolo - Derivate"

2. In PomodoroLogger creo board "Studio Matematica" con liste:
   - To Do
   - In Progress
   - Done

**Workflow:**

**Lunedì mattina:**
```
1. Apro SiYuan → "Algebra Lineare - Capitolo 1"
2. PomodoroLogger rileva automaticamente
3. Chiede: "Creare card per 'Algebra Lineare - Capitolo 1'?"
4. Accetto → card creata in "To Do"
5. Avvio timer Pomodoro (25 min)
6. Studio concentrato
7. Timer finisce → card si sposta automaticamente a "Done"
8. Tempo registrato: 25 min su "Algebra Lineare - Capitolo 1"
```

**Sera:**
```
9. Alle 20:00 export automatico a SiYuan
10. Nel mio "Daily Note" appare:

## 📅 Studio del 16 Novembre 2025

| Documento | Pomodori | Tempo |
|-----------|----------|-------|
| Algebra Lineare - Cap 1 | 3 | 1.25h |
| Calcolo - Derivate | 2 | 0.83h |

**Totale:** 5 Pomodori, 2.08h di studio
```

---

### Scenario 2: Preparazione Esame

**Setup:**
In SiYuan creo documento "Piano Studio Esame Fisica":

```markdown
# Piano Studio Esame Fisica

## Argomenti da studiare

* [ ] Meccanica Newtoniana
  {: custom-pomodoro-board="Fisica" custom-estimated-pomodoros="5"}
* [ ] Termodinamica
  {: custom-pomodoro-board="Fisica" custom-estimated-pomodoros="4"}
* [ ] Elettromagnetismo
  {: custom-pomodoro-board="Fisica" custom-estimated-pomodoros="6"}
```

**Workflow:**

```
1. In PomodoroLogger: click "Sync from SiYuan"
2. Le 3 task vengono importate nella board "Fisica"
3. Ogni task mostra: "Stimato: X Pomodori"
4. Inizio a studiare Meccanica Newtoniana
5. Ogni Pomodoro completato:
   - Incrementa "Actual time" nella card
   - Aggiorna attributo in SiYuan (custom-actual-pomodoros)
6. Quando finisco tutti i Pomodori di Meccanica:
   - Card → Done in PomodoroLogger
   - Checkbox si spunta in SiYuan ✅
```

---

### Scenario 3: Dashboard Settimanale

In SiYuan creo "Dashboard Studio":

```markdown
# 📊 Dashboard Studio

{: custom-pomodoro-widget="week-chart"}

## Obiettivi Settimanali

{: custom-pomodoro-goals}

## Documenti Più Studiati

{: custom-pomodoro-top-docs="10"}
```

Il widget chiama API PomodoroLogger e renderizza grafici live.

---

## Considerazioni Tecniche

### Sicurezza e Privacy

✅ **Conforme con Security Audit:**
- Connessione solo localhost (127.0.0.1:6806)
- Nessun cloud, nessun server esterno
- Token salvato localmente (encrypted storage)
- Disabilitabile completamente

### Performance

**Ottimizzazioni:**
- Debounce su window detection (non controllare ogni millisecondo)
- Cache dei documenti SiYuan
- Batch updates per sync
- WebSocket per real-time invece di polling

### Compatibilità

**Versioni SiYuan supportate:**
- SiYuan >= 2.8.0 (API stabile)

**Sistemi operativi:**
- macOS ✅
- Windows ✅
- Linux ✅

### Testing

**Test da implementare:**
1. Unit tests per SiYuanConnector
2. Integration tests per sync
3. E2E tests per workflow completi
4. Performance tests (1000+ cards)

---

## Alternative e Estensioni Future

### Integrazione Anki

Possibile estensione per tracciare tempo su review Anki:

```typescript
// Rilevare finestra Anki
const ankiMatch = activeWin.title.match(/^(.*) - Anki$/);

if (ankiMatch) {
    const deckName = ankiMatch[1];
    // Traccia tempo su deck specifico
    await trackAnkiDeck(deckName);
}
```

### Plugin SiYuan Dedicato

Sviluppare plugin SiYuan ufficiale che:
- Mostra timer Pomodoro direttamente in SiYuan
- Pulsanti rapidi per creare task
- Widget embedded con statistiche

### API REST per PomodoroLogger

Esporre API REST locale per permettere integrazioni da:
- Script Python per data analysis
- Alfred workflows
- Raycast extensions
- Altri strumenti di produttività

---

## Conclusioni

Questa integrazione trasforma PomodoroLogger e SiYuan in un **sistema unificato di studio e produttività** perfetto per studenti e professionisti.

**Benefici chiave:**
1. ✅ Workflow semplificato (un'unica fonte di verità)
2. ✅ Tracciamento automatico del tempo
3. ✅ Statistiche dettagliate centralizzate
4. ✅ Motivazione aumentata (visualizzare progressi)
5. ✅ Completamente offline e privacy-first

**Prossimi passi:**
1. Review questa proposta
2. Prioritizzare le funzionalità
3. Iniziare con Milestone 1
4. Iterare in base a feedback

---

**Domande? Feedback? Discussione aperta! 🚀**
