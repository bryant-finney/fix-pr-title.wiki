```json
{
  "folders": [
    {
      "path": "."
    }
  ],
  "settings": {
    "eslint.enable": true,
    "jest.runMode": {
      "type": "watch"
    },
    "eslint.format.enable": true,
    "eslint.lintTask.enable": true,
    "eslint.options": {
      "overrideConfigFile": ".github/linters/.eslintrc.yml"
    }
  },
  "launch": {
    "version": "0.2.0",
    "configurations": [
      {
        "command": "node",
        "request": "launch",
        "type": "node-terminal",
      }
    ]
  }
}
```