# Voice AI Agent (course helpdesk)

A voice helpdesk agent: it listens to a spoken question, turns speech into text, finds the right FAQ, answers using only that FAQ, and speaks the answer back.

Pipeline: audio in -> speech to text (Groq Whisper) -> find FAQ -> LLM answer -> text to speech (gTTS) -> audio out

All numbers below come from the executed notebook `voice_ai_agent.ipynb` (no errors in the run).

**Important:** Colab has no microphone, so the "caller" is a computer voice made with gTTS from 7 test questions. The speech is clean and synthetic, not a real noisy human recording. The FAQ content (a fictional course helpdesk) is made up for this demo.

## Result

7 spoken test calls (6 FAQ questions and 1 out of scope question).

| Call | Question (spoken) | Word error rate | FAQ cited | Right FAQ | Right fact in answer | Tokens |
|---|---|---|---|---|---|---|
| 1 | How many days do I have to ask for a refund? | 0.0 | FAQ-1 | yes | yes | 268 |
| 2 | When will I receive my certificate after finishing the program? | 0.0 | FAQ-2 | yes | no (see note) | 354 |
| 3 | When are the live doubt sessions held? | 0.0 | FAQ-3 | yes | yes | 268 |
| 4 | How long is the whole program? | 0.0 | FAQ-4 | yes | yes | 249 |
| 5 | Can I pay the fee in installments? | 0.0 | FAQ-5 | yes | yes | 216 |
| 6 | Do I get lifetime access to the recorded lectures? | 0.0 | FAQ-6 | yes | yes | 192 |
| 7 | What is the weather in Sagar today? | 0.0 | none (handed to human) | yes | yes (handoff) | 0 |

- Average word error rate (speech to text): **0.0** on this clean computer-generated speech
- Right FAQ found: **7 out of 7**
- Answer has the right fact (automatic check): **6 out of 7**
- Average time per call (listen + think + speak): **1.08 seconds** (listen 0.20 to 0.55 s, think 0 to 0.90 s, speak 0.27 to 1.00 s)
- Whole run: 6 LLM calls, 1,547 tokens, 2.9 seconds of LLM time (0.5 seconds per call), estimated LLM cost about $0.0006 (rough guess, not the real Groq price; speech to text and gTTS costs not included)

**Note on call 2:** the automatic check looks for the digit "3", but the agent answered "within three working days" (spelled out), so the check marked it wrong. Reading the answer by hand, it is correct. The honest automatic score is 6/7, and 7/7 after a manual read.

**Out of scope call:** the weather question matched no FAQ, so the agent made no LLM call (0 tokens) and said: "I am not sure about that one. Let me connect you to a human helpdesk agent."

## How it works

1. A test question is turned into an mp3 with gTTS (the stand-in caller).
2. Groq Whisper (`whisper-large-v3-turbo`) turns the audio into text.
3. Simple word matching finds the best FAQ (keywords count double). If nothing matches, the agent hands off to a human without calling the LLM.
4. The LLM answers in under 2 short sentences using only that FAQ, and the answer cites the FAQ id.
5. gTTS turns the answer into an mp3.
6. Time is saved for each stage. Word error rate is calculated with jiwer.

Model: `openai/gpt-oss-120b` on Groq. Language: Python.

## Project checklist

| Item | What was done |
|---|---|
| Evaluation and accuracy | Word error rate (jiwer), right FAQ found (7/7), right fact in answer (6/7 automatic, 7/7 by hand) |
| Source citations | Every answer comes from one FAQ and cites its id, checked against the expected FAQ (7/7) |
| Cost and latency tracking | Seconds per stage (listen, think, speak) per call, total tokens, calls and estimated cost |
| Fallbacks | No FAQ match means no LLM call and a handoff to a human; empty speech gives a "could not hear" reply |

## STAR

- **Situation:** Helpdesk callers want a quick spoken answer, and a voice bot that makes up answers is worse than none.
- **Task:** Build a voice agent that answers only from a FAQ, cites the FAQ, and hands off when it does not know.
- **Action:** Chained Groq Whisper speech to text, a keyword FAQ lookup, a short LLM answer limited to that FAQ, and gTTS speech out, with a human handoff when no FAQ matches and timing for every stage.
- **Result:** Found the right FAQ on 7 of 7 test calls, answered at about 1.1 seconds per call on 1,547 tokens, and handed the out of scope question to a human with zero LLM tokens.

Resume bullet: *Built a voice AI helpdesk agent (Python, Groq Whisper + gpt-oss-120b, gTTS) that cited the right FAQ on 7/7 test calls at about 1.1 s per call, with a human-handoff fallback that used 0 LLM tokens on an out-of-scope question.*

## Limits

- The caller voice is computer generated, so the 0.0 word error rate is not what real people, accents or background noise would give.
- Only 7 test calls and 6 FAQs, so these scores are a small sample.
- The FAQ is fictional and the matching is simple word counting. A real system would use embeddings.
- The "right fact" check is a keyword check and wrongly failed one correct answer (call 2).
- The agent waits for the full audio file. A real phone agent needs live streaming and interruption handling.

## How to run

1. Open `voice_ai_agent.ipynb` in Google Colab.
2. Run all cells from the top.
3. Paste your Groq API key when it asks.

Needs internet (Groq and gTTS).

Portfolio: https://akshatkesharwani-info.github.io/
GitHub: https://github.com/akshatkesharwani-info
