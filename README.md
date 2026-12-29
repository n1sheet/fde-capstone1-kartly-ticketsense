# TicketSense (Capstone 1)

LLM order desk for Kartly, an online shop in India. For each customer message it:

1. Labels the intent of the ticket.
2. Resolves routine order tickets with an agent that uses tools.
3. Checks every reply against Kartly's records before it is sent.
4. Hands anything unsure to a human.

It is served through a FastAPI app, which runs inside the notebook.

Author: [Nisheet Sharma](https://github.com/n1sheet)

## Files

- `NS_Kartly_Ticketsense.ipynb`: the graded notebook, with outputs
- `mise.toml`: the Python version and virtual environment

## How to run

1. Get a free API key from [console.groq.com](https://console.groq.com).
2. Install Python 3.12 and the packages:

   ```bash
   pip install openai datasets "fastapi[standard]" httpx pydantic python-dotenv ipykernel
   ```

3. Create a file called `.env` next to the notebook and add your key:

   ```
   GROQ_API_KEY=your_key_here
   ```

4. Open the notebook in VS Code, choose the Python 3.12 environment and click Run All.

On Google Colab, add `GROQ_API_KEY` to Colab Secrets instead of using `.env`.

Groq limits how many requests you can make a day, so a first full run on the free plan can take more than one day. Finished answers are saved, so you can run it again to continue.
