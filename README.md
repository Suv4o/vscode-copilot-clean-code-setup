# VS Code Copilot Clean Code Setup

Custom VS Code Copilot configuration that enforces Robert C. Martin's Clean Code principles. Copilot agents automatically follow these rules while writing code, and a pre-PR reviewer skill checks changed files before you create a pull request.

## Supported Languages

- TypeScript with NestJS
- TypeScript with React
- Java with Spring Boot

## Structure

```
.github/
├── copilot-instructions.md                    # Always-on Clean Code rules for all Copilot interactions
├── instructions/
│   ├── nestjs.instructions.md                 # NestJS-specific rules (applied to *.ts files)
│   ├── react.instructions.md                  # React-specific rules (applied to *.tsx, *.jsx files)
│   └── spring-boot.instructions.md            # Spring Boot-specific rules (applied to *.java files)
└── skills/
    └── clean-code-reviewer/
        └── SKILL.md                           # Pre-PR review skill
```

## How It Works

### While Coding (Automatic)

The rules in `copilot-instructions.md` are loaded into every Copilot interaction (chat, edit, agent mode). Language-specific instruction files activate based on the file type you're working in. Copilot will automatically:

- Write small, single-purpose functions (under 20 lines)
- Use DTOs/objects when a function needs more than 3 parameters
- Extract loop bodies into named functions
- Avoid side effects, null returns, and commented-out code
- Follow proper naming conventions
- Apply framework-specific patterns (thin controllers, proper error handling, etc.)

### Before Creating a PR (Manual)

Type `/clean-code-reviewer` in VS Code Copilot Chat. The skill will:

1. Find all files changed in your branch compared to `main`
2. Read each file and check it against a 40-item Clean Code checklist
3. Produce a structured report with file paths, line numbers, rule violations, severity, and suggested fixes
4. Give an overall assessment: Ready for PR or Needs work

## Rules Enforced

The setup covers all major Clean Code principles:

- **Functions** — single responsibility, small size, max 3 params, no side effects, extract loop/try-catch bodies, DRY
- **Naming** — intent-revealing, pronounceable, no encodings, correct part of speech, consistent vocabulary
- **Structure** — SRP, Open/Closed, cohesion, Law of Demeter, no magic numbers, encapsulated conditionals
- **Error Handling** — exceptions over error codes, no null returns, domain-specific error wrapping
- **Comments** — no commented-out code, no redundant comments, rewrite unclear code instead of commenting
- **Testing** — FIRST principles, one concept per test, Arrange-Act-Assert, descriptive test names

## Setup

1. Copy the `.github/` directory into your project repository
2. Open the project in VS Code with GitHub Copilot installed
3. Copilot will automatically pick up the instructions

No additional configuration needed.
