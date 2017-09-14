## Introduction
The **Player API** is our public API where you can request a radio player for your station. The **Player API** requests the **Data API** for song information and is [rate limited](#rate-limits).

## API Queries
To request the API, simply use the endpoint `https://apis.radioplanet.co.uk/widget/player?param1&param2`.

#### `Station=string` (Default: `none`)
This is the name of the station, as seen on Radionomy e.g. justchilldnb from www.radionomy.com/en/radio/justchilldnb/.

#### `Type=n` (Default: `0`)
The player currently supports 2 types, a full sized player and a minified player.
* `0` - Full Player
* `1` - Mini Player

#### `Collapsible=true|false` (Default: `false`)
Toggles whether or not the player is collapsible.

#### `Theme=n` (Default: `0`)
The player currently supports 1 theme.
* `0` - [Clean](#)

#### `Color=n` (Default: `0`)
The player currently supports 4 color schemes as listed below.
* `0` - Dark (White Text on Grey Background)
* `1` - Light (Black Text on White Background)
* `2` - Lava (White Text on Red Background)
* `3` - Firey (White Text on Orange Background)
* `4` - Banana (Black Text on Yellow Background)
* `5` - Green (White Text on Green Background)
* `6` - Blue (White Text on Blue Background)

#### `Autoplay=true|false` (Default: `true`)
Whether or not the player should automatically start when the page loads

#### `Volume=0-100` (Default: `50`)
What volume should the player start at.

#### `Social=string` (Default: `none`)
| Network Name | Technical Name | Link                            | Full Request    | Example Request                 |
|--------------|----------------|---------------------------------|-----------------|---------------------------------|
| Facebook     | `Facebook`     | `https://facebook.com/Link`     | `Facebook:Link` | `Facebook:ChillDnbRadio`        |
| Twitter      | `Twitter`      | `https://twitter.com/Link`      | `Twitter:Link`  | `Twitter:ChillDnbRadio`         |
| TuneIn       | `Tunein`       | `https://tunein.com/radio/Link` | `TuneIn:Link`   | `Tunein:Just-Chill-DnB-s282744` |
| Website      | `Website`      | `Link` (Without http/https)     | `Website:Link`  | `Website:chilldnb.com`        |
| Email        | `Email`        | `Link`                          | `Email:Link`    | `Email:mail@chilldnb.com`       |

Full request example: `Facebook:ChillDnbRadio|Twitter:ChillDnbRadio|Tunein:Just-Chill-DnB-s282744|Website:chilldnb.com|Email:mail@chilldnb.com`

To request additional social networks, please submit an issue.

## Status codes
####`100-199`: Internal Status
    - `100`: Service okay.
    - `101`: Service temporarily unavailable.
    - `102`: Internal error. Please submit an issue.

####`200-299`: Parameters
    - `200`: Parameters okay.
    - `201`: Invalid station URL.
    - `202`: Invalid player type.
    - `203`: Invalid collapsible flag.
    - `204`: Invalid theme specified.
    - `205`: Invalid colour specified.
    - `206`: Invalid autoplay setting.
    - `207`: Invalid volume setting.
    - `208`: Invalid social settings.

## Rate Limits
To be added