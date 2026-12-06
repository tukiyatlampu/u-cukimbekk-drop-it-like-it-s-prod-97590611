# Test results

Local run, 2026-12-07 (Node v24.22.1), zero errors:

```text
$ MAKEFUN_OUTPUT_DIR=/tmp/o2a node main.ts
Wrote 102 characters to /tmp/o2a/entry.txt
$ MAKEFUN_OUTPUT_DIR=/tmp/o2b node main.ts
Wrote 102 characters to /tmp/o2b/entry.txt
$ cmp /tmp/o2a/entry.txt /tmp/o2b/entry.txt
BYTE-IDENTICAL
$ stat -c '%a %s' /tmp/o2a/entry.txt
644 102
$ cat /tmp/o2a/entry.txt
I dropped the production database to match the Jira mockup; the 6 million customers were not pictured.
$ wc -c .makefun/owner.json
58 .makefun/owner.json
```

Checks verified:

- Two runs byte-identical (deterministic), mode 0644, 102 bytes.
- Gate: 102 characters is inside 1–280; single line; not
  whitespace-only.
- Brief: the line names the production database (validated in code;
  the program throws before writing if any check fails).
- Claim file: `.makefun/owner.json` is 58 bytes, byte-identical to
  the proven example package's claim file.
