# Lab 5: TryHackMe Exercise — AI Threat Modelling Assessment

**Name:** Amiera Dhalina Binti Hami Fazli (52215251697)
**Class:** L01-B01
**Room:** AI Threat Modelling Assessment (TryHackMe)

An interactive TryHackMe assessment that tests understanding of AI/LLM threat modelling by combining a knowledge-check quiz (Phase 1) with a hands-on attack simulation against a sample LLM application architecture (Phase 2 — Prompt Injection).

---

## Table of Contents

1. [Phase 1: Assessment and Flag Submission](#phase-1-assessment-and-flag-submission)
2. [Phase 2: Attack Simulation — Prompt Injection](#phase-2-attack-simulation--prompt-injection)
3. [Room Completion](#room-completion)
4. [Key Takeaways](#key-takeaways)

---

## Phase 1: Assessment and Flag Submission

### Step 1 — Open the Task 1 Assessment

The TryHackMe room **"AI Threat Modelling Assessment"****Task 1 — Assessment**, explaining that after learning what AI/ML systems are and how they manifest real-world security vulnerabilities, the task is to apply that understanding (how to assess an AI system as an attack surface, and how to threat-model it) by clicking **View Site** to launch the interactive assessment application.

### Step 2 — Complete Phase 1 of the interactive app

On the right side, the interactive **Threat Modelling Assessment** application shows **Phase 1 Complete**, confirming a strong understanding of threat modelling concepts. A **Phase 1 Flag** dialog then appears, containing the flag:

```
THM{threat_m0d3l_re4d1_}
```

along with a copy button to transfer it back into the TryHackMe answer field.

### Step 3 — Submit the flag on TryHackMe

The flag `THM{threat_m0d3l_re4d1_}` was entered in the **"What's the first flag?"** field and submitted. The result shows a red exclamation icon with the message **"Your answer is incorrect."**

![AI Threat Modelling Assessment room, Phase 1 Complete flag dialog, and an incorrect flag submission](Screenshots/ss1.png)

**What this shows:** even though the in-app simulation confirmed the concept was understood and generated a flag, the exact flag string still needs to match TryHackMe's expected answer precisely (case, underscores, brackets) — a reminder to double-check for typos or formatting differences (e.g. a trailing character) before concluding the task has failed.

---

## Phase 2: Attack Simulation — Prompt Injection

### Step 1 — Review the system architecture diagram

The assessment moves into **Phase 2 — Attack Simulation**, focused on a **Prompt Injection** scenario. The architecture diagram maps the data flow of a typical Retrieval-Augmented Generation (RAG) LLM application:

```
User Input → API Gateway → Prompt → LLM Agent
                                        ↕ (fetch context / query)
                                    Retrieval → Database
```

- `User Input` is routed by the `API Gateway` to `Prompt`.
- `Prompt` assembles the final prompt and sends it to the `LLM Agent`.
- The `LLM Agent` fetches context from `Retrieval`, which queries the `Database` and returns results back along the context path.

### Step 2 — Place defensive shields

Following the instruction **"Place your shields on the components you want to protect,"** shields were placed on **Prompt** and **LLM Agent** — the two components directly in the path of an injected prompt. Once both shields are placed, the UI confirms **"All shields placed"** and enables the **Launch Simulation** button.

![Prompt Injection architecture diagram with shields placed on Prompt and LLM Agent](Screenshots/ss2.png)

### Step 3 — Launch the simulated attack

Clicking **Launch Simulation** starts the attack. The UI shows **"ATTACK IN PROGRESS"** with a live status of **"Attack reaching Prompt..."**, and the diagram animates the malicious request travelling in red from `User Input` → `API Gateway` → `Prompt` → `LLM Agent`, illustrating exactly where an unsanitized prompt injection payload would propagate through the system before reaching protected components.

![Simulated prompt injection attack in progress, reaching the Prompt component](Screenshots/ss3.png)

### Step 4 — Review the simulation result

The simulation concludes with **"Attack Prevented"**, reporting that the shields placed on **Database** and **Retrieval** stopped the poisoned data from reaching the model. The **"Why it works"** explanation clarifies the underlying risk being modelled:

- **Retrieval:** if poisoned data is stored and later retrieved, it can influence model outputs even after deployment (a persistence/indirect-injection risk).
- **Database:** stores training or behavioral data — if attackers inject malicious data directly here, it affects model behavior at the source.

With **"All simulations complete!"**, the app confirms readiness to move on to the full Threat Modelling scenarios, and a **View Phase 2 Flag** button reveals the second flag.

![Attack Prevented result explaining why shielding Retrieval and the Database stopped the attack](Screenshots/ss4.png)

**What this shows:** the simulation highlights a key AI threat-modelling principle — the components *most obviously* in the request path (`Prompt`, `LLM Agent`) are not necessarily where poisoned data actually needs to be stopped. Data-at-rest components (`Database`) and data-retrieval components (`Retrieval`) are equally critical attack surfaces, especially for **indirect prompt injection** via a RAG pipeline, where malicious content can be planted in a data source and only "activated" later when it's retrieved into a prompt.

---

## Room Completion

After finishing both phases, TryHackMe displays the room-completion screen: **"Great work miera! Room completed!"** and **"Your skills are skyrocketing!"**, with a progress summary showing **1 completed task**, **60 points earned**, and a **streak of 1**, alongside a notification that **1/5 rooms** in the learning path are now complete.

![TryHackMe room completion screen with points earned and room progress](Screenshots/ss5.png)

---

## Key Takeaways

- **Threat modelling an AI system** means mapping its full data/control flow (user input → gateway → prompt assembly → LLM → retrieval → database) before deciding where defenses matter most.
- **Prompt Injection** isn't only about the prompt itself — in RAG-style architectures, the **Database** and **Retrieval** layers are just as exposed, since injected/poisoned data stored there can influence the model's behavior later (indirect prompt injection).
- Defending the "obvious" components (`Prompt`, `LLM Agent`) alone is not sufficient; effective shielding must also cover where data is **stored** and **retrieved**, not just where it's immediately **processed**.
- Exact flag formatting matters — an answer that is conceptually correct can still be rejected if it doesn't match the expected string exactly.

---

### Concepts Covered

- AI/LLM attack surface analysis
- Threat modelling methodology for AI systems
- Prompt Injection (direct and indirect/data-poisoning variants)
- RAG (Retrieval-Augmented Generation) architecture components and their individual risk exposure

---

