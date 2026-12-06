## Development and Deployment of a 'Chat with LLM' Application Using the Gradio Blocks Framework

### AIM:
To design and deploy a "Chat with LLM" application by leveraging the Gradio Blocks UI framework to create an interactive interface for seamless user interaction with a large language model.

### PROBLEM STATEMENT:
Traditional text-based applications do not provide an interactive way for users to communicate with a Large Language Model (LLM) and obtain meaningful responses. This experiment addresses the problem by developing a Chat with LLM application that allows users to enter natural-language queries and receive AI-generated responses. The system uses an LLM through an API and integrates the Gradio Blocks framework to provide a simple and interactive chat interface for user interaction.

### DESIGN STEPS:
### Algorithm

1. Start the application.
2. Import the required libraries such as Gradio, Requests, and OS.
3. Load the Hugging Face API key and LLM API endpoint from environment variables.
4. Create a function to accept the user's text message.
5. Send the message to the LLM through an API request.
6. Receive the generated response from the LLM.
7. Extract the generated text from the API response.
8. Display the user's message and the LLM response in the Gradio chatbot interface.
9. Allow the user to enter another message and continue the conversation.
10. Stop the application.

### PROGRAM:
```
import os
import requests
import gradio as gr
from dotenv import load_dotenv, find_dotenv

load_dotenv(find_dotenv())

API_KEY = os.environ["HF_API_KEY"]
ENDPOINT = os.environ["HF_API_FALCOM_BASE"]


def chat(message, history):

    response = requests.post(
        ENDPOINT,
        headers={
            "Authorization": f"Bearer {API_KEY}",
            "Content-Type": "application/json"
        },
        json={
            "inputs": message,
            "parameters": {
                "max_new_tokens": 150,
                "temperature": 0.7
            }
        }
    )

    if response.status_code != 200:
        raise Exception(
            f"API Error {response.status_code}: {response.text}"
        )

    result = response.json()
    reply = result[0]["generated_text"]

    history = history or []
    history.append((message, reply))

    return history, ""


with gr.Blocks(css="""
    .gradio-container {
        max-width: 650px !important;
        margin: auto;
    }

    #chatbox {
        height: 280px !important;
    }
""") as demo:

    gr.Markdown("## Chat with LLM")

    chatbot = gr.Chatbot(elem_id="chatbox")

    message = gr.Textbox(
        label="Message",
        placeholder="Enter your message...",
        lines=2
    )

    button = gr.Button("Send")

    button.click(
        chat,
        inputs=[message, chatbot],
        outputs=[chatbot, message]
    )


gr.close_all()

demo.launch(share=True, server_port=None)
```
### OUTPUT:

<img width="1098" height="518" alt="ex08" src="https://github.com/user-attachments/assets/7961bade-87f4-48a0-a03a-c09f9e33d544" />


### RESULT:
The Chat with LLM application was successfully developed using the Gradio Blocks framework. The system accepts user queries, sends them to the LLM through the API, generates appropriate responses, and displays the conversation through an interactive chatbot interface.
