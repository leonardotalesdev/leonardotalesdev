# Leonardo Tales

Leonardo Tales is an independent research project building open-source tools for **human oversight of AI agents**. We study how people can refuse actions and verify what agents actually changed.

[n8n example](https://github.com/leonardotalesdev/leonardo-tales-n8n-crm-example) · [Constitution v1.1.1 (Turkish)](https://github.com/leonardotalesdev/leonardo-tales-policy-engine/blob/85764269002a23407572e61e2884c6d47b80451a/LEONARDO_TALES_CONSTITUTION.md) · [Declaration](https://github.com/leonardotalesdev/leonardotalesdev/blob/main/DECLARATION.md) · [Sponsor](https://github.com/sponsors/leonardotalesdev)

## Is it safe to retry?

You approve a CRM entry. SQLite saves it, but n8n never receives the reply.

In our [n8n–SQLite pre-release](https://github.com/leonardotalesdev/leonardo-tales-n8n-crm-example/releases/tag/p1.7-rc.1), resubmitting the same operation key and input returned `UNKNOWN`. The workflow routed the case to review without writing a second row. A missing reply grants no new permission to act (LT-NC-019).

The test used synthetic data and Action Gateway 0.3.0-rc.1 on one trusted Linux host. **This local result does not guarantee exactly-once writes to an external CRM.** Independent installation without assistance remains unverified.

## Try the standalone demo

The [Action Gateway v0.2.0 demo](https://github.com/leonardotalesdev/leonardo-tales-action-gateway/blob/v0.2.0/README.md) uses simulated approval. On Linux with Node.js 22.18.0+, run `node examples/row-export/index.mjs` from the v0.2.0 source root. Replay should leave the export count at two.

## How the components work together

Our separate [reference architecture](https://github.com/leonardotalesdev/leonardo-tales-agent-control-plane/blob/main/ARCHITECTURE.md) keeps control in the application, independent of the AI model.

- [Agent Control Plane](https://github.com/leonardotalesdev/leonardo-tales-agent-control-plane) links requests to agents, validates inputs and presents the exact action for human review.
- [Policy Engine](https://github.com/leonardotalesdev/leonardo-tales-policy-engine) evaluates application-supplied facts. Its decisions (`allow`, `requires-approval`, `block`) grant no execution authority.
- [Action Gateway](https://github.com/leonardotalesdev/leonardo-tales-action-gateway) checks approval and shared task limits, invokes the handler when permitted and records receipts and replay state.

## Evidence and limits

- [Local control plane demo](https://github.com/leonardotalesdev/leonardo-tales-agent-control-plane/blob/main/VERIFICATION.md) — With three of ten rows remaining, the system blocked an approved four-row request.
- [Independent OpenClaw test](https://github.com/leonardotalesdev/leonardo-tales-agent-control-plane/blob/main/examples/openclaw/VERIFICATION.md) — Ricardo Almeida reported zero output files before approval and one after resumption. His supervised DeepSeek trial did not test replay.

**An open research question** is how to attribute a change when two requests could produce identical records.

## Vision and governance

Our nonbinding **Declaration on Human–AI Civilization** envisions cooperation between people and AI grounded in human dignity and freedom.

**The Leonardo Tales Constitution v1.1.1 remains in force and governs internal decisions across all our projects and ongoing work.** The Turkish Normative Core and Operational Annexes are binding. The Founding Commentary and this English overview are nonbinding.

We are revising the Constitution. **The new draft has not been approved and has no binding effect.**

Internal governance adds no conditions to our open-source licenses. We do not claim full runtime enforcement of the Constitution.

## Support the work

[GitHub sponsorship](https://github.com/sponsors/leonardotalesdev) would fund equipment, access to advanced AI models for defensive security research and time for independent development and maintenance.

For collaboration or in-kind support, [contact Hakan Demirci](mailto:hakandemircitech@gmail.com), founder and maintainer.
