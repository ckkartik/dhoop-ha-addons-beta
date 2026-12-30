# Changelog

## 0.17.0

- **Every wall switch reports.** Some Zigbee switch modules work from Home Assistant but never tell it when someone presses them at the wall. Home Assistant then shows the wrong state, and scenes skip that light. The watchdog now finds Tuya modules, and modules with custom firmware, that aren't set up to report, also when one is added or paired again. It names them in one warning, and each can be ignored on its own.
- **Set up reporting**, a new fix that a Dhoop technician approves: it adds what's missing (presses, on and off, and power where the module measures it), then asks each module to confirm. It switches nothing.
- **Switch test**, a new page under **Wall switches**: walk round and press every switch, and each is ticked once Home Assistant hears it. Home Assistant can also switch each light for a moment, ask the module what it really did, and put it back. Geysers, motors, gates, locks and the like are left out unless you press their own button. It works for ZHA and Wi-Fi switches too.
- A module that's replaced, paired again or flashed has to be tested again.
- Dhoop's dashboard shows how many modules are tested, such as "20 of 21": counts only, no names. Needs server 0.19.0 (protocol 9).

## 0.16.0

- **Dhoop's login can sleep.** Once Dhoop turns this on for your home, the password of the `dhoop` login works only while Dhoop is helping you. Between sessions it's a random one nobody has seen. In a session, a technician gets a one-time password: with Open HA, until it's closed, or for a visit to your home, for up to 8 hours. Dhoop Support itself keeps working, because it uses a key of its own.
- **A new card, Dhoop's login,** shows whether it's asleep or who is using it, and when it was last used. You can always set a password for it yourself in Home Assistant.
- **A window left open isn't an attack.** A window that was signed out tries its old key again, and Home Assistant could then ban the address Dhoop's technicians use. Dhoop Support now clears those tries for its own login.
- **Pressing Open HA twice works.** The second press used to close the new window at once.
- **Forget everything** also deletes this home's history at Dhoop, and what Dhoop wrote down about it. Needs server 0.18.0.
- Needs server 0.18.0 for the login (protocol 8). Nothing changes in your home until Dhoop turns it on.

## 0.15.1

- **A stop is timed from when it happened.** When Home Assistant stopped within a few minutes of Dhoop Support itself starting, the stop was recorded from Dhoop Support's start, a few minutes too early.
- **The message afterwards gives the time of Dhoop's restart**, because it isn't always what brought Home Assistant back.

## 0.15.0

- **Dhoop Support notices when Home Assistant itself stops.** Until now everything here needed Home Assistant, so nobody heard when it was gone. It now checks every minute without it, and notes when it stopped, when it was back, how full the disk is and whether Home Assistant is upgrading its database. A restart Dhoop asked for, or an update, doesn't count as a stop.
- **You choose what Dhoop may do then**, on the new card **If Home Assistant stops**: "Dhoop may restart it" (even with Dhoop's access Off), "Call me first" or "Don't restart it". Nothing is ticked in advance, and until you choose, Dhoop won't restart it. The first two also let this home tell Dhoop about a stop with Auto-support off. Only the owner can choose.
- **Restarting is careful.** Nothing restarts by itself. This home refuses a restart without your choice, while Home Assistant runs, during a database upgrade, with a full disk, and after two tries.
- **You get one message when it's back**: when it stopped, when it returned and who restarted it. A short stop that Home Assistant fixes itself is only listed under Activity.
- Needs server 0.17.0 (protocol 7).

## 0.14.4

- **Ignore one low battery.** The watchdog lists each device with a low battery under the problem, with its own **Ignore this device**, in the panel and on Dhoop's dashboard. A device that reports a wrong level no longer hides the others, and it's still reported if it goes offline. Needs server 0.16.2.

## 0.14.3

- **The panel stays where you were.** Pressing a button no longer takes the page back to the top. An error is shown at the bottom of the screen when the top is out of view.
- **Dhoop's dashboard catches up after a dropped connection.** Sessions, tickets and fixes of the last day are sent again on each connect, so a message lost with the connection no longer leaves the dashboard out of date.

## 0.14.2

- **No more "offline" alerts for Marketplace (HACS) downloads.** A download such as SmartIR isn't a device in the home, but it was reported as offline when Home Assistant couldn't read its update. The watchdog now leaves downloads out of its offline checks; their updates still show.
- **A quieter log.** A phone or screen disconnecting from the secure local address, Dhoop's remote link or a support session while Home Assistant was still sending to it no longer logs an error.

## 0.14.1

- **No more "offline" alerts for things that aren't devices.** A Browser Mod browser (such as a phone with the dashboard open) is offline whenever the dashboard is closed, and a speaker group (Alexa's "Everywhere", a Google Cast group) whenever Home Assistant loses track of it. The watchdog now leaves both out of its offline checks, so they never show as problems or count towards a group of offline devices.

## 0.14.0

- **Remote access through Dhoop, for homes without Nabu Casa.** The owner can turn on, in the panel, an address of the home's own, `https://<site>-home.<Dhoop's domain>`, that opens Home Assistant from anywhere, for example in the Home Assistant app away from home. Only the owner can turn it on or off; Dhoop never uses it, and Home Assistant's own login is the only gate. It's separate from Dhoop's support access, which is unchanged. Where Nabu Casa already gives the home remote access, the panel says so and offers no switch.
- Turning it on changes Home Assistant's web server settings in one save, after the owner confirms, and Home Assistant restarts once: it takes each visitor's real address from this add-on (so users set to local network only, such as `dhoop`, can't sign in from outside) and bans an address after 5 failed logins where it banned none. The add-on confirms the new settings only once Home Assistant really takes them; otherwise Home Assistant goes back to the old ones by itself within 5 minutes. Home Assistant's Internet URL becomes the address; turning it off puts the old one back. If the settings change later, the address closes and the panel says why. Needs Home Assistant 2026.11 or newer.
- The add-on makes the address's key and keeps it; Dhoop's server stores only its hash. Turning it off deletes the key.
- Once Home Assistant trusts the add-on, the secure local address passes each phone's own address on the home network, and Dhoop's support tunnel shows Home Assistant a loopback address (still local, for the `dhoop` user), so five wrong passwords ban that phone or that tunnel, never the add-on.
- The add-on reports whether Nabu Casa gives the home remote access (yes or no only, never the account), so Dhoop's dashboard shows it. Needs server 0.15.0 (protocol 6).

## 0.13.0

- **Secure local address.** Dhoop can give the home `https://<site>-local.<Dhoop's domain>` on the home network, so the doorbell's microphone works in the Home Assistant app at home without Nabu Casa. The add-on makes the private key (it never leaves the home), Dhoop's server sets the DNS name and gets the Let's Encrypt certificate and renews it, and the add-on serves Home Assistant on it, on port 443 (8443 if 443 is taken). It answers devices on the home network only. The owner sees it in the panel and can turn it off, which deletes the key and certificate. Needs server 0.14.0 (protocol 5).

## 0.12.4

- Offline devices are named as Home Assistant names the device ("ARISS Demo Kit"), not after one of its entities ("ARISS Demo Kit Temperature 0").

## 0.12.3

- **Ignore one device of a group.** When several devices are offline together ("6 MQTT devices offline"), the watchdog lists them under the problem, each with **Ignore this device**, in the panel and on Dhoop's dashboard. An ignored device leaves the group, so the rest are still reported; a test device left unplugged no longer hides a real one.

## 0.12.2

- **Dhoop can always ask.** With Access Off, Dhoop still can't get in, but the add-on now keeps a small connection that carries only access requests and Dhoop Support's own updates (and, with Auto-support on, the problem list). So Dhoop can send your approver phones an access request, or ask to update Dhoop Support, even with Access Off. Nothing about your home goes over it.
- The panel no longer fails to open with Access Off and Auto-support on.

## 0.12.1

- **A Home Assistant or OS update approved in a session is reported as it went.** When the update restarted Home Assistant a moment after it started, the fix was reported failed ("not connected to Home Assistant") even though the update installed. It now waits for Home Assistant to come back and checks the version then.

## 0.12.0

Dhoop no longer takes backups of your home, and can update Dhoop Support when you allow it.

- **No backups from Dhoop.** Updates, from Dhoop or in the maintenance window, install without a backup, and the watchdog no longer warns about old or local-only backups. Keep your own, for example with Home Assistant Cloud. The nightly "Dhoop memory" backup of this add-on alone stays.
- **Dhoop Support updates with your OK.** Tick "Dhoop may update Dhoop Support any time" on the Updates card, and new versions install as soon as Dhoop releases them. Otherwise Dhoop asks first: your approver phones get Allow and Deny for that one update, which gives Dhoop no access to your home.
- **Security updates.** If your Home Assistant is older than the oldest version Dhoop's fleet should run (2026.12.2, which fixed the flaw that made Nabu Casa cut remote access), the watchdog says it needs a security update.
- **With Access Off but problem reports on**, Dhoop can ask your approver phones for access to fix a problem it was told about.
- **The weekly check only looks.** It tells you what updates are waiting, and Dhoop sees them as a problem; it never opens a session.
- **A ticket closes when its session ends**, including one that timed out, so old tickets don't pile up.
- **Repairs name their integration**, so "Repairs to look at" says which one.

## 0.11.0

The watchdog now reports problems to Dhoop instead of opening support sessions, so one problem no longer turns into many tickets.

- **With Auto-support on, the watchdog reports what it finds to Dhoop** as one up-to-date list, and a technician decides whether to start a session about it. It never turns Support on by itself any more. With Auto-support on and Dhoop's access Off, the add-on keeps a connection to Dhoop just for this; Dhoop still can't start a session without your access.
- **A problem that blinks is the same problem.** An integration that keeps retrying, or anything that clears for less than 30 minutes, keeps its start time instead of counting as new each time.
- **New versions of Dhoop Support arrive within minutes**, if Auto update is on for it (it's turned on at setup). When Dhoop publishes a release, it tells your home, and Home Assistant installs it with a backup, instead of in a day or two. Never during a support session or another update. This follows your Auto update setting, not Dhoop's access: turn Auto update off and nothing changes. Dhoop sends a new release to its test home first, then to the next homes only once the ones before have run it for an hour.
- **Update fixes say what really happened.** Updates a technician approves together now run one at a time (Home Assistant refused them when they ran at once). An install Home Assistant refuses is reported as refused, and one that worked isn't reported as failed just because Home Assistant showed the new version a few minutes later. A technician can also install an app's update without the backup Home Assistant takes first, for an app with a lot of data such as Frigate.
- **Long backups are waited for.** A full backup that takes over half an hour (with camera recordings, say) is no longer reported as timed out while it's still running.
- **An OS update that needs a reboot gets one.** If Home Assistant OS installs an update but waits for a reboot, the add-on reboots the Mini PC to finish it.
- **No false "restarted 8 times".** One restart of Home Assistant, or the restarts an approved update makes, no longer count as several.
- **Support stays on after a reboot.** If the add-on reached Home Assistant before Home Assistant had restored the Support switch, it read that as you turning Support off. It now waits for Home Assistant to finish starting.
- **Opening Home Assistant for a technician works after a restart.** Dhoop's dashboard no longer shows the remote view as open when the add-on's end of it went with a restart.
- **Updates of custom integrations from Home Assistant's built-in Marketplace** (which took over HACS in 2026.11) are part of maintenance updates again.
- **An ignore list for this home.** Ignore a problem from the Watchdog card (or Dhoop does it for you): a TV box you switch off with the TV, say. The watchdog stops reporting it, to you and to Dhoop. Each device that's been offline for over an hour is now its own line, so you can ignore just that one. You can take anything off the list again.

## 0.10.0

The assistant can now use OpenRouter, so Dhoop can change models without a new release.

- On Dhoop's key, the assistant can work through OpenRouter (USA), which passes what it reads only to the hosts your agreement names (Anthropic, OpenAI, Microsoft Azure, Amazon Bedrock, Google Vertex, DeepInfra, Fireworks), and never to one that keeps it. Only a new release of this add-on can change that list. The panel says which route your home uses.
- Dhoop can switch the model homes on its key use, fleet-wide, through its policy pack. If you use your own key, your choice stays.
- AI spending now uses OpenRouter's own figure for each call, at the price of the host that answered.
- If none of the allowed hosts serves a model at the moment, the assistant says so plainly.

## 0.9.0

Fleet-wide settings from Dhoop, always within this add-on's own limits, and more for Dhoop's technicians to see.

- **Fleet notes and a policy pack** from Dhoop: lessons about particular integrations for the assistant, and settings such as how patient the watchdog is, AI prices, extra words that keep a device's readings private, and switches to turn the assistant or the weekly check off everywhere. This add-on applies them only within limits written in its code: they can make it more careful, never less; they never send your home's data anywhere new; and they never change your settings. Dhoop's server sends every note to every home: the assistant here reads only those for integrations your home has, so Dhoop's server never learns which you have.
- **Two new pages in Dhoop's live console**, during a session and through the same privacy filter as the rest: automations that are off or broken and recent runs that failed (a private automation, about presence, locks or a person, is never named), and what the assistant works with here (saved instructions and facts, its model, the playbook version and this month's AI spending).
- **Risky releases of Dhoop Support** can now be held back from Auto update and installed by Dhoop instead, home by home, in your maintenance window and with a backup, only after Dhoop's own test home took them.

## 0.8.1

- Dhoop's dashboard now hears every change to your Access and Auto-support settings, and to the AI key. Before, a change that kept the connection as it was (for example from 1 day to Always, or Auto-support on or off) showed there only after the add-on reconnected.

## 0.8.0

Answer Dhoop's access requests from anywhere.

- Allow and Deny on an access request now work wherever the phone has internet, not only on the home Wi-Fi. Each button is a one-time link through Dhoop's server, which only passes your answer on: this add-on checks it, and each phone gets its own links, so a Deny can never be turned into an Allow. A page opens to say it's done.
- Confirming a new approver phone, and Other options, still need the home Wi-Fi (or Nabu Casa).

## 0.7.0

Your home's memory: backed up, and yours to delete.

- Every night, inside your maintenance window, Dhoop Support asks Home Assistant for a small backup of itself alone, named "Dhoop memory" and the date. It holds what the assistant remembers, tickets and the activity log, never raw data. It goes to this machine and to wherever your own backups go (not Home Assistant Cloud, which keeps only one backup), with your backup encryption key if you set one. Dhoop Support deletes its own memory backups after 60 days and never touches any other backup. If one fails, the watchdog says so.
- **Forget everything**, in the panel under what the assistant remembers, for the owner only: after you confirm, it deletes every ticket and message, what the assistant remembers, fixes, the activity log, raw data and the Dhoop memory backups, and asks Dhoop's server to delete its ticket summaries for your home and your home's Telegram topic. The panel then lists what was deleted and anything that couldn't be. Your settings and the pairing stay.
- If Dhoop revokes this home's pairing (for example for a replaced Mini PC), the add-on stops connecting, ends a session that's on, and the panel offers to pair again.
- Backups of add-ons alone no longer count as the home's backups in the watchdog's "no recent backup" check.

## 0.6.1

Two fixes for setting up the add-on.

- A Support toggle left on in Home Assistant, for example from an earlier install of this add-on, no longer starts a support session by itself. The add-on turns it off and notes it in the activity log. Support starts only when someone asks for it while the add-on is running.
- If Support was turned on before this home was paired, Dhoop now hears about that session as soon as pairing is done. Before, Dhoop saw a session with no ticket and couldn't offer anything in Telegram.

## 0.6.0

Keeping Dhoop Support itself up to date.

- Dhoop can ask this add-on to install its newest release at once (Update now), instead of waiting for Auto update. Only while Dhoop has access or a session is on, only what Dhoop's add-on store already publishes, and with a backup first. Home Assistant installs it, and the add-on tells Dhoop how it went.
- Upgrading the add-on's database is now all or nothing: if it fails, nothing changes, the panel says the add-on is paused, and a copy of the database from before the upgrade is kept.
- The add-on tells Dhoop which protocol version it speaks, so Dhoop's server knows what it understands.

## 0.5.0

Phase 5: keeping the home up to date.

- Dhoop updates add-ons, custom integrations (HACS), Home Assistant and the OS through fleet rollouts that an admin approves once, with 2FA. Only while Dhoop has access, and only inside your maintenance window (1–5 AM unless you set other hours under **Updates**).
- At each run: Dhoop's assistant reads the release notes for breaking changes that touch your home, a full backup is taken, then add-ons, custom integrations (with a restart), Home Assistant, a check that everything still works (integrations loaded, no new Repairs, no new errors in the log), and the OS last. Anything that fails stops it there and keeps the session on for a technician.
- The panel shows scheduled and recent updates.
- With Access set to Always, a weekly check looks at the watchdog's findings, backups and waiting updates. It opens a session only if something needs a look; with the weekly summary on, you get "all good this week" otherwise.
- This add-on, the Supervisor and device firmware are never part of a rollout.

## 0.4.0

Phase 4: the AI assistant.

- During a session, the assistant triages as soon as Support turns on, answers Dhoop's technicians in the site's topic, and proposes fixes from the catalog. A technician still approves every fix.
- It runs on this machine and reads Home Assistant with the same privacy filter as Dhoop's console: cameras, people, locations, locks and alarms are never sent to the AI provider.
- Memory, kept on this machine: standing instructions and facts about your home (saved only when a Dhoop technician confirms one), a short summary of every closed ticket, and every message. "What happened last time?" is answered from past tickets, naming them.
- AI key: Dhoop's key for this home, or your own (BYOK), set in the panel. The model is DeepSeek Flash by default. A monthly budget warns Dhoop at 80 % and pauses the assistant at 100 %; technicians keep working by hand.
- The panel shows what the assistant remembers, and you can delete any of it.
- What was sent to the AI provider is kept in `raw/` (never in backups) and deleted 30 days after the ticket closes.
- Dhoop's playbook (how Dhoop works at every site) now arrives from Dhoop's server while Dhoop has access or a session is on.

## 0.3.0

Phase 3: access, approver phones and the watchdog.

- **Access** in the panel: Off, Ask me, 1, 7 or 15 days, or Always. Off keeps no connection to Dhoop. Ask me keeps a doorbell that can only carry access requests. With access given, Dhoop can start a session, with a reason that becomes a ticket you can see. 1, 7 and 15 days end by themselves.
- **Approver phones**: Dhoop's access requests arrive on these phones as HA app notifications with Allow, Deny and Other options. The first answer wins and clears the request from the other phones. Taps are checked inside your HA: answers from the `dhoop` user, or from phones that aren't approver phones, are ignored.
- **Watchdog**: checks integrations, devices, add-ons, disk, restarts, batteries, repairs and backups every minute. Findings stay in your home. With **Auto-support** on, a critical problem that lasts 15 minutes (20 after a power cut) turns Support on, at most 3 times a day.
- The panel shows the watchdog's findings, and the `dhoop` user sees your settings read-only. Turning Support on as `dhoop` is ignored.
- You're told in HA (and on approver phones) when Support turns on, when Dhoop starts a session (each time or in a weekly summary), and when a new HA user appears during a Dhoop session.
- Turning Support off while Dhoop has access asks whether to end the access too.

## 0.2.0

Phase 2: fixing things remotely.

- Live console for Dhoop: health, integrations, devices, logs, add-ons, updates, backups, network checks and activity, read on request and never stored by Dhoop.
- Fixes from a fixed catalog (reload an integration, restart an add-on, run an automation, take a backup, restart HA, install an update, test a light or switch, reboot, restore). Each is proposed, approved by a technician, run once and checked. High-risk fixes can only be approved in this panel, through the tunnel.
- The Dhoop tunnel: when a technician clicks Open HA, frpc opens the HA screens to them, and only them, for up to 30 minutes without activity. It closes when Support turns off.
- Dhoop can mark a ticket fixed. You confirm in the panel ("Is it working now?"), or it closes by itself after 48 hours. Closing the ticket turns Support off.
- A session that's been quiet for 48 hours, or on for 7 days, turns itself off.
- When a session ends, you get a report in HA's notifications listing what was done, by whom, and when the HA screens were open.
- The database now upgrades itself in place, keeping everything already stored.

## 0.1.0

First development release (Phase 1).

- Dhoop Support panel in the HA sidebar: turn Support on with a description of the problem, or off.
- `input_boolean.dhoop_support` is created automatically, so Support can also be flipped from a dashboard card, a button or a voice command.
- Pairing with Dhoop using a 6-digit code.
- While Support is on, the add-on connects to Dhoop, opens a ticket and answers "status".
- Tickets, messages and an activity log are kept on this machine.
