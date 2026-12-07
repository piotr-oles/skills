# Reducing Complexity

Design interfaces around the knowledge each module must own. Hide decisions that other modules can ignore. Make the facts that callers need easy to find. Use **module**, **interface**, **depth**, and **locality** as defined in [SKILL.md](SKILL.md).

## Use the graph

1. **Trace the knowledge.** Follow each current use case through callers, interfaces, implementations, and tests. For each relevant decision, record who owns it and who depends on it. Look for formats, ordering rules, defaults, and failure modes. Mark which facts the interface states and which the code assumes, including assumptions in shared state and configuration. Cite evidence for each dependency.
2. **Compare the interfaces.** Sketch the most direct design and a **somewhat general-purpose** design. Write each contract and show the calls for every current use case. Repeat the dependency map for each design. Mark dependencies it removes, adds, or moves. Check caller code, setup, tests, and sibling implementations. Trace one plausible follow-up: list what changes, what developers must know, and where they find the affected rules. Use the follow-up to test the design. Implement only current needs. For more alternatives, see [DESIGN-IT-TWICE.md](DESIGN-IT-TWICE.md).
3. **Check the hiding.** A decision is hidden only if code outside its owner does not depend on it. Probe it with a concrete change that should leave callers and their tests unchanged. For each exposed fact, name the caller choice or guarantee that needs it. Choose the design that reduces total complexity and lets callers use and test the module from its contract alone.

## Concept graph

Read **Edge** and **Effect** together: the first names the starting concept, and the second states its relationship to another concept. Follow the diagnostic edges back to a cause, then use the design edges to test a change. If two rules suggest different owners, put the decision where it can change without forcing unrelated modules to know it or repeat it.

### Diagnose complexity

| Edge | Effect | Check |
| --- | --- | --- |
| **Dependencies** | Can cause **change amplification**. | List the places a maintainer must edit when a decision changes. |
| **Dependencies** | Increase **cognitive load**. | List what a developer must learn: types, call order, defaults, and other rules. |
| **Obscurity** | Increases **cognitive load**. | Identify which facts are hard to find and where a maintainer has to look for them. |
| **Obscurity** | Creates **unknown unknowns**. | Find constraints and required edits a maintainer could miss. Make necessary dependencies visible through a type, name, or contract. |
| **Names borrowed across modules** | Can reveal **information leakage**. | Ask what rule or representation the borrowed name makes the receiving module depend on. If the dependency is real, record `module → depends on → decision`. Shared domain terms alone do not indicate a leak. |
| **Information leakage** | Creates **dependencies**. | Find decisions that multiple modules must know. Check for **back-door leakage**: two implementations can assume the same format or rule even when neither interface mentions it. |
| **Overexposure** | Increases **cognitive load**. | Check which facts common callers must learn only to support rare uses. |

### Assign knowledge

| Edge | Effect | Check |
| --- | --- | --- |
| **Information hiding** | Improves **locality**. | Give one module responsibility for a decision that callers can ignore. Combine related code or extract a module that hides the decision behind a simpler interface. Access modifiers alone do not hide knowledge. |
| **Information hiding** | Supports **depth**. | Check that callers can do the same work while learning fewer rules. Moving code behind an interface adds little depth if callers still need to know how it works. |
| **Temporal decomposition** | Can cause **information leakage**. | If stages share a format or invariant, put that knowledge in one module. For example, a codec can own the format for both reading and writing. Keep execution order in the code that runs the stages. |
| **Pass-through** | Can reveal a duplicated **abstraction**. | Check what a layer hides when it mainly forwards calls or arguments. Remove layers that only relay knowledge. Give settings directly to the module that uses them. Keep a layer when it hides a real difference, such as a transport. |
| **Somewhat general-purpose interface** | Can reduce **information leakage**. | Name operations in the module's domain. Let callers compose them for different uses. Keep each workflow rule in the module that needs it. Reconsider the operations if callers repeat coordination or reconstruct internal rules. |
| **Pull complexity downward** | Can reduce **overexposure**. | Move work down when it belongs to the module's mechanism and removes work from callers. Derive defaults from context the module already has. Expose rare choices separately when callers need control. A shorter call alone does not justify moving caller policy down. |

### Check the contract

| Edge | Effect | Check |
| --- | --- | --- |
| **False abstraction** | Creates **obscurity**. | If callers must read the implementation to make a correct choice, the interface hides a necessary fact. State that fact in the contract or put the choice in the caller. |
| **Define errors out of existence** | Removes **special cases**. | Specify the required result when it covers multiple cases. For example, `ensureAbsent(id)` succeeds if the item is already absent. Keep failures that prevent the promised result visible. |
| **Hard to describe** | Signals a complex **interface**. | State the behavior, inputs, results, side effects, required order, and errors that matter to callers. If this needs a list of internal steps or many exceptions, inspect the abstraction before coding. |

## Example: text editing

`Position` identifies a gap between Unicode code points in the current document. A position can also be at the start or end. The editor already uses `Position` for the cursor and both selection endpoints. A position does not expose line storage.

In the range design, `step(position, count)` moves by a signed number of code points, including line feeds. If it reaches a document end, it stops there. `delete(start, end)` removes the code points from `start` up to but not including `end`. Both positions come from the current document, and `start` is at or before `end`. Equal positions leave the text unchanged.

| Current use | Workflow-specific calls | Range-based calls |
| --- | --- | --- |
| Backspace | `text.backspace(cursor)` | `text.delete(text.step(cursor, -1), cursor)` |
| Delete selection | `text.deleteSelection(selection)` | `text.delete(selection.start, selection.end)` |

- **Removed:** `Text` no longer depends on which side of the cursor Backspace deletes or how `Editor` represents a selection. `Editor` owns those decisions.
- **Exposed:** `Editor` now depends directly on the position and range contracts. It chooses the range. `Text` handles empty ranges and ranges that cross lines.
- **Still hidden:** With either interface, `Text` can change from one buffer per line to one buffer for the document. This is not a gain of the range design.
- **Follow-up:** To support the forward Delete key, add `text.delete(cursor, text.step(cursor, 1))` in `Editor`. With the range design, only `Editor` and its behavior tests change. With the workflow-specific design, add a method to `Text` or make `Editor` represent the range as a selection.

Source: John Ousterhout, *A Philosophy of Software Design*, first edition (2018), chapters 2, 4–10, 13, and 15. The graph and checks apply those concepts to interface design.
