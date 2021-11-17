If a website doesn't offer a download button, you can still (usually) download the animation, even if the animation doesn't appear to be loading in the browser. That's because the swf file is still sent to the browser to be loaded.

So in order to download an animation:

1. Go to a page where it's attempting to load a flash animation.

2. Open the developer console, either by right clicking anywhere on the page and selecting inspect or by pressing F12.

3. Go to the network tab and in the filter input field, enter: .swf

4. Reload the page and let it load for a bit.

5. If you look a bit further down at the panel, you should see a file that appeared, that ends with .swf, double click it to download the file.

---

One thing to keep in mind is that not all animations can be played as is, as some of them rely on other swf files that are loaded at a later point. In that case, it's best to look for a site where you can download a zip of the animation.

Animations like that are referred to as standalone animations in flash-toy-sync. You can read more about standalone animations [here](https://github.com/notSafeForDev/flash-toy-sync-v3/wiki/Standalone-Animations).
