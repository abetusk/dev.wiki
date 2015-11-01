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

Using ImageMagick is sometimes slow.  Using `kazam` (and only capturing a window) will create an `mp4` file that can be exploded:

```bash
$ ffmpeg -i inp.mp4 pic%03d.jpg
$ for x in `ls pic*.jpg`
do
  mogrify -crop 1000x700+0+70 $x
done
$ convert -layers optimize pic*.jpg out.gif
```

Where `mogrify` alters the image file in place and `-crop` crops the top pixels (to get rid of the tabs and URL if it's a web browser, say).

###### 2015-11-01

