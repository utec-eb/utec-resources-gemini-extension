# UTEC Industry Resource Center for Gemini CLI

A [Gemini CLI](https://geminicli.com/) extension that connects the UTEC Industry Resource Center, a heavy-industry engineering library, so Gemini can search and read its articles while it answers your question.

## Install

```bash
gemini extensions install https://github.com/utec-eb/utec-resources-gemini-extension
```

Restart Gemini CLI, then ask, for example: "Use the UTEC library: what causes crane wheel flange wear?"

The extension adds one remote MCP server, `https://resources.utec.co/mcp`, and a short `GEMINI.md` context file. Nothing is installed or run on your computer, and no account or key is needed.

## What's in the library

The UTEC Industry Resource Center holds more than 400 technical articles in four libraries: Crane Wheels; Heat Treating and Annealing; CNC Machine Services; and Industrial Material Handling Systems, focused on heavy, continuous-duty equipment. The articles are written for engineers, maintenance managers, and procurement specialists in heavy industry.

Three read-only tools:

- `search`: find articles by keyword or question, across the whole library or one subject library. Each result gives the page URL to cite, a short excerpt, and the date the article was last updated.
- `fetch`: read an article in full, by its id or its resources.utec.co URL.
- `list_topics`: see the libraries, their sections and categories, and how many articles each holds.

## More

- Library: https://resources.utec.co/
- Setup for Claude, ChatGPT, Grok, Cursor and VS Code: https://resources.utec.co/ai-assistants/
- Privacy policy: https://utec.co/privacy-policy/
- Support: support@utec.co

Published by UTEC Industrial, Spokane Valley, WA.
