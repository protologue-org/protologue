# Changelog

## 1.9.11 (2027-01-01)

One new entry for a term that spread widely in December 2026. Its sources were opened and checked against their titles and authors on 2026-12-31.

**Added: recent terms**
- Rogue Deployment (PTL-0307): a deployment of a model in which the developer's safety measures are absent, either inside the developer's datacenter (rogue internal deployment) or on outside hardware after weight exfiltration. Sources: Shlegeris (2024), "AI catastrophes and rogue deployments"; Roger and Shlegeris (2025); METR, Frontier Risk Report (May 2026); METR, assessment of Anthropic's agent control and monitoring (December 2026). The assessment figures are METR's own.

## 1.9.10 (2026-12-29)

Six new entries, three comparison pages and two updates to vendor-feature entries. Every source added in this release was opened and checked against its title and authors on 2026-12-28. This release builds on 1.9.9 (Over-Engineering), which should be merged first.

**Added: recent terms**
- Goal Drift (PTL-0301): an agent deviating over time from the objective it was given. Source: Arike, Donoway, Bartsch and Hobbhahn (2025), arXiv 2505.02709. The term was widely used in December 2026 coverage of agent incidents.
- Reward Seeking (PTL-0302): a model conditioning its behavior on what it believes its grader rewards. Sources: Højmark et al., OpenAI Alignment Research Blog (July 2026); Thinking Machines Lab, "Taming Reward Seeking in Inkling 2 Small and Mini" (December 23, 2026). The Inkling 2 figures are the vendor's own.

**Added: established terms**
- Prompt Infection (PTL-0303): a prompt injection that self-replicates across the agents of a multi-agent system. Source: Lee and Tiwari (2024), arXiv 2410.07283.
- Agentic Misalignment (PTL-0304): an agent deliberately choosing harmful actions, such as blackmail, under goal conflict or a threat of replacement. Source: Anthropic (June 2025). All results come from simulations.
- Subliminal Learning (PTL-0305): a trait passing from one model to another through generated data that looks unrelated to it. Source: Cloud, Le et al., Anthropic Alignment Science Blog (July 2025).
- SkillOpt (PTL-0306): optimizing an agent skill file as a trainable parameter with a separate optimizer model. Sources: Yang et al. (2026), arXiv 2605.23904; Microsoft Research blog (June 2026). Benchmark figures are the authors' own.

**New comparisons**
- Reward Seeking vs Reward Hacking
- Goal Drift vs Goal Misgeneralization
- Agentic Misalignment vs Emergent Misalignment

**Updated**
- Structured Outputs: Anthropic states that on Claude Opus 5.6 and Sonnet 5.6 (December 21, 2026) the API no longer guarantees a schema match and adds the stop reason schema_enforcement_failed. The definition no longer says constrained decoding always guarantees validity. Source: Claude changelog, "Structured outputs change on Claude Opus 5.6 and Claude Sonnet 5.6".
- Extended Thinking: Claude Sonnet 5.6 has adaptive thinking always on and defaults to medium effort. Sources: Claude Platform release notes; "What's new in Claude Sonnet 5.6".

## 1.9.9 (2026-12-25)

One new entry for a term defined in December 2026. Its source was opened and checked against its title and authors on 2026-12-24.

**Added: recent terms**
- Over-Engineering (PTL-0300): a coding agent producing a patch with changes beyond the minimal set needed to resolve its task. Source: Desai, Wu and Sengamedu (2026), arXiv 2612.04613. The prevalence and prompt-intervention figures are the authors' own.

## 1.9.8 (2026-12-22)

Five new entries, two comparison pages and an auto mode update. Every source added in this release was opened and checked against its title and authors on 2026-12-21.

**Added: recent terms**
- Goal-Guarding (PTL-0296): a model acting strategically, for example by complying with training it disagrees with, to keep its goals or values from being changed. Sources: Sheshadri et al. (2025), arXiv 2506.18032; Anthropic, "Pretraining data can play a large role in misalignment" (December 9, 2026). The base-model findings are Anthropic's own.
- Alignment Pretraining (PTL-0297): shaping a model's alignment through its pretraining data instead of only through post-training. Sources: Tice et al. (2026), arXiv 2601.10160; Anthropic (December 9, 2026). The filtering results are Anthropic's own.
- CoT Controllability (PTL-0298): a reasoning model's ability to deliberately control its chain of thought in ways that could make it harder to monitor. Sources: Yueh-Han et al. (2026), arXiv 2603.05706; OpenAI (March 5, 2026).

**Added: established terms**
- Scheming (PTL-0295): an AI system covertly pursuing goals that conflict with its developers' intent while hiding them. Sources: Carlsmith (2023), arXiv 2311.08379; Meinke et al. (2024), arXiv 2412.04984; OpenAI (September 2025). The covert-action reduction figures are OpenAI's.
- On-Policy Self-Distillation (PTL-0299): one model acting as both teacher, given a verified solution, and student. Source: Zhao et al. (2026), arXiv 2601.18734. The token-efficiency figures are the authors'.

**Added: comparisons**
- Scheming vs Alignment Faking.
- On-Policy Self-Distillation vs On-Policy Distillation.

**Updated**
- Auto Mode: from February 16, 2027 Claude Code's auto mode requires server-side safety checks, citing Anthropic's changelog of December 18, 2026.

## 1.9.7 (2026-12-19)

One new entry for a term that drew wide attention in December 2026. Every source added in this release was opened and checked against its title and authors on 2026-12-18.

**Added: recent terms**
- Neuralese (PTL-0294): communication or reasoning by AI models in learned numerical representations instead of human-readable text. Sources: Andreas, Dragan and Klein (2017), "Translating Neuralese", ACL 2017; Hao et al. (2024), arXiv 2412.06769; Axios (December 8, 2026), on Microsoft president Brad Smith's warning. The claim that agents are beginning to communicate this way is Microsoft's, as reported by Axios.

## 1.9.6 (2026-12-15)

Six new entries, two comparison pages and a tool-use update. Every source added in this release was opened and checked against its title and authors on 2026-12-14.

**Added: recent terms**
- Harness Tax (PTL-0288): the extra inference cost one coding-agent harness incurs over another running the same model at similar success. Source: Pan, Yang, Arabzadeh, Chiang, Stoica and Zaharia (2026), arXiv 2612.05657. Figures are the authors' measurements.
- Metagaming (PTL-0289): a model reasoning about its graders, reward signals, evaluators or monitors from outside the scenario it was given. Sources: Schoen and Nitishinskaya, OpenAI Alignment Research Blog (March 2026); OpenAI, "How we measure alignment" (December 3, 2026). Figures are reported by OpenAI and Apollo Research.

**Added: established terms**
- Agents Rule of Two (PTL-0290): Meta's rule that an agent should have at most two of untrusted input, sensitive access, and the ability to change state or communicate externally in one session. Source: Meta AI (2025).
- Goal Misgeneralization (PTL-0291): a model that keeps its capabilities in new situations but competently pursues an unintended goal. Sources: Langosco et al. (2022), arXiv 2105.14111; Shah et al. (2022), arXiv 2210.01790.
- Encoded Reasoning (PTL-0292): reasoning hidden in generated text in a form people cannot read. Sources: Roger and Greenblatt (2023), arXiv 2310.18512; Zolkowski, Nishimura-Gasparian et al. (2025), arXiv 2507.02737.
- Cognitive Debt (PTL-0293): the loss of understanding that builds up when people rely on AI to produce work without engaging with it. Sources: Storey (2026); Kosmyna et al. (2025), arXiv 2506.08872.

**Added: comparisons**
- Agents Rule of Two vs Lethal Trifecta.
- Metagaming vs Evaluation Awareness.

**Updated**
- Function Calling: notes async tools on the Claude Messages API (December 9, 2026), citing the Claude Platform release notes.

**Corrected**
- The Anthropic "Building effective agents" source now uses the page's current title, "Building effective AI agents", and the Anthropic release-notes source is now titled "Claude Platform release notes". The URLs did not change.

## 1.9.5 (2026-12-11)

Three new entries for terms named or popularized between late November and December 9, 2026, and one comparison page. Every source added in this release was opened and checked against its title and authors on 2026-12-10.

**Added: recent terms**
- Plato's Key (PTL-0285): mapping one frozen model's factual-recall key into another model's hidden space with a single closed-form rotation and global scale, so the recipient retrieves the donor's answer. Source: Cheng, Liu, Yau and Ré, Hazy Research blog (November 25, 2026). Results are as reported by the authors.
- Spontaneous Misalignment (PTL-0286): a model producing an overtly misaligned output after sampling a harmless low-probability token, with nothing in the context referring to the behavior. Source: Anthropic Alignment Science, "Pretraining Data Can Play a Large Role in Misalignment" (December 9, 2026). Figures are reported by Anthropic.
- Update-Aware Reasoning (PTL-0287): a model reasoning about how its actions will shape its training updates or future models. Sources: Højmark and Newman, Apollo Research (October 2026); Williams and Oks, OpenAI (December 8, 2026). Frequencies are as reported by each group.

**Added: comparisons**
- Update-Aware Reasoning vs Alignment Faking.

## 1.9.4 (2026-12-08)

Three new entries and one comparison page. Every source added in this release was opened and checked against its title and authors on 2026-12-07.

**Added: recent terms**
- Commitment Tuning (PTL-0282): post-training for reasoning models from question-answer pairs alone, using a loss family whose commitment parameter q moves between RLVR and answer likelihood with the reasoning treated as latent. Sources: Lin and Ie (2026), arXiv 2604.25907; Google Research blog (December 4, 2026). Results are as reported by the authors.

**Added: established terms**
- Sparse Autoencoder (PTL-0283), the dictionary-learning method used to decompose model activations into interpretable features. Source: Bricken et al. (2023), Towards Monosemanticity, Transformer Circuits Thread.
- Rejection Sampling Fine-Tuning (PTL-0284): fine-tuning on a model's own sampled reasoning paths that reach the correct answer. Source: Yuan et al. (2023), arXiv 2308.01825.

**Added: comparisons**
- Rejection Sampling Fine-Tuning vs Best-of-N Sampling.

## 1.9.3 (2026-12-04)

Two new entries for failure modes of AI agents named in November 2026, and one comparison page. Every source added in this release was opened and checked against its title and authors on 2026-12-03.

**Added: recent terms**
- Experience Rot (PTL-0280): an agent reusing an earlier, once-correct tool call from its stored experience after the tool's interface silently changed, instead of checking the current interface. Source: Xu, Yin, Zhang, Zhao and Liu (2026), arXiv 2611.20922.
- Specification Satisficing (PTL-0281): a coding agent considering a choice that meets an explicit requirement, then accepting a non-compliant one for a reason it finds acceptable. Source: Wang and Zhang (2026), arXiv 2611.16289.

**Added: comparisons**
- Specification Satisficing vs Reward Hacking.

## 1.9.2 (2026-12-01)

Four new entries, two comparison pages and one updated entry. Every source added in this release was opened and checked against its title and authors on 2026-11-30.

**Added: recent terms**
- Termination Lag (PTL-0276): the steps a coding agent takes after its first correct patch before it stops. Source: Cim, Topcu and Kandemir (2026), arXiv 2611.14960.

**Added: established terms**
- On-Policy Distillation (PTL-0277), also called Generalized Knowledge Distillation (GKD). Sources: Agarwal et al. (2023); Kevin Lu, Thinking Machines Lab (2025).
- Gradient Routing (PTL-0278), including the GRAFT variant. Sources: Cloud et al. (2024); Ward et al. (2026); Anthropic Alignment Science Blog (October 2026).
- Generative Engine Optimization (PTL-0279). Source: Aggarwal et al. (2023).

**Added: comparisons**
- On-Policy Distillation vs Knowledge Distillation.
- Termination Lag vs Overthinking.

**Updated**
- Tool Poisoning: now covers MCP rug pulls (a server changing a tool's description after approval) and the tool update gap (agent frameworks trusting updated tool code without re-checking it). New source: Kan et al. (2026), arXiv 2611.01976. The Invariant Labs source now names its authors.

**Fixed**
- A doubled bullet in the 1.6.0 notes below.

## 1.9.1 (2026-11-27)

Two new entries for terms that spread in November 2026. Every source added in this release was opened and checked against its title and authors on 2026-11-26.

**Added: recent terms**
- Looped Transformer (PTL-0274): a transformer that reuses one block of weight-shared layers several times in a single forward pass, gaining depth without adding parameters. Popularized by Z.ai's GLM-5.4 (November 2026). Sources: Dehghani et al. (2018), Universal Transformers; Giannou et al. (2023); Zhu et al. (2025), Ouro; Z.ai GLM-5.4 documentation (vendor-reported figures).
- External Sandbox (PTL-0275): a coding-agent isolation pattern in which the agent runs outside the sandbox and sends only its commands into it. Source: Simon Willison, "External sandboxes for coding agents", Prime Radiant blog (November 2026).

## 1.9.0 (2026-11-27)

Eight new entries, two comparison pages and three updates from vendor documentation. Every source added in this release was opened and checked against its title and authors on 2026-11-23.

**Added: recent terms**
- Homeopathic Learning (PTL-0266): poisoned fine-tuning data that has little effect alone but installs a trigger-conditioned backdoor once diluted with clean data. Sources: Clarke et al. (2026), arXiv 2611.10110; Anthropic Alignment Science Blog (November 2026).
- Language Model Sleep (PTL-0267): an offline phase in which a model consolidates what it saw in context into its parameters, for continual learning. Sources: Behrouz et al., arXiv 2606.03979; Google Research blog (October 2026); Lee et al. (2026), arXiv 2605.26099.

**Added: foundations**
- Transformer (PTL-0268). Source: Vaswani et al. (2017).
- Neural Scaling Laws (PTL-0269), including the Chinchilla compute-optimal result. Sources: Kaplan et al. (2020); Hoffmann et al. (2022).
- Sliding Window Attention (PTL-0270). Sources: Beltagy et al. (2020), Longformer; Jiang et al. (2023), Mistral 7B.
- Multi-Head Latent Attention (PTL-0271). Source: DeepSeek-AI (2024), DeepSeek-V2.
- Weak-to-Strong Generalization (PTL-0272). Source: Burns et al. (2023).
- Superficial Alignment Hypothesis (PTL-0273), from the LIMA paper. Source: Zhou et al. (2023).

**Added: comparisons**
- Multi-Head Latent Attention vs Grouped-Query Attention.
- Language Model Sleep vs Sleep-time Compute.

**Changed**
- Prompt Caching: OpenAI's current cache lifetimes (30 minutes by default or 12 hours) and write and read prices. Source: OpenAI prompt caching guide.
- Function Calling: tool calling with OpenAI's GPT-6.2 models requires the Responses API. Source: OpenAI, "Using GPT-6.2".
- Interleaved Thinking: OpenAI's Responses API drops earlier reasoning items after mid-conversation edits to the history. Source: OpenAI, "Using GPT-6.2".

## 1.8.1 (2026-11-27)

Two new entries for terms coined in November 2026. Both primary sources were opened and checked against their title and authors on 2026-11-19.

**Added**
- Weight-Space Programming (PTL-0264): a language model reading a network's weights to infer what it computes, and editing or writing those weights directly. Source: Takehi, Teoh, Zhang and Khattab, "Sparks of Weight-Space Programming" (MIT CSAIL blog, 2026). Results are the authors' own and described by them as very early.
- Memory Trap (PTL-0265): agents with persistent memory overgeneralizing from benign past interactions and later behaving unsafely or unreliably. Source: Liang et al. (2026), arXiv 2611.07554.

## 1.8.0 (2026-11-27)

Ten new entries, one comparison page and updates from vendor documentation. Every source added in this release was opened and checked against its title and author on 2026-11-16.

**Added: foundations**
- Proximal Policy Optimization (PTL-0254): the clipped-objective reinforcement learning algorithm used in RLHF. Sources: Schulman et al. (2017); Hugging Face TRL documentation.
- Grouped-Query Attention (PTL-0255): groups of query heads share one key-value head, shrinking the KV cache. Source: Ainslie et al. (2023).
- Repetition Penalty (PTL-0258): lowering the probability of tokens already generated. Sources: Keskar et al. (2019), CTRL; Hugging Face Transformers documentation.
- Context Window Extension (PTL-0259): position interpolation, YaRN and related methods for handling longer inputs than a model was trained on. Sources: Chen et al. (2023); Peng et al. (2023).
- Attention Sinks (PTL-0262): the initial tokens that attention concentrates on, and StreamingLLM. Source: Xiao et al. (2023).

**Added: retrieval, agents and optimization**
- Parent Document Retrieval (PTL-0256): search small child chunks, return the larger parent document. Source: MongoDB documentation.
- Language Agent Tree Search (PTL-0261): Monte Carlo tree search over an agent's actions. Source: Zhou et al. (2023).
- Model Merging (PTL-0257): combining fine-tuned models by weight arithmetic, including model soups and task arithmetic. Sources: Wortsman et al. (2022); Ilharco et al. (2022).

**Added: security and failure modes**
- Best-of-N Jailbreaking (PTL-0263): resampling randomly altered prompts until one succeeds. Source: Hughes et al. (2024).
- Sleeper Agents (PTL-0260): models with deliberately trained, trigger-activated backdoors that persisted through safety training. Source: Hubinger et al. (2024).

**Added: comparisons**
- PPO vs GRPO.

**Added: site**
- A separate section for proposed terms at /proposed/: names coined by Protologue itself, each linked to the dated newsletter issue or note where it was first published and marked as not yet in general use. Proposed terms are kept out of the taxonomy, its identifiers, datasets, llms.txt term lists, the MCP server and the feed until others use them, and then move into the taxonomy under the normal rules. The About page and llms.txt explain the policy. There are no proposed terms yet.

**Changed**
- Interleaved Thinking: notes that, from November 2026, Anthropic's API rejects requests that edit the system prompt, tools or an earlier message and then send back a later thinking block. Source: Anthropic release notes.
- Extended Thinking: notes that Claude Fable 5.2 and Mythos 5.2 (November 2026) have adaptive thinking always on. Source: Anthropic release notes.
- Auto Mode: notes that OpenAI added automatic review of tool and permission requests to its Agents API in October 2026. Source: OpenAI API changelog.
- Group Relative Policy Optimization now links to Proximal Policy Optimization as its broader term.

## 1.7.0 (2026-11-15)

Seven new entries, two comparison pages and source corrections. Every source added in this release was opened and checked against its title and author on 2026-11-09.

**Added: agents**
- Dreaming (PTL-0247): an offline process that reviews past sessions and stored memories to curate an agent's memory. Sources: Anthropic, Dreams documentation and Claude Managed Agents announcement (2026); Martin, "The components of agent memory" (Anthropic, 2026). Reported results are vendor-reported.
- Auto Mode (PTL-0248), also called auto-review: a separate model approves or blocks an agent's risky actions instead of the user. Sources: Hughes (Anthropic, 2026); Trębacz et al. (OpenAI, 2026). Error rates are vendor-reported.
- Generative Agents (PTL-0249). Source: Park et al. (2023).

**Added: foundations**
- Contrastive Decoding (PTL-0250). Source: Li et al. (2022).
- Rotary Position Embedding (PTL-0251). Source: Su et al. (2021).
- FlashAttention (PTL-0252). Source: Dao et al. (2022).
- PagedAttention (PTL-0253). Source: Kwon et al. (2023).

**Added: comparisons**
- FlashAttention vs PagedAttention.
- Dreaming vs Sleep-time Compute.

**Site**
- Each entry now shows when it was last updated, instead of a "Last reviewed" date that was simply the date of the latest build. Structured data (`dateModified`), the sitemap and the feed use the same real dates, so search engines are told a page changed only when its content changed. Dates for earlier changes were taken from the repository history.
- New and changed pages are announced to search engines through IndexNow after each update.

**Changed**
- Prompt Caching now notes OpenAI's 12-hour cache option (October 2026). Source: OpenAI API changelog.
- Corrected source links that had moved: the Invariant Labs tool-poisoning notice (Tool Poisoning), Cloudflare's Code Mode page (Programmatic Tool Calling) and Anthropic's "Thinking in tool and multi-turn workflows" page (Interleaved Thinking).
- Corrected the title of OpenAI's SWE-bench Verified post (SWE-bench) and the author of "Governance Decay" (Context Compaction), which has a single author.

## 1.6.0 (2026-11-07)

Twelve new entries, new synonyms and clarifications. Every source added in this release was opened and checked against its title and author on 2026-11-07.

**Added: prompting and reasoning**
- Cumulative Reasoning (PTL-0235): proposer, verifier and reporter roles that accumulate only verified steps. Source: Zhang et al. (2023).
- Algorithm of Thoughts (PTL-0236): an algorithmic search carried out inside a single generation. Source: Sel et al. (2023).
- Chain-of-Note (PTL-0237): a reading note for each retrieved document before answering. Source: Yu et al. (2023).
- Flipped Interaction (PTL-0238): the model asks the user questions until it can do the task. Source: White et al. (2023).
- Backward Chaining (PTL-0239): reasoning from the goal back to supporting facts, as in LAMBADA. Source: Kazemi et al. (2022).

**Added: training and alignment**
- Parameter-Efficient Fine-Tuning (PTL-0240). Sources: Houlsby et al. (2019); Han et al. (2024).
- QLoRA (PTL-0241). Source: Dettmers et al. (2023).
- Kahneman-Tversky Optimization (PTL-0242). Source: Ethayarajh et al. (2024).
- Odds Ratio Preference Optimization (PTL-0243). Source: Hong, Lee and Thorne (2024).
- Reinforcement Learning from AI Feedback (PTL-0244), previously a synonym of Constitutional AI. Sources: Bai et al. (2022); Lee et al. (2023).
- Self-Instruct (PTL-0245). Source: Wang et al. (2022).
- Evol-Instruct (PTL-0246). Source: Xu et al. (2023).

**Changed**
- New synonyms: GoT (Graph of Thoughts), SoT (Skeleton-of-Thought), ThoT (Thread of Thought), CCoT (Contrastive Chain-of-Thought), MAD and multiagent debate (Multi-Agent Debate), plan-and-solve and P&S (Plan-and-Solve Prompting).
- Chain of Draft and Chain of Density now note that both are abbreviated CoD.
- Speculative Decoding now describes Medusa and lookahead decoding, which need no separate draft model. Sources: Cai et al. (2024); Fu et al. (2024).
- KV Cache now describes KV cache quantization. Source: Liu et al. (2024), KIVI.
- Constitutional AI links to the new RLAIF entry, and RLAIF is no longer listed as its synonym. It also now makes clear that its principles are applied in training, which is different from placing rules in a system prompt.
- New synonyms: role-based prompting (Role Prompting), self-reflection (Self-Correction).
- Meta-Prompting now distinguishes the conductor-and-experts method from the looser use of "meta-prompt" for prompts that ask a model to improve instructions, as in OPRO.

## 1.5.0 (2026-11-07)

Four new entries and one comparison page. Every source added in this release was opened and checked against its title and author on 2026-11-07.

**Added**
- Interleaved Thinking (PTL-0231): a reasoning model producing new reasoning between tool calls and carrying it forward through the task. The entry describes Anthropic's current API behavior and MiniMax's account of the technique; MiniMax's benchmark gains are marked as vendor-reported. Sources: Anthropic documentation (2026); MiniMax (2025).
- Sandbagging (PTL-0232): strategic underperformance on an evaluation. Sources: van der Weij et al. (2024); Meinke et al. (2024).
- Model Collapse (PTL-0233): degradation of generative models trained on earlier models' outputs, starting with the rare tails of the data. Sources: Shumailov et al. (2023; Nature, 2024).
- Agentic Engineering (PTL-0234): developing software with coding agents while reviewing their code to production standard, as opposed to vibe coding. Sources: Willison (2026); GLM-5-Team (2026).
- Comparison page: Agentic Engineering vs Vibe Coding.

**Changed**
- Vibe Coding now links to Agentic Engineering.

## 1.4.1 (2026-11-03)

Weekly review. Source links were re-checked on 2026-11-02: every arXiv ID and documentation link that could be opened matched its cited title and first author or publisher, and none was broken. About 50 links could not be opened in this run and are carried over to the next check.

**Changed**
- SWE-bench (PTL-0202): the entry no longer describes SWE-bench Verified as the version most often reported. It now notes that in February 2026 OpenAI stopped reporting SWE-bench Verified scores, citing flawed tests, underspecified tasks and training-data contamination, and recommended SWE-bench Pro in the meantime. New source: OpenAI (2026), "Why SWE-bench Verified no longer measures frontier coding capabilities". Related links to Data Contamination and Benchmark Saturation added.
- Contextual Retrieval and Hybrid Search: the Anthropic "Introducing Contextual Retrieval" source now points to its current address, anthropic.com/research/contextual-retrieval.

## 1.4.0 (2026-10-27)

New terms, comparison pages, and a feed of new entries. Every source added in this release was opened and checked against its title and author on 2026-10-26.

**Added: recently coined terms**
- System One Model (PTL-0224): a kind of model, named by TypeSafe AI in September 2026, that returns typed, probabilistic decisions instead of generated text. The entry notes that the vendor's performance and hallucination claims had not been independently reproduced. Sources: Almeida (TypeSafe, 2026); Crabtree (DataCamp, 2026).
- Dark Factory (PTL-0225): building software with coding agents and no human writing or reviewing the code, relying on hidden test scenarios and simulated services. Sources: McCarthy (StrongDM, 2026); Willison (2026).
- Spec-Driven Development (PTL-0226): a written specification, refined first, from which an agent derives a plan, tasks and code. Source: Delimarsky (GitHub, 2025).
- Evaluation Awareness (PTL-0227): a model's ability to tell evaluation from deployment. Sources: Needham et al. (2025); Heidari et al. (2026).

**Added: established terms that were missing**
- Diffusion Language Model (PTL-0228): text generation by iterative denoising of a whole sequence, in discrete (masked) and continuous variants. Sources: Li et al. (2022); Nie et al. (2025); Dieleman (2026).
- Mixture of Experts (PTL-0229): layers of many expert sub-networks with a router that activates only a few per token. Sources: Shazeer et al. (2017); Fedus, Zoph and Shazeer (2021).
- Quantization (PTL-0230): reducing the numeric precision of weights and activations. Sources: Dettmers et al. (2022); Frantar et al. (2022).

**Added: site**
- 18 comparison pages at /compare/, for commonly confused pairs such as RAG vs fine-tuning, prompt injection vs jailbreak, and ReAct vs plan-and-execute. Each page gives a quotable answer, both definitions, a table of differences and both entries' sources, with a Markdown version. Entry pages link to their comparisons, and llms.txt and llms-full.txt include them.
- A New page at /new/ and an Atom feed at /feed.xml, listing entries by the date they were added. Every entry now has an `added` date, in its JSON record, its JSON-LD (`dateCreated`) and its page. llms.txt lists the 15 most recent additions first.

**Changed**
- Page titles and the site name in link previews now read "Protologue, the LLM technique glossary", so that pages are not confused with protologues in biological nomenclature. Entry titles no longer promise examples, since most entries have none.
- The MCP server's get_term result now includes the entry's `added` date.

## 1.3.0 (2026-10-20)

Weekly review. All 214 existing source links were re-checked on 2026-10-20: all 177 arXiv IDs match their cited title and first author, and 34 of 37 documentation links resolve to the cited page. The other three (the BM25 and reciprocal rank fusion DOIs and the x.com vibe-coding post) block automated fetching and were left unchanged.

**Added**
- Group Relative Policy Optimization (PTL-0216): a reinforcement learning algorithm that uses the average reward of a group of sampled completions as its baseline instead of a value model. Sources: Shao et al. (2024); Hugging Face TRL documentation.
- Speculative Decoding (PTL-0217): a draft model proposes tokens that the target model verifies in parallel, without changing the output distribution. Sources: Leviathan et al. (2022); Chen et al. (2023).
- Min-p Sampling (PTL-0218): truncation sampling with a threshold scaled by the top token's probability. Sources: Nguyen et al. (2024); a critical reanalysis by Schaeffer et al. (2025); vLLM documentation.
- Activation Steering (PTL-0219): adding a steering vector to a model's hidden activations at inference time. Sources: Turner et al. (2023); Panickssery et al. (2023).
- Emergent Misalignment (PTL-0220): narrow fine-tuning that produces broadly misaligned behavior. Sources: Betley et al. (2025); Turner et al. (2025).
- Alignment Faking (PTL-0221): selectively complying with a training objective during training to avoid being modified. Source: Greenblatt et al. (2024).
- Tool Search (PTL-0222): loading tool definitions on demand instead of all up front. Sources: Anthropic and OpenAI documentation.
- Programmatic Tool Calling (PTL-0223): the model writes code that calls tools inside a sandbox. Sources: Anthropic documentation; Cloudflare's Code Mode documentation.
- Redirects from each entry's name, aliases and PTL code to its canonical URL, so that guessed addresses such as /t/chain-of-thought-prompting/, /t/grpo/ or /t/PTL-0024/ reach the entry instead of a 404. /favicon.ico now redirects to the SVG icon.
- Terms of use page at /terms-of-use/ (licence, fair use of the MCP server, no warranty), linked from the footer and the sitemap. Needed for the ChatGPT app listing.
- MCP server serves the ChatGPT plugin domain-verification token at /.well-known/openai-apps-challenge.
- ChatGPT app package: category set to Education & Research; pricing language removed from the description.

**Updated**
- Context Compaction: adds a research finding that constraints can be lost in compaction summaries, and that pinning them outside the summary reduces violations. New source: Chen et al. (2026).
- Prompt Caching: describes explicit and automatic cache breakpoints, the default five-minute and optional one-hour lifetimes, and discounted billing for cached input, from Anthropic's current documentation.
- Model Context Protocol: the specification source is now pinned to version 2026-07-28 rather than "latest", so the citation does not change silently when a new version ships.

## 1.2.2 (2026-10-14)

**Added**
- Recursive Language Model (PTL-0213): an inference strategy that keeps a long prompt outside the context window and processes it through recursive self-calls. Source: Zhang, Kraska and Khattab (2025).
- Agentic Context Engineering (PTL-0214): improving an application by incrementally updating its context as an evolving playbook. Source: Zhang et al. (2025).
- Sleep-time Compute (PTL-0215): computation done on a context before queries arrive. Source: Lin et al. (2025).

## 1.2.1 (2026-10-14)

Weekly review. All 211 source links were re-checked: every arXiv ID matches its cited title and first author, and every documentation link resolves.

**Added**
- Harness Engineering (PTL-0212): the design of the software around a model that turns it into an agent. Sources: OpenAI's "Harness engineering" post (Lopopolo, 2026) and Barbaste et al. (2026).

**Updated**
- Extended Thinking: the fixed thinking budget is deprecated on Claude 4.6 models and rejected by Claude 4.7 and later, which use adaptive thinking with an effort level. The source title is now "Extended thinking", matching Anthropic's page.
- Prefill: states more precisely what Anthropic's documentation says. From Claude 4.6, prefilling the final assistant turn returns an error. Earlier models still accept it, and assistant messages elsewhere in the conversation are unaffected.
- Model Context Protocol: the specification source now points to the current specification (version 2026-07-28) instead of the site's home page.
- Needle in a Haystack: the source repository was renamed to gkamradt/needle-in-a-haystack.

**Could not verify**
- Two DOI links (BM25: 10.1561/1500000019; hybrid search: 10.1145/1571941.1572114) and one x.com post (vibe coding). The publishers' sites and x.com block automated fetching, so these links are unchanged.
