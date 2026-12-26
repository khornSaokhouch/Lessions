# Lesson 4: Final Project — Notes REST API

Now let's combine **Modules**, **`fs/promises`**, and **Express.js** to build a real **Notes API** that saves notes to a `notes.json` file so your data is never lost!

---

## Project Structure

```text
my-notes-api/
├── package.json     <-- Set "type": "module"
├── notes.json       <-- Created automatically to store notes
└── server.js        <-- Your Express API server
```

---

## Step 1: Setup

```bash
mkdir my-notes-api
cd my-notes-api
npm init -y
npm install express
```
Make sure `"type": "module"` is inside `package.json`.

---

## Step 2: Write `server.js`

```js
import express from "express";
import { readFile, writeFile } from "fs/promises";

const app = express();
const PORT = 4000;
const DATA_FILE = "./notes.json";

app.use(express.json());

// Helper: Read notes from notes.json (returns [] if file doesn't exist yet)
async function loadNotes() {
  try {
    const data = await readFile(DATA_FILE, "utf-8");
    return JSON.parse(data);
  } catch {
    return [];
  }
}

// Helper: Save notes to notes.json
async function saveNotes(notes) {
  await writeFile(DATA_FILE, JSON.stringify(notes, null, 2));
}

// 1. GET /notes -> Get all notes
app.get("/notes", async (req, res) => {
  const notes = await loadNotes();
  res.json(notes);
});

// 2. POST /notes -> Create a new note
app.post("/notes", async (req, res) => {
  const { title, content } = req.body;
  if (!title || !title.trim()) {
    return res.status(400).json({ error: "Title is required" });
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

// 3. DELETE /notes/:id -> Delete a note by ID
app.delete("/notes/:id", async (req, res) => {
  const id = Number(req.params.id);
  const notes = await loadNotes();
  const filtered = notes.filter((note) => note.id !== id);

  if (filtered.length === notes.length) {
    return res.status(404).json({ error: "Note not found" });
  }

  await saveNotes(filtered);
  res.json({ success: true });
});

app.listen(PORT, () => {
  console.log(`Notes API running at http://localhost:${PORT}`);
});
```

---

## Step 3: Run & Test Your API

Start the server:
```bash
node server.js
```

Test with `curl` in a second terminal:
```bash
# 1. Create a note
curl -X POST http://localhost:4000/notes \
  -H "Content-Type: application/json" \
  -d '{"title":"First Note","content":"Node.js is awesome!"}'

# 2. List all notes
curl http://localhost:4000/notes
```

Open `notes.json` in your folder—your note is saved on disk!

---

## What's Next?

You can connect your **Next.js frontend** from the Next.js lessons to this **Node.js backend**, or replace `notes.json` with a real database like **SQLite** or **PostgreSQL**!
