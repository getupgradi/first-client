# 🏪 First Client · أول كليان

[English](#english) · [الدارجة](#الدارجة)

<a name="english"></a>

**Give Claude a local shop's details. Get a demo website for that shop, and the message to send the owner.**

Made for people looking for their first web client: showing an owner a page with their own name and hours is easier than explaining what you do.

One HTML file, in the shop's language. No code to write.

<p align="center"><img src="images/gym.png" width="220"> <img src="images/salon.png" width="220"> <img src="images/library.png" width="220"></p>

The three sites are for three fictional shops, all in [`examples`](examples) with the notes each one started from. Download a folder and open `index.html` to try the class days, the slot picker and the school list.

## What it does

- Picks colors, type and one working element from the trade, and answers the question customers ask most.
- Is told never to invent a price, phone number, opening hour or review. A script compares the numbers and contacts on the page with your notes, and the missing facts are listed for you to ask the owner.
- Marks the page as a proposal, not the shop's official site, and asks search engines not to index it.
- Writes a short first message, answers to "too expensive", "later" and "I already have Instagram", and one follow-up.

## Install

**claude.ai**: download `first-client.zip` from [Telegram](https://t.me/getupgradi), then Settings → Capabilities → Skills → Upload, from a computer browser.

**Claude Code**: copy the `first-client` folder into `~/.claude/skills/` (Windows: `C:\Users\YOU\.claude\skills\`).

Then give Claude the shop's details and say: *"Make a site for this shop."*

## Limits

- It does not find clients for you and does not promise one.
- Write to one shop at a time. Mass messages are spam and get accounts blocked.
- The check script needs Python 3.8+, and Chrome or Edge for the screenshots. Without them Claude goes through the same list by reading.
- Tested on three sample shops with Claude Opus 5.6 in Claude Code on Windows. Not tested yet on Mac, Linux or inside claude.ai.
- Remove the proposal line and the `noindex` tag only when the owner agrees.

<a name="الدارجة"></a>

## الدارجة

**عطي لـ Claude معلومات شي محل، وكيصاوب ليه سيت واجد باش توريه لمولاه، ومعاه الميساج اللي تصيفط ليه.**

مقادة للي باغي يصاوب السيتات وكيقلب على أول كليان.

- كل محل بالديزاين ديالو: لاصال، صالون، مكتبة...
- ما كتخترع لا ثمن لا نمرة لا وقت. اللي ناقص كتقولو ليك باش تسول عليه مول المحل.
- كتكتب فالسيت بلي راه غير اقتراح، ماشي السيت الرسمي ديال المحل.
- كتوجد ليك شنو تجاوب إلا قال ليك "غالي" ولا "من بعد" ولا "عندي إنستغرام".

**كيفاش تخدم بيها**

1. تيليشارجي `first-client.zip` من [التيليغرام](https://t.me/getupgradi).
2. دخل لـ Claude من البيسي: Settings ← Capabilities ← Skills ← Upload.
3. حط المعلومات ديال المحل وقول: "صاوب ليا سيت لهاد المحل".

السكيل ما كتضمنش ليك كليان. وصيفط لمحل بمحل، ماشي نفس الميساج لكلشي.

---

Made by [@getupgradi](https://instagram.com/getupgradi) · Telegram: [t.me/getupgradi](https://t.me/getupgradi)

License: MIT.
