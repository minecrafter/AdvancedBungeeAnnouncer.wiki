To an average player, AdvancedBungeeAnnouncer appears to them as an auto-announcer. To the administrator, however, AdvancedBungeeAnnouncer is more complex than that.

# User-facing changes

You may grant permissions to suppress announcements for a user or group either globally or on a certain server:

* `advancedbungeeannouncer.ignore`: Suppresses all announcements, globally.
* `advancedbungeeannouncer.ignore.server.<server name>`: Suppresses all announcements on a server.

# The /announcer command

The /announcer command is the main way in which you can interact with AdvancedBungeeAnnouncer. Unless otherwise noted, these commands require permission `advancedbungeeannouncer.admin`.

'''Note''': It may be more convenient to edit `announcements.yml` directly. See the announcements.yml file section below.

## /announcer reload

Reloads AdvancedBungeeAnnouncer's configuration and announcements.

## /announcer about

Displays information about the plugin, namely the name, version, author, and license.

## /announcer create

This command creates a new announcement. It accepts the following parameters:

* `id`: A name to identify this announcement.
* `servers`: The list of servers on which this announcement will appear on:
:* `global`: Displays on all servers.
:* A server name: Displays on the specified server.
:* Regex: Displays on all servers whose BungeeCord names match the regex.
:* A semicolon-separated list: Displays on all servers on the list.
* All other parameters are interpreted as the first line of the announcement.

## /announcer remove

This command removes an announcement. The only parameter accepted is the name of the announcement to remove.

## /announcer setline

This command updates one line of an announcement. It accepts the following parameters:

* `id`: The name that identifies this announcement.
* `number`: The number of the line you wish to edit. This is zero-based; use /announcer info to get a list of all the lines in the announcement and the size.
* All other parameters are interpreted as the new line in the announcement.

## /announcer addline

This command adds one line to the end of an announcement. It accepts the following parameters:

* `id`: The name that identifies this announcement.
* All other parameters are interpreted as the new line in the announcement.

## /announcer removeline

This command removes one line from an announcement. It accepts the following parameters:

* `id`: The name that identifies this announcement.
* `number`: The number of the line you wish to remove. This is zero-based; use /announcer info to get a list of all the lines in the announcement and the size.

## /announcer list

This command lists all announcements available.

## /announcer info

This command lists the announcement ID, lines of the announcement, and the servers the announcement is sent to. It only accepts one parameter, the name of the announcement to view.

# The announcements.yml file

In most cases, it is easier to edit `announcements.yml` directly. Please note, however, that you will need to run `/announcer reload` in order for the changes to apply.

## Example announcements.yml

```yaml
first:
  text: |-
    This is AdvancedBungeeAnnouncer, developed by tuxed.
    It supports multi-line announcements, global announcements...
  servers:
  - global
second:
  text: And even server-specific announcements!
  servers:
  - pvp
  - creative
third:
  text: '&9It even has support for colors!'
  servers:
  - global
fourth:
  text: '{"text":"Oh, and even JSON!","color":"gold"}'
  servers:
  - global
DO_NOT_TOUCH_VERSION: 1
```

## Announcement format

### text

The text section is a string that specifies the text for the announcement. This can use legacy text (with `&` color codes and text) or JSON.

### servers

The servers section is a list that specifies where this announcement will be sent. The list may contain the following:

* `global`: Sends this announcement to all servers.
* Server name: Sends this announcement to the specified server.
* Regex: Sends this announcement to servers whose BungeeCord names match the regex.
