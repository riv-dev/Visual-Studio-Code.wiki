1. Go to User Snippets: `Code/Preferences/User Snippet`
2. Select language in dropdown box, for examples `sass`
3. Create a simple snippet

```json
    "Comment": {
        "prefix": "com",
        "body": [
            "// ==================================================",
            "// $1 ",
            "// =================================================="
        ],
        "description": "For comment"
    }
```
4. Reload Editor
5. Type `com`, the prefix `com` display at the end of autocomplete panel

* For the complex snippet, you will want to ref to: https://code.visualstudio.com/Docs/customization/userdefinedsnippets