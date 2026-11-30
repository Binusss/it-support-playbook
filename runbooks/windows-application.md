# Runbook: a Windows application is slow or will not open

**Type:** Study reference · **Goal:** Collect useful evidence and avoid losing the user's work.

## Gather the symptoms

Ask for the application name and version, the exact error, when it started, and the steps that trigger it. Find out whether one application or the whole device is affected. Record any recent update or installation as context; do not assume it caused the issue.

## Observe before changing anything

1. Ask the user to save work in applications that still respond.
2. Reproduce the issue once, if doing so will not lose work or repeat a harmful action.
3. Open Task Manager with `Ctrl + Shift + Esc` and observe CPU, memory, and disk activity while the issue occurs.
4. Check whether the system drive has available space in File Explorer.
5. Record the application version and any visible error details. If relevant logs are available, note the event time and message.

A resource spike is a clue. It does not identify the cause by itself. Avoid closing a process just because it is busy; unsaved work or a required service could be affected.

## Choose a focused next step

| Observation | Possible next step |
| --- | --- |
| Only one application fails | Check that application's support instructions and known issues. |
| One document fails but a new blank document works | Investigate that file, its format, and its permissions. |
| Only a network feature fails | Use the [network runbook](network-connectivity.md). |
| Several applications are affected | Investigate device resources, available space, and system errors. |
| An account or permission message appears | Confirm the intended access and follow the organization's identity-verification process. |

If restarting the application is appropriate, confirm that work is saved first. On a managed device, follow the team's procedure before rebooting, installing updates, reinstalling software, or changing access. Record each approved change and its outcome.

## Verify the result

Repeat the original steps, reopen the affected file or feature, and ask the user to confirm that the task works. Record remaining limitations. If the issue continues, escalate with the exact error, versions, reproduction steps, observed resource use, and actions tried.

## User update template

> I can see that [specific task] is failing. I have checked [observations]. My next step is [action], which may [brief impact]. I will update you after that check.

Complete the [support ticket](../templates/support-ticket.md) so another technician can continue without repeating the same work.
