# Repository Guidelines

## Project Structure & Module Organization
TypeScript sources live under `/src`. CPU, MMU, timers, and cartridge logic sit in `/src/core` with submodules like `cpu.ts`, `opcodes.ts`, and `cart/mbc1.ts`. Rendering, UI panels, and the ROM loader belong in `/src/frontend`, while shared helpers stay in `/src/utils`. Tests mirror the core layout in `/tests`, using folders such as `cpu/` or `mmu/` with file names like `ld-opcodes.test.ts`.

## Build, Test, and Development Commands
Run `npm install` once to pull dependencies. `npm run dev` starts the Vite harness with hot reload, while `npm run build` creates the production bundle. Use `npm run test` for the Vitest suite or `npm run test -- cpu` to scope to a directory. `npm run lint` enforces ESLint + Prettier, `npm run format` writes fixes, and `npm run check` stitches lint + test to mirror CI.

## Coding Style & Naming Conventions
Indent with two spaces and rely on Prettier for wrapping and quotes (double quotes in TypeScript, single quotes in config). Use strict TypeScript types; keep side effects inside orchestrators such as `mmu.ts`. Favor camelCase for variables/functions, PascalCase for classes and exported types, and SCREAMING_SNAKE_CASE only for opcode tables or constants. Keep opcode tables immutable (`const`) and prefer pure helpers inside `alu.ts`.

## Testing Guidelines
Vitest drives all unit and integration tests, with `fast-check` for property-based coverage of arithmetic and flag handling. Create one `*.test.ts` per feature and align names with the opcode or module under test. When validating timing-sensitive work (e.g., HALT or DMA), assert cycle counts and serial output. Aim for ≥90% meaningful coverage per opcode set.

## Commit & Pull Request Guidelines
Prefix commits with the ticket ID from PLAN.md, e.g., `GB-021: implement rotate/shift CB ops`. Keep messages in imperative mood and mention affected modules. Pull requests must describe scope, testing evidence (commands run, ROM output), and link to the tracked ticket. Include screenshots or short clips when frontend panels change.

## Tooling & DX Notes
Enable Husky hooks with `npm prepare` to run pre-commit lint/test checks locally. Use the web harness serial console to verify CPU instruction ROMs; capture the serial log for PR validation. Trace-heavy debugging should leverage `logger.ts` or `tracer.ts` toggles so production builds stay clean.
