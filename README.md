<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/readme/wordmark-dark.svg">
    <img src="assets/readme/wordmark.svg" alt="OTTO" width="222">
  </picture>
</p>

# A commitment tracker that remembers for you.

OTTO keeps what you said you'd do and checks in when something slips, without judgment.

<br>

<a href="#01-install"><img src="assets/readme/set-up-otto.svg" alt="Set up OTTO" height="64"></a>

<sub>v5.2.0 · Needs Python 3.11 or newer. About five minutes.</sub>

<br>

> [!WARNING]
> **Your commitments are saved as plain text** on your computer. If you turn on WhatsApp, each message is also sent to Anthropic to be read. [More on privacy](#04-privacy)

<br>

| Go to | When you want to |
|:---|:---|
| **[01 Install](#01-install)** | Install it and add a commitment |
| **[02 Commands](#02-commands)** | Learn the commands |
| **[03 WhatsApp](#03-whatsapp)** | Connect WhatsApp |
| **[04 Privacy](#04-privacy)** | Know where your data goes |
| **[05 Reference](#05-reference)** | Read the design and the license |

<img src="assets/readme/section-1.svg" alt="Section 1 of 5" width="100%" height="80">

## 01 Install

**1. Get the code**

```bash
git clone https://github.com/JosephOIbrahim/OTTO.git
cd OTTO/otto_v4
```

<br>

**2. Install it**

```bash
pip install -e .
```

<br>

**3. Add your first commitment**

```bash
otto add "Send Sam the deck"
otto list
```

If you see it in the list, **you're done.** You don't need an API key for this. `pip` calls this version 5.0.0b1, which is expected.

<br>

**Stuck?** Stop at any step and come back tomorrow. Or [open an issue](https://github.com/JosephOIbrahim/OTTO/issues) with what you ran and what you saw.

<img src="assets/readme/section-2.svg" alt="Section 2 of 5" width="100%" height="80">

## 02 Commands

| Command | What it does |
|:---|:---|
| **`otto list`** | Shows what's active. Add `--due` for overdue or `--all` for everything |
| **`otto add "text"`** | Adds a commitment |
| **`otto done <id>`** | Marks it done |
| **`otto park <id>`** | Sets it aside, guilt-free |
| **`otto snooze <id> 4h`** | Brings it back later. Use `30m`, `4h` or `2d` |
| **`otto nudge`** | Checks what needs a follow-up now |
| **`otto energy`** | Tells OTTO how you're doing |

<br>

**`otto nuke` deletes everything.** There is no undo.

<img src="assets/readme/section-3.svg" alt="Section 3 of 5" width="100%" height="80">

## 03 WhatsApp

This part is for developers. It needs a WhatsApp Business app from Meta, a public web address, and a [Claude API key](https://console.anthropic.com/settings/keys).

<br>

```mermaid
flowchart TD
    accTitle: How OTTO follows up
    accDescr: You send a message. OTTO finds the commitment and saves it. Later it checks whether a nudge would help, and you decide what to do.
    A["You send<br/>a message"] --> B["Commitment<br/>found"]
    B --> C["Saved"]
    C --> D["Good time<br/>to nudge?"]
    D --> E["You do it<br/>or park it"]
    classDef default fill:#CFCFCF,stroke:#0A0A0A,stroke-width:1.5px,color:#0A0A0A
    classDef software fill:#FF7759,stroke:#0A0A0A,stroke-width:2.5px,color:#0A0A0A
    class B,C,D software
    linkStyle default stroke:#808080,stroke-width:2px
```

<sub>Orange is OTTO. Gray is you. OTTO can also decide to stay quiet.</sub>

<br>

**1.** Set these in your terminal. **OTTO doesn't read a `.env` file.**

```bash
export ANTHROPIC_API_KEY="your-key"
export WHATSAPP_VERIFY_TOKEN="your-token"
export WHATSAPP_APP_SECRET="your-secret"
export OTTO_ENV=production
export OTTO_DETECTOR_MODEL=claude-sonnet-4-6
```

Keep the last line. The default model, Opus 4.7, rejects a setting that OTTO sends, so no commitments would be found.

**2.** Start the server:

```bash
otto watch --schedule
```

**3.** In your Meta app, point the webhook at `https://your-address/webhook/whatsapp`, use the same verify token, and subscribe to messages.

<br>

**Reminders show up in the terminal only.** Sending them through WhatsApp doesn't work yet, because OTTO has no phone number to send to.

<img src="assets/readme/section-4.svg" alt="Section 4 of 5" width="100%" height="80">

## 04 Privacy

| What | Where it goes |
|:---|:---|
| **Your commitments** | `~/.otto/commitments.db` on your computer, not encrypted |
| **WhatsApp messages** | To Anthropic, to look for a commitment |
| **Commitments you type in** | Nowhere else, unless you add WhatsApp sending keys. Then reminder text goes to Meta |

<br>

There is no OTTO account and no cloud sync.

<img src="assets/readme/section-5.svg" alt="Section 5 of 5" width="100%" height="80">

## 05 Reference

| Page | What it holds |
|:---|:---|
| **[Full guide](docs/guide.md)** | Diagrams, models, principles and tests |
| **[Hardening plan](OTTO-HARDENING-BLUEPRINT.md)** | The security and reliability design |

<br>

### License

[MIT](LICENSE).
