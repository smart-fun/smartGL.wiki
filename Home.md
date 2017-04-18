# Welcome to the smartGL wiki! #

Here are some advanced uses of smartGL library.

* [Animated Sprite Textures](https://github.com/smart-fun/smartGL/wiki/Animated-Sprite-Textures)
* [Collisions with Sprites](https://github.com/smart-fun/smartGL/wiki/Collisions-with-Sprites)
* [Texts as Textures](https://github.com/smart-fun/smartGL/wiki/Texts-as-Textures)

## Take a Screenshot ##

It is possible to take a "screenshot" (Bitmap) of the smartGLView. Just call takeScreenshot on the smartGLRenderer and get the result in a callback.

```java
SmartGLRenderer renderer = smartGLView.getSmartGLRenderer();
renderer.takeScreenshot(new OpenGLRenderer.OnTakeScreenshot() {
    @Override
    public void screenshotTaken(Bitmap bitmap) {
        // use the bitmap here, for example to put it in a ImageView
        ImageView screenshotView = (ImageView) findViewById(R.id.screenshotView);
        screenshotView.setImageBitmap(bitmap);
    }
});
```

## Transparent Background ##

Some people asked me how to have a transparent background for the SmartGLView. OpenGL on Android allows to do that with a kind of workaround: you have to put the surface on top of the window. The counterpart is that there is no way to display a standard Android layout on top of the surface (like to do a Hud in a game).

```java
smartGLView.setZOrderOnTop(true);
smartGLView.getSmartGLRenderer().setClearColor(0,0,0,0);
```