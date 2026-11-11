# security-bluebook-builder

An agent skill that writes a short, enforceable security policy (a "Blue Book") for any app that handles sensitive data.

## What it is
You describe your app in a few lines. The skill returns one Markdown document that states, in MUST / SHOULD / CAN language, how the app classifies data, where its trust boundaries sit, how sessions and tokens are handled, what gets logged, how long data is kept, and what happens during an incident. It ends with a go/no-go checklist you can run before each release.

Unknowns never get papered over. Anything you can't answer yet appears as `TODO` with a stated assumption, so the gaps stay visible.

## Who it's for
- Founders and small teams shipping an app that touches PII, PHI, financial data or OAuth tokens, with no security lead on staff.
- Engineers who need a written policy before a security review, a vendor questionnaire or a partner integration.
- Agent builders who want their agents to follow written data rules instead of improvising them.

## Quick start
1. Copy the skill into your agent's skills folder:
   ```bash
   git clone https://github.com/SHADOWPR0/security-bluebook-builder.git
   cp -R security-bluebook-builder ~/.claude/skills/security-bluebook-builder
   ```
   Other agent environments: point the skill or rules loader at `SKILL.md`.
2. Ask your agent:
   ```text
   Use the security-bluebook-builder skill. Write a Blue Book for our app.
   ```
3. Answer up to six short questions (data classes, trust boundaries, auth, storage, third parties, retention). Skip any you can't answer; they become TODOs.

## Example
Prompt:
```text
Use the security-bluebook-builder skill. App: a client portal for a small
accounting firm. Clients upload tax documents. Google sign-in. Files in S3,
metadata in Postgres. Email via a transactional provider. Keep files 7 years.
```

Excerpt of the output:
```markdown
## Data Classification and Handling
- Financial (tax documents): MUST be encrypted at rest (S3 SSE-KMS) and in
  transit (TLS 1.2+). MUST NOT appear in logs, error reports or email bodies.
- Tokens/credentials: OAuth refresh tokens MUST be stored server-side only,
  encrypted, and revoked on sign-out.

## Retention and Deletion
- Default retention: 7 years for client tax documents (firm requirement).
- User-initiated deletion: TODO (assumption: deletion requests are reviewed
  against the 7-year requirement before files are removed).

## Security Gates (go/no-go)
- [ ] No financial data in application logs (checked against a sample of 100 log lines)
- [ ] Refresh-token revocation tested on sign-out
```

## How it works
1. **Gather:** the skill asks only for what the template needs, at most six questions.
2. **Draft:** it fills `references/bluebook_template.md`, a fixed outline of fifteen sections, from scope and threat model to security gates and a pre-launch go/no-go checklist, so every Blue Book has the same shape and reviewers know where to look.
3. **Guardrails:** it never writes secrets or credentials into the document, marks unknowns as TODO with an assumption, fails closed when a required control isn't available, and adds nothing you didn't ask for.
4. **Check:** before returning, it confirms every required section is present.

## Files
```text
security-bluebook-builder/
  SKILL.md                         # the skill instructions
  references/bluebook_template.md  # the Blue Book outline the skill fills
```

## Limits
The Blue Book is a working policy, not a certification or legal advice. Have a qualified reviewer check it before you rely on it for compliance.

## Author
Maintained by the owner of [@SHADOWPR0](https://github.com/SHADOWPR0). Issues and suggestions are welcome in this repo.
