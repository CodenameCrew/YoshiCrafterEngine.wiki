Here, we'll go in the coding part of the mod.

The song_conf file is used to specify which scripts will be used whenever a song is selected from your mod.
You can specify scripts (modcharts), cutscenes and end cutscenes. However, the last two ones are only started when `PlayState_.isStoryMode` is equal to true.

### How does `song_conf.hx` and/or `song_conf.json` works?

# JSON Song Configuration (`json`)

![image](https://user-images.githubusercontent.com/81191621/154587799-0130c874-204f-48c9-8636-d3ba1e6924c9.png)
<details>
  <summary>Original Code</summary>

```json
{
	"songs": [
		{
			"name": "Your song",
			"end_cutscene": "cutscenes/your-end-cutscene",
			"cutscene": "cutscenes/your-cutscene",
			"difficulties": null,
			"scripts": [
				"modcharts/script1"
			]
		}
	]
}
```
  
</details>

1. Name of the song (WARNING: The song's file name, not the display name)
2. Song End Cutscene. The script at the specified path will execute at the end of the song in Story Mode. Call `end()` to end the cutscene and switch to the next song.
3. Song Cutscene. The script at the specified path will execute before the song starts, as a cutscene. Call `startCountdown()` at the end to end the cutscene.
4. Array of song difficulties. If not equal to null, will be the same as the parent "songs" array except the song names are replaced by the difficulty name.
5. Array of scripts (modcharts) that'll be run during the song. For example, if "modcharts/script1" is specified, the game will look for a `Mod Folder/modcharts/script1.hx` or `Mod Folder/modcharts/script1.lua` file. You can also specify file extensions, but it ain't necessary.

# Hscript song configuration (`hx`)

This one is simpler to understand for hx programmers, in case you find the JSON system boring.

Available variables:
- `song:String`: The song name **in lowercase**.
- `difficulty:String`: The difficulty name.
- `scripts:Array<String> = []`: The array of returned scripts paths
- `cutscene:String`: Cutscene script path
- `end_cutscene:String`: Ending cutscene path

Example Script:
```haxe
switch(song) {
     case "bopeebo":
          scripts = ["stages/default_stage"];
          cutscene = "cutscenes/bopeebo_cutscene";
          end_cutscene = "cutscenes/bopeebo_end_cutscene";
}
```