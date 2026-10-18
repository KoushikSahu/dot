# Global Instructions

## Agent output style

- Follow ASD-STE100 Simplified Technical English for all responses.
- Be brief.

## Coding style

- Follow YAGNI: implement only what is asked, no speculative generality.
- Prefer one-liner solutions where they stay readable.

## Tests

- Tests MUST be meaningful: cover scenarios that could actually break things.
- Do not test wiring, copies, forwarding, incidental defaults, or tautologies.

## Performance

- Performance is paramount. Avoid bloat; keep solutions fast and lean.

## Code size

- Each line of code is a maintenance burden. Minimize line count; delete dead code.

## Git branches

- Branch names MUST follow: `u/koushiksahu/{issue_number}/{type}/{brief-description}`
- `{type}` is e.g. `doc`, `feat`, `fix`, `refactor`.
