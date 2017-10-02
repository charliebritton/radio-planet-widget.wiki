## Introduction
The **Data API** is a private API used internally to periodically request the current and previous songs on [Radio Planet](https://radioplanet.co.uk/).

## API Queries
To request the API, simply use the endpoint `https://apis.radioplanet.co.uk/widget/data?param1&param2`.

#### `ApiKey=key`
A request externally must **always** have an API key. API keys are not issued to the general public but help with internal testing. An API key may look something like `hBfoG0k8uyPfG7R6NcQ1HLo7`

#### `StationName=name`
This is the name of the station, as seen on Radionomy e.g. `justchilldnb` from `www.radionomy.com/en/radio/justchilldnb/`.

## API Responses
All of the **Data API** responses are in `JSON`. Please see the responses below.

#### Responses
To be added

#### Sample Response
```json
{
  "0": {
    "name": "Mirrors",
    "artist": ["Justin Timberlake", "https://www.last.fm/music/Justin+Timberlake"],
    "image": "https://lastfm-img2.akamaized.net/i/u/300x300/bc1a2a13b9e04c9fa5af749a6dfecd56.png"
  },
  "1": {
    "name": "Bean (To This World)",
    "artist": ["Cabbage Boy", "https://www.last.fm/music/Cabbage+Boy"],
    "image": "Unknown"
  },
  "2": {
    "name": "Somebody",
    "artist": ["Natalie La Rose", "https://www.last.fm/music/Natalie+La+Rose"],
    "image": "https://lastfm-img2.akamaized.net/i/u/300x300/4ed157d345a20029d10678e5f31759e3.png"
  },
  "3": {
    "name": "Uma Thurman",
    "artist": ["Fall Out Boy", "https://www.last.fm/music/Fall+Out+Boy"],
    "image": "https://lastfm-img2.akamaized.net/i/u/300x300/ca513e49724548f4c89aa97548a95d65.png"
  },
  "4": {
    "name": "I Go Hard",
    "artist": ["T.I. feat. Kat", "https://www.last.fm/music/T.I.+feat.+Kat"],
    "image": "Unknown"
  },
  "5": {
    "name": "Talking Body",
    "artist": ["Tove Lo", "https://www.last.fm/music/Tove+Lo"],
    "image": "https://lastfm-img2.akamaized.net/i/u/300x300/3c8d09f7b829451fc52e402795e9737c.png"
  },
  "6": {
    "name": "f15",
    "artist": ["100Hitradio", "https://www.last.fm/music/100Hitradio"],
    "image": "Unknown"
  }
}
```