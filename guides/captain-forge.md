# Captain Forge

**Captain Forge** menu. System view.

Add your own Asterisk settings, scripts and dialplan without changing the CaptainPBX files. Your text is kept apart from ours, so updates do not overwrite it. This is for people who know Asterisk or can write a small script.

## The three pages

| Page | Use it to |
| --- | --- |
| **Asterisk Config** | Add your own settings, such as an option one trunk or phone needs |
| **AGI Scripts** | Run a script, or ask your own web system, during a call |
| **Dialplan** | Write your own piece of dialplan and use it as a step in an IVR |

## Do this: change an Asterisk setting

1. Open **Captain Forge → Asterisk Config**.
2. Use a template, or add an empty file for the part you want to change.
3. Choose **Save and apply**. CaptainPBX tests the text first. If the test fails, nothing changes on your phone system.
4. To go back, choose **Undo last change**.

## Do this: let a script route a call

1. Open **Captain Forge → AGI Scripts** and choose **New script**, or start from a template.
2. List the answers the script can give, such as `vip` or `new`.
3. Under **Try it**, enter a caller number and choose **Run**. This works without a call and without saving, but your web system is really asked.
4. Choose who can use it: all organizations, or only the ones you pick.
5. Save it. In the organization's [IVR](ivr.md), add the step **AGI script**, choose the script, and set where each answer goes.

A piece of dialplan works the same way: write it on **Dialplan**, confirm with your password, then add the step **Dialplan** in the IVR.

## You are done when

Your file or script shows as **Live**, and a test call takes the path you expect.
