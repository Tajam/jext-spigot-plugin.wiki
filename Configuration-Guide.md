# General Configuration

Jext plugin offers the ability to auto kick any players who decline server resource pack upon joining the server and specify kick messages.

```yaml
# Kick players who decline server resource pack
force-resource-pack: true

# Kick message for rejecting server resource pack
resource-pack-decline-kick-message: "Please enable resource pack for the music!"
```

Furthermore, it also provides the ability to decide whether to kick players who failed to download resource pack due to certain errors and specify kick messages.

```yaml
# Ignore if player somehow failed downloading the resource pack
ignore-failed-download: false

# Kick message for player who failed downloading the resource pack
failed-download-kick-message: "Resource pack download failed, please re-join to try again."
```

Due to the limitation, server owners can decide whether to allow the same music overlapping each other or not.

```yaml
# Allow/Disallow overlapping music (two jukebox playing same music together)
allow-music-overlapping: false
```

# Adding Custom Disc

Following is an example of the configuration for a custom disc. You may use it as a template

```yaml
disc:
  "Music Title 1": 
    namespace: "namespace.of.the.music_1"
    author: "Author Name 1"
    model-data: 0
    lore:
      - "Some lore for this disc"
  "Music Title 2":
    namespace: "namespace.of.the.music_2"
    author: "Author Name 2"
    model-data: 1
    lore:
      - "Some lore for this disc"
      - "More lore for this disc"
```

## Namespace

The namespace for the disc is the same as the one you added in the resource pack `sounds.json`. You may read [this page](https://minecraft.gamepedia.com/Resource_pack#Sounds) for more information. This is very important as the namespace must match the one in `sounds.json` or the plugin will not work correctly. Here is an example of `sounds.json`:

```yaml
"noma.brainpower": {
  "sounds": [
    {
      "name": "records/brainpower",
      "stream": true
    }
  ]
}
```

In the example, `noma.brainpower` is the namespace for the custom song we added into the resource pack. Therefore, to add a music disc for this particular song, your configuration will look something like this:

```yaml
disc:
  "Brain Power": 
    namespace: "noma.brainpower"
    author: "NOMA"
    model-data: 1
    lore:
      - "Electronic Dance Music"
      - "NOMA's 1st album"
```

## Custom Model Data

The `model-data` field in the disc configuration is for setting the custom model data value for the disc. This will allow the custom disc to have different textures rather than the boring green colour Cat music disc.

Currently, there is no guide on here to teach you how to add custom textures for the disc but soon it will be covered later. You can always search for it on Google, there is plenty of information on it.