---
name: advisor-capability-preflight
description: Check and configure documentation capabilities before an OEM/ISV Advisor interaction. Use when the advisor starts, when Salesforce Docs MCP or official-documentation access may be missing, when a customer asks to install or approve documentation tools, or when the active harness changes.
metadata:
  version: "1.1.1"
  contract-schema: "1.0.0"
  role: "capability-preflight"
  primary-capability: "foundation"
  contract: "references/skill-contract.json"
---

Follow the instructions below. Read [this skill's contract](references/skill-contract.json)
only to clarify a handoff, missing dependency, or ambiguous authority boundary.
It is a tooling declaration, not execution permission; the active primary owns synthesis.

# Advisor capability preflight

Establish documentation capability without touching a Salesforce org. Keep this
setup separate from the partner's advisory decision.

Salesforce Docs MCP is optional but highly recommended. Missing or declined MCP
access must never block the advisor; continue with the approved fallback and
label unsupported current claims as unknown.

## Preflight

1. Read `references/documentation-policy.json`. If it is missing, unreadable or
   has the wrong shape, report `policy: missing` or `policy: invalid`, give Salesforce Docs MCP the
   status `unknown`, and offer no web fallback, because the exact domains are
   unknown. Continue in packaged-knowledge mode and recommend restoring the
   complete skill folder.
2. Inspect only the tools exposed by the current harness. Do not probe an org,
   Salesforce CLI, credentials, or unrelated MCP servers.
3. Treat Salesforce Docs MCP as connected only when an exposed tool name matches
   the policy patterns. Never infer connection from a file, product name, or
   remembered installation.
4. Read `.advisor/capabilities.json` under the explicitly selected project root
   when available. Reuse choices only for the same harness, project, and policy.
   Legacy records without project scope need one confirmation, not silent reuse
   in another project. A schema 2 record whose approved scope is missing or
   malformed approves nothing; ask again. Recorded preference is not proof of host access. In app
   sessions without durable project storage, retain the decision only in session
   context; do not claim it persists into another conversation. Treat a
   temporary cloud container the same way unless the customer names a
   repository and approves committing the record there.
5. If MCP is missing, recommend it once and offer exactly these choices:
   - install or connect Salesforce Docs MCP when the harness exposes an identified
     installation candidate;
   - continue with approved official Salesforce web documentation;
   - continue without external documentation.
6. Before installation, show the server identity, transport, URL or marketplace
   source, requested permissions, and whether authentication is required. Ask
   for explicit approval. One approval covers only that identified identity.
   A listed candidate is not a verified one: report its `verification` value
   (`not_performed` for maintainer-listed metadata). You may re-read the
   policy's `provenance_review` URL read-only to confirm the listing; that
   confirms the listing and its review date, not endpoint health.
7. If no maintainer-listed or otherwise established installation source is available, say so. Recommend the
   Salesforce-managed marketplace or workspace-admin route; do not invent an
   endpoint and do not substitute an org/data MCP.
8. If Docs MCP is unavailable and web fallback is needed, ask once whether the
   exact documentation domains may be used read-only for this project, unless
   an applicable recorded choice or explicit repository policy already covers
   them. Do not ask about unused web fallback when Docs MCP is exposed. Host
   or enterprise prompts still apply and always win. The customer may approve
   the policy list, narrow it, or add sources; keep exactly what was approved.
   Label any addition outside the policy as customer-approved, not
   policy-approved.
9. Record an approved or declined choice only after the customer answers. Run
   `scripts/record_preference.py` to save the decision without secrets. Pass
   each approved source with `--approved-host` or `--approved-url-prefix` when
   the customer narrowed or extended the list; without them, an approval
   records the policy's full list.
10. Continue in degraded mode when the customer declines or configuration is
    blocked. Do not fail readiness solely because MCP is absent. Label
    unsupported current claims as unknown.

Run `scripts/check_preflight.py --harness <active-harness> --project-root <approved-project-root>`
when deterministic status is useful. It reads that project's `.advisor/capabilities.json`
by default; pass `--preferences <approved-preference-file>` to select another
record explicitly. Record choices with the same `--project-root` and policy
version. Pass each exposed tool as `--tool <name>`; never probe an org to discover
documentation tools. Deferred tools may need loading through the host before
use. Exposed names are not proof of a successful fetch. If the script or file
tools are unavailable, follow this procedure from session context instead.
`ready` describes documentation setup; `advisory_ready` permits bounded Ask
guidance even when optional setup is incomplete. The script reports
`policy_status`, the approved scope it found, and `listed_install_candidates`
with a `verification` value per candidate; none of these prove a live fetch.
Read `references/harness-setup.md` only for the active harness.

## Source order

1. Practitioner knowledge supplied by the owning advisor skill.
2. Connected Salesforce Docs MCP.
3. Machine-readable content on an approved official domain.
4. Public HTML on an approved official domain.
5. Unknown with the missing source identified.

Documentation may corroborate or conflict with practitioner knowledge; silence
does not invalidate explicitly labeled practitioner knowledge.

## Output

Return a compact capability receipt containing:

- harness and documentation policy status;
- Salesforce Docs MCP status: `connected` (an exposed tool matches the policy
  patterns), `not_connected` (tools are exposed but none match), `unavailable`
  (no tool inventory was supplied), or `unknown` (the policy is missing or
  invalid);
- approved-web status with the exact approved hosts and URL prefixes, marking
  any outside the policy;
- consent still required;
- configuration action performed or blocked;
- fallback mode;
- evidence labels and exact source identities.

Do not repeatedly display the receipt after readiness is established unless the
harness, policy version, MCP identity, or customer preference changes.

## Configuration authority

Ask explains options; Assess inspects only approved configuration. Installing
or connecting an MCP or recording durable preferences is configuration-only
Act: show the exact project/harness/server scope and obtain explicit approval.
This does not authorize org access or other domain actions.
