# sonnypyo

[한국어](README.ko.md)

I build open-source tools for testing AI agents, checking release installs and reproducing XR bugs. All five demos run in your browser without an account.

**Start here** · Open [MCP Inspector Kit](https://sonnypyo.github.io/mcp-inspector-kit/) and choose **Wrong status**. See which check catches a tool that accepts a duplicate entry.

## [MCP Inspector Kit](https://github.com/sonnypyo/mcp-inspector-kit)

Write a JSON test case, replay a saved response, then run the same checks against a local MCP server.

[**Try the demo**](https://sonnypyo.github.io/mcp-inspector-kit/) · [Install](https://github.com/sonnypyo/mcp-inspector-kit#install) · [Match assertion numbers](https://github.com/sonnypyo/mcp-inspector-kit/issues/1)

## [Release Rehearsal](https://github.com/sonnypyo/release-rehearsal)

Would a fresh install work without a maintainer account? Inspect a real GitHub release, then switch to **Example · bad checksum** to see where the check stops.

[**Try the demo**](https://sonnypyo.github.io/release-rehearsal/) · [Install](https://github.com/sonnypyo/release-rehearsal#check-a-release) · [Community fix by Aflah210](https://github.com/sonnypyo/release-rehearsal/pull/2)

## [Can I Glass?](https://github.com/sonnypyo/caniglass)

Choose **Live captions** to find smart glasses with display and microphone APIs. Follow links to vendor documentation and see what still needs hardware testing.

[**Try the demo**](https://sonnypyo.github.io/caniglass/lab/) · [Install](https://github.com/sonnypyo/caniglass#sdk-and-mcp-server) · [Check a source or device](https://github.com/sonnypyo/caniglass/blob/main/CONTRIBUTING.md#focused-first-tasks)

## [Agent Cost Replay](https://github.com/sonnypyo/agent-cost-replay)

Keep the token counts fixed and compare two price sheets. In the Codex sample, set the alternative **Cache read** rate to 2.00 to reverse the result. Prices are illustrative.

[**Try the demo**](https://sonnypyo.github.io/agent-cost-replay/) · [Install](https://github.com/sonnypyo/agent-cost-replay#install) · [Show category changes](https://github.com/sonnypyo/agent-cost-replay/issues/1)

## [XR Session Lab](https://github.com/sonnypyo/xr-session-lab)

A callback arrives after a new XR session starts. Compare **Reproduce bug** and **Run with guard** to see how session ownership changes the result. The views are simulated.

[**Try the demo**](https://sonnypyo.github.io/xr-session-lab/) · [Install](https://github.com/sonnypyo/xr-session-lab#use-with-playwright) · [Test the WebGL fallback](https://github.com/sonnypyo/xr-session-lab/issues/1)

## How they work together

[Can I Glass? installation checks](https://github.com/sonnypyo/caniglass/actions/workflows/rehearse.yml) use Release Rehearsal to [install pinned assets](https://github.com/sonnypyo/caniglass/blob/main/releases/rehearsal.json) with npm and Python. A separate job runs [seven MCP cases](https://github.com/sonnypyo/caniglass/tree/main/releases/mcp) against the published server.

For independent compatibility checks, I used the [Everything reference server](https://github.com/sonnypyo/mcp-inspector-kit/blob/main/examples/everything.json) and [Gemini CLI Core with synthetic events](https://github.com/sonnypyo/agent-cost-replay/blob/main/checks/gemini-core.mjs).
