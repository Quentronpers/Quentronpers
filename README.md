# Quentin Decrossac

Eight years in B2B electronic security (CCTV) and EV charging, now a student at 42 Lyon (since November 2025). I build LLM tools that read technical documents, and I publish how often they get it wrong. I write the code with Claude Code. Every SecuExtractor figure is measured against a 50-datasheet ground truth, and its README explains how that ground truth was built.

## Tools used in these projects

![Python, C, Bash, Linux, Debian, Docker, Git, GitHub Actions, PyTorch](https://skillicons.dev/icons?i=python,c,bash,linux,debian,docker,git,githubactions,pytorch)

![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?logo=claude&logoColor=white) ![Ollama](https://img.shields.io/badge/Ollama-000000?logo=ollama&logoColor=white) ![Hugging Face Transformers](https://img.shields.io/badge/Hugging_Face_Transformers-FFD21E?logo=huggingface&logoColor=black) ![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?logo=langchain&logoColor=white) ![MCP](https://img.shields.io/badge/MCP-000000?logo=modelcontextprotocol&logoColor=white) ![Pydantic](https://img.shields.io/badge/Pydantic-E92063?logo=pydantic&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white) ![pdfplumber](https://img.shields.io/badge/pdfplumber-3776AB?logo=python&logoColor=white) ![uv](https://img.shields.io/badge/uv-DE5FE9?logo=uv&logoColor=white) ![raylib](https://img.shields.io/badge/raylib-000000?logo=raylib&logoColor=white)

## Featured

### [SecuExtractor](https://github.com/Quentronpers/SecuExtractor)
How often does a local LLM get CCTV power specs wrong? A pipeline that extracts power data from IP-camera datasheets, with a source quote for every value, deterministic checks, and a 50-datasheet ground truth.

- `qwen3:14b` on one 16 GB consumer GPU: 90.1 % of fields correct on 35 test datasheets, 96.4 % of the values it marks confident.
- A hosted 120B model does not beat it on this set (+2.1 points, not significant at 95 %).
- Both beat a regular-expression baseline. Missed targets and limitations are published in the README.

`Python` `Ollama` `pydantic` `evaluation` `bootstrap CI`

## 42 Lyon projects

### LLMs
| Project | What it does |
|---|---|
| [call-me-maybe](https://github.com/Quentronpers/call-me-maybe) | Function calling with a small model: constrained decoding masks the logits at each step, so the output always matches the JSON schema. |
| [Agent-Smith](https://github.com/Marchombre21/Agent-Smith) | Code agent written without an agent framework: the model writes Python, a sandbox runs it, the output goes back to the model. Runs MBPP and SWE-bench tasks on free LLM providers. Pair project with bfitte. |
| [RAG-against-the-machine](https://github.com/Quentronpers/RAG-against-the-machine) | Local RAG over the vLLM codebase: BM25 retrieval, answers from Qwen3-0.6B. Recall@5 of 85 % on the documentation questions. |

### Algorithms
| Project | What it does |
|---|---|
| [Fly-in](https://github.com/Quentronpers/Fly-in) | Routes a drone fleet through a network with capacity limits, as a max-flow problem on a time-expanded graph (Edmonds-Karp). Python, with an Arcade visualisation. |
| [push_swap](https://github.com/Quentronpers/push_swap) | Sorts a stack with a limited set of operations, picking the algorithm according to how disordered the input is. In C, pair project with ldemaill. |

### Games and networking
| Project | What it does |
|---|---|
| [The Answer Protocol](https://github.com/AYMAN-070/The-Answer-Protocol) | Multiplayer text adventure over TCP: a C server built on `select()`, a CLI client, and a Raylib GUI client. I designed the world and built the GUI. Pair project with ayhammou. |
| [Pac-Man](https://github.com/steph-mai/PacMan) | Pac-Man in object-oriented Python: generated mazes, four ghosts that chase or flee, JSON configuration, high scores. Pair project with stmaire. |

### C and systems
| Project | What it does |
|---|---|
| [Codexion](https://github.com/Quentronpers/Codexion) | Concurrency simulation in the spirit of the dining philosophers: POSIX threads, mutexes, condition variables, FIFO or earliest-deadline-first scheduling. |
| [Libft](https://github.com/Quentronpers/Libft) · [get_next_line](https://github.com/Quentronpers/GNL) · [ft_printf](https://github.com/Quentronpers/Printf) | The first C projects: a standard library rewrite, line reading from a file descriptor, printf. |
| [Born2BeRoot](https://github.com/Quentronpers/B2BR) | Hardened Debian server in a VM: LVM, sudo and password policy, SSH, UFW, cron monitoring script. |
| [NetPractice](https://github.com/Quentronpers/Net-Practice) | Ten IP addressing and routing exercises: subnets, gateways, routing tables. |

### Python modules
[00](https://github.com/Quentronpers/Python00) · [01](https://github.com/Quentronpers/Python01) · [02](https://github.com/Quentronpers/Python02) · [03](https://github.com/Quentronpers/Python03) · [04](https://github.com/Quentronpers/Python04) · [05](https://github.com/Quentronpers/Python05) · [06](https://github.com/Quentronpers/Python06) · [07](https://github.com/Quentronpers/Python07) · [08](https://github.com/Quentronpers/Python08) · [09](https://github.com/Quentronpers/Python09) · [10](https://github.com/Quentronpers/Python10)

## Contact
[LinkedIn](https://www.linkedin.com/in/quentin-decrossac/) · French and English (TOEIC 905)
