# Nox Notes

Nox Notes is a local-first, installable notes app for desktop and mobile. Your notes, tasks, events, and attachments are kept in the browser's IndexedDB. The app shell and local tools work offline after the first visit. Browser storage still has a device-specific quota, so export backups for important notes.

## Features

- Notes with tags, search, favorites, links, and file attachments (including PDFs and images)
- Calendar events and a separate to-do list with due dates
- Flowcharts, simple mind maps, and notes-based diagrams
- On-device extractive summaries and flashcards; quiz generation can use an online AI provider you configure
- YouTube transcript summarizing. Paste captions/transcript, or use an AI provider that can access the video URL. A YouTube link by itself does not contain captions.
- Per-note AES-GCM password lock on this device
- JSON backup and restore
- Optional Supabase sync and OpenAI-compatible online AI, configured by the user

## Publish with GitHub Pages

In this repository, open **Settings → Pages**. Select **Deploy from a branch**, choose `main` and `/(root)`, then save. The app will be available at:

`https://shadow-abyss.github.io/nox-notes/`

Open the URL on a PC or phone and use the browser's **Install app** or **Add to Home Screen** option. Offline use becomes available after the first visit.

## Optional sync

Sync requires a Supabase project and a table named `nox_notes_sync`. Run this in the Supabase SQL editor:

```sql
create table nox_notes_sync (
  id text primary key,
  payload jsonb not null,
  updated_at timestamptz not null default now()
);
alter table nox_notes_sync enable row level security;
create policy "nox device sync" on nox_notes_sync
  for all to anon
  using ((current_setting('request.headers', true)::json ->> 'x-nox-sync-id') = id)
  with check ((current_setting('request.headers', true)::json ->> 'x-nox-sync-id') = id);
```

In **Settings & sync**, enter the project URL and anon key. Keep the generated Sync ID private and enter the same Sync ID on each device. Notes are sent to the Supabase project you configure and are not encrypted by Nox Notes before upload. Do not use sync for sensitive notes unless you add your own encryption and understand the project access rules.

## Optional online AI

In **Settings & sync**, enter an OpenAI-compatible API endpoint, model name, and provider key. The key remains in this browser tab's session storage and is sent directly to that provider. Each online request sends the selected note text or transcript to the provider. Offline study helpers use local text extraction and do not call an AI service.

## Privacy

**We do not collect your data.** Nox Notes has no Nox-operated account or notes server. Data stays in this browser unless you export it, configure your own sync service, or send text to an AI service you connect. Review those providers' privacy terms before connecting.
