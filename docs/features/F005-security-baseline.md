# F005 — Security gate baseline

## Why
The fleet security gate (cardmem F427, components' security-gate engine) runs in this repo on every push, every PR and nightly. Its newest run on main is RED. Owner, 20 Nov 2026: «Intet skal ud af huset der ikke er hermetisk lukket». Security is enforced centrally (D-db0927); the fixes are this repo's own.

Measured 6 Dec 2026 by cardmem (F427.3 baseline, cardmem_security_status): run https://github.com/cbroberg/devclean/actions/runs/47630614887 — failed checks: sast.

## Findings (from the run log, read with cardmem_ci_log)
```
### security / sast
sast            RED   blocking 6 · acknowledged 0
##[error][sast] javascript.lang.security.detect-child-process.detect-child-process index.js:128 — Detected calls to child_process from a function argument `dirPath`. This could lead to a command injection if the input is user controllable. Try to avoid calls to child_process, and if it is needed e
##[error][sast] javascript.lang.security.detect-child-process.detect-child-process index.js:150 — Detected calls to child_process from a function argument `dirPath`. This could lead to a command injection if the input is user controllable. Try to avoid calls to child_process, and if it is needed e
##[error][sast] javascript.lang.security.detect-child-process.detect-child-process index.js:168 — Detected calls to child_process from a function argument `rootPath`. This could lead to a command injection if the input is user controllable. Try to avoid calls to child_process, and if it is needed
##[error][sast] javascript.lang.security.detect-child-process.detect-child-process index.js:182 — Detected calls to child_process from a function argument `rootPath`. This could lead to a command injection if the input is user controllable. Try to avoid calls to child_process, and if it is needed
##[error][sast] javascript.lang.security.detect-child-process.detect-child-process index.js:199 — Detected calls to child_process from a function argument `rootPath`. This could lead to a command injection if the input is user controllable. Try to avoid calls to child_process, and if it is needed
##[error][sast] javascript.lang.security.detect-child-process.detect-child-process index.js:209 — Detected calls to child_process from a function argument `rootPath`. This could lead to a command injection if the input is user controllable. Try to avoid calls to child_process, and if it is needed
##[warning][sast] 2 lower-severity Semgrep finding(s) — reported, not blocking
##[error]Process completed with exit code 1.
```

## How to fix
- deps: lift the vulnerable package to a fixed version (the OSV id names it). A breaking major is its own decision — say so on this card.
- sast: fix the code Semgrep points at; a provable false positive is waived only in the gate's own config with the reason written there.
- workflows: zizmor — pin actions by SHA, narrow permissions, never interpolate untrusted input in run:.
- install / sbom: a frozen, committed lockfile that installs with scripts disabled.
Never a disabled check, never an exclusion of .github/ or a lockfile. An acknowledgement is .github/security-ack.json with id, reason (≥10 chars) and an expiry date.

## Re-measure
cardmem_security_status({ project: "devclean" }) — green on main is the only proof.
