# omlx#5205 — before/after screenshots for the three previously missing swept error states

Real dashboard pages served by two isolated one-shot servers, headless Chromium at 2×
(1440 px CSS viewport), **light theme**, **English UI**. All three states were induced
through the real app; nothing is mocked in the DOM or the database.

| | commit | source |
|---|---|---|
| before | `396847114fd1b39a91ce0d2ccf8a07c5283b6a6a` | `upstream/main` |
| after | `7169b338347f26066789cc344a729bf92c225e59` | PR head `fix/dashboard-danger-text` = before + merge commit + this PR's 7 files |

The PR branch was merged with `upstream/main` (`git merge --no-ff`, clean) and pushed as a
fast-forward to its own head; `git diff upstream/main..HEAD` shows only the PR's own
templates/test/docs. See `logs/git-merge-evidence.txt`.

Model: **Qwen3-0.6B-4bit** only (`/tmp/omlx-shot-model-root`, ~336 MB, offline MLX).
No 35B model, no production `:8000`/PID 1384, no real credentials/HF token.
Test API key: `local-test-5205`. Separate `HOME` + `--base-path` per server under
`/tmp/omlx-shots-5205` (removed after the run).

## Files

### Composites for the PR body (`compose.py`)

| file | what it shows |
|---|---|
| `compare-model-task-error.png` | Models → Downloader, DOWNLOAD QUEUE with failed HF task: before above, after below |
| `zoom-model-task-error.png` | the model-task error text enlarged, before/after |
| `compare-bench-upload-error.png` | Bench → Performance, COMMUNITY BENCHMARK UPLOAD with the failed PP1024 upload: before above, after below |
| `zoom-bench-upload-error.png` | the upload error text enlarged, before/after |
| `compare-accuracy-low-category.png` | Bench → Intelligence, HELLASWAG result card with category breakdown expanded and scrolled to the <0.4 rows: before above, after below |
| `zoom-accuracy-low-category.png` | the 0.0% category rows from the same table, before/after |

### Raw captures (the evidence; composites only add labels/whitespace)

| file | state |
|---|---|
| `model-task-error-{before,after}.png` | DOWNLOAD QUEUE card with the failed task (2464×252) |
| `model-task-error-{before,after}-zoom.png` | clipped error line incl. 14 px padding (2260×88) |
| `bench-upload-error-{before,after}.png` | COMMUNITY BENCHMARK UPLOAD card, `0/1 uploaded` (2464×376) |
| `bench-upload-error-{before,after}-zoom.png` | the red x-circle + ProxyError span (2264×80) |
| `accuracy-low-category-{before,after}.png` | HELLASWAG result card, 30.0%, category breakdown expanded & scrolled (2464×1054) |
| `accuracy-low-category-{before,after}-zoom.png` | the breakdown table clipped from the first fully visible row (2364×450) |

### Scripts and logs

- `serve.py` — start/stop the two isolated servers (`python3 serve.py start both|before|after`, `stop ...`).
- `capture_model_task_error.py` / `capture_bench_upload_error.py` / `capture_accuracy_low_category.py <before|after>` — Playwright capture (interpreter: `pr-audit-2026-12-26/.venvs/pr-omlx-6245/bin/python`).
- `compose.py`, `verify_pixels.py` — composites and exact-pixel check (run with the bundled Pillow Python).
- `logs/{before,after}-server.log` — full server logs of both one-shot instances.
- `logs/dom-style-evidence.txt` — computed class/color/text read from the live DOM for every state, plus the accuracy run's category rows.
- `logs/pixel-check.txt` — exact `#EF4444`/`#DC2626` pixel counts in the zoom captures.
- `logs/git-heads.txt`, `logs/git-merge-evidence.txt`.

## What each capture did

Environment: `HOME=/tmp/omlx-shots-5205/home-<side>`, `--base-path /tmp/omlx-shots-5205/base-<side>`,
`--model-dir /tmp/omlx-shot-model-root --no-hf-cache --api-key local-test-5205 --host 127.0.0.1`,
ports **18471 (before)** / **18472 (after)**. App Python and PYTHONPATH as in `serve.py`.
Logged in with `POST /admin/api/login` (test key) inside Playwright; theme forced with
`localStorage['omlx-chat-theme']='light'` + `color_scheme='light'`; locale `en` (server default).

### 1. Model-task error — `_models.html:861` (also `:1315`, `:1684`)

The Downloader form pre-checks `/admin/api/hf/model-info`; an unknown repo is rejected in
the browser before a task exists. So the task is started by POSTing the form's own endpoint:

```
POST /admin/api/hf/download {"repo_id":"LXD-8/omlx-shot-5205-missing","hf_token":"","files":null}
```

The real `HFDownloader` asks HuggingFace (`401 Unauthorized` in the log), the task goes
`failed` with
`Repository not found: LXD-8/omlx-shot-5205-missing. This may be a gated model that requires HuggingFace authentication.`
(0 bytes downloaded), and the page is reloaded and screenshotted from the persisted task list.

Measured: before `p.text-red-500` = `rgb(239,68,68)`; after `p.text-red-600` = `rgb(220,38,38)`.
Same error text both sides.

### 2. Benchmark community-upload error — `_bench.html:453`

1. `POST /admin/api/global-settings {"network_https_proxy":"http://127.0.0.1:9"}` on the one-shot
   server only (the same setting the Settings page writes). `requests.post` to `https://omlx.ai/api/benchmarks`
   then fails with a real `ProxyError`; nothing reaches omlx.ai (the log records the error in <0.1 s).
2. Bench → Performance: model `Qwen3-0.6B-4bit`; uncheck `PP4096`, `2x batch`, `4x batch`
   (PP1024, generation length 128 fixed by the form) → **Run Benchmark** → **Unload models and run**.
3. The server runs one PP1024/TG128 single test (`Benchmark started: … tests=1`), emits `done`,
   tries the upload, emits `upload` with the error → `benchUploadResults` → red row.

Measured: before `span.text-red-500` = `rgb(239,68,68)`; after `text-red-600` = `rgb(220,38,38)`.
Both cards show `0/1 uploaded` and the identical ProxyError string; log
`Benchmark upload error for pp1024: …` + `Benchmark upload complete: 0/1 succeeded, skipped=0`.

### 3. Low category scores — `_bench_accuracy.html:531`

Bench → Intelligence through the UI: model `Qwen3-0.6B-4bit`, **Thinking Mode Off**
(the model defaults to On; off makes each MC question use the 128-token limit), Batch Size 4x,
deselect MMLU/TruthfulQA/HumanEval, select **HellaSwag** at its smallest offered size **30**,
**Add & Run** → confirm. The 30 bundled HellaSwag questions are scored locally
(`omlx/eval/data`, no network). Result card: `9 / 30 correct · 1.6s`, **30.0%**,
`Not uploaded (needs at least 100 questions)`, `Hit token limit 2 / 30`, finished-only accuracy
`28.6%`; 18 activity-label categories, 12 below 0.4 (28.6% once, eleven at 0.0%).
`Show category breakdown` was opened and the inner 240 px table scrolled to the bottom.

Measured: every <0.4 score `<td>` uses before `text-red-500` = `rgb(239,68,68)`, after
`text-red-600` = `rgb(220,38,38)`. The two runs produced identical scores and identical rows.

## Verification

- **DOM classes / colors** in `logs/dom-style-evidence.txt`; each capture script asserts the
  expected color for its side.
- **Rendered pixels** (`logs/pixel-check.txt`): in each zoom PNG the exact colour counts are
  identical between sides, only the hex differs:

  | zoom | before `#EF4444` | before `#DC2626` | after `#EF4444` | after `#DC2626` |
  |---|---|---|---|---|
  | model-task error | 3041 | 0 | 0 | 3041 |
  | bench upload error | 11162 | 0 | 0 | 11162 |
  | accuracy 0.0% rows | 1431 | 0 | 0 | 1431 |

- **Code** (`git diff upstream/main..HEAD`, in `logs/git-merge-evidence.txt`):
  `_models.html:861/:1315` & `:1684` `text-red-500`→`text-red-600`;
  `_bench.html:453` `text-red-500`→`text-red-600`;
  `_bench_accuracy.html:531` `'text-red-500'`→`'text-red-600'`.
  These are the exact elements captured (task.error `<p>`, upload `r.error` `<span>`, score `<td>`).
- All 12 PNGs were inspected visually: no token, no account, no user data — only the test key
  (never rendered), the fake repo id `LXD-8/omlx-shot-5205-missing`, `Qwen3-0.6B-4bit`, empty
  usage stats, and `/private/tmp/...`-style sandbox paths.

## Cost

Only Qwen3-0.6B-4bit (~336 MB): one PP1024/TG128 throughput test per server (bench start →
upload error ≈ 1.4 s / 1.7 s) and one 30-question HellaSwag run per server (card time 1.6 s;
batch 4, thinking off). Two short server lifetimes (~4 min before, ~4 min after), no full-size
model, no HF download of weights, no community upload.

## Cleanup

- Both one-shot servers stopped with `serve.py stop both`; ports 18471/18472 confirmed free;
  no `omlx.cli serve` test process left; temp `/tmp/omlx-shots-5205` removed and both detached
  worktrees removed from the clone.
- Production `http://127.0.0.1:8000/health` → **200** (PID 1384 untouched).
- `~/.omlx/bin/omlx-cluster-python` mtime still `2026-12-26 18:12:23`, before this session
  started (19:08); never rewritten because `HOME` was isolated.
- `work/omlx-5205` is clean, HEAD = origin head = `7169b338347f26066789cc344a729bf92c225e59`.

## Caveats

- The Upload error text is a proxy connection error (real exception text from the app), not a
  server-side rejection, because a dead proxy was the safe way to fail without posting real
  benchmark data to the community leaderboard.
- The accuracy table scroller is 240 px tall: the card screenshot starts mid-row at its top
  (`Cutting the grass`), exactly as the scrolled widget renders; the zoom crop starts at the
  first fully visible row.
- HellaSwag's 2/30 token-limit warning is the app's own notice; scores are shown as-is.
