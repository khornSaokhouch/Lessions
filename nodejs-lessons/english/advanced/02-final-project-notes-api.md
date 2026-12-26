# Advanced 02: Final Project — Notes REST API

## In Simple Words

Up until now, any data stored in a JavaScript array (`const notes = []`) disappeared the moment you restarted your server. In this final project, you will combine **Express.js**, **input validation**, and **`fs/promises`** to build a complete **Notes REST API** that saves every note to a real `notes.json` file on disk!

Think of a **REST API** like a filing cabinet with four standard actions (**CRUD**):
- **Create (`POST /notes`):** Add a new note to the cabinet.
- **Read (`GET /notes` and `GET /notes/:id`):** Look at all notes or one specific note.
- **Update (`PATCH /notes/:id`):** Edit the title or content of an existing note.
- **Delete (`DELETE /notes/:id`):** Remove a note from the cabinet.

---

## Step 1: File Storage Helpers (`storage.js`)

Keeping file-reading and file-writing logic in its own module keeps your Express routes clean and easy to read.

```js
// storage.js
import { readFile, writeFile } from "fs/promises";

const DATA_FILE = "./notes.json";

export async function loadNotes() {
  try {
    const raw = await readFile(DATA_FILE, "utf-8");
    return JSON.parse(raw);
  } catch (err) {
    // If notes.json doesn't exist yet, start with an empty list
    if (err.code === "ENOENT") return [];
    throw err;
  }
}

export async function saveNotes(notes) {
  await writeFile(DATA_FILE, JSON.stringify(notes, null, 2), "utf-8");
}
```

---

## Step 2: Full Notes REST API (`server.js`)

Now wire up all CRUD endpoints in `server.js` using `loadNotes` and `saveNotes`.

```js
// server.js
import express from "express";
import { loadNotes, saveNotes } from "./storage.js";

const app = express();
const PORT = process.env.PORT || 4000;

app.use(express.json());

// READ all notes
app.get("/notes", async (req, res, next) => {
  try {
    const notes = await loadNotes();
    res.json(notes);
  } catch (err) {
    next(err);
  }
});

// CREATE a new note
app.post("/notes", async (req, res, next) => {
  try {
    const { title, content } = req.body;
    if (typeof title !== "string" || !title.trim()) {
      return res.status(400).json({ error: "Title is required" });
    }

    const notes = await loadNotes();
    const newNote = {
      id: Date.now(),
      title: title.trim(),
      content: typeof content === "string" ? content.trim() : "",
      createdAt: new Date().toISOString(),
    };

    notes.push(newNote);
    await saveNotes(notes);
    res.status(201).json(newNote);
  } catch (err) {
    next(err);
  }
});

// UPDATE an existing note
app.patch("/notes/:id", async (req, res, next) => {
  try {
    const id = Number(req.params.id);
    const notes = await loadNotes();
    const note = notes.find((n) => n.id === id);

    if (!note) {
      return res.status(404).json({ error: "Note not found" });
    }

    if (typeof req.body.title === "string" && req.body.title.trim()) {
      note.title = req.body.title.trim();
    }
    if (typeof req.body.content === "string") {
      note.content = req.body.content.trim();
    }
    note.updatedAt = new Date().toISOString();

    await saveNotes(notes);
    res.json(note);
  } catch (err) {
    next(err);
  }
});

// DELETE a note
app.delete("/notes/:id", async (req, res, next) => {
  try {
    const id = Number(req.params.id);
    const notes = await loadNotes();
    const filtered = notes.filter((n) => n.id !== id);

    if (filtered.length === notes.length) {
      return res.status(404).json({ error: "Note not found" });
    }

    await saveNotes(filtered);
    res.json({ success: true, deletedId: id });
  } catch (err) {
    next(err);
  }
});

// Centralized error handler
app.use((err, req, res, next) => {
  console.error(err);
  res.status(500).json({ error: "Internal Server Error" });
});

app.listen(PORT, () => {
  console.log(`Notes API running at http://localhost:${PORT}`);
});
```

---

## Step 3: Testing Your API with `curl`

```bash
# 1. Create a note
curl -X POST http://localhost:4000/notes \
  -H "Content-Type: application/json" \
  -d '{"title":"First Note","content":"Node.js is awesome!"}'

# 2. List all notes
curl http://localhost:4000/notes

# 3. Delete a note (replace <ID> with the id returned above)
curl -X DELETE http://localhost:4000/notes/<ID>
```

---

## Key Concepts Quick Reference

| Action | HTTP Method & Path | Success Status | What It Does |
| :--- | :--- | :--- | :--- |
| **List** | `GET /notes` | `200 OK` | Returns array of all saved notes |
| **Create** | `POST /notes` | `201 Created` | Validates input, adds note, saves `notes.json` |
| **Update** | `PATCH /notes/:id` | `200 OK` | Updates fields on matching note |
| **Delete** | `DELETE /notes/:id` | `200 OK` | Removes matching note from `notes.json` |

---

## Common Mistakes / Tips

> **Tip:** Notice how `loadNotes()` only catches `err.code === "ENOENT"` (file not found) and re-throws other errors. If `notes.json` contains corrupted JSON, you want to know about it instead of silently overwriting your data with `[]`!

- **Comparing string IDs to numbers:** `req.params.id` is always a string (like `"1710000000"`), while `Date.now()` is a number. Always convert with `Number(req.params.id)` before comparing with `===`.
- **Forgetting `try / catch` in `async` routes:** In Express 4, an unhandled error inside an `async` route won't reach your error middleware unless you catch it and call `next(err)`.
- **Using `PUT` vs `PATCH`:** `PATCH` is ideal for partial updates (updating just `title` without erasing `content`).

---

## Mini Exercise

1. Create `storage.js` and `server.js` using the code above (ensure `"type": "module"` is in `package.json`).
2. Add a new `GET /notes/:id` route that returns a single note by `id`, or `404` if not found.
3. Add optional search filtering to `GET /notes`: if `?q=keyword` is provided, return only notes whose `title` or `content` includes that keyword (case-insensitive).
4. Test creating, searching, updating, and deleting notes with `curl`, then restart the server and verify your notes are still saved in `notes.json`.
