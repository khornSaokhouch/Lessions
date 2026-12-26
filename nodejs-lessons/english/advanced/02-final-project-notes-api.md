# Advanced 02: Final Project — Notes REST API

Combine **Modules**, **`fs/promises`**, and **Express.js** to build a persistent **Notes API** saved to `notes.json`!

## `server.js`

```js
import express from "express";
import { readFile, writeFile } from "fs/promises";

const app = express();
const PORT = 4000;
const DATA_FILE = "./notes.json";

app.use(express.json());

async function loadNotes() {
  try {
    return JSON.parse(await readFile(DATA_FILE, "utf-8"));
  } catch {
    return [];
  }
}

async function saveNotes(notes) {
  await writeFile(DATA_FILE, JSON.stringify(notes, null, 2));
}

app.get("/notes", async (req, res) => {
  res.json(await loadNotes());
});

app.post("/notes", async (req, res) => {
  const { title, content } = req.body;
  if (!title?.trim()) {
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

app.delete("/notes/:id", async (req, res) => {
  const id = Number(req.params.id);
  const notes = await loadNotes();
  const filtered = notes.filter((n) => n.id !== id);
  if (filtered.length === notes.length) {
    return res.status(404).json({ error: "Note not found" });
  }
  await saveNotes(filtered);
  res.json({ success: true });
});

app.listen(PORT, () => console.log(`Notes API running at http://localhost:${PORT}`));
```

## Test with `curl`
```bash
curl -X POST http://localhost:4000/notes -H "Content-Type: application/json" -d '{"title":"First Note","content":"Node.js is awesome!"}'
curl http://localhost:4000/notes
```
