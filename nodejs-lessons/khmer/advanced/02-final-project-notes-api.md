# កម្រិតខ្ពស់ ០២: គម្រោងចុងក្រោយ — Notes REST API

## ពន្យល់ឱ្យងាយយល់

នៅក្នុងមេរៀននេះ យើងនឹងបូកបញ្ចូលចំណេះដឹងទាំងអស់ដែលបានរៀនកន្លងមក — **Express.js**, **ES Modules**, **`fs/promises`**, **Async/Await**, **Validation**, និង **Error Handling** — ដើម្បីបង្កើតកម្មវិធីពិតប្រាកដមួយគឺ **Notes REST API** (ប្រព័ន្ធគ្រប់គ្រងកំណត់ត្រា)។

ស្រមៃថា API នេះគឺជា **សៀវភៅកំណត់ត្រាឌីជីថល** ដែលរក្សាទុកទិន្នន័យក្នុងឯកសារ `notes.json` ជំនួសឱ្យការទុកក្នុង Memory (ដូច្នេះទោះបីអ្នកបិទ Server ហើយបើកវិញ កំណត់ត្រារបស់អ្នកនៅតែមានដដែល!)។ វាគាំទ្រមុខងារ **CRUD** ពេញលេញ៖
- **C**reate (`POST /notes`): បង្កើតកំណត់ត្រាថ្មី
- **R**ead (`GET /notes` និង `GET /notes/:id`): មើលកំណត់ត្រាទាំងអស់ ឬតាម ID
- **U**pdate (`PATCH /notes/:id`): កែប្រែកំណត់ត្រា
- **D**elete (`DELETE /notes/:id`): លុបកំណត់ត្រា

---

## ឧទាហរណ៍កូដជាជំហានៗ

### ឧទាហរណ៍ទី ១: បង្កើត Module គ្រប់គ្រងទិន្នន័យ (`storage.js`)

យើងបំបែកកូដអាន និងសរសេរឯកសារ `notes.json` ទៅក្នុង `storage.js` ដើម្បីឱ្យ `server.js` ស្អាត និងងាយអាន៖

```js
// storage.js
import { readFile, writeFile } from "fs/promises";

const DATA_FILE = "./notes.json";

// អានកំណត់ត្រាទាំងអស់ពី notes.json (បើមិនទាន់មានឯកសារ ត្រឡប់ [])
export async function loadNotes() {
  try {
    const raw = await readFile(DATA_FILE, "utf-8");
    return JSON.parse(raw);
  } catch {
    return [];
  }
}

// រក្សាទុក Array កំណត់ត្រាទៅក្នុង notes.json
export async function saveNotes(notes) {
  await writeFile(DATA_FILE, JSON.stringify(notes, null, 2), "utf-8");
}
```

### ឧទាហរណ៍ទី ២: បង្កើត CRUD Routes ពេញលេញក្នុង `server.js`

ឥឡូវនេះ យើងប្រើ `loadNotes` និង `saveNotes` នៅក្នុង Express Routes ទាំងអស់៖

```js
// server.js
import express from "express";
import { loadNotes, saveNotes } from "./storage.js";

const app = express();
const PORT = 4000;

app.use(express.json());

// ១. Read: ទាញកំណត់ត្រាទាំងអស់ (គាំទ្រការស្វែងរក ?q=...)
app.get("/notes", async (req, res, next) => {
  try {
    let notes = await loadNotes();
    const query = req.query.q?.toLowerCase();
    if (query) {
      notes = notes.filter((n) => n.title.toLowerCase().includes(query));
    }
    res.json(notes);
  } catch (err) {
    next(err);
  }
});

// ២. Create: បង្កើតកំណត់ត្រាថ្មី
app.post("/notes", async (req, res, next) => {
  try {
    const { title, content } = req.body || {};
    if (!title?.trim()) {
      return res.status(400).json({ error: "ត្រូវការចំណងជើង (title)" });
    }

    const notes = await loadNotes();
    const newNote = {
      id: Date.now(),
      title: title.trim(),
      content: content?.trim() || "",
      createdAt: new Date().toISOString(),
    };

    notes.push(newNote);
    await saveNotes(notes);
    res.status(201).json(newNote);
  } catch (err) {
    next(err);
  }
});

// ៣. Update: កែប្រែកំណត់ត្រាតាម ID
app.patch("/notes/:id", async (req, res, next) => {
  try {
    const id = Number(req.params.id);
    const { title, content } = req.body || {};
    const notes = await loadNotes();

    const note = notes.find((n) => n.id === id);
    if (!note) {
      return res.status(404).json({ error: "រកមិនឃើញកំណត់ត្រានេះទេ" });
    }

    if (title !== undefined) note.title = title.trim();
    if (content !== undefined) note.content = content.trim();
    note.updatedAt = new Date().toISOString();

    await saveNotes(notes);
    res.json(note);
  } catch (err) {
    next(err);
  }
});

// ៤. Delete: លុបកំណត់ត្រាតាម ID
app.delete("/notes/:id", async (req, res, next) => {
  try {
    const id = Number(req.params.id);
    const notes = await loadNotes();
    const filtered = notes.filter((n) => n.id !== id);

    if (filtered.length === notes.length) {
      return res.status(404).json({ error: "រកមិនឃើញកំណត់ត្រានេះទេ" });
    }

    await saveNotes(filtered);
    res.json({ success: true, message: "បានលុបកំណត់ត្រាដោយជោគជ័យ" });
  } catch (err) {
    next(err);
  }
});

// Error Handler រួម
app.use((err, req, res, next) => {
  console.error(err);
  res.status(500).json({ error: "មានបញ្ហានៅក្នុង Server" });
});

app.listen(PORT, () => {
  console.log(`Notes API កំពុងដំណើរការនៅ http://localhost:${PORT}`);
});
```

### ឧទាហរណ៍ទី ៣: សាកល្បង API ជាមួយ `curl` ក្នុង Terminal

```bash
# បង្កើតកំណត់ត្រាថ្មី (POST)
curl -X POST http://localhost:4000/notes \
  -H "Content-Type: application/json" \
  -d '{"title":"កំណត់ត្រាដំបូង","content":"Node.js ពិតជាអស្ចារ្យ!"}'

# មើលកំណត់ត្រាទាំងអស់ (GET)
curl http://localhost:4000/notes
```

---

## សេចក្តីសង្ខេបគោលគំនិតសំខាន់ៗ

- **CRUD Operations**: មូលដ្ឋានគ្រឹះនៃ REST API (Create = `POST`, Read = `GET`, Update = `PATCH`/`PUT`, Delete = `DELETE`)។
- **Separation of Concerns**: បំបែកការគ្រប់គ្រងទិន្នន័យ (`storage.js`) ចេញពី HTTP Routes (`server.js`) ដើម្បីងាយស្រួលផ្លាស់ប្តូរទៅ Database ពិត (ដូចជា SQLite) នៅពេលក្រោយ។
- **Data Persistence**: រក្សាទុកទិន្នន័យក្នុងឯកសារ `notes.json` ដើម្បីកុំឱ្យបាត់បង់ពេល Server Restart។
- **`try / catch` + `next(err)`**: ការពារកុំឱ្យ Server គាំងពេលមានបញ្ហាអាន/សរសេរឯកសារ។

---

## កំហុសឆ្គងញឹកញាប់ និងគន្លឹះ (Common Mistakes / Tips)

> **Tip:** ការប្រើ `Date.now()` ជា ID គឺងាយស្រួលសម្រាប់គម្រោងសិក្សា ប៉ុន្តែក្នុងគម្រោងពិតគួរប្រើ `crypto.randomUUID()` (មានស្រាប់ក្នុង Node.js) ឬ Database Auto-Increment ID ដើម្បីកុំឱ្យជាន់ ID គ្នា។

- **កំហុសទី ១: ភ្លេចបម្លែង `req.params.id` ទៅជាលេខ**
  - `req.params.id` តែងតែជា String (ឧ. `"1710000000"`)។ បើ ID ក្នុង `notes.json` ជាលេខ ការប្រៀបធៀប `n.id === req.params.id` នឹងចេញ `false` រហូត! ត្រូវប្រើ `Number(req.params.id)`។
- **កំហុសទី ២: មិនបានពិនិត្យ `if (!note)` មុនកែប្រែ**
  - បើអ្នកប្រើប្រាស់ផ្ញើ `PATCH /notes/999` ដែលមិនមាន ID នោះ ហើយអ្នកមិនបាន `return res.status(404)...` ទេ កូដនឹងគាំង (`Cannot set properties of undefined`)។
- **កំហុសទី ៣: ប្រើ JSON file សម្រាប់អ្នកប្រើប្រាស់ច្រើនព្រមគ្នា**
  - ការរក្សាទុកក្នុង `.json` សមស្របសម្រាប់គម្រោងតូច ឬសិក្សាប៉ុណ្ណោះ។ សម្រាប់ប្រព័ន្ធធំ គួរប្រើ Database ពិតដូចជា **SQLite** ឬ **PostgreSQL**។

---

## លំហាត់អនុវត្ត

1. បង្កើតគម្រោង `notes-api` ដោយដំឡើង `express` និងបង្កើត `storage.js` និង `server.js` ដូចឧទាហរណ៍ខាងលើ។
2. បន្ថែម Route `GET /notes/:id` ដើម្បីទាញយកកំណត់ត្រាតែមួយតាម ID (បើរកមិនឃើញ ត្រឡប់ Status `404`)។
3. បន្ថែម Property `isPinned: false` ទៅក្នុងកំណត់ត្រាថ្មីនីមួយៗ ហើយអនុញ្ញាតឱ្យ `PATCH /notes/:id` អាចកែប្រែ `isPinned` បាន។
4. សាកល្បងដំណើរការ CRUD ទាំង ៤ (`POST`, `GET`, `PATCH`, `DELETE`) តាមរយៈ Postman ឬ `curl` ហើយបើកមើលឯកសារ `notes.json` ដើម្បីផ្ទៀងផ្ទាត់ថាទិន្នន័យពិតជាបានផ្លាស់ប្តូរ។
