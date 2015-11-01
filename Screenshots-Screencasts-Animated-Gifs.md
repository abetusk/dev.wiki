Screencasts
---

I've found `kazam` to work very well.

```bash
$ sudo apt-get install kazam
$ kazam
```

Screenshots
---

### Gimp

`File->Create->Screenshot`


### ImageMagick

```bash
$ import -window root screenshot.png
```


Animated Gifs
---

### ImageMagick

```bash
$ convert -delay 1 -layers optimize inp*.png anim.gif
```

Quick and dirty way to create animated Gifs from a window
---

```bash
$ winid=`xwininfo | grep -o 'Window id: [^ ]* ' | cut -f3 -d' '` ; echo $winid
```

Click on the window in question and make sure the portion of the
window you want to record is exposed.

```bash
$ for x in {1..10}
do
  import  -window $winid out$x.png
  sleep 0.1
done
```

Once the `out{1..10}.png` files are created, coalesce them into an animated Gif:

```bash
$ convert -delay 1 -layers optimize out*.png anim.gif
```

###### 2015-11-01

