# GENAI144 - Build and deploy a winter storm triage agent with Antigravity CLI (Challenge Lab)

Four checkpoints: Task 2, Task 3, Task 4, Task 5. Task 1 has none.

This lab is driven by prompts typed into the `agy` chat, not by shell scripts. Every prompt has a copy button on the lab page that is already filled with your bucket, model and region. Use those buttons. This file tells you where it breaks and gives you a check after every task.

## Known lab traps/bugs (read first)

1. The checker only reads files in your grading bucket. Each task needs a file with the exact name `summary_task2.md`, `summary_task3.md`, `summary_task4.md`, `summary_task5.md`. The agent sometimes writes the file but does not upload it, or changes the name. Run the check block after every task.
2. `agy` must be started from `~/antigravity-challenge`. Started from anywhere else it does not read `.agents/mcp_config.json` and the cymbal-logistics server is missing.
3. The two export lines in Task 1 live only in the terminal tab where you typed them. If you restart `agy` in a new tab, paste those two lines again first.
4. Sign in with the lab student account when the authorization link opens, not your personal Google account.
5. If the first Hello gives a connection error: type /exit, then run `agy` again.
6. Wait until /mcp shows cymbal-logistics as initialized before asking anything. Asking too early = the agent says it has no such tools.
7. Task 4 installs uv in the second tab only. If the agent in the first tab says uvx or agents-cli is not found, see "If the agent cannot find agents-cli" in Task 4.
8. Stop the local playground with CTRL+C before Task 5. It holds port 8080.
9. Task 5 deploy takes 5-10 minutes. Do not interrupt it. Wrong region or a missing `--no-agent-identity` flag = failed deploy or a failed check. Use the lab's own prompt, it has both.
10. The agent is not deterministic. If an answer is wrong or a file is missing, send the same lab prompt again.
11. The checker lags. If a check fails, wait 30-60 seconds and click again.
12. Trust the countdown on your lab page, not the advertised duration.

## Task 1. Editor and agy sign-in

Follow the lab's Task 1 steps as written (Open Editor, View > Toggle Hidden Files, Terminal > New Terminal, the two export lines, `agy`, then the sign-in menu). Menu answers, in order:

1. Authentication method: option 2 (Use a Google Cloud project)
2. Sign-in method: option 1 (Continue with Google Cloud), open the link, sign in as the student, paste the code back
3. Billing model: option 2 (Pay As You Go)
4. Project: paste the Project ID from the lab page
5. Region: global
6. Color scheme: any, then Next, Done, ENTER to trust the folder
7. Type /model and choose the model named on your lab page
8. Type Hello and wait for an answer

Now open a second terminal tab (the + button in the Terminal toolbar). This is your check tab for the whole lab. Paste there:

```bash
gcloud config get-value project > ~/project
gcloud storage ls | grep -- '-grading' > ~/gradebucket
gcloud storage ls | grep -- '-lab-scripts' > ~/scriptbucket
head ~/project ~/gradebucket ~/scriptbucket
```

You should see your project ID and two bucket names starting with gs://. If ~/project is empty, run the lab's `export` lines in this tab too and use the Project ID from the lab page: `echo "PASTE_PROJECT_ID" > ~/project`.

## Task 2. MCP server

In the first tab type /exit. Then use the lab's three copy buttons in order (mkdir + download + cd, pip3 install, the mcp_config.json block). Confirm in the same tab:

```bash
cd ~/antigravity-challenge
ls mcp/cymbal_direct_mcp.py .agents/mcp_config.json
grep -c "def " mcp/cymbal_direct_mcp.py
pwd
```

Both paths must print with no error, and pwd must end in /antigravity-challenge. Then run `agy`, type /mcp, wait for cymbal-logistics to initialize, press ESC, and send the lab's two test prompts and then the lab's summary prompt (copy buttons).

Check, in the second tab:

```bash
gcloud storage ls `cat ~/gradebucket`
gcloud storage cat `cat ~/gradebucket`summary_task2.md
```

You should see summary_task2.md listed, containing cymbal-logistics and the three tool names get_order_status, get_customer_loyalty_info, issue_disruption_compensation.

Only if the file is missing from the bucket (skip this if the check passed):

```bash
cat > ~/antigravity-challenge/summary_task2.md <<'EOF'
# Task 2 summary

MCP server name: cymbal-logistics

Tools registered on this server:
- get_order_status
- get_customer_loyalty_info
- issue_disruption_compensation
EOF
gcloud storage cp ~/antigravity-challenge/summary_task2.md `cat ~/gradebucket`
gcloud storage ls `cat ~/gradebucket`
```

Check my progress: Verify the logistics MCP server configuration

## Task 3. Workspace rule and skill

In the `agy` tab send the lab's prompts in order, one at a time, waiting for each to finish (copy buttons): the GEMINI.md rules prompt, the "What rules have been set" prompt, the winter-storm-triage skill prompt, the /winter-storm-triage test prompt, then the summary prompt.

If /winter-storm-triage is not recognized: type /exit, run `agy` again from `~/antigravity-challenge`, and resend it.

Check, in the second tab:

```bash
cd ~/antigravity-challenge
ls GEMINI.md .agents/skills/winter-storm-triage/SKILL.md
grep -c -i "always_on" GEMINI.md
grep -i -E "platinum|gold|silver|member" .agents/skills/winter-storm-triage/SKILL.md | head -8
gcloud storage ls `cat ~/gradebucket`
```

You should see both files, a count of 1 or more for always_on, the four tiers with their credits (100, 50, 25, 10), and summary_task3.md in the bucket. The test answer for order CYM-EC-9921 must be Gold tier: 50 credit and Next-Day Air.

Only if summary_task3.md exists locally but is missing from the bucket:

```bash
find ~/antigravity-challenge -maxdepth 2 -name "summary_task3.md"
gcloud storage cp ~/antigravity-challenge/summary_task3.md `cat ~/gradebucket`
gcloud storage ls `cat ~/gradebucket`
```

If the find prints nothing, the agent never wrote it. Send the lab's summary prompt again.

Check my progress: Verify agent custom skill and workspace rules

## Task 4. Scaffold with Agents CLI

1. In the `agy` tab: type /config, set Tool Permission to always-proceed, press ESC.
2. In the second tab: use the lab's copy button for the uv install (three lines). Then confirm:

```bash
ls ~/.local/bin/uv ~/.local/bin/uvx
```

3. Back in the `agy` tab: send the lab's scaffold prompt (copy button, it carries your model ID). Wait for the project summary.

Check, in the second tab:

```bash
ls ~/antigravity-challenge/winter-storm-triage/app/agent.py
grep -n -i -E "model|mcp" ~/antigravity-challenge/winter-storm-triage/app/agent.py | head -12
```

You should see agent.py, your model ID from the lab page, and a reference to the MCP server script.

4. In the second tab: use the lab's copy buttons for the `cd` + `uv add` lines and then `agents-cli playground` (answer n to telemetry). Web Preview > Preview on port 8080, choose app in the dropdown, and ask: Where is my order CYM-EC-1002?

The answer must mention the storm delay, a 100 credit and Next-Day Air (Platinum tier). Then press CTRL+C in the second tab.

5. In the `agy` tab: send the lab's summary prompt.

```bash
gcloud storage ls `cat ~/gradebucket`
```

You should see summary_task4.md. If it exists locally but not in the bucket:

```bash
gcloud storage cp ~/antigravity-challenge/summary_task4.md `cat ~/gradebucket`
gcloud storage ls `cat ~/gradebucket`
```

Check my progress: Verify the scaffolded agent application prototype

### If the agent cannot find agents-cli

Skip this unless the agent reports that uvx or agents-cli is not found. In the `agy` tab type /exit, use the lab's copy button for the PATH export line (the middle line of the uv install block), then:

```bash
cd ~/antigravity-challenge
agy --dangerously-skip-permissions
```

and send the scaffold prompt again.

## Task 5. Deploy to Agent Runtime

Make sure the playground is stopped (CTRL+C in the second tab). In the `agy` tab send the lab's deploy prompt (copy button, it carries your region and the `--no-agent-identity` flag). Wait 5-10 minutes for the resource path.

Check, in the second tab:

```bash
ls ~/antigravity-challenge/winter-storm-triage/app/cymbal_direct_mcp.py
```

The file must exist. If it does not, the agent skipped the copy step: send the deploy prompt again.

Console: Gemini Platform > Agents > Deployments > winter-storm-triage > Playground, and send:

```text
Where is my order CYM-EC-1002?
```

Expected: Platinum tier, 100 compensation credit and Next-Day Air upgrade.

Then in the `agy` tab send the lab's final summary prompt.

```bash
gcloud storage ls `cat ~/gradebucket`
gcloud storage cat `cat ~/gradebucket`summary_task5.md
```

You should see all four summary files, and summary_task5.md must hold the reasoningEngines resource path, your region and a service account email. If it exists locally but not in the bucket:

```bash
gcloud storage cp ~/antigravity-challenge/summary_task5.md `cat ~/gradebucket`
gcloud storage ls `cat ~/gradebucket`
```

Check my progress: Verify live agent deployment on Agent Runtime
