# Reducing Complexity

Design interfaces around the knowledge each module must own. Hide decisions that other modules can ignore. Make the facts that callers need easy to find. Use **module**, **interface**, **depth**, and **locality** as defined in [SKILL.md](SKILL.md).

## Use the graph

1. **Trace the knowledge.** Follow each current use case through callers, interfaces, implementations, and tests. For each relevant decision, record who owns it and who depends on it. Look for formats, ordering rules, defaults, and failure modes. Mark which facts the interface states and which the code assumes, including assumptions in shared state and configuration. Cite evidence for each dependency and name any **red flags** found in the code.
2. **Compare the interfaces.** Sketch the most direct design and a **somewhat general-purpose** design. Write each contract and show the calls for every current use case. Repeat the dependency map for each design. Mark dependencies it removes, adds, or moves. Separate decisions that stay hidden under both designs, and count only real differences as gains. Check caller code, setup, tests, and sibling implementations. Trace one plausible follow-up: list what changes, what developers must know, and where they find the affected rules. Use the follow-up to test the design. Implement only current needs. For more alternatives, see [DESIGN-IT-TWICE.md](DESIGN-IT-TWICE.md).
3. **Check the hiding.** A decision is hidden only if code outside its owner does not depend on it. Probe it with a concrete change that should leave callers and their tests unchanged. For each exposed fact, name the caller choice or guarantee that needs it. Choose the design that reduces total complexity and lets callers use and test the module from its contract alone.

## Concept graph

In each table below, read the first column and **Effect** together: the first names the starting concept, and **Effect** states its relationship to another concept. Spot a **red flag**, trace its effect back to a **complexity cause**, then use a **design lever** to test a change. If two rules suggest different owners, put the decision where it can change without forcing unrelated modules to know it or repeat it.

### Complexity causes

- **Dependencies → change amplification:** List the places a maintainer must edit when a decision changes.
- **Dependencies → cognitive load:** List what a developer must learn: types, call order, defaults, and other rules.
- **Obscurity → cognitive load:** Identify which facts are hard to find and where a maintainer must look for them.
- **Obscurity → unknown unknowns:** Find constraints and required edits a maintainer can miss, for example:
  - call order, lifecycle, and locking rules
  - shared state, config, and hidden input mutation
  - event flows, hooks, and dynamic wiring (reflection, DI, string lookups)
  - persisted or wire formats (DB, cache, queues)
  - implicit units or invariants (time units, time zones, sort order)
  - untyped/structural matches and silent catch-alls (default branches, parallel tables)

  Check whether breaking one or adding a case fails loudly at build or test time, or silently at runtime. Make necessary dependencies visible through types, names, or contracts.

### Red flags

Use these names to flag design problems while reviewing or designing code. Each flag is a symptom that points to an underlying complexity cause.

| Red flag | Effect | Check |
| --- | --- | --- |
| **Shallow module** | Adds **cognitive load** without **depth**. | Interface is nearly as complex as the implementation. Combine it with related code, hide more decisions behind the interface, or remove it (see the deletion test in [SKILL.md](SKILL.md)). |
| **Information leakage** | Creates **dependencies**. | Find decisions that multiple modules must know. Check for **back-door leakage**: two implementations can assume the same format or rule even when neither interface mentions it. |
| **Names borrowed across modules** | Can reveal **information leakage**. | Ask what rule or representation the borrowed name makes the receiving module depend on. If the dependency is real, record `module → depends on → decision`. Shared domain terms alone do not indicate a leak. |
| **Temporal decomposition** | Can cause **information leakage**. | Code splits modules by execution order instead of hidden knowledge. If stages share a format or invariant, put that knowledge in one module. For example, a codec can own the format for both reading and writing. Keep execution order in the code that runs the stages. |
| **Overexposure** | Increases **cognitive load**. | Check which facts common callers must learn only to support rare uses. |
| **Pass-through method** | Can reveal a duplicated **abstraction**. | Check what a layer hides when a method mainly forwards calls or arguments with a similar interface. Remove layers that only relay knowledge. Give settings directly to the module that uses them. Keep a layer when it hides a real difference, such as a transport. |
| **Repetition** | Signals a missing **abstraction**. | Nontrivial code repeats across sites with identical or near-identical logic. Extract one shared abstraction or merge the modules that repeat the logic. |
| **Special-general mixture** | Can cause **information leakage**. | A general-purpose module contains code for one specific use case. Move the workflow rule to the caller and keep the lower module general. |
| **Conjoined methods** | Creates **dependencies** and **obscurity**. | Understanding one method requires reading another method's implementation, or two separated code blocks depend on each other's internals. Combine them or redraw the interface so each piece stands alone. |
| **False abstraction** | Creates **obscurity**. | If callers must read the implementation to make a correct choice, the interface hides a necessary fact. State that fact in the contract or put the choice in the caller. |
| **Comment repeats code** | Leaves **obscurity** unresolved. | A comment restates facts obvious from the nearby code or names. Delete the comment, or replace it with non-obvious intent, units, or invariants. |
| **Implementation documentation contaminates interface** | Increases **cognitive load**. | Interface documentation describes internal steps that callers do not need. Keep interface documentation on the contract (behavior, inputs, outputs, invariants, errors). Move internal details to implementation comments. |
| **Vague name** | Creates **obscurity**. | A name is too broad to identify what the entity holds or does. Rename it to give a precise mental image. Short loop counters (`i`, `j`) are acceptable in a loop of a few lines. |
| **Hard to pick name** | Signals an unclear **abstraction**. | No short, accurate name fits the entity. Inspect the design; the entity likely mixes unrelated responsibilities or lacks a clear abstraction. |
| **Hard to describe** | Signals a complex **interface**. | State the behavior, inputs, results, side effects, required order, and errors that matter to callers. If this needs a list of internal steps or many exceptions, inspect the abstraction before coding. |
| **Nonobvious code** | Creates **obscurity** and **unknown unknowns**. | A quick read does not show the code's meaning or behavior (for example, generic pairs, hidden event flows, or implicit rules). Make the intent explicit in types, names, or control flow. Add a comment only when code cannot express the reason. |
| **Unjustified defence in depth** | Adds **cognitive load**, **dependencies**, or **obscurity**. | Code adds redundant internal guards, silent fallbacks for contract violations, or hardening against rare, low-impact edge cases (for example, harmless timing races or zip-bomb checks in an internal tool) that do not earn their complexity cost. |

### Design levers

| Lever | Effect | Check |
| --- | --- | --- |
| **Information hiding** | Improves **locality**. | Give one module responsibility for a decision that callers can ignore. Combine related code or extract a module that hides the decision behind a simpler interface. Access modifiers alone do not hide knowledge. |
| **Information hiding** | Supports **depth**. | Check that callers can do the same work while learning fewer rules. Moving code behind an interface adds little depth if callers still need to know how it works. |
| **Somewhat general-purpose interface** | Can reduce **information leakage**. | Name operations in the module's domain. Let callers compose them for different uses. Keep each workflow rule in the module that needs it. Reconsider the operations if callers repeat coordination or reconstruct internal rules. |
| **Pull complexity downward** | Can reduce **overexposure**. | Move work down when it belongs to the module's mechanism and removes work from callers. Derive defaults from context the module already has. Expose rare choices separately when callers need control. A shorter call alone does not justify moving caller policy down. |
| **Define errors out of existence** | Removes **special cases**. | Specify the required result when it covers multiple cases. For example, `ensureAbsent(id)` succeeds if the item is already absent. Keep failures that prevent the promised result visible. |
| **Peer symmetry** | Reduces **obscurity** and **cognitive load**. | Put sibling adapters behind the same seam at the same structural level so readers locate every implementation predictably, even when one adapter is thin. Apply the deletion test to the seam, not one sibling. |
| **Match defences to risk** | Reduces **cognitive load**, **dependencies**, and **obscurity**. | Validate untrusted input once at the entry seam and trust contracts across internal seams. Weigh probability, exposure (trusted/local vs untrusted/public), and recoverability (two-way door: rerun or rollback fixes it; one-way door: security or authorization, data loss or corruption, financial impact, irreversible external side effects) against complexity cost (duplicated rules, dead branches, masked bugs). Prefer loud fail-fast assertions over silent fallbacks. Remove defences for redundant internal checks or rare, two-way-door failures directly; escalate to the user on one-way-door failures or when risk or seam trust is unclear. When a defence is kept, add a brief comment stating the risk it guards against so future maintainers do not remove or re-evaluate it. |

Source: Adapted from John Ousterhout, *A Philosophy of Software Design*, first edition (2018), chapters 2, 4–10, 13–15, 18, and Summary of Red Flags, extended with local interface and defence-in-depth checks.
