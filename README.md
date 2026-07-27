# Reality IR

> A typed, law-governed epistemic contract for turning heterogeneous sources into bounded evidence, governed judgment, institutional memory, and—when justified—executable inquiry.

Reality IR sits at the centre of the Reality Compiler, but it is not the whole system.

**Reality Compiler** is the source-first research workbench. **Reality IR** is the durable representation through which claims, observations, uncertainty, verdicts, beliefs, capabilities, and actions remain distinct, traceable, and governable.

The implementation is deterministic where authority changes state. AI may interpret a source, propose structure, identify candidate evidence, or recommend a next action. It may not create evidence, issue its own RealityVerdict, change belief, authorize capability, or trigger execution.

## The operating loop

~~~text
Source + question
  → guided workflow routing
  → bounded interpretation
  → Reality IR
  → evidence, capability, and authority checks
  → memory, belief review, or executable inquiry
  → observation
  → RealityVerdict
  → operator-approved belief update
~~~

This is not a generic question-answering pipeline. Every result must say what the evidence supports, what remains uncertain, what is blocked, and what the next justified action is.

## What Reality IR represents

Reality IR is a versioned, validated schema for the epistemic objects a learning institution must keep separate:

- sources, provenance, and evidence
- reported results and observations
- claims, assumptions, conditions, and constraints
- questions, uncertainty, and knowledge debt
- hypotheses, relations, and contradictions
- actions, experiments, and success criteria
- RealityVerdicts and BeliefStates
- belief lineage, capability gain, and failure

Unknown fields are rejected unless they enter through an explicit extension boundary. Archived records are immutable. Current belief may change; recorded history may not be silently rewritten.

## Source-first workbench

The current implementation exposes Reality Compiler as a functional local operator workbench.

An operator supplies a URL or pasted source together with a question or goal. The system selects a bounded lane for the source rather than forcing every problem through one model. Current guarded routes include:

- scientific and paper evidence review
- AI claim and benchmark review
- formal-candidate checking with a local proof assistant
- model-versus-measurement comparison
- causal-scope and overclaim review
- measured-dataset inspection and optimization
- source discovery, acquisition, and provenance tracking
- Solaris memory search

The primary result is human-readable:

- the bounded answer
- supported and scoped claims
- blocked overreach
- matching evidence and lineage
- uncertainties and limitations
- the selected route and authority
- the next safe action
- the evidence required to unlock stronger action

Raw artifacts remain available underneath for audit, but they are not the operator experience.

## Governed state transitions

Reality IR makes epistemic transitions explicit:

~~~text
Source
  → Candidate evidence
  → Observation
  → RealityVerdict
  → BeliefState
  → Justified action
~~~

An observation does not update belief directly. It first enters a separately reviewed RealityVerdict. A second explicit approval may then create a new BeliefState with recoverable ancestry. Prior archive history remains unchanged.

A plausible interpretation is not evidence. Retrieved memory is not truth. A simulation is not physical validation. A proof sketch is not formal proof. A benchmark result is not universal capability.

These boundaries are enforced as contracts rather than left to prompting discipline.

## System architecture

| System | Current role |
|---|---|
| **Reality Compiler** | Routes sources and questions through bounded research workflows and presents operator-readable results |
| **Reality IR** | Carries typed epistemic state, provenance, lineage, scope, and authority boundaries |
| **[Solaris](https://github.com/Solinvict/SOLARIS)** | Preserves append-only institutional memory and supports bounded retrieval without promoting memory to truth |
| **[AEON](https://github.com/Solinvict/aeon-23-overview)** | Receives eligible measured substrates and performs operator-approved local surrogate experimentation |
| **Operator surface** | Controls review, archive append, verdict approval, belief update, and governed execution |

The Work and Codex connection uses the same backend through a read-only MCP bridge. It can analyze sources, extract Reality IR, prepare evidence reviews, inspect formal candidates, compare measurements, search Solaris, and report system status. It cannot mutate the archive, approve a verdict, update belief, execute AEON, or perform physical action.

## Authority model

| Layer | Authority |
|---|---|
| Source | Supplies candidate evidence |
| Router | Selects a bounded workflow |
| AI advisor | Interprets and proposes |
| Reality IR | Validates structure, lineage, and scope |
| RealityVerdict | Arbitrates an observation before belief can change |
| Capability layer | Determines what the available evidence justifies |
| Operator | Approves governed state-changing actions |
| Solaris | Preserves and retrieves institutional memory |
| AEON | Executes only within an approved, actionable substrate |
| Reality | Alone validates |

## Constitutional laws

1. **Reality is the authority**  
   The system may reason, model, and simulate. Only observation can validate.

2. **Observation precedes interpretation**  
   Sources, reported results, observations, verdicts, and beliefs remain separate objects.

3. **Archive invariance**  
   Evidence may be superseded, disputed, or falsified, but never silently rewritten.

4. **Belief requires lineage**  
   Every non-root belief identifies what changed, why, and from which prior state.

5. **Authority changes are explicit**  
   Extraction, review, verdict, belief update, and execution are distinct transitions.

6. **Ignorance is first-class**  
   Unknown, assumed, observed, believed, and blocked remain distinguishable.

7. **Contradictions are fertile**  
   Disagreement produces rival explanations, scoped uncertainty, knowledge debt, and discriminating tests.

8. **Retrieval is not activation**  
   Memory may inform a decision without becoming truth or executable authority.

9. **Capability follows evidence**  
   A capability exists only within the boundary demonstrated by its proof and recorded in the capability ledger.

## What has been demonstrated

The private implementation currently demonstrates bounded local behaviour across:

- strict Reality IR validation and canonical round-trip checks
- append-only archive preservation
- explicit Observation → RealityVerdict → BeliefState transitions
- recoverable belief lineage without historical rewrite
- source-aware routing and operator-readable result contracts
- scoped evidence review across scientific, AI, causal, mathematical, and measurement lanes
- local Lean checking for exact formal candidates
- Solaris archive inspection and intent-aware memory retrieval
- candidate-pattern boundaries that prevent retrieved memory from becoming truth
- actionability gates for grounded factors, responses, rows, targets, and objectives
- operator-approved AEON planning and local surrogate execution
- bounded hidden-optimum recovery over selected measured substrates
- public-source discovery, provenance filtering, target selection, and data acquisition
- capability and blocker ledgers that track changes in justified action space
- a read-only Work and Codex bridge over the governed backend
- regression and preflight checks covering the principal operator flows

One end-to-end executable path is:

~~~text
Source discovery
  → provenance and eligibility review
  → target and objective selection
  → measured-data acquisition
  → Reality IR compilation
  → actionability gate
  → operator-approved AEON execution
  → immutable Observation
  → RealityVerdict review
  → operator-approved BeliefState
~~~

These are proofs of named behaviours under declared boundaries—not evidence of universal scientific autonomy.

## What is not claimed

Reality IR does not currently prove:

- autonomous discovery at open-internet scale
- universal paper or visual-document understanding
- clinical causal authority
- arbitrary theorem proving
- arbitrary simulation or PDE validation
- physical laboratory execution
- universal optimization quality
- unrestricted adversarial-web robustness
- production deployment security

A blocked universal claim is a successful guardrail, not a result to hide.

## Current status

~~~text
A bounded adaptive research institution with a functional local operator workbench.
~~~

The implementation remains private while its architecture, governing doctrine, proof boundaries, and selected results are documented publicly here.

## North Star

Reality Compiler exists to build infrastructure for learning: systems that can preserve evidence, expose uncertainty, propose discriminating inquiry, act within justified boundaries, and adapt through contact with reality.

Reality IR makes that progress auditable. Every claimed advance must identify its evidence class, capability before, capability after, justified action-space change, and remaining boundary.

---

**Private implementation. Public architecture and proof record.**
