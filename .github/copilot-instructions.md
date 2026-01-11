<!-- .github/copilot-instructions.md for js-basic repo -->

# Copilot Instructions — js-basic

This repository is minimal: it currently contains `variables.js` and an empty `README.md`.
Use these instructions to be immediately productive when editing or extending the project.

1) Big picture
- **Repo shape:** single-file JavaScript project. No `package.json`, build tooling, or tests are present.
- **Intent:** small examples or exercises touching JavaScript variables and basic language features. Any change should preserve that lightweight, educational scope unless the user asks to expand the project structure.

2) What to inspect first (discoverable files)
- **`variables.js`**: primary source file. It is currently empty — any assumptions about exports, module system (CommonJS vs ESM), or runtime should be confirmed.
- **`README.md`**: currently empty; used for usage notes if the user adds them.

3) Running & debugging
- There is no build system. To run code, assume Node.js is available on macOS `zsh`. Example commands (adjust if a `package.json` or toolchain is later added):

  - Quick run (CommonJS or mixed): `node variables.js`
  - If files use ES modules (`export`/`import`) and Node complains, run with: `node --input-type=module variables.js` or add `"type": "module"` to `package.json`.

4) Module / export conventions (project-specific guidance)
- Because no `package.json` is present, do not assume ESM. When adding exports, prefer the simplest approach and include a comment indicating why you chose CommonJS or ESM.
- Example patterns to use exactly in `variables.js` when adding exports:

  - CommonJS (works with plain Node):

  ```js
  // Use CommonJS when no package.json present
  const PI = 3.1415;
  module.exports = { PI };
  ```

  - ES Module (use only if you add `package.json` with `"type": "module"` or user requests ESM):

  ```js
  // Use ESM only when repo type is explicitly set
  export const PI = 3.1415;
  ```

5) Coding style & small-project conventions
- Keep changes minimal and self-contained in `variables.js` unless the user asks to add project scaffolding.
- Use explicit named exports (or properties) rather than mutating globals.
- Add short inline comments explaining purpose — the repo appears educational.

6) When to create new files
- Ask the user before adding `package.json`, tests, or folders. If the user asks for a fuller project, create a minimal `package.json` and include `scripts` for `start`/`test` and document commands in `README.md`.

7) Pull request & commit guidance for AI agents
- Make small commits with descriptive messages: `feat: add PI constant to variables.js` or `chore: add package.json for ESM`.
- If changing module type (CommonJS ↔ ESM), include a short migration note in `README.md` and update examples.

8) Questions to ask the user (if unclear)
- Do you want this repo to remain a single-file exercise, or should I scaffold a Node project with `package.json` and tests?
- Should I prefer CommonJS or ES modules for new code?

9) Example actionable tasks an agent can take now
- Add a small example export to `variables.js` (use CommonJS) and update `README.md` with a one-line usage example.
- If asked to expand: create `package.json` with `"type":"module"` only after confirming preference.

If anything here is unclear or you want additional rules (linting, test framework, CI), tell me which direction you prefer and I'll update this file.
