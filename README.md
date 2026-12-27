# Vulnerability Management: The Game

You run security for a growing company. New vulnerabilities keep turning up, your team never has enough time, and the business still expects its work done. Every two weeks, you decide: what do you fix first, what do you leave open, and what do you invest in?

This is a free, turn-based strategy game that runs in your browser. There is nothing to install and no account to create.

| Version | Play | Best for |
| :--- | :--- | :--- |
| **v2: This Time It's Critical** (2026) | **[Play v2](https://sqlfan.github.io/vuln-mgmt-the-game/v2/)** | Most people. Has a guided tutorial, scenarios, more realistic choices, and a review of how you did |
| **v1: Secure The Business** (the original) | [Play v1](https://sqlfan.github.io/vuln-mgmt-the-game/) | A quicker, simpler game, or seeing where it started |

**New to security?** Start v2 and choose *Your First 90 Days*. It teaches one idea at a time and assumes no security knowledge.

## What is vulnerability management?

All software has flaws, and some of them let attackers in. Each one that gets discovered is recorded as a finding. Vulnerability management is the ongoing work of finding those flaws, deciding which matter most, and fixing them before someone uses them.

The hard part is that there are always more flaws than time. Teams have to weigh how severe a flaw is, how exposed it is, how long it has been open, and what else the business needs that week. This game is about those trade-offs.

## Version 2: This Time It's Critical

Each turn is a two-week sprint. You have 12 units of team time to split between required work, fixing flaws, and investing in your team. Run out of the company's Trust and you're out of a job.

**What you'll deal with**

- **Deadlines are not safety.** A deadline says when a fix is expected. Any open flaw can be attacked, and the odds climb every sprint, faster if it faces the internet.
- **Patching a container is not fixing the image.** Patch only the running container and the flaw can come back. Rebuild the image and deploy it to fix the problem at its source.
- **Severity is not the whole story.** A CVSS score says how bad an attack could be, not how likely one is.
- **Sometimes there is no fix yet.** Mitigate the flaw early to make an attack less likely while you wait for the vendor. Accepting a risk that already has a fix gets expensive quickly.
- **The business needs your team too.** Other teams' work competes for the same time, and only part of it is announced in advance.
- **Investment compounds.** Training prevents flaws in your own code. Automation finds unrecorded systems, speeds up patching, and rebuilds images for you.

You can view your open findings by due date, severity, exposure, age, or location, and the in-game manual includes a glossary that matches the game's plain wording to the terms professionals use. Changed your mind? Undo takes back anything you did this sprint, until you end it.

**Game modes**

| Mode | Length | Goal |
| :--- | :--- | :--- |
| Your First 90 Days | 6 sprints | Learn the game with a guided tutorial |
| Standard | 26 sprints | Keep the company's trust for a full year |
| Scenarios | 26 sprints | Survive a year with a difficult start |
| Endless | No limit | See how long you can last as it gets harder |

**Scenarios**

- **The Inheritance:** take over someone else's backlog, including risks they accepted for you.
- **The Merger:** your company buys another one, with its people, its software, and its open findings.
- **The Audit:** a year of regular audits, slower vendors, and more flaws in software you bought.
- **The Morning After:** start the day after a breach, when Trust is low but everyone wants to help.

Runs of three sprints or more end with a graded review of your decisions, and charts that show whether you kept up with new findings. Security incidents are listed but not graded, because when attackers strike is partly luck.

## Version 1: Secure The Business

The original game has the same core idea with fewer moving parts. Spend your capacity on mandatory work, patches, training, automation, or new features, and keep your Business Health above zero.

- **Patch** a vulnerability to remove it, if the vendor has released a fix.
- **File an exception** to stop its clock. This ties up capacity every sprint and raises the chance of an exploit.
- **Build features** to turn spare capacity into score, at the risk of adding more vulnerabilities.
- **Train and automate** to slow new vulnerabilities and make patching cheaper.

Play *Standard Operation* (26 sprints) or *Endless Defense* (until you are compromised).

## Is it realistic?

It is a simplified model, meant for learning and discussion. The trade-offs are real, but the numbers are tuned to make a good game. The company, systems, and vulnerabilities are made up, including the CVE, GHSA, and scanner numbers. The CWE weakness types are real. Please don't use it as a guide for setting real deadlines or policy.

## Privacy

There are no accounts, and neither game has any tracking code. v2 saves your best scores only in your own browser and loads nothing from other sites. v1 loads its styling from the Tailwind CDN. Both are hosted on GitHub Pages.

## For developers

| Path | What it is |
| :--- | :--- |
| `public/v2/index.html` | All of v2 in one file: plain HTML, CSS, and JavaScript, with no dependencies |
| `src/`, `index.html` | v1, built with React and Vite |
| `.github/workflows/main.yml` | Builds and publishes the site on every push to `main` |

**Run v2:** download `public/v2/index.html` and open it in a browser.

**Run v1:** you need [Node.js](https://nodejs.org/) 18 or later.

```bash
git clone https://github.com/sqlfan/vuln-mgmt-the-game.git
cd vuln-mgmt-the-game
npm install
npm run dev
```

Then open the address shown in the terminal.

## Feedback

Found a bug, or something that doesn't match how it works in practice? [Open an issue](https://github.com/sqlfan/vuln-mgmt-the-game/issues). Please say which version you were playing.
