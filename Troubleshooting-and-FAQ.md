# Troubleshooting and FAQ

### `WARNING: [youtube] No supported JavaScript runtime could be found`
* **Cause:** `deno.exe` was installed via `winget`, but the current terminal or Python process has not reloaded `PATH`.
* **Fix:** Open a brand-new terminal window and verify `where deno`. If running from an IDE or background process that does not inherit User `PATH`, configure `"js_runtimes"` explicitly in `ydl_opts`:
  ```python
  "js_runtimes": {"deno": {"path": r"C:\path\to\deno.exe"}}