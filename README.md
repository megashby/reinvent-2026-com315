# Beyond the Docs: Operating Scoped VPC Endpoints in Real Environments

**AWS re:Invent 2026 · COM315 · Chalk talk**

Companion reference materials for COM315. **Draft — private working repository, not yet ready for attendee distribution.**

## About the session

Private connectivity does not automatically mean restricted access. We'll explore what happens when scoped VPC endpoint policies encounter unexpected identities, AWS-managed dependencies, DNS behavior, and shared infrastructure.

## Speakers

### Meg Ashby
_Bio pending speaker approval._

- [GitHub](https://github.com/megashby)
- LinkedIn and other links: _to be added_

### Kenneth Attard
_Bio and profile links pending speaker approval._

## Resources

- [AWS official documentation and examples](docs/aws-references.md)
- [Endpoint policy patterns and caveats](docs/endpoint-policy-patterns.md)
- [Troubleshooting checklist](docs/troubleshooting.md)

## Discussion themes

1. **Unexpected identities** — the identity on a request isn't always the identity you expected.
2. **Hidden service dependencies** — legitimate dependencies can cross resource boundaries.
3. **Unexpected network paths** — DNS and routing influence which endpoint a request uses.
4. **Custom PrivateLink integrations** — consumer and provider boundaries add complexity.
5. **Shared environments** — different teams and tenants may need different boundaries.

Detailed scenario walkthroughs and solutions will be added after the chalk talk to preserve the live exercises.

---

*Unofficial companion material, not an AWS publication. Verify behavior against current AWS documentation and your service-specific requirements.*
