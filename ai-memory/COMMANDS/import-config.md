# /import config

> Import a Guardian configuration bundle into the current project.

---

## INPUT

```
/import config <path-to-export.yaml>
```

---

## STEPS

1. Validate bundle shape (`guardian_version`, `config`, `profiles`).
2. Confirm version compatibility with current Guardian (`2.0`).
3. Preview diff vs current `PROJECT_CONFIG.md` and active profiles.
4. **Ask user to confirm** — import is destructive to current config.
5. On confirm:
   - back up current config → `/ai-memory/REPORTS/config-backup-<date>.yaml`.
   - write new `PROJECT_CONFIG.md`.
   - write bundled profiles to their target paths (suffix `-imported` if collision).
   - apply override files if present.
6. Run `/init guardian` to reload.
7. Run `/audit architecture` to detect violations introduced by new config.

---

## OUTPUT

```
Imported: <path>
Backup: REPORTS/config-backup-<date>.yaml
Profiles installed: <list>
Violations after import: <n>
```

---

## FAILURE

- Version mismatch → refuse with explicit message.
- Bundle malformed → refuse with field-level error.
- User declines confirmation → abort with no changes.
