# Multi-agent debate

A LangGraph state machine in which four LLM agents argue a decision out before a verdict is given. A moderator
frames the question, a proponent and an opponent trade arguments for a set number of rounds, each pulling evidence
from the context documents you supply, and a judge reads the full transcript and rules.

```
moderator ──► proponent ──► opponent ──┬──► judge ──► end
                  ▲                    │
                  └──── next round ◄───┘
```

## Pieces

| File | Role |
|---|---|
| `graph.py` | Builds the `StateGraph`: nodes, the round loop and the hand-off to the judge |
| `state.py` | Typed debate state: question, arguments so far, current and maximum round |
| `agents/nodes.py` | Moderator, proponent, opponent and judge nodes, each a Llama 3.3 70B call through Groq with JSON-shaped output |
| `tools/retriever.py` | Lexical evidence retriever that biases each side's query toward benefits or risks |
| `prompts/system_prompts.py` | System prompt for each role |
| `run_debate.py` | Interactive command-line runner with a sample build-vs-buy scenario |

## Run it

```bash
pip install -r requirements.txt
echo "GROQ_API_KEY=your-key" > .env
python run_debate.py
```

Enter a question and the number of rounds (default 2), then use the sample business context or type your own
documents one per line.


---

More of my GPU and LLM systems work: [github.com/aditii010](https://github.com/aditii010)
