# announcements.yml

_See [[Usage]] for reference._

# config.yml

## Example

```yaml
# =========================
# AdvancedBungeeAnnouncer configuration
# =========================

#
# ++ ANNOUNCEMENTS.YML HAS THE ANNOUNCEMENTS. ++
#         They are _NOT_ in this file!
#

# --
# ANNOUNCER CUSTOMIZATION
# --

# AdvancedBungeeAnnouncer runs on a static delay between all announcements.
# This value lets you change the delay. It must be specified in seconds.
# Default: 180 (3 minutes)

delay: 180

# This option changes how announcements are selected.
# Choices available:
# - sequential: default, picks announces as they are iterated over
# - random: picks a random announcement for each server

choose-announcement-via: sequential

# This lets you set a prefix for the announcements.
# Useful if you want to give your network an "identity" of sorts.

prefix: ""

# Choose how the announcements are displayed.
# Choices available:
# - chat: Sends messages to chat
# - action: Sends the announcement as an above action bar message (>=1.8)
# - title: Sends the announcement as a title. (>=1.8)
# - boss_bar: Sends the announcement as a boss bar message. (>=1.9)

display: chat

# Allows to customize how long the action bar remains on the screen.
# The message will be present for this many seconds at least.
# Values below or equal to 1 will only send the message once.
action-bar-period: 1

# Allows to customize the display of titles to clients.
title:
  title: "&c&lAnnouncement"
  fade-in: 40
  stay: 80
  fade-out: 40

# Boss bar configuration.
bar-display:
  # Colors: PINK, BLUE, RED, GREEN, YELLOW, PURPLE, WHITE
  color: white
  # Divisions: NONE, SIX, TEN, TWELVE, TWENTY
  # You can _not_ use numbers, you must use these words.
  division: solid
```

# Options

## delay

The <code>delay</code> option allows you to set the delay between announcements, in seconds.

## choose-announcement-via

The <code>choose-announcement-via</code> option allows you to select how announcements are selected. Valid options are:

* <code>sequential</code>: Announcements are selected in the order they appear in announcements.yml.
* <code>random</code>: Announcements are selected at random.

## prefix

The <code>prefix</code> option allows you to prepend a prefix to your announcements, if desired. This option supports <code>&</code> color codes.

## display

The <code>display</code> option allows you to tweak the way announcements are shown:

* <code>chat</code>: Default recommended option, sends the announcement in chat.
* <code>action</code>: Sends the announcement above the player's action bar. 1.7 users will get announcements in chat instead. Only the last line of announcement will be shown with this option.
* <code>title</code>: Sends the announcement as a title.

## action-bar-period

The <code>action-bar-period</code> allows you to specify how long the action bar message should remain on the screen.

## title

### title

Specify a legacy format chat message to change the 'title' sent. The announcement is always a subtitle.

### fade-in / fade-out / stay

Specifies how long the title should spend fading in, staying (fully displayed), and fading out. These values are in ticks.

## bar-display

### color

Specifies the color of the boss bar. Available colors are PINK, BLUE, RED, GREEN, YELLOW, PURPLE, and WHITE.

### division

Specifies how much the boss bar should be divided up. By default, AdvancedBungeeAnnouncer sends full health. Available options are NONE, SIX, TEN, TWELVE, and TWENTY.
