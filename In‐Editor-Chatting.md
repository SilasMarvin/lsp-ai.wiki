# In-Editor Chatting

LSP-AI utilizes code actions to provide the ability to perform in-editor chatting.

For information on configuring chatting see [the Configuration page](https://github.com/SilasMarvin/lsp-ai/wiki/Configuration#in-editor-chatting).

## The Chat Life Cycle

You can declare multiple types of chat code actions that utilize different models and different prompts. For an example:

```json
{
  "chat": [
    {
      "trigger": "!C",
      "action_display_name": "Chat",
      "model": "model1",
      "parameters": {
        "max_context": 4096,
        "max_tokens": 1024,
        "system": "You are a code assistant chatbot. The user will ask you for assistance coding and you will do you best to answer succinctly and accurately"
      }
    },
    {
      "trigger": "!CC",
      "action_display_name": "Chat with context",
      "model": "model1",
      "parameters": {
        "max_context": 4096,
        "max_tokens": 1024,
        "system": "You are a code assistant chatbot. The user will ask you for assistance coding and you will do you best to answer succinctly and accurately given the code context:\n\n{CONTEXT}"
      }
    }
  ]
}
```

Assume I have the following text open in my editor:
```
!C Who are you?
```

When I prompt my code editor for actions (in Helix you press space a) it will first make a request to the language server asking what code actions the language server can provide. In this scenario, LSP-AI will see the `!C` text and respond saying the `Chat` action is available. If the text in the document had been `!CC Who are you?` LSP-AI would have responded saying the `Chat with context` action is available.

It does not matter where your cursor is in the file. As long as one of the `trigger`s is present in the file the action will be available.

If we run the `Chat` action, our editor will make a request to LSP-AI telling it to resolve the `Chat` action. LSP-AI will read the current file, parse the trigger and `<|user|>` and `<|assistant|>` delimiters into messages and forward the parsed messages along with any specified messages and or system prompt to the model for completion. 

In this case, this results in the document being updated to:
```
!C Who are you?

<|assistant|>
I am an AI code assistant designed to help with programming-related questions and tasks. I can provide explanations, code snippets, debugging help, and general coding advice across various programming languages and topics. How can I assist you with your coding needs today?

<|user|>
```

To send another message in the chain of conversation we must enter it below the `<|user|>` tag.
```
!C Who are you?

<|assistant|>
I am an AI code assistant designed to help with programming-related questions and tasks. I can provide explanations, code snippets, debugging help, and general coding advice across various programming languages and topics. How can I assist you with your coding needs today?

<|user|>
What did I just ask you?
```

Which after running the code action results in:
```
!C Who are you?

<|assistant|>
I am an AI code assistant designed to help with programming-related questions and tasks. I can provide explanations, code snippets, debugging help, and general coding advice across various programming languages and topics. How can I assist you with your coding needs today?

<|user|>
What did I just ask you?


<|assistant|>
You asked me "Who are you?"

<|user|>
```

## Making this Work

You probably don't want to chat in the middle of Python file as it will be riddled with pyright warnings and rather annoying. Instead I typically chat in markdown files (which I have no other language server enabled for). Why Markdown? LSP-AI needs to be running on the file you want to chat in. I use the Helix text editor and Helix doesn't seem to support language servers for txt files but it does for Markdown. For my setup I have enabled LSP-AI to run on markdown files and that means I can chat in them cleanly. I have also created a shortcut `Ctrl-t` that opens a file called `lsp-ai-chat.md` that I use to chat in.

## Prompting

Read the [Prompting page](https://github.com/SilasMarvin/lsp-ai/wiki/Prompting) for an understanding of how prompting works. When building prompts for chatting we do not recommend using the `{CODE}` keyword as that will be the chat itself. Remember the `{CODE}` keyword is the code around your cursor.

If you want to chat with your code base you can use the `{CONTEXT}` keyword. Make sure you use a Memory Backend that provides context (not the FileStore backend). The VectorStore is the recommended backend for providing context. More information on that soon.
