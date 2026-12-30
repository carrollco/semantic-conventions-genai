# AI sandbox execution semantics — cross-provider discovery proposal

**Status:** Discussion draft, not an accepted OpenTelemetry specification.  
**Related issue:** [open-telemetry/semantic-conventions-genai#311](https://github.com/open-telemetry/semantic-conventions-genai/issues/311).  
**Proposed workstream:** Cross-provider execution interoperability.

This note is intended to support discussion with the original proposer and GenAI SIG before implementation. It is not a request for assignment, an assertion of sponsorship, or a competing project proposal. Repository placement and ownership are open questions.

## Motivation

An agent tool invocation may trigger one or several executions in an isolated environment. Operators need to distinguish what the agent requested, what the sandbox provider reports actually happened, and what telemetry was collected. Without shared semantics, correlation and failure analysis require provider-specific interpretation.

The goal is a minimal common model for correlating executions with agent activity across unrelated sandbox APIs, not a new security product or a guarantee of sandbox isolation.

## Prior discussion and acknowledgment

The broad sandbox convention effort was proposed by [c3013 in #311](https://github.com/open-telemetry/semantic-conventions-genai/issues/311). This workstream builds on existing ideas from [Rul1an (observation basis and completeness)](https://github.com/open-telemetry/semantic-conventions-genai/issues/311#issuecomment-4723638963), [HarperZ9 (execution receipts)](https://github.com/open-telemetry/semantic-conventions-genai/issues/311#issuecomment-4827572071), [opelbn (independent telemetry correlation)](https://github.com/open-telemetry/semantic-conventions-genai/issues/311#issuecomment-5343286144), and [carrollco (pre-dispatch refusal versus post-dispatch failure)](https://github.com/open-telemetry/semantic-conventions-genai/issues/311#issuecomment-7202309396). These remain the contributors' ideas; this proposed experiment aims to validate a narrow interoperable subset, not claim their origination.

The existing [GenAI command execution tool span refinement](https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/registry/spans/refinement.gen_ai.execute_tool.command.md) is the starting point for overlap analysis. Reuse established tool call identity, trace context, process exit status and error attribution wherever applicable. Only propose new concepts when evidence demonstrates a gap.

## Initial scope

These are conceptual fields, not proposed attribute or metric names.

| Concept | Question | Design constraint |
| --- | --- | --- |
| Sandbox identity | Which environment hosted execution? | Provider-scoped identity and lifecycle must be understood. |
| Execution identity | Which specific invocation is being observed? | Determine whether a provider-issued identifier is available and stable; do not mislabel a client-generated correlation ID as provider evidence. |
| Outcome | What is known about execution? | Distinguish success, nonzero exit, confirmed timeout or termination, pre-dispatch refusal, post-dispatch failure, and unknown state where supported. |
| Duration | How long did the operation take? | Define timing boundary and observation basis; distinguish client round-trip from provider execution time. |
| Tool-call correlation | Which agent tool invocation caused execution? | Support zero, one or multiple executions per tool call, including distinct retries; use trace context and existing identifiers where applicable. |

An outcome and its observability are distinct. A timeout at the SDK boundary does not by itself establish remote termination; absent telemetry does not demonstrate absence of execution. IDs are correlation data, not credentials or proof of authorization. Unique identifiers belong in trace/resource context as appropriate, not histogram dimensions.

Out of scope: raw code, prompts, input/output content, security findings, resource utilization metrics, OS-level sensor instrumentation, and attestation. The design must not foreclose later work in those areas.

## Cross-provider validation

Candidate backends:

- [E2B Python SDK](https://github.com/e2b-dev/e2b/tree/main/packages/python-sdk)
- [OpenSandbox](https://github.com/opensandbox-group/OpenSandbox)

Confirm supported SDK versions, runtime requirements, provider-specific semantics, and access before testing. Use only authorized, isolated environments, harmless deterministic workloads, and synthetic data. Python is the initial research language; other language coverage can follow community agreement.

| Scenario | What to establish |
| --- | --- |
| Successful execution | One correlated execution and an observed successful result. |
| Nonzero exit | Exit status and outcome are correctly distinguished from transport errors. |
| Timeout | Separate client wait timeout from provider-confirmed terminal status; report unknown if not verifiable. |
| Pre-dispatch refusal | Identify whether the API can demonstrate that execution never started. |
| Post-dispatch interruption | Do not infer process completion or success from a transport error. |
| Multiple executions/retry | Preserve distinct execution identities under a common tool call; do not encourage retry without a reliable execution-state determination. |
| Missing observation | Distinguish unknown execution state from telemetry/export failure; record what the harness can actually establish. |

The two implementations must use the same conceptual mapping without erasing vendor differences. Unsupported cases will be documented instead of fabricated. A client wrapper is not independent proof of what occurred inside a sandbox.

## Deliverables and review gates

1. **Community alignment:** Confirm overlap, willing contributors, workstream ownership, sponsorship, and the appropriate specification repository with the existing proposer and SIG. No specification changes before that discussion.
2. **Mapping:** Compare pinned APIs with existing OpenTelemetry conventions and document observed gaps and uncertainties.
3. **Reference experiments:** Reproducible harness, version pins, sanitized telemetry, deterministic fixtures, expected outcomes, error handling, and explicit coverage limitations. Preserve the source evidence needed to reproduce findings.
4. **Review:** Invite feedback from the original issue participants and provider maintainers. Iterate on the narrow model and seek independent reproduction or implementation.
5. **Specification:** Only after alignment and evidence, propose changes through the agreed OpenTelemetry process, with proper attribution and validation.

The desired longer-term result is public adoption by a sandbox provider and an observability consumer. Neither adoption nor maintainer endorsement is claimed today.

## Open questions for the SIG

- Is this a useful initial workstream under #311, and who should coordinate it?
- Which existing resource, span, and command conventions should be reused? Where should sandbox-specific semantics live?
- What evidence should distinguish pre-dispatch refusal from post-dispatch uncertainty?
- Is provider execution duration exposed consistently, or should initial coverage rely on a precisely named client-side measurement?
- When should instrumentations propagate or link identity, especially for asynchronous executions and retries?
- What sponsorship and review path should apply to a minimal proposal?

**Working note:** AI-assisted drafting using ChatGPT; pending Suman Guha's personal technical review. No experiment has been run and no convention change is implemented by this document.
