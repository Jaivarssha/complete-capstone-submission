#### System 1 — Agentic loop

**1. Loop control**

In run `20261215_124135`, claim `claim_06_low_confidence_escalation` produced the stop_reason sequence `tool_use → tool_use → tool_use → tool_use → end_turn`. The loop control is implemented in `claims_intake/loop.py`, in the `run_agent_loop()` function. It continues when `response.stop_reason == "tool_use"`, returns when it equals `"end_turn"`, and raises `UnexpectedStopReason` for any other value. This prevents the agent from silently stopping or retrying incorrectly. Evidence: `runs/20261215_124135/traces/claim_06_low_confidence_escalation.jsonl` and `claims_intake/loop.py`.
**2. Anti-pattern**

An important anti-pattern is stopping the agent loop merely because the model returned a response, instead of checking the actual `stop_reason`. If the loop stopped on `tool_use`, the requested tool would never execute and the claim could remain incomplete. The claim 06 trace demonstrates why this matters: the agent needed multiple tool calls before reaching `end_turn`. Relevant evidence: `runs/20261215_124135/traces/claim_06_low_confidence_escalation.jsonl` and `tests/test_antipatterns.py`.

**3. Tool design**

The claims agent uses separate tools for policy lookup, recording claim facts, requesting clarification, and escalation. Their descriptions and required inputs help Claude select the correct action instead of treating similar claim information as interchangeable. Structured tool errors are more useful than generic error strings because they can identify the error category and whether retrying is appropriate. This helps the agent recover or choose another action rather than blindly repeating a failed call. Evidence: `claims_intake/tools.py` and the claim 06 trace.

**4. Your numbers**

For `claim_06_low_confidence_escalation`, the run completed in 5 turns with an estimated cost of $0.0034. It escalated because the available information did not provide enough confidence to safely determine the claim category. The complete run `20261215_124135` processed 8 claims, with 7 routed and 1 escalated, at an estimated total cost of $0.0194. The README sample should be compared with these figures to explain any difference in claim complexity and tool usage. Evidence: `runs/20261215_124135/summary.md` and the claim 06 trace.

### System 2 — Context strategy

**5. The reduction**

The baseline context contained 52,347 tokens, while the assembled context contained 22,802 tokens. This achieved a 56.44% reduction. The active section dominated the assembled context with 21,374 tokens because it contained the current conversation details needed to answer ongoing questions accurately. Preserving recent active information helps avoid losing important transaction details. Evidence: `runs/20261215-125528/budget.json`.

**6. Summarize vs preserve**

The strategy is to summarize older resolved information while retaining important active details that must remain accurate. The assembled sections contained 270 tokens for case facts, 612 for resolved refunds, 567 for resolved subscriptions, and 21,374 for active context. This reduces unnecessary history while protecting information needed for current decisions. Evidence: `runs/20261215-125528/budget.json`.

**7. Facts block**

The main evaluation file `eval.jsonl` passed all 6 questions. The control evaluation `eval_control.jsonl` passed Q1 but failed Q6, which required the exact structured status `in_progress`. This demonstrates that a compressed context can still answer the main questions correctly but may lose a precise structured fact when the relevant facts are not preserved. Evidence: `runs/20261215-125528/eval.jsonl` and `runs/20261215-125528/eval_control.jsonl`.

### System 3 — Claude Code config

**8. Path-scoped rules**

The API rule contains this frontmatter glob:

`paths:`
`  - "src/api/**/*"`

This means the API conventions apply to files under `src/api/` rather than every file in the project. It is better than putting all conventions in a directory-level `CLAUDE.md` because unrelated frontend or database work does not need to load API-specific instructions. Evidence: `.claude/rules/api.md`.

**9. Forked skill**

The deploy-check skill uses `context: fork` and a restricted `allowed-tools` list containing read-only operations such as `Read`, `Grep`, `Glob`, and selected Git and GitHub commands. Running it in a fork keeps detailed investigation output out of the main conversation context. The read-only permissions reduce the risk of accidental project changes, pushes, or deployments. Without these controls, the skill could clutter the main context or have a wider operational impact. Evidence: `.claude/skills/deploy-check/SKILL.md`.

**10. Scope**

The project-level configuration is stored in the repository through `CLAUDE.md`, `.claude/rules/`, and `.claude/skills/`. These files are shared with teammates through version control. User-level configuration belongs under `~/.claude/` and contains personal preferences or tools that should not be shared with the project. The configuration tests verify that the documentation explains this distinction and that user-level configuration is not version-controlled. Evidence: `CLAUDE.md` and `tests/test_us01_claude_md_hierarchy.py`.

### System 4 — Orchestration

**11. Push work down**

The warm database contained 40 defects, but the SQL query selected only 17 relevant defects. The query filters records using `WHERE ts > ?`, orders by timestamp, and applies a limit. The query plan showed `SEARCH defects USING INDEX idx_defects_ts (ts>?)`. This reduces unnecessary history sent to the model and makes the process more efficient. Evidence: `data/warm.sqlite`, `shift_monitor/warm.py`, and the Shift C run output.

**12. Crash recovery**

**Fork Isolation and Finding Merge**

The orchestration layer supports isolated investigations through session forking. When a hypothesis needs separate investigation, the `fork` function copies the main hot state into a dedicated folder for that hypothesis. Each fork maintains its own scratchpad, so investigation notes and findings do not directly modify the main session state. Once the investigation is complete, `merge_findings` appends the fork's findings to the main scratchpad without overwriting or rewriting existing entries. This ensures that parallel investigations remain isolated while allowing validated findings to be incorporated into the main orchestration workflow. The three fork-related tests verify this isolation and merge behaviour.

**13. Small state**

The generated `data/hot_state.json` file was 965 bytes. Keeping hot state small makes it easier to load, recover, and maintain during repeated shift runs. Detailed historical information remains in the warm database rather than being copied into every new model context. This is important for a system that runs continuously across shifts. Evidence: `data/hot_state.json` and its measured size of 965 bytes.

## Part 2 — Synthesis

**14. Three layers**

- **Model:** Claude's decision-making and tool selection in the claims agent, evidenced by `runs/20261215_124135/traces/claim_06_low_confidence_escalation.jsonl`.
- **Harness:** The claims agent loop in `claims_intake/loop.py`, which manages tool execution and continues or stops according to the model's `stop_reason`.
- **Orchestration:** The multi-shift monitoring workflow, which coordinates defect retrieval, state management, and shift processing. Evidence: `shift_monitor/warm.py` and the Shift C recorded-response run.

These layers work together: the model makes decisions, the harness controls execution, and orchestration coordinates the larger workflow.

**15. Deterministic vs prompt**

The System 4 warm-tier retrieval is deterministic because `shift_monitor/warm.py` executes a defined SQL query and uses the `idx_defects_ts` index to retrieve relevant records. The model-guided analysis interprets the selected defect information and produces a shift summary, as seen in the recorded Shift C output. Deterministic code is appropriate for database filtering, limits, and safety constraints because the behavior must be predictable. Prompt-guided behavior is appropriate for interpreting findings and generating useful explanations.

**16. Context, two faces**

System 2 manages context within a conversation by reducing 52,347 baseline tokens to 22,802 assembled tokens, a 56.44% reduction. System 4 manages context across shifts by keeping compact state in a 965-byte `data/hot_state.json` file and storing historical defects in `data/warm.sqlite`. Both systems avoid carrying unnecessary information into the next model operation. System 2 uses summarization and preservation, while System 4 uses separate hot and warm storage with recovery logic.

**17. Reliability you can't see in one run**

A successful run alone cannot prove that the system will recover correctly after an interruption. System 4 includes crash-recovery tests in `tests/test_us03_crash_recovery.py`, alongside the recovery logic in `shift_monitor/recovery.py`. The recovery logic distinguishes between recent incomplete work and stale work using a 30-minute threshold. Testing these situations matters because a production system must handle interruptions without incorrectly continuing from outdated state or losing important findings.

**18. Blast radius**

I would choose System 3 because its deploy-check skill is designed to restrict the impact of automated checks. Its `.claude/skills/deploy-check/SKILL.md` uses `context: fork` and a read-only `allowed-tools` list. This limits the skill to inspecting files and selected Git or GitHub information instead of modifying application code or deploying changes. The kill switch is to stop invoking the skill and, if necessary, remove or disable its project skill definition. This keeps the impact of a misbehaving check limited.

## Part 3 — Honest assessment

**19. What broke**

During System 3 setup, the first test execution failed with `ModuleNotFoundError: No module named 'yaml'` because the project dependencies were not installed in that system's environment. I fixed this by running `./.venv/bin/python -m pip install -e ".[dev]"` in the System 3 solution folder. After installing the dependencies, I ran `./.venv/bin/python -m pytest tests/ -v` and all 35 tests passed. The validator also returned `OK` with exit code 0. Evidence: System 3 test output and validator output.

**20. What you'd change**

I would improve the System 2 context strategy by adding stronger preservation and validation for important structured facts, such as payment status. In my run, the main evaluation passed all 6 questions, but the control evaluation failed Q6 because the exact `in_progress` status was not retained. I would introduce a dedicated structured-facts section for critical values and validate it before assembling the final context. This would help preserve important transaction details while still reducing the overall token count. Evidence: `runs/20261215-125528/eval.jsonl`, `runs/20261215-125528/eval_control.jsonl`, and `runs/20261215-125528/budget.json`.

