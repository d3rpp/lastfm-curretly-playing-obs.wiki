This program can be used with OBS to show, with minimal delay, what song is currently playing on stream

## Support

| Name | Status | Note |
| :---: | :---: | --- |
| Tidal | ✅ | with ~1 second of delay |
| Spotify | ✅ | Spotify has a tendency to break on the occasion, but otherwise functions without issue with minimal delay |
| Apple Music | ❔ | I haven't been able to get this working, Apple is very protective of this stuff, does work if you're using [Cider](https://cider.sh) as it has its own last.fm integration |
| YouTube Music | ❔ | un-tested |
| SoundCloud | ❔ | un-tested |

If you can help me test this, please let me know and I'd be happy to change this table

## Installation
To install, download the latest release of the software, and place it somewhere where OBS can access it. In OBS, add a browser source and set the width to the width of the whole screen, and the height to 300px. the software will change its width to suit the name it needs to show.

Once this is done, create a `constants.js` which we will use to store config, it should look like this

```js
window.config = {
	/** @type string */
	user: '**YOUR LAST.FM USERNAME**',
	/** @type string */
	api_key: '**LAST.FM API KEY**',
	/** @type boolean */
	blur_album_art: true,
	/** @type boolean */
	disappear_on_not_playing: true
};
```

where `**YOUR LAST.FM USERNAME**` is the last.fm username of what you'd like to track and `**LAST.FM API KEY**` is the last.fm api key that you would like to use, if you do not have one, you can make one [here](https://www.last.fm/api/account/create).

## Issues?

If you have any issues, feel free to contact me at [info@d3rpp.dev](mailto:info@d3rpp.dev?subject=Issue%20with%20Scrobbler) or on discord at d3rpp#4608