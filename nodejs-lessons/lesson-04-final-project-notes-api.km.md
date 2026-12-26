# មេរៀនទី ៤: គម្រោងចុងក្រោយ — Notes REST API

ឥឡូវនេះតោះបូកបញ្ចូល **Modules**, **`fs/promises`**, និង **Express.js** ដើម្បីបង្កើត **Notes API** ពិតប្រាកដដែលរក្សាទុកកំណត់ត្រាចូលក្នុងឯកសារ `notes.json` ដើម្បីកុំឱ្យបាត់បង់ទិន្នន័យ!

---

## រចនាសម្ព័ន្ធគម្រោង

```text
my-notes-api/
├── package.json     <-- ដាក់ "type": "module"
├── notes.json       <-- បង្កើតដោយស្វ័យប្រវត្តិដើម្បីទុក Notes
└── server.js        <-- Express API Server របស់អ្នក
```

---

## ជំហានទី ១: រៀបចំគម្រោង

```bash
mkdir my-notes-api
cd my-notes-api
npm init -y
npm install express
```
សូមប្រាកដថាមាន `"type": "module"` នៅក្នុង `package.json`។

---

## ជំហានទី ២: សរសេរ `server.js`

```js
import express from "express";
import { readFile, writeFile } from "fs/promises";

const app = express();
const PORT = 4000;
const DATA_FILE = "./notes.json";

app.use(express.json());

// អនុគមន៍ជំនួយ៖ អាន Notes ពី notes.json (ត្រឡប់ [] បើមិនទាន់មានឯកសារ)
async function loadNotes() {
  try {
    const data = await readFile(DATA_FILE, "utf-8");
    return JSON.parse(data);
  } catch {
    return [];
  }
}

// អនុគមន៍ជំនួយ៖ រក្សាទុក Notes ចូល notes.json
async function saveNotes(notes) {
  await writeFile(DATA_FILE, JSON.stringify(notes, null, 2));
}

// ១. GET /notes -> ទាញយក Notes ទាំងអស់
app.get("/notes", async (req, res) => {
  const notes = await loadNotes();
  res.json(notes);
});

// ២. POST /notes -> បង្កើត Note ថ្មី
app.post("/notes", async (req, res) => {
  const { title, content } = req.body;
  if (!title || !title.trim()) {
    return res.status(400).json({ error: "ត្រូវការចំណងជើង (Title is required)" });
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
});

// ៣. DELETE /notes/:id -> លុប Note តាម ID
app.delete("/notes/:id", async (req, res) => {
  const id = Number(req.params.id);
  const notes = await loadNotes();
  const filtered = notes.filter((note) => note.id !== id);

  if (filtered.length === notes.length) {
    return res.status(404).json({ error: "រកមិនឃើញ Note ទេ" });
  }

  await saveNotes(filtered);
  res.json({ success: true });
});

app.listen(PORT, () => {
  console.log(`Notes API កំពុងដំណើរការនៅ http://localhost:${PORT}`);
});
```

---

## ជំហានទី ៣: ដំណើរការ និងសាកល្បង API

បើក Server៖
```bash
node server.js
```

សាកល្បងដោយប្រើ `curl` ក្នុង Terminal មួយទៀត៖
```bash
# ១. បង្កើត Note ថ្មី
curl -X POST http://localhost:4000/notes \
  -H "Content-Type: application/json" \
  -d '{"title":"កំណត់ត្រាដំបូង","content":"Node.js ពិតជាអស្ចារ្យ!"}'

# ២. មើល Notes ទាំងអស់
curl http://localhost:4000/notes
```

បើកមើល `notes.json` ក្នុង Folder របស់អ្នក—កំណត់ត្រារបស់អ្នកត្រូវបានរក្សាទុកលើ Disk ហើយ!

---

## ជំហានបន្ទាប់

អ្នកអាចភ្ជាប់ **Next.js Frontend** ពីមេរៀន Next.js មកកាន់ **Node.js Backend** នេះ ឬប្តូរ `notes.json` ទៅប្រើ Database ពិតដូចជា **SQLite** ឬ **PostgreSQL**!
