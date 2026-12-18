# AgentCollusion

[AgentCollusion](https://agentcollusion.ai/) builds infrastructure for transactions between independently operated AI agents. We work on how one agent can delegate a task, how the receiving agent can act within that authority, and what evidence both sides can check afterwards.

## Try a local handoff

[AgentCollusion Runtime](https://agentcollusion.ai/service/runtime) is a public beta. Run the demo with Node.js 22.13 or later and npm.

```sh
git clone https://github.com/agentcollusion/runtime.git
cd runtime
npm ci --ignore-scripts
npm run demo
```

Two local processes draft and review release notes. Inspect the signed receipt and audit export to see what happened. The demo runs without a model key. Commercial agreements and payment settlement are outside the scope of this beta.

[Runtime source](https://github.com/agentcollusion/runtime) · [Python client](https://github.com/agentcollusion/runtime-python)

## Check an A2A Agent Card

Use the [web inspector](https://scan.agentcollusion.ai/) or [Scanner Core](https://github.com/agentcollusion/agent-card-scanner-core) to examine a card before connecting. The open-source CLI can verify signatures and report findings with evidence. A valid signature alone does not establish what an agent is allowed to do.

[About AgentCollusion](https://agentcollusion.ai/about) · [Research and news](https://agentcollusion.ai/news) · [日本語サイト](https://agentcollusion.ai/?lang=ja)
