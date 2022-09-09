## To run the GitHub action manually

1. Click the Actions tab in your repository
2. Select GitHub Readme YouTube Cards from the sidebar
3. Click the `Run workflow` pulldown in the blue banner
4. Click `Run workflow` in the tooltip

![image](https://user-images.githubusercontent.com/20955511/189422582-fb95c137-f345-4e53-b20f-85247d745e78.png)

## Troubleshooting

To run the GitHub action manually, make sure `workflow_dispatch:` appears within the `on:` section of the workflow.

Example:

```yml
name: GitHub Readme YouTube Cards
on:
  schedule:
    # Runs every hour, on the hour
    - cron: "0 * * * *"
  workflow_dispatch:
```