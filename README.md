# Fresh Cuts AI Assistant

![Chat page answering questions about hours and prices](screenshot.jpg)

A customer support chatbot for a small barbershop. Customers can ask about prices, hours and location, and the bot answers using only the shop's own info, so it won't make up a price or an hour. If it doesn't know something, it says so.

I built it to see how a small business could handle the everyday questions without someone answering the phone all day.

Live demo: https://ai-support.streamlit.app/

## What it does

- Chat page built with Streamlit, with a button to start a new conversation
- Owner dashboard where the shop owner can update prices, hours and location without touching any code
- All the shop's details live in business.json, so the same bot can be set up for a different business
- Uses the Google Gemini API, with instructions that keep every answer tied to the business info
- Messages are capped at 500 characters, and if the API call fails the user gets a friendly message instead of an error

## Built with

Python, Streamlit, Google Gemini API (google-genai), python-dotenv

## Running it locally

```
git clone https://github.com/Ubzzy/ai-customer-support-assistant.git
cd ai-customer-support-assistant
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Add a `.env` file with your Gemini key:

```
GEMINI_API_KEY=your_key_here
```

Then start whichever part you want:

```
streamlit run web.py          # customer chat
streamlit run dashboard.py    # owner dashboard
python main.py                # chat in the terminal
```

## What I want to add next

- Upload documents (like a services menu) and have the bot answer from them
- Store conversations and business info in a database instead of a JSON file
- Automated tests
