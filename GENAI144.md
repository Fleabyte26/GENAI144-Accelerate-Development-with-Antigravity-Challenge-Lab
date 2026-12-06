# GENAI144 - Build and deploy a winter storm triage agent with Antigravity CLI (Challenge Lab)

Four checkpoints: Task 2, Task 3, Task 4, Task 5. Task 1 has none.

This lab is driven by prompts typed into the `agy` chat, not by shell scripts. Every prompt has a copy button on the lab page that is already filled with your bucket, model and region. Use those buttons. This file tells you where it breaks and gives you a check after every task.

## Known lab traps/bugs (read first)

1. The checker only reads files in your grading bucket. Each task needs a file with the exact name `summary_task2.md`, `summary_task3.md`, `summary_task4.md`, `summary_task5.md`. The agent sometimes writes the file but does not upload it, or changes the name. Run the check block after every task.
2. `agy` must be started from `~/antigravity-challenge`. Started from anywhere else it does not read `.agents/mcp_config.json` and the cymbal-logistics server is missing.
3. The two export lines in Task 1 live only in the terminal tab where you typed them. If you restart `agy` in a new tab, paste those two lines again first.
4. If the first Hello gives a connection error: type /exit, then run `agy` again.
5. Wait until /mcp shows cymbal-logistics as initialized before asking anything. Asking too early = the agent says it has no such tools.
6. Task 4 installs uv in the second tab only. If the agent in the first tab says uvx or agents-cli is not found, see "If the agent cannot find agents-cli" in Task 4.
7. Stop the local playground with CTRL+C before Task 5. It holds port 8080.
8. Task 5 deploy takes 5-10 minutes. Do not interrupt it. Wrong region or a missing `--no-agent-identity` flag = failed deploy or a failed check. Use the lab's own prompt, it has both.
9. The agent is not deterministic. If an answer is wrong or a file is missing, send the same lab prompt again.
10. The checker lags. If a check fails, wait 30-60 seconds and click again.
11. The red errors in the editor's right-hand panel ("problem enabling the Cloud AI Companion API", "Agent process failed to restart") belong to Gemini Code Assist, not to `agy`. Ignore them or close the panel.
12. Type prompts into `agy` exactly. It treats anything you type as a request, so a half-pasted or reworded line sends it off doing something else. Press ESC to cancel.
13. Trust the countdown on your lab page, not the advertised duration.

## Task 1. Editor and agy

Follow the lab's Task 1 steps as written. No checkpoint here.

Now open a second terminal tab (the + button in the Terminal toolbar). This is your check tab for the whole lab. Paste there:

```bash
gcloud config get-value project > ~/project
gcloud storage ls | grep -- '-grading' > ~/gradebucket
gcloud storage ls | grep -- '-lab-scripts' > ~/scriptbucket
head ~/project ~/gradebucket ~/scriptbucket
```

You should see your project ID and two bucket names starting with gs://.

## Task 2. MCP server

In the `agy` tab type /exit to get back to the shell prompt, then paste:

```bash
mkdir -p ~/antigravity-challenge/mcp
gcloud storage cp `cat ~/scriptbucket`cymbal_direct_mcp.py ~/antigravity-challenge/mcp/
cd ~/antigravity-challenge
pip3 install "mcp<2" fastmcp pydantic-settings --break-system-packages
mkdir -p .agents
cat << 'EOF' > .agents/mcp_config.json
{
  "mcpServers": {
    "cymbal-logistics": {
      "command": "python3",
      "args": [
        "mcp/cymbal_direct_mcp.py"
      ]
    }
  }
}
EOF
ls mcp/cymbal_direct_mcp.py .agents/mcp_config.json
pwd
```

Both paths must print with no error, and pwd must end in /antigravity-challenge.

Then in the same tab type `agy`, type /mcp, wait until cymbal-logistics shows as initialized, and press ESC.

Send these two prompts in `agy`, one at a time:

```text
What tools do you have in your cymbal-logistics MCP server?
```

```text
What is the status of order CYM-EC-9921?
```

The agent must list three tools and report the order as delayed by a severe winter storm.

Now build the summary prompt with your own bucket in it. Paste this in the second tab (the check tab):

```bash
printf 'Create a file named summary_task2.md that lists:\n- The registered MCP server name\n- The names of the three available tools registered on this server\nUpload the summary to %s\n' `cat ~/gradebucket`
```

It prints four lines of text. Copy those four lines and paste them into `agy` as the prompt. (The same prompt is on the lab page under "Verify your progress" in Task 2.)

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

Five prompts, sent in the `agy` tab one at a time. Wait for each to finish before the next.

If `agy` asks "Run this command?" for a gcloud storage command, choose option 2 (always allow in this conversation). Until you answer, the upload does not happen.

Prompt 1 - create the rule:

```text
Add rules to a GEMINI.md file in the root of my workspace (~/antigravity-challenge/). The rules must be configured as always_on and enforce the following code organization rules:
1. All new Python code files must start with a docstring at the top of the file explaining what the file does.
2. All new Python code files must start with a commented copyright statement for "Cymbal Direct" at the top of the file.
3. All custom agent skills must be created in the root of the workspace under the .agents/skills/ directory.
```

Prompt 2 - confirm the rule:

```text
What rules have been set for this workspace?
```

Prompt 3 - create the skill. Paste this in the second tab to print the prompt, then copy the printed lines into `agy`:

```bash
printf 'Create an agent skill named winter-storm-triage. The skill should dictate the standard operating procedures for customers whose packages are delayed due to severe winter storms. It must:\n1. Require the agent to use get_order_status and get_customer_loyalty_info to verify the order.\n2. Apply the following compensation based on loyalty tier:\n   - Platinum: \044100 credit, Next-Day Air shipping upgrade\n   - Gold: \04450 credit, Next-Day Air shipping upgrade\n   - Silver: \04425 credit, 3-Day Select shipping upgrade\n   - Member: \04410 credit, Priority Shipping upgrade\n3. Require the agent to call issue_disruption_compensation to apply the refund.\n4. Draft an empathetic customer response detailing the resolution.\n'
```

It prints nine lines, with the four tier amounts shown as dollar values.

Prompt 4 - test the skill:

```text
/winter-storm-triage a customer's package (order CYM-EC-9921) is lost in the winter storm. Please find their customer ID and loyalty tier, and write a response to the customer.
```

The answer must be Gold tier: 50 credit and Next-Day Air. If /winter-storm-triage is not recognized: type /exit, run `agy` again from `~/antigravity-challenge`, and resend it.

Prompt 5 - the summary. Paste this in the second tab to print the prompt with your bucket in it, then copy the printed lines into `agy`:

```bash
printf 'Create a file named summary_task3.md in my project directory (~/antigravity-challenge/) that lists:\n- The workspace rule file name (GEMINI.md) and its trigger configuration\n- The name of the custom agent skill created for winter storm triage\n- The compensation rules (credits and shipping upgrades) for all four loyalty tiers\n- The actual response generated by the agent for order CYM-EC-9921\nUpload the summary to %s\n' `cat ~/gradebucket`
```

Check, in the second tab:

```bash
cd ~/antigravity-challenge
ls GEMINI.md .agents/skills/winter-storm-triage/SKILL.md
grep -c -i "always_on" GEMINI.md
grep -i -E "platinum|gold|silver|member" .agents/skills/winter-storm-triage/SKILL.md | head -8
gcloud storage ls `cat ~/gradebucket`
```

You should see both files, a count of 1 or more for always_on, the four tiers with their credits (100, 50, 25, 10), and summary_task3.md in the bucket. 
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
