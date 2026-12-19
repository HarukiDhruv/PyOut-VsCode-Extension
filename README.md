# PyOut

PyOut displays Python output beside your code in VS Code. [Watch the demo](./assests/demo.mp4).

## Features

| Feature                   | Description                                                                 |
|---------------------------|-----------------------------------------------------------------------------|
|  **Inline Output**        | Displays Python output beside the executed line using code lens or overlay  |
|  **Gemini Integration**   | Get AI-powered summaries and explanations *(optional)*                      |
|  **Easter Egg Trigger**   | Type fun keywords to launch browser-based games                             |             
|  **Customizable UI**      | Future updates will allow output box styling and themes                     |

---

## How it works (illustrative example)

```ts
// 1. Listen to Python execution
vscode.workspace.onDidSaveTextDocument((document) => {
  if (document.languageId === 'python') {
    runPythonCode(document); // Executes and processes output
  }
});

// 2. Show inline result
function showInlineOutput(line: number, output: string) {
  const decoration = createInlineTextDecoration(output);
  editor.setDecorations(decorationType, [decoration]);
}
```

## Development setup

```bash
git clone https://github.com/HarukiDhruv/PyOut-VsCode-Extension.git
cd PyOut-VsCode-Extension
npm install
```

## Contributing

Fork the repository, make your changes on a feature branch and open a pull request describing how you tested them.

Built by Dhruba Hazarika and Ujwal Thakur.
