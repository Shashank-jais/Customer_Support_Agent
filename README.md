# Customer Support Agent

Customer Support Agent is an AI-powered FastAPI application designed to automate and streamline customer support for an e-commerce platform. It leverages Google Gemini/ADK agents to handle post-purchase service requests such as order tracking, returns, complaints, and cancellations, providing a seamless and personalized support experience.

## Features

- **Conversational AI**: Uses Google Gemini/ADK LLM agents for natural, context-aware customer interactions.
- **Multi-Agent Architecture**: Delegates tasks to specialized sub-agents for order tracking, returns, complaints, and cancellations.
- **Session & State Management**: Maintains user context, order history, and interaction logs for personalized support.
- **Database Integration**: Uses SQLite for local data storage (orders, returns, complaints, cancellations, users).
- **Extensible**: Easily add new sub-agents or tools for additional support scenarios.

## Project Structure

```
CustomerSupportAgent/
├── main.py                  # FastAPI app entry point
├── db.py                    # Database connection utilities
├── utils.py                 # Session, state, and interaction history helpers
├── requirements.txt         # Python dependencies
├── insertdata.py            # Data import from CSV to database
├── orders_table.py          # Orders table schema and sample data
├── returns_table.py         # Returns table schema
├── complaint_table.py       # Complaints table schema
├── cancellations_table.py   # Cancellations table schema
├── CustomerSupport.csv      # Sample customer data
├── UsersDataset.csv         # Sample user data
├── customer_support.db      # SQLite database file
├── my_agent_data.db         # (Optional) Additional agent data
├── root_agent/
│   ├── agent.py             # Root LLM agent and orchestration logic
│   └── sub_agent/
│       ├── track_order_agent/      # Order tracking agent
│       ├── return_product_agent/   # Product return agent
│       ├── raise_complaint_agent/  # Complaint handling agent
│       └── cancel_order_agent/     # Order cancellation agent
└── myenv/                   # Python virtual environment
```

## How It Works

- **API Endpoint**: `/chat` (POST) — Accepts user messages and user_id, manages session, and returns agent responses.
- **Root Agent**: Orchestrates user queries, delegates to sub-agents based on intent, and manages state.
- **Sub-Agents**:
  - **Track Order Agent**: Provides order status and delivery updates.
  - **Return Product Agent**: Handles product return requests (if eligible).
  - **Raise Complaint Agent**: Logs complaints and provides reference numbers.
  - **Cancel Order Agent**: Processes order cancellations (if allowed).
- **Database**: Stores users, orders, returns, complaints, and cancellations.

## Setup Instructions

1. **Clone the Repository**
   ```sh
   git clone <repo-url>
   cd CustomerSupportAgent
   ```

2. **Create and Activate Virtual Environment**
   ```sh
   python -m venv myenv
   myenv\Scripts\activate  # On Windows
   # Or: source myenv/bin/activate  # On Linux/Mac
   ```

3. **Install Dependencies**
   ```sh
   pip install -r requirements.txt
   ```

4. **Set Up Environment Variables**
   - Create a `.env` file if needed for Google ADK or database credentials.

5. **Initialize Database**
   - Run the table scripts to create and populate tables:
     ```sh
     python orders_table.py
     python returns_table.py
     python complaint_table.py
     python cancellations_table.py
     ```
   - (Optional) Import sample data:
     ```sh
     python insertdata.py
     ```

6. **Run the FastAPI Server**
   ```sh
   uvicorn main:app --reload
   ```

7. **Test the API**
   - Use [Swagger UI](http://127.0.0.1:8000/docs) or Postman to interact with `/chat` endpoint.

## API Example

**POST** `/chat`
```json
{
  "user_id": "<user_id>",
  "message": "Where is my order?"
}
```

**Response**
```json
{
  "session_id": "...",
  "response": "Your order is out for delivery and expected by ...",
  "state": { ... }
}
```

## API Demo & Swagger UI

Below are screenshots of the FastAPI Swagger UI in action, demonstrating how to interact with the `/chat` endpoint and view responses:

### Example Request
![Swagger UI Request Example](attachments/image1.png)

### Example Response
![Swagger UI Response Example](attachments/image2.png)

In this example, a POST request is made to `/chat` with a JSON body:

```json
{
  "user_id": "1",
  "message": "what can you do me?"
}
```

The API responds with a session ID, a helpful message outlining the agent's capabilities, and the current state (including the user ID). This demonstrates the conversational and context-aware nature of the Virtuon Customer Support Agent.

> _See the attached images above for a visual demonstration of the API workflow and response format._

## Conversational UI Example

Below is a screenshot of the Virtuon Customer Support Agent's conversational UI in action. This demonstrates how the agent interacts with users, handles order tracking queries, and provides context-aware, step-by-step assistance:

![Conversational UI Example](attachments/image.png)

In this example, the user asks to list and track their orders. The agent:
- Greets the user and offers available support options.
- Asks for clarification if multiple orders match the query.
- Provides detailed order status, including product names, order dates, delivery status, and next steps.
- Maintains a helpful, professional, and interactive conversation flow.

This showcases the agent's ability to manage complex customer support scenarios in a user-friendly chat interface.

## Technologies Used
- Python 3.11+
- FastAPI
- Google Gemini / ADK
- SQLite
- SQLAlchemy, Pandas (for data import)
- Pydantic
- Uvicorn

## Customization & Extensibility
- Add new sub-agents in `root_agent/sub_agent/` for more support scenarios.
- Modify agent instructions and tools for new business logic.
- Integrate with other databases or cloud services as needed.

## License
MIT License

---

*For questions or contributions, please open an issue or pull request.*
