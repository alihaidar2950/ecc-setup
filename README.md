# Set up ECC with Claude Code

**The full guide is now at [iqan.io/g/ecc](https://iqan.io/g/ecc), in Arabic and English.** It's easier to read on a phone, and it's the version I keep up to date.

<div dir="rtl">

**الدليل الكامل صار عـ [iqan.io/g/ecc](https://iqan.io/g/ecc)، بالعربي والإنكليزي.** أسهل للقراءة عالتلفون، وهونيك بحدّثو.

</div>

<div dir="rtl">

دليل سريع لتركّب [ECC](https://github.com/affaan-m/ECC) مع Claude Code، وتبلّش تبني فكرتك. بياخد حوالي 15 دقيقة.

**شو بدّك قبل ما تبلّش:**

- اشتراك Claude مدفوع (Pro أو أعلى).
- كمبيوتر Windows أو Mac أو Linux.

</div>

*A quick guide to installing [ECC](https://github.com/affaan-m/ECC) with Claude Code. You need a paid Claude plan (Pro or higher) and a Windows, Mac or Linux computer. English is under the Arabic in each step.*

> Checked against the ECC and Claude Code docs on 24 December 2026, for ECC 2.2.3. If a command fails, the [ECC README](https://github.com/affaan-m/ECC#install-ecc) has the latest steps.

---

## 1. Install Node.js and Git

<div dir="rtl">

نزّل **Node.js** (نسخة 18 أو أحدث) من [nodejs.org](https://nodejs.org)، و**Git** من [git-scm.com](https://git-scm.com).

</div>

Install **Node.js** 18 or newer and **Git** from the links above.

## 2. Install Claude Code

<div dir="rtl">

على Windows، افتح **PowerShell** وحطّ:

</div>

On Windows, open **PowerShell** and run:

```powershell
irm https://claude.ai/install.ps1 | iex
```

<div dir="rtl">

على Mac أو Linux، افتح **Terminal** وحطّ:

</div>

On Mac or Linux, open **Terminal** and run:

```sh
curl -fsSL https://claude.ai/install.sh | bash
```

<div dir="rtl">

بعدها اكتب `claude` وسجّل دخول بحسابك، وبعدين اطلع منه بـ `/exit`.

</div>

Then run `claude`, sign in with your account, and leave with `/exit`.

## 3. Check that everything is there

<div dir="rtl">

سكّر الـ terminal وافتحه من جديد، وجرّب هول التلاتة. كل واحد لازم يعطيك رقم نسخة:

</div>

Close and reopen the terminal, then run these three. Each one should print a version:

```sh
node --version
git --version
claude --version
```

## 4. Install ECC

<div dir="rtl">

على Windows، بـ **PowerShell**:

</div>

On Windows, in **PowerShell**:

```powershell
npx.cmd ecc-universal@2.2.3 setup
```

<div dir="rtl">

على Mac أو Linux:

</div>

On Mac or Linux:

```sh
npx ecc-universal@2.2.3 setup
```

<div dir="rtl">

بس يسألك، نقّي **Global user** و **Standard** hooks، وأكّد.

</div>

When it asks, choose **Global user** and **Standard** hooks, then confirm.

## 5. Make sure it worked

<div dir="rtl">

افتح Claude Code من جديد، واكتب:

</div>

Start a new Claude Code session and run:

```text
/plugin list
```

<div dir="rtl">

لازم تشوف `ecc@ecc` وإنو enabled.

</div>

You should see `ecc@ecc` enabled.

## 6. Start your project

<div dir="rtl">

اعمل folder جديد وافتح Claude فيه:

</div>

Make a new folder and start Claude inside it:

```sh
mkdir my-idea
cd my-idea
claude
```

<div dir="rtl">

انسخ هيدا الطلب، وغيّر الفكرة:

</div>

Paste this prompt and replace the idea with yours:

```text
I want to build [describe your idea in two or three sentences].
Use the planner agent to ask me what you need, then write a plan for the
smallest version that works. Do not write code until I approve the plan.
```

## Good to know

<div dir="rtl">

- **ECC ببلاش، بس Claude مش ببلاش.** بتدفع اشتراكك، وهيدا الاشتراك إلو حدود استخدام.
- **إنت المسؤول عن النتيجة.** راجع وجرّب اللي بينبنى، خصوصاً إذا فيه دفع أو معلومات ناس.
- **ما تحطّ كلمات السر أو الـ API keys بالكود.**
- **لتحدّث ECC،** أعد تشغيل نفس أمر التركيب.

</div>

- **ECC is free, Claude isn't.** You pay for your plan, and it has usage limits.
- **You own the result.** Review and test what gets built, above all anything that handles payments or people's data.
- **Never put passwords or API keys in your code.**
- **To update ECC,** run the same install command again.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| `command not found` or "not recognized" | Reopen the terminal. If it still fails, reinstall that tool. |
| "Running scripts is disabled" on Windows | Type `npx.cmd` instead of `npx`. |
| npm reports a version or cache error | Run `npm view ecc-universal version` and use the version it prints. |
| Something else | Check the [ECC README](https://github.com/affaan-m/ECC#install-ecc) and [Claude Code setup docs](https://code.claude.com/docs/en/setup). |

---

ECC is built by [Affaan Mustafa](https://github.com/affaan-m) and is open source under the MIT license. This guide is unofficial and isn't affiliated with ECC or Anthropic.

Made by [@alihaidar.dev](https://www.instagram.com/alihaidar.dev/).

---

### What next? · شو بعد؟

- ⭐ Star this repo if it helped, so more people find it.
- Follow [@alihaidar.dev](https://www.instagram.com/alihaidar.dev/) on Instagram or [TikTok](https://www.tiktok.com/@alihaidar.dev) for the next free guide.
- All my free guides: [iqan.io/guides](https://iqan.io/guides) and [github.com/alihaidar2950](https://github.com/alihaidar2950?tab=repositories)

<div dir="rtl">

إذا فادك، حطّ ⭐ عالـrepo، وتابعني عَ [إنستغرام](https://www.instagram.com/alihaidar.dev/) أو [تيك توك](https://www.tiktok.com/@alihaidar.dev) لتوصلك الأداة الجاية ببلاش.

</div>
