Making Custom Weeks is different in Remastered+, Instead of the boring old weeks its the Gorefield inspired week system, which means that story and freeplay are combined into 1 state, how cool is that?

# How to change the Week Metadata?

Now theres a Entirely Reworked Week Editor which has all the things you need there, now if you want to do it manually heres what it should look like

```
{
   "filename": "your-week-here",
   "title": "Your Week Title Here",
   "difficulties": "",
   "storySongs": "song-1",
   "unlocked": true,
   "freeplayUnlocked": true,
   "playableCharacter": "bf",
   "songs": [
      {
         "id": "song-1",
         "name": "Song 1",
         "icon": "bf",
         "unlocked": true,
         "hidden": false,
         "freeplayOnly": false
      }
   ]
}
```