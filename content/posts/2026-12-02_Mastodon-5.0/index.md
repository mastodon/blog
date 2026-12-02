---
title: "Mastodon 5.0"
description: "This release makes Mastodon easier to learn by putting key features where anyone can find them, whether they’re brand new here or have been using Mastodon for a decade."
date: 2026-12-02
draft: false
authors:
 - mastodon
categories:
- New Features
tags:
- mastodon
- changelog
resources:
- name: hero
  src: hero.png
---

In the season of Mastodon’s 10th birthday, we are very proud to announce Mastodon 5.0.

Our latest version is the result of 6 months of work by our team, which started back in May with a [weeklong research event](/2026/08/discovery-week-2026-what-we-learned-and-what-were-doing-next/). Thoughtful participation and feedback from a diverse group of users in this process allowed us to identify key themes that informed [our roadmap](https://joinmastodon.org/roadmap). That and [several](/2026/08/5.0-laying-the-foundation/) [rounds](/2026/10/5.0-a-closer-look/) of [community engagement](https://community.joinmastodon.org/) since then have made 5.0 an important first step in our journey towards a Mastodon that's powerful but simple to use.

## What's new in the UI

5.0 makes Mastodon easier to learn by putting key features where anyone can find them, whether they’re brand new here or have been using Mastodon for a decade.

### Composer

**Minimisable popout composer:** The composer now opens in a centred modal, so you get more space to create and to learn about your options when composing. If you need to check the thread you're replying to, you can minimise it. Your in-progress post or [message](#name-changes) stays put until you come back. (Composer docking and inline replies are planned for 5.1.)

{{< figure video="minimizing_composer.mp4" >}}

**Composer settings:** Visibility, language, and quote settings now live in a toolbar right above your text. Visibility is now separated from quote settings since it can’t be edited after posting. The visibility selector labels now clearly spell out who can really see your followers-only posts, and remove the confusing [“quiet public”](#name-changes) term (to publish under the setting formerly known as “quiet public”, simply select “Hide from search results”). Additional subtle visual differences help users to easily distinguish between posts and private messages.

{{< figure video="visibility_selector_before.mp4" caption="Visibility selector, 4.6">}}

{{< figure video="visibility_selector_after.mp4" caption="Visibility selector, 5.0">}}

**Sensitive content:** The action to add a content warning is now more clearly labelled, and you can blur sensitive media directly from the attachment(s).

{{< figure video="blurring_media.mp4" >}}

### Navigation

You can now quickly create your own [custom feeds](#name-changes) and switch between them, right from the sidebar.

{{< figure video="switching_feeds.mp4" >}}

The sidebar also collapses. In the advanced interface (deck mode), that gives your columns more reading space. In the single-column layout, it makes for a more minimalist experience. (We couldn't fit further advanced interface improvements into this release, but we're tracking them in the App Feedback forum.)

{{< figure video="sidebar_collapse.mp4" >}}

### Updates to visibility displays on posts

We’re no longer relying on icons to communicate visibility. Instead, followers-only posts contain an explicit “to Followers” label next to the author name. Private messages and replies go a step further, mentioning the first recipient and a count of others who can see the message.

{{< figure src="./visibility_display.png" caption="A Followers only post header in Mastodon 5.0" >}}

### New controls and quick actions

Existing actions, like muting an account or following a hashtag, previously required navigating to another page. Now you can take these actions directly from posts in your feed. Additionally, you can quickly copy the link to any post from the share icon in its action bar.

Two new settings under *Preferences > Appearance > Advanced Settings* allow you greater control over your feed experience: Hide your own posts/boosts from your home feed, and hide interaction counts if you prefer. (Improvements to settings navigation and UI are planned for the next release.)

### Design system updates

**Color:** Mastodon 5.0 includes a new visual language, including an expanded colour palette. Customise the look of your Mastodon UI by choosing from 5 theme colours. Combine those with light/dark mode and high contrast mode for up to 20 combinations. 😎 (Admins will be able to set a default accent colour in a future release.)

{{< figure video="new_color_themes.mp4" >}}

**Type:** Mastodon 5.0 switches the main UI typeface from Roboto to Inter, a typeface whose taller x-height and open spacing improve legibility at smaller sizes. Inter also offers more language support compared to Roboto, with a glyph set over twice the size of Roboto’s.

**Iconography:** Mastodon 5.0 features new icons, dropping Google’s Material to adopt Phosphor, an extensive open-source icon library (that even happens to have a Mastodon icon!).

**Animation:** [Liking](#name-changes) and boosting posts is now extra delightful, thanks to micro-interactions contributed by [Rolle Laukkarinen](https://github.com/rollecode).

{{< figure video="sidebar_collapse.mp4" >}}


We’ve updated spacing, sizing, and curvature. And while not visible to the eye, our team has also worked hard to consolidate and improve the accessibility of frequently-used components like buttons and menus.

### Name Changes

Several UI elements have been renamed to more common and accurate terms to improve clarity and avoid misunderstanding.

- Private mentions >> Messages (Message, sometimes Private Message or Private Reply)
- Lists >> Custom Feeds (Custom Feed, Create Feed, Delete Feed)
- Bookmark >> Save Post (Saved Posts)
- Quiet Public >> Public, hidden from search (Hide from search results; also applies to discovery feeds)
- Trending >> Explore (reverting to a previous name)
- Favourite >> Like
- Live Feeds >> Public Feeds

## Changes for moderators

Moderation is a critical part of operating a Mastodon server and we want to make that job easier. To that end, we have unified the various moderation flows into a new single page where moderators can see all available options, alongside clear explanations of what will happen when they confirm.

“Warning Presets” are now called “Canned Moderation Responses” and you have the option to restrict any response to a specific moderation action, making these prepared responses much easier to use.

We’ve also implemented the first step of block/allow list synchronisation. Ultimately, this feature will allow server administrators to configure external lists of servers to block and/or allow, and decide if they want to apply the actions from those lists automatically or after a manual review. This is behind an experimental feature flag for now to allow us (and adventurous server admins) some time to test it in the wild and be confident is works as expected before making it available to all in our next release. This work has [been sponsored by the Sovereign Tech Agency](/2026/04/sovereign-tech-agency-funding/).

## Changes for server administrators

The fediverse’s strength is in its distributed, diverse nature and we want to show off the independent communities that make it up. With the new interface, you'll notice your server's name now comes first in the navigational column. Server administrators can add their own branding by uploading an app icon, which appears to the left of the server name.

We’ve added a new “Server health” page in the administration area. This is intended as a single place to ensure that your server is correctly configured and help you fix any issues that crop up. We plan to add more checks and details in upcoming versions. This work was supported by [NLNet and the NGI0 Commons Fund](https://nlnet.nl/project/Mastodon-for-institutions/).

Relays have been a Mastodon feature for quite a long time and they are getting several improvements in this release. Administrators can now mark a relay as opt-in, letting users chose if they want to send their posts to the relay or not. To save on storage costs, relays can be set as “broadcast only”. This option continues to send your users’ content to the relay as before, but will not ingest content from the relay (which would take up storage space on your server).  You can learn more about this in our new [Relay documentation page](https://docs.joinmastodon.org/admin/relays/).

The default `robots.txt` file has been updated to forbid indexing by the major AI crawlers. Administrators can now provide their own `robots.txt`, customised as they see fit.

Finally, we’ve included a fix for a long time performance issue with Mastodon related to account deletions. When an account is deleted, either by the user or through a moderation action, Mastodon sends a deletion notice for the account to every Fediverse server it knows, to ensure they all understand that the account no longer exists. When many accounts were deleted at once (as when acting upon a wave of malicious account registrations), this could send hundreds of millions of these deletion notices over a short time, taking significant resources. In 5.0, we have introduced a new server setting which requires account fetching requests be signed by the requesting server. This allows the host server to track which others know of each account (often a very small number, in the case of mass moderation actions). Deletion notices can then be sent only to that subset of servers, greatly lowering the performance overhead of these events.

# What do you think?

Is something working well for you, or getting in your way? With 5.0, we are just beginning a new chapter in Mastodon’s story. We laid a strong foundation with feedback from the community in our Discovery Week months ago and iterated based on reactions to our beta versions. Your experiences and ideas will continue to drive our path forward.

We look forward to hearing from you [on our new Discourse forum](https://community.joinmastodon.org/). You don't need a GitHub account to participate. Of course, we are still happy to see issues filed on GitHub if you’re comfortable there.
