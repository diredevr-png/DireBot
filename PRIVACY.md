# DireBot privacy notice

Last changed: 15 November 2026

## The short version

DireBot runs on your PC. It has no accounts of ours, no analytics, no
tracking and no crash reports, and no ads except the sponsor link in the
Support panel (see "The Support panel"). **Nothing you do in DireBot
is sent to us (DireDevR).** What DireBot keeps stays in its data folder
on your PC. What it sends goes only to the sites you connect, to do what
you asked. We don't sell or share anyone's personal information, because
we never get it.

Who's who: DireBot is a tool you run. What it keeps about you and your
viewers is yours, on your PC, and you decide what happens to it. The
only time we see any of it is if you send us a support zip (see "If you
ask us for help").

## What DireBot keeps, on your PC

All of it is in the **data** folder next to DireBot.exe:

- Your logins for Twitch, and for Kick, YouTube and the other sites if
  you connect them. They're **locked to your Windows account on this
  PC**: a copy of the folder on another PC or account can't be opened,
  and you just log in again there.
- Your settings, commands, alerts, deck, looks and plans.
- What your viewers do in your chat, as the sites show it to everyone:
  their names and account numbers, points, quotes, streaks and queue
  spots, and for each stream who chatted and how much, follows, subs,
  cheers, raids, highlighted messages and clips. This makes your recap,
  report, timeline and points work.
- The notes you write about chatters (a nickname, a birthday, anything
  else), and the birthday a viewer tells DireBot with !birthday (a day
  and a month, never a year).
- The last 30 messages read out loud, as the sound files the overlay
  plays (older ones are deleted as new ones are made).
- The Log of what DireBot did (up to about 2 MB, the oldest part
  dropped). Passwords, logins and webhooks are hidden in it.
- Backups of your settings: one a day for the last 14 days, up to 10
  more made by hand or just before an update, a restore or a move, and
  the last 3 made just before a new look (never your logins).

How long: recaps and timelines for your last 10 streams; "last seen" for
about two years; points, quotes and streaks until you change or delete
them; YouTube viewers' names and channel numbers as the YouTube section
below says. Delete the data folder and it's all gone.

DireBot never keeps your stream key (it goes straight into OBS), your
passwords for Twitch or the other sites (you sign in on their own pages),
or any card numbers.

## Your camera, microphone and heart rate

- **Camera.** The face avatar and the throws at your face follow your
  face with the camera you pick, inside OBS on this PC. It finds where
  your eyes, mouth and head are, frame by frame, and nothing more: it
  doesn't recognise who you are, and no picture or face data is saved or
  sent anywhere. A phone face app (VTube Studio, MeowFace, iFacialMocap)
  sends its face numbers to DireBot over your own Wi-Fi only.
- **Microphone.** DireBot reads how loud your mic is from OBS (a number,
  many times a second) for the mic watch, the talking mouth and voice
  clips. It never records or keeps what you say. Clips and replays are
  made by Twitch or by OBS on your PC, like any clip.
- **Heart rate.** If you connect Pulsoid or HypeRate, your heart rate is
  shown on stream while it comes in. It isn't saved.

## Where things go

DireBot only talks to these, and only when it says:

- **Twitch** - Once you log in, the whole time DireBot runs. Your login, and what DireBot does for you on your channel: reading chat and your alerts, sending chat, and what you change from DireBot (title, rewards, polls, clips, your schedule). Emote pictures and clips come from Twitch's own sites - and while your clip queue is open, a Twitch clip chat sends is looked up there and plays in Twitch's own player on the Clip queue layer.
- **Kick** - Only if you connect Kick. Your Kick login, the chat you send, and your stream info when you change it. Your channel's chat is read from Kick's live feed, the way kick.com's own page reads it (Kick runs that feed on Pusher's servers).
- **YouTube (Google)** - Only if you connect YouTube - or, while your clip queue is open, when chat sends a YouTube link and when it plays. Your YouTube login, the chat you send, your stream info when you change it, and clips you choose to post as Shorts. For the clip queue: the video's link, to YouTube's public look-up for its title and picture (no login), and YouTube's own player on the Clip queue layer, which sees your internet address as any website does.
- **Discord** - Only with a Discord webhook you added. The posts you set up: going live, your stream report, and alerts when something breaks.
- **GitHub** - Every few hours to check for a new DireBot, and when you open Downloads or install an add-on. Nothing about you. GitHub sees your internet address, as any website you visit does.
- **7TV, BetterTTV and FrankerFaceZ** - When chat connects, and every half hour after - and when one of their emotes is thrown at your face avatar. Your Twitch channel's number, to get your channel's emotes. A thrown emote's picture is fetched from the site it's on (7TV's, BTTV's or FFZ's, as Twitch's and Kick's come from theirs); nothing about you or the viewer goes with it.
- **ntfy** - Only if you turn on alerts on your phone. What broke, in a line ("OBS lost Twitch"), to your own topic.
- **TikTok** - Only if you connect TikTok to post clips - or, while your clip queue is open, when chat sends a TikTok link and when it plays. Your TikTok login and the clips you choose to post. For the clip queue: the TikTok's link, to TikTok's public look-up for its title and picture (no login), and TikTok's own player on the Clip queue layer, which sees your internet address as any website does.
- **Medal** - Only while your clip queue is open and takes Medal clips: when chat sends a Medal link, and when it plays. The clip's link, to Medal's public look-up for its title, picture and player (no login), and Medal's own player on the Clip queue layer, which sees your internet address as any website does. Nothing about you or the viewer who sent it goes there.
- **Facebook and Instagram (Meta)** - Only if you connect them to post clips - and, with Accounts → Go-live posts ticked, when you go live. Your login and the clips you choose to post, and your "I'm live" post with the link to your stream.
- **Threads** - Only if you connect Threads to post clips - and, with Accounts → Go-live posts ticked, when you go live. Your login and the clips you choose to post, and your "I'm live" post with the link to your stream.
- **Bluesky** - Only if you sign in to Bluesky (Accounts → Go-live posts): when you sign in, when you go live with it ticked, and when you send a test or delete one. Your handle and the app password you made, to sign in (to Bluesky, or the server your account is on - which DireBot finds from your handle through Bluesky's public directory), then your "I'm live" post with the link to your stream and its picture.
- **Philips Hue** - Only when you press Find my bridge. Nothing about you: it asks where the Hue bridge on your network is.
- **StreamElements** - Only when you bring your things over from StreamElements (Commands → From another bot). The token you paste, to read your own channel's commands, timed messages, quotes, banned phrases and viewers' points. It's used for those reads and forgotten; nothing on StreamElements is changed.
- **Nightbot** - Only when you bring your things over from Nightbot (Commands → From another bot). Your own Nightbot app's ID and secret (and, if Nightbot asks, the sign-in you approve), to read your commands, timers, regulars and blacklist. The sign-in is given back straight after; nothing on Nightbot is changed.
- **Fourthwall** - Only if you connect your Fourthwall shop (Accounts → Fourthwall & Patreon): every half a minute while DireBot runs. The API user you made in your shop's settings, to read your own shop's new orders, tips and members for their alerts. DireBot keeps only the name each supporter gave and what they bought or tipped - never an email or an address - and changes nothing on Fourthwall.
- **Patreon** - Only if you connect your Patreon (Accounts → Fourthwall & Patreon): every minute or so while DireBot runs, and about once a month to keep the sign-in going. Your own client's tokens, to read your campaign's members for new patron alerts: their name, tier and when they joined - never an email or an address. Nothing on Patreon is changed.
- **Pulsoid** - Only if you connect Pulsoid (Effects → Heart rate): once to check the token when you connect it, then the whole time DireBot runs, listening for your heart rate. The token you made on pulsoid.net, to read your own heart rate. Nothing is sent to Pulsoid but that; your heart rate isn't saved to disk.
- **HypeRate** - Only if you connect HypeRate (Effects → Heart rate): the whole time DireBot runs, listening for your heart rate. The API key HypeRate gave you and your HypeRate ID, to read your own heart rate. Nothing else is sent; your heart rate isn't saved to disk.
- **Yours** - Web requests you make, and any address you type in yourself (your own ntfy server, update address or Downloads list) - only what you set them to send.

Each site handles what it gets under its own privacy policy.

## YouTube and Google

DireBot uses YouTube API Services when you connect YouTube, through the
Google project you make. With it, DireBot reads your live chat and your
channel's name and number, sends chat, changes your stream's title and
details when you ask, and uploads the clips you choose to post as
Shorts. It keeps your YouTube login (locked to this PC) and, for your
points and recaps, the names and channel numbers of people who chat on
your stream. None of it is shared with anyone, or with us.

YouTube's rules say an app may keep what it gets from YouTube for 30
days, then has to check it again or delete it. So once a month DireBot
asks YouTube for the names of the YouTube viewers it keeps (one small
request for every 50 of them), puts in any new name, and forgets anyone
YouTube no longer has. If DireBot can't ask for 30 days - for example
you're signed out of YouTube - it forgets the YouTube viewers it couldn't
check: their names, points, streaks and notes. In recaps and timelines
more than 30 days old, a YouTube viewer DireBot couldn't check shows as
"a YouTube viewer".

- YouTube's Terms of Service: https://www.youtube.com/t/terms
- Google's Privacy Policy: https://policies.google.com/privacy
- To stop DireBot using your YouTube account: press **Sign out** under
  Accounts → Kick & YouTube (that deletes the login on this PC), and you
  can also take away its access any time on Google's security settings
  page: https://security.google.com/settings/security/permissions

## Taking access away from the other sites

Signing out in DireBot deletes that login from this PC. You can also
take away DireBot's access on the site itself: Twitch (Settings →
Connections, https://www.twitch.tv/settings/connections), Kick (your Kick
account's connected apps or your own Kick app), and the posting sites in
their own app settings.

## Your phone and the panel

The panel opens on this PC. If you turn on the phone panel, it's reached
on your own network, or from anywhere through your own Tailscale - always
with its secret link, which you can change any time (Settings → Phone →
New link). The overlay pages OBS shows need no link; with the phone panel
on, devices on your network can see what they show.

## Cookies and browser storage

The panel keeps a cookie in your browser so it remembers you're allowed
in, and remembers its colours and text size on that screen. That's all:
no tracking cookies, no advertising, nothing from other sites. When a
video plays in Twitch's, YouTube's or TikTok's own player (clips and the
clip queue), that player is their page and uses their cookies.

## The Support panel

The Support panel lists ways you can support DireDevR if you want to:
Ko-fi, merch, Twitch subs, DireDevR's Discord, and a sponsored link to
Beard Octane with our code DireDevR10. DireBot sends nothing to any of
these sites when it shows the panel. A link opens that site in your
browser only when you click it, and the site handles you under its own
privacy policy. If you buy with our code, Beard Octane can tell us that a
sale used the code.

If you do tip, sub, order or join, that site tells us what it tells
anyone in our place: Ko-fi, the name you use there, the amount, any
message and your email if you let it; Twitch, your Twitch name and your
sub; Fourthwall (the merch shop), your order and what it needs to get it
to you; Discord, your Discord name and profile. We use that only to say
thanks, help with your order, run the server and keep our own records,
and never sell or share it.

## Your viewers

DireBot only uses what Twitch, Kick and YouTube show everyone in your
chat. It's kept on your PC for your stream, and only you can see it. If a
viewer asks you to remove what you keep about them, tap their name in
DireBot's chat and press **Forget this viewer** on their chatter card.
It removes their points, watch time, streak, notes, birthday, queue spot,
"last seen" and their arrival sound (Community → Welcomes), takes their
name out of your saved recaps and timelines (the follow or sub still
counts, as "Someone") and off the quotes they added, and does the same in
DireBot's backups and Log. It can't be undone. What Twitch, Kick and
YouTube keep, your recordings and clips, and posts already sent aren't
DireBot's to change.

## If you ask us for help

The zip **Save logs for help** makes (Settings → Log) holds DireBot's
settings and Log so we can see what went wrong. Before it's made, logins,
passwords, webhooks and tokens are blanked, and your viewers' points,
recaps, queue and notes are left out - but the Log can still show
viewers' names (for example "Sam followed"). Send it only if you're fine
with us seeing that. We use it only to help you and delete it within 30
days.

## Children

DireBot isn't meant for anyone under 13, the youngest age Twitch,
YouTube and Kick allow, and we don't knowingly get anything from anyone,
of any age.

## Changes

When DireBot starts sending something new, or this notice changes, the
new notice is shown in the panel before you carry on.

Questions about privacy: diredevr@gmail.com, or DireBot's GitHub page,
https://github.com/diredevr-png/DireBot.
