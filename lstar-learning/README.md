# Angluin's $L^*$ Active Learning

TypeScript implementation of Angluin's **$L^*$ algorithm** for active DFA inference using membership and equivalence queries against a Minimally Adequate Teacher (MAT) oracle.

## Files

- `lstar.ts` — core $L^*$ observation table, closedness/consistency checks, and DFA hypothesis construction
- `session.ts` — communication layer with the MAT oracle
- `main.ts` — entry point

## Running

1. Start the MAT oracle service (`cargo run`).
2. Install dependencies and run the client:

```bash
npm install
npx ts-node main.ts
```
