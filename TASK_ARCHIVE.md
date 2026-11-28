# TASK ARCHIVE

Closed tasks, newest first.

---

## [EOL] Line endings - CLOSED

- **STARTED:** 2026-11-28
- **LAST WORKED:** 2026-11-28
- **WHAT:** Use Windows CRLF line endings for text files

**TODOS:**

- [TD1] [USER] [CLOSED: WD1] Set `.gitattributes` to `* text=auto eol=crlf`
  and `*.sh text eol=lf`, then run `git add --renormalize`

**WORK DONE:**

- [WD1] (2026-11-28) Done. Existing files converted to CRLF with
  `git add --renormalize`. Release build passed and the app loaded an XML
  file (tested by the user).
