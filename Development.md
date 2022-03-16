## VS Code Environment

When using `nodeenv` to provide NodeJS environment,
VS Code cannot run the npm scripts easily, and we should
run the task under special shell environment.

The following is the recommended configuration for VS Code tasks.

```json
{
	"version": "2.0.0",
	"tasks": [
		{
			"type": "npm",
			"script": "server",
			"options": {
				"shell": {
					"executable": "bash",
					"args": ["--rcfile", "${workspaceFolder}/venv/bin/active", "-c"]
				}
			},
			"problemMatcher": [],
			"label": "npm: server",
			"detail": "hexo server"
		}
	]
}
```