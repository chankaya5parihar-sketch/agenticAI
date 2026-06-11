# Coding Agent From Scratch — Master Roadmap

**Goal:** Build a coding agent (mini Claude Code) that takes a GitHub issue and produces a working patch. No frameworks. Evaluated on SWE-bench Lite.

**Provider:** Google Gemini API (free tier) → possibly small Anthropic/OpenAI top-up at Step 4.
**Language:** Python.
**Rule:** Build first, read second. Max ~2 hrs reading per step.

---

## How to use this file
- Check boxes as you go.
- When starting a new Claude chat, say: *"Continue guiding me on my coding agent roadmap — I'm on Step N, here's where I'm stuck: ..."* (Claude can also search past chats.)
- Keep this file in your project repo as `ROADMAP.md` and commit progress notes under each step.

---

## STEP 0: Setup ✅ (mostly done)
- [x] API key obtained (Gemini)
- [ ] Python 3.10+ venv created, `pip install google-genai`
- [ ] Git repo initialized (`coding-agent/`)
- [ ] First successful plain API call (no tools) — "hello world" completion

---

## STEP 1: The Bare Loop (Week 1)

**Build:** `agent.py` (~80–100 lines). One fake tool: `get_weather(city)` returning hardcoded data. A while loop: send messages → if function call, execute + append result → loop; if plain text, print + exit.

**Test prompt:** "What's the weather in Delhi and Mumbai, and which is hotter?" (forces 2 sequential calls + reasoning)

**Gemini specifics:**
- Use the `google-genai` SDK; tool calling is called **"function calling"**
- Model: `gemini-2.0-flash` or newer flash model (free tier friendly)
- The model returns a `function_call` part → you execute → send back a `function_response` part
- Docs: https://ai.google.dev/gemini-api/docs/function-calling

**Read:**
- [ ] Gemini function calling docs (basic flow + examples only)
- [ ] Anthropic "Building effective agents" — https://www.anthropic.com/research/building-effective-agents (concepts; provider-agnostic)
- [ ] (Optional, AFTER building) Thorsten Ball "How to build an agent" — ampcode.com/how-to-build-an-agent

**Done when:**
- [ ] Loop handles 2+ tool calls in one conversation
- [ ] Every API call is logged; you can watch the message array grow
- [ ] You can explain in one sentence why the tool result is sent back as a new message in the conversation history

---

## STEP 2: File Tools (Week 1–2)

**Build:** Three real tools: `read_file(path)`, `list_files(dir)`, `edit_file(path, old_str, new_str)`. Then: create a small Python file with a deliberate bug, and prompt the agent: "There's a bug in calc.py, find it and fix it."

**Key lessons:** tool descriptions ARE prompt engineering; return errors as strings (not exceptions) so the model can self-correct; str-replace editing beats whole-file rewrite.

**Read:**
- [ ] Gemini docs: function declarations / schemas (how descriptions shape behavior)
- [ ] Anthropic "Claude Code: best practices" blog — what tools a production agent exposes
- [ ] (Optional) Aider's tool schemas on GitHub

**Done when:**
- [ ] Agent finds and fixes a single-file bug end-to-end without you touching the file
- [ ] Agent recovers gracefully when it tries to read a nonexistent file (error string → retries correctly)

---

## STEP 3: Shell + Tests + Sandboxing (Week 2–3)

**Build:** `run_bash(command)` tool with `subprocess` (ALWAYS set `timeout=`). Agent workflow: fix bug → run pytest → read failures → fix again → re-run until green. Then containerize: agent runs inside Docker, repo mounted as volume.

**Read:**
- [ ] Docker Get Started parts 1–2 (build image, run container, mount volume)
- [ ] Anthropic "Computer use" docs — safety/sandboxing section (how a lab frames shell-access risk)
- [ ] (Optional) Python subprocess docs: timeout, capture_output

**Done when:**
- [ ] Agent fixes a bug it can only diagnose by RUNNING the tests (not visible by reading)
- [ ] An infinite-loop command gets killed by your timeout, agent sees the error and adapts
- [ ] Everything runs inside a container; agent cannot touch your host filesystem

---

## STEP 4: Real Repos + Context Management (Week 3–4)

**Build:** `search_code(pattern)` tool (shell out to ripgrep). Truncation policy for big files (head + tail, or line ranges). Conversation-history compaction when context grows. Test on a real small open-source repo (~5–50 files): give it a real closed issue, compare its patch to the actual fix.

**Decision point:** if Gemini free-tier limits or model quality blocks you here, consider $5 Anthropic top-up (Haiku/Sonnet) for the rest.

**Read:**
- [ ] Anthropic "Effective context engineering for AI agents" blog
- [ ] ripgrep README (flags: -n, -C, -t, --max-count)
- [ ] (Optional) Aider's "repo map" blog post — best cheap trick in repo-scale context

**Done when:**
- [ ] Agent solves an issue requiring changes across 2+ files
- [ ] A repo too big for the context window still works (search + snippets, not whole files)
- [ ] You have a written (even 5-line) policy for what gets truncated/summarized when

---

## STEP 5: Planning + Sub-agents (Week 5)

**Build:** Plan-then-execute mode: agent first writes a step plan, then executes steps. A sub-agent: e.g. "reviewer" agent that critiques the main agent's diff before finalizing. Compare: does planning actually improve success on your test issues, or just burn tokens? Keep notes.

**Read:**
- [ ] RE-READ "Building effective agents" — orchestrator-workers + evaluator-optimizer patterns (it reads differently now)
- [ ] Anthropic "How we built our multi-agent research system" blog
- [ ] (Optional) ReAct paper (arxiv 2210.03629) — you already implemented it; the paper names it

**Done when:**
- [ ] You have at least one concrete example where planning helped, and one where it didn't
- [ ] Reviewer sub-agent catches at least one real mistake the main agent made

---

## STEP 6: SWE-bench Lite + Write-up (Week 6)

**Build:** Run your agent on a subset (e.g. 25–50 instances) of SWE-bench Lite. Score it. Analyze every failure: loop? wrong file? bad edit? context overflow? Write the blog post / README: architecture, score, failure taxonomy, lessons.

**Read:**
- [ ] swebench.com — task format (issue in, patch out, hidden tests judge)
- [ ] SWE-bench GitHub repo README — running the harness
- [ ] (Optional) SWE-agent paper — their "agent-computer interface" findings validate your Step 2 work

**Done when:**
- [ ] You have a real % score on SWE-bench Lite subset
- [ ] A failure taxonomy table (failure mode → count → example)
- [ ] Public write-up + repo published. THIS is the interview asset.

---

## After this (optional Week 7–8)
Port the loop architecture to a Kalpastro content agent → "built a SWE-bench-evaluated agent, then applied it to an autonomous content business I run."

## Provider escape hatches
- Gemini free tier: ~flash models, generous daily limits
- Groq free tier: Llama models, OpenAI-compatible
- GitHub Models: free with GitHub account, OpenAI-compatible
- Ollama local: qwen2.5-coder:7b / llama3.1:8b (offline fallback; dumber but educational)
- OpenAI-compatible format = same code, swap base URL

## Progress log
| Date | Step | What I did | Stuck on |
|------|------|-----------|----------|
|      |      |           |          |
