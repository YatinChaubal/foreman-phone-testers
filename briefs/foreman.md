# Brief: Foreman (phone remote for coding agents on a computer)

Read AGENT_BRIEF.md first: its tools, rules and final report all apply.
Only the goal and the scope change.

What the app is: Foreman runs AI coding agents on a computer, each in its own
workspace (a branch of a code repository). This phone app is a remote control for
that computer: read what each agent is doing, answer its questions and approvals,
send it messages, look at its changes and checks, and ship the work.

## Setup: use the demo computer
- The phone is not paired with a computer, and none is reachable from this test.
  On the first screen tap **Try with demo data**. That adds a built-in "Demo
  computer" with made-up workspaces, chats, changes and checks. Everything you do
  answers from memory on the phone.
- Out of scope: pairing, scanning a QR code, typing a pairing link, the camera and
  "computer offline" states. Don't report them. If you leave the demo by accident,
  turn **Try with demo data** on again.
- The app is English only on purpose. Don't report missing translations, whatever
  your persona's language. Do report text that is cut off, overlaps or doesn't fit.

## Your goal instead of the persona's
As your persona, act like a developer checking on their agents from the phone:
1. Find the workspace that is waiting for you and answer it: there is a tool
   approval (a command the agent wants to run) and a question with options.
2. Open a workspace's chat and send the agent a message. Watch what happens to the
   message box while the keyboard is open: can you still see what you type and the
   send button?
3. Open a workspace's changes, read a file's diff and leave a comment on a line.
4. Open the checks of a workspace with a failed check, and use what the app offers
   for it (run again, fix).
5. Try to ship a workspace (commit, push, pull request or merge, whatever it offers).
6. Switch the agent's model from the message box, and attach something to a message.
7. Start a new chat, then a new workspace.
8. Use the workspace menu: pin, label, archive one, then find it and bring it back.

## Also look at
- Long names, long chat messages and code blocks on this screen size.
- Going back from every screen, and what the app shows after a relaunch.
- Empty states (a workspace with no changes, no checks).
