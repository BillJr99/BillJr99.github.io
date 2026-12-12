---
title: 'Cloud Compute for Agents'
date: 2026-12-12
permalink: /posts/2026/12/cloud-compute-for-agents/
tags:
 - ai
 - agentic
 - jetstream2
 - codespaces
 - github-actions
 - colab
 - mcp
 - mcpproxy
---

In [Running a Team of Coding Agents](/posts/2026/11/agent-team-board-containers/) and [Rules, Reminders, and Scripted Checks for a Team of Coding Agents](/posts/2026/11/agent-team-rules-and-checks/), I described agents that run on one small always-on server and send their builds and tests to a second computer, where each job runs in a throwaway container.  That second computer runs only a couple of container jobs at a time, and as the number of agents grew, finished work began to wait in line for a test run.  More hardware was one option.  However, most of the waiting came in bursts, and several services I already have access to offer compute that costs nothing within their free or included tiers.  This post describes how I now use five of them alongside my own machines: GitHub Actions for public repositories, GitHub Codespaces as overflow build capacity, a small Oracle Cloud Always Free virtual machine for light jobs, the Jetstream2 research cloud for academic work, and Google Colab, reached through an MCP server, for notebook and GPU work.

## Three rules for every outside service

The same three rules govern every service below.

1. **Staying within my Subscription Limits:**  I use what is free, then what my existing plans already include, and nothing beyond that.  Where a service offers a spending limit, I set it to zero, so running out of an allowance stops the work instead of producing a bill.  The tools also track their own use and stop well before the limit, so the zero limit is only a backstop.
2. **Data Privacy:**  Public code and public tasks may go to any of these services.  Private code goes only where I have allowed it, such as my own GitHub codespaces; signing keys and secrets never leave my own machines; and student data never goes to any of them.  Each service gets only the class of work its terms and my own rules allow.
3. **Elastic Capacity:**  Instead of a fixed number of machines or jobs, each tool starts more work while the measured use stays under a target and slows down when it runs ahead.  A hard stop applies only near the limit itself.

## GitHub Actions for public repositories

GitHub Actions minutes are [free for public repositories](https://docs.github.com/en/billing/managing-billing-for-your-products/managing-billing-for-github-actions/about-billing-for-github-actions) on standard runners, so for public projects GitHub's own CI is now the primary build and test signal, and my machines add parallel runs only when they have room.  Before this change, many of my public repositories ran CI only when someone started it by hand, so agents ran the same tests on my computers instead.

Now the build and test workflow in each public repository runs on every push to any branch and on every merge to the default branch.  Each workflow has a `concurrency` group keyed on the branch, with `cancel-in-progress` set, so a new push cancels the older run for that branch, and a push and its pull request share one group instead of testing the same commit twice.  An agent pushes a branch after a leak scan and then reads the run for that exact commit.  It does not open a pull request just to trigger CI.  Release, publishing and Pages workflows were left as they were.

Some work still runs locally: private repositories, anything that needs a secret or a signing key, tests that need my own hardware, and batch or lint passes that are cheaper to run at home.

## GitHub Codespaces as overflow build capacity

A [GitHub codespace](https://docs.github.com/en/codespaces/overview) is a Linux virtual machine that GitHub runs for one repository and branch.  It builds its environment from the repository's [dev container](https://docs.github.com/en/codespaces/setting-up-your-project-for-codespaces/adding-a-dev-container-configuration/introduction-to-dev-containers) definition, clones the code, and accepts `gh codespace ssh` and `gh codespace cp` from the command line.  My GitHub plan includes a monthly allowance of Codespaces compute and storage.  Meanwhile, test runs for one private firmware project regularly waited one to three hours for a free slot on my build computer, and Actions could not help, because the project is private.

I added a dev container to that project that builds the same image my own test gate uses, and a small command-line tool that runs one command in a codespace and brings back only the results.  For each run, it:

1. checks the month's use against the included allowance and refuses to start if a new run could push it past 95 percent, or if any spending has appeared at all;
2. reuses a stopped codespace for the same repository and branch, or creates a 4-core one with a 15-minute idle timeout;
3. uploads a `git archive` of the one commit under test, so no other files, environment variables or credentials travel with it;
4. runs the command, copies the named result folders back, and stops the codespace on every exit path, including errors and interrupts;
5. records the run's core-hours in a local ledger, because GitHub's billing figures for Codespaces compute can lag by hours.

The order for any build is therefore: Actions first for public repositories, then a free slot on my own build computer, and then a codespace.  There is no fixed cap on the number of codespaces.  A new one starts while the projected use for the month stays under 95 percent of the allowance; if the month is running ahead of a straight line through the allowance, at most two run at once until the line catches up.  Release signing for every project stays on my own machines, and no secret, key or token ever goes into a codespace.

The first attempt failed with "failed to start SSH server," because a dev container needs the [`sshd` feature](https://github.com/devcontainers/features/tree/main/src/sshd) for `gh codespace ssh` to work.  After adding it, each test gate took about fifteen minutes from start to stop and produced the same verdict it produces on my own computer: one real test failure on one branch and clean passes on the rest.  Two codespaces running in parallel cleared five waiting branches and one pull request in about an hour, work that had been sitting in the queue.

## An Oracle Cloud Always Free virtual machine for light jobs

[Oracle Cloud's Always Free tier](https://www.oracle.com/cloud/free/) includes a small virtual machine that costs nothing to keep running, and I set one up as an extra host for light, public work.  It has two virtual CPUs and about 1 GB of memory, so it cannot run a Gradle build or a large test suite.  However, it handles short jobs well: link checks, leak scans, linters, Python unit tests and small scripted jobs on public repositories.  It also keeps a mirror of each of my public repositories, as a second copy in case one is lost.

Because the machine is so small, I added a swap file and a monitor that stops a runaway process before memory runs out, so one oversized test cannot freeze the host.  It accepts only key-based SSH logins and installs security updates on its own.  A job reaches it much as it reaches a codespace: the tracked files of one worktree are copied over, the command runs under a time limit, the output comes back, and the copy is removed.  The nightly link check of my course websites and the nightly leak scan of my public repositories run there when it has capacity and move to my build computer when it does not.

The order for builds does not change: Actions, then my own build computer, then a codespace.  This machine takes light jobs when those are busy, and nothing on it is the only copy of anything.  No student data, confidential data, secrets, keys or tokens ever go to it.

## Jetstream2 for academic and research work

[Jetstream2](https://jetstream-cloud.org/) is an NSF-funded research cloud, available through an [ACCESS](https://access-ci.org/) allocation, and its terms limit it to research and education.  In [an earlier post](/posts/2026/10/jetstream2-classroom-vms/) I described how I use an allocation to give every student in a class their own virtual machine.  Jetstream2 also runs an [inference service](https://docs.jetstream-cloud.org/inference-service/overview/) that serves several open-weight language models to anyone with an ACCESS account.  The models run on Jetstream2's own hardware, the service does not train on prompts, and its [policies](https://docs.jetstream-cloud.org/general/policies/) keep data protected by FERPA or HIPAA off it.

My agents reach these models through [llmproxy](https://github.com/BillJr99/llmproxy), the gateway that also routes them to other free model pools.  Because Jetstream2 has usage restrictions, I keep it out of llmproxy's automatic "free" pools.  An agent gets a Jetstream2 model only when it asks for one by name, and only for academic and research work such as public course material without student data, research code, and reviews of public repositories.  The service answers with an HTTP 429 when it is at capacity, so agents back off and retry, or move to another pool, rather than wait.

## Google Colab through the Colab MCP server

The newest piece is [Google Colab](https://colab.research.google.com/), for notebook work and the occasional GPU.  Google publishes [colab-mcp](https://github.com/googlecolab/colab-mcp), a small Apache-2.0 MCP server that lets an agent edit and run cells in a notebook open in a browser.  It connects in three steps:

1. The server opens a WebSocket on `localhost` at a random port, guarded by a random per-session token.  It accepts one connection at a time, and only from Colab's own web origins.
2. At first it offers a single tool, which opens a browser on the same machine at a Colab page whose address carries the port and token.
3. The Colab page connects back to the WebSocket.  The server then passes along the notebook tools that the page provides, such as running a cell, and sends the MCP `notifications/tools/list_changed` message so the client fetches the new tool list.

The server has no key or sign-in of its own.  Access is whatever Google account is signed in to the browser.

This works directly in a desktop client such as Claude Code, but I wanted it in [mcpproxy](https://github.com/BillJr99/mcpproxy), my container that hosts MCP servers for all of my agents ([I wrote about it here](/posts/2026/05/mcpproxy/)).  The plain setup ran into three problems.  The container has no browser to open; the random port inside the container cannot be reached from outside it; and mcpproxy advertised only the tools listed in its configuration and ignored `list_changed`, so a client would have seen the first tool and never the notebook tools.

I changed mcpproxy in three ways, all described in [Part 3.1 of its README](https://github.com/BillJr99/mcpproxy#part-31-servers-that-add-tools-while-running-google-colab):

- **Tools added at run time.**  When a server announces `list_changed`, mcpproxy lists that server's tools again after the current call, registers the new ones under the provider's prefix, removes any it added earlier that the server withdrew, and forwards `list_changed` to the client that made the call.  This applies to any server that adds tools while it runs, not only Colab.
- **A launcher.**  The image includes a small launcher that runs colab-mcp unchanged except for three things: the WebSocket listens on a fixed port (8766 by default), it never tries to open a browser, and an added tool returns the Colab URL so the agent can hand it to me.  The origin check, the token check and the one-connection limit stay as Google wrote them.
- **Networking.**  The container publishes port 8766 on the host's loopback interface only, never on the local network.  When the browser runs on a different computer, an SSH tunnel (`ssh -N -L 8766:127.0.0.1:8766 ...`) forwards the port, because the Colab page connects to `localhost` on the port named in its URL.

With the tunnel, a session runs as follows: I start the tunnel, the agent gives me the URL, I open it in a browser signed in to Google, and the agent's next call returns once the page has connected and the notebook tools appear.  When the work is done, I disconnect and delete the runtime, close the tab and stop the tunnel.

### A browser next to mcpproxy instead of a tunnel

The tunnel asks something of me every session: start the tunnel, open a URL and keep the tab open.  The alternative is to run the browser beside mcpproxy.  A Chromium container shares mcpproxy's network namespace, so the Colab page in that browser reaches colab-mcp's WebSocket as `localhost`, and no tunnel is needed.  I sign in to Google once, through the container's web desktop page.  After that, the launcher opens the Colab URL in that browser over the [Chrome DevTools Protocol](https://chromedevtools.github.io/devtools-protocol/), so a session needs no action from me, and new notebooks start from a template that requests a T4 GPU.

A second browser container, with an empty profile that is never signed in to anything, serves the agents' general browsing through [Playwright's MCP server](https://github.com/microsoft/playwright-mcp), which connects to it over the same protocol.  I can watch or take over either browser through its web desktop page.  Because the signed-in profile holds a live Google session, I treat it like a secret, and the agents' browser tool never connects to the signed-in browser.  Colab compute stays within what my plan includes, and I never buy more.

#### Setting up hands-off Colab sessions

Colab shows two dialogs when an agent opens a notebook, and the setup treats them differently.  The first, "Connect to a local Colab MCP server," asks permission for the MCP connection.  The second appears for any notebook opened from GitHub: a warning that Google did not write the notebook, after which no cell runs until a person clicks "Run anyway."  That second dialog is a warning about trusting the notebook's code, so the launcher never clicks it.  Instead, the starting notebook lives in my own Google Drive, where Colab does not show the warning.  The setup takes six steps:

1. **Save the template in Drive.**  Open the T4 template notebook from the mcpproxy repository in a browser signed in to the Google account you will use, and choose File, then Save a copy in Drive.  The GitHub warning appears, but that is harmless here, because the notebook is only copied, not run.  Colab opens the copy in a new tab.
2. **Point the provider at the copy.**  Put the new tab's address, which has the form `https://colab.research.google.com/drive/<id>`, in the Colab provider's YAML as `COLAB_MCP_NOTEBOOK_URL`.  That YAML sits in the proxy's local configuration, not in any repository, so the notebook's address stays private.
3. **Let the launcher accept the connection.**  Set `COLAB_MCP_AUTO_CONNECT=1` in the same YAML.  The launcher then clicks Connect in the "Connect to a local Colab MCP server" dialog, and only there; it never clicks the code-trust warning.
4. **Sign in once.**  Open the browser container's web desktop page, through an SSH port forward if you are on another computer, and sign in to Google.  From then on, sessions open with no action from you.
5. **Reload after changes.**  Reload the proxy after any change to the YAML.  If you replace the proxy container itself, recreate the browser containers as well, because they share its network.
6. **Use one GPU session at a time.**  Run one GPU session at a time on the account.  The template asks Colab for a T4 GPU, and an agent may change the runtime type or install packages when a job needs it.

In a test on December 12 on the T4, a half-precision matrix multiplication ran at about 25 TFLOPS, against about 0.1 on the runtime's CPU, and a small MNIST model trained for one epoch in under 5 seconds and reached 98.5% test accuracy.

The same rules apply here as everywhere else.  Colab work is public only: no student data, no private notes, no secrets in cells, and no Google Drive mounted in the session, since anything run in the notebook runs on Google's machines under my account.  Use stays within what my Google plan already includes, one session runs at a time, and colab-mcp is pinned to a released version whose changes I read before any upgrade.

This part is new and still being rolled out.  The mcpproxy change has unit tests and passed CI, and an end-to-end test confirmed that the launcher refuses a wrong origin and a wrong token, that the notebook tools appear after the connection, and that a call to run a cell goes through.  That test used a stand-in page that speaks the same protocol as Colab.  The tunnel path has since run against the real Colab page, on both a CPU runtime and a T4 GPU.  The browser container path, described in [Part 3.1.1 of the mcpproxy README](https://github.com/BillJr99/mcpproxy#part-311-colab-without-an-ssh-tunnel-a-browser-container), has also run a hands-off session on a T4 with nobody touching the browser.  I expect to use it for small machine learning experiments, transcription of public audio, and testing public course notebooks.

## Resources

- [Jetstream2](https://jetstream-cloud.org/), its [inference service](https://docs.jetstream-cloud.org/inference-service/overview/) and [usage policies](https://docs.jetstream-cloud.org/general/policies/)
- [ACCESS](https://access-ci.org/), which provides Jetstream2 allocations
- [Oracle Cloud Free Tier](https://www.oracle.com/cloud/free/), including the Always Free virtual machines
- [GitHub Codespaces documentation](https://docs.github.com/en/codespaces) and [dev containers](https://docs.github.com/en/codespaces/setting-up-your-project-for-codespaces/adding-a-dev-container-configuration/introduction-to-dev-containers)
- [About billing for GitHub Actions](https://docs.github.com/en/billing/managing-billing-for-your-products/managing-billing-for-github-actions/about-billing-for-github-actions), including free minutes for public repositories
- [googlecolab/colab-mcp](https://github.com/googlecolab/colab-mcp), Google's MCP server for Colab
- [BillJr99/mcpproxy](https://github.com/BillJr99/mcpproxy), especially Parts [3.1](https://github.com/BillJr99/mcpproxy#part-31-servers-that-add-tools-while-running-google-colab) and [3.1.1](https://github.com/BillJr99/mcpproxy#part-311-colab-without-an-ssh-tunnel-a-browser-container) of the README
- [Playwright MCP server](https://github.com/microsoft/playwright-mcp), used for the agents' own browser
- [BillJr99/llmproxy](https://github.com/BillJr99/llmproxy), the model gateway
- [Giving Every Student Their Own VM](/posts/2026/10/jetstream2-classroom-vms/), on Jetstream2 classroom provisioning
