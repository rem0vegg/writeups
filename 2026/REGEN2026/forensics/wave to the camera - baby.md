# wave to the camera | baby

*say cheeeeese*

**Flag format:** `{part1_part2}`
**Attachment:** `challenge.mp3`
**Author:** gigachen

**Solution:**

I opened `challenge.mp3` in Audacity to check the spectrogram, but Audacity showed an error and suggested using ffmpeg:

![](../assets/regen_c0f008ee4a.png)

Then I checked the spectrum with ffmpeg:

```
ffplay -f lavfi "amovie=challenge.mp3,showspectrumpic=s=1280x720"
```

![](../assets/regen_1da9d149fd.png)

There seems to be a flag format here. So I made a bigger spectrum and zoomed in with:

```
ffplay -f lavfi "amovie=challenge.mp3,showspectrumpic=s=8192x2048, crop=2000:1500:1500:200"
```

![](../assets/regen_b3fff1e9ea.png)

It is much clearer now. The first part of the flag is `PETIR{dont_forget_to}`.

Next I ran `binwalk` on `challenge.mp3`:

![](../assets/regen_3d46a84f0e.png)

It found a zip file, so I extracted it with `binwalk`:

![](../assets/regen_c1bf0e11f1.png)

After extracting, there is a `pt2.jpg`. I checked its metadata and found the second part of the flag: `take_more_photos_zx9w2m41pq}`.

**Flag:** `PETIR{dont_forget_to_take_more_photos_zx9w2m41pq}`
