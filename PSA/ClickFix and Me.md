ClickFix is a social engineering technique that tricks people into copying and pasting malicious PowerShell commands to "fix" fake computer problems. It's become the second most common attack vector behind phishing, surging 517% in the first half of 2025. Multiple threat actor groups have adopted this technique over the past year, using it to deliver everything from infostealers to ransomware. Basically, you see a fake error message that says "hey, copy and paste this command to fix your browser," and if you do it, you just installed malware for them.

## How does this affect me?

Simple: if you fall for it, you're handing attackers the keys to your computer. ClickFix campaigns distribute NetSupport RAT, Lumma Stealer, DarkGate, Latrodectus, and other malware families that can steal your credentials, take screenshots, access your files, and generally turn your machine into their playground. Security researchers have tracked nearly a dozen incident response cases where ClickFix led to full organizational takeovers, credential theft, data exfiltration, and ransomware deployments.

The attack works because it bypasses your security software entirely. You're not clicking a malicious attachment or visiting an obviously sketchy website - you're manually typing commands into PowerShell because some helpful dialog box told you it would fix your computer. Your antivirus can't protect you from yourself.

## How do I protect myself?

Don't copy and paste random commands into your computer. Ever. If someone asks you to manually run code on your computer, most likely this is an attack using the ClickFix technique.

Here's what ClickFix looks like: You visit a website and get a dialog box saying there's an error with your browser, a document won't open, or you need to verify you're not a robot. The box includes a "Fix" button and instructions to copy some text, open Windows Run (Win+R), paste the text, and hit Enter. Sometimes it's dressed up as a CAPTCHA. Sometimes it's a fake Microsoft Word or Google Chrome error.

The instructions are always suspiciously specific: press Windows key plus R, paste this long string of text, hit Enter. In Windows 11, you might be told to paste commands into the search bar instead.

Just don't do any of it. Close the tab and move on with your life.

## How do I protect others?

Train your coworkers that copying and running encoded PowerShell is never the solution to a legitimate computer problem. Real software doesn't get fixed by pasting mysterious commands into terminals.

Consider blocking the Win+R key combination on corporate devices if employees don't actually need the Run dialog for their daily work. Also maybe don't mention to IT that you learned this from a PSA about people falling for fake computer fix scams.

Set up proper email filtering and web filtering to catch the phishing emails and compromised websites that deliver these attacks. ClickFix campaigns heavily rely on phishing, malvertising, and SEO poisoning to lure users to malicious pages.

## Should I panic and treat this as the end of computing as we know it?

No, that's stupid and it scares people.

This is just the latest version of "click here to fix your computer" scams that have existed forever. ClickFix is successful because it preys on people's innate desire to be helpful and independent, providing what appears to be both a problem and a solution so people feel empowered to "fix" the issue themselves without needing to alert their IT team.

The technique works well enough that threat actors from multiple countries have incorporated it into their operations over a three-month period from late 2024 through early 2025. But it's not some revolutionary breakthrough - it's just social engineering with extra steps.

## What exactly happens in these attacks?

ClickFix deceives users into browsing seemingly legitimate but compromised websites that prompt users with pop-ups requiring them to press buttons like "Fix It" or "I am not a robot." When you click the "Copy Fix" button, it copies base64-encoded PowerShell commands to your clipboard that typically download and execute malware from remote servers.

The PowerShell script often includes steps to evade detection, such as clearing clipboard contents and running processes in minimized windows. The commands might download ZIP archives containing legitimate software components that are then sideloaded with malicious DLLs, or they might fetch JavaScript droppers that extract malware from CAB files.

The result is whatever malware they want to install: remote access tools, credential stealers, or worse.

## Why is this working so well?

This technique is a direct result of people getting better at protecting themselves online. Macros are less likely to work, invoice lures are suspicious, and unsolicited links or attachments with clearly malicious content will get blocked by security mechanisms.

So attackers adapted. Instead of trying to sneak malware past your defenses, they convince you to install it yourself using instructions that look helpful and official.

The number of domains hosting ClickFix content is consistently rising, and threat actors are now selling builders that provide other attackers with ClickFix weaponized landing pages.

## Someone told me this only affects certain browsers or operating systems.

Wrong. The attack vector affects all major operating systems, including Windows, Linux and macOS. The specific commands might be different, but the social engineering principle works everywhere.

## I think I already fell for this, what do I do?

Disconnect from the internet immediately. Run a full antivirus scan. Change your passwords from a different, clean device. Check your accounts for unauthorized activity.

Contact your incident response team if you're in a corporate environment - ClickFix has led to full organizational compromises in multiple documented cases. Also maybe don't mention that you copied random PowerShell commands from a website because a dialog box told you it would fix your browser.

The good news is you'll never fall for this again because now you know what it looks like. The bad news is you probably just gave attackers access to everything on your computer.