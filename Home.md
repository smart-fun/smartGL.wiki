# Welcome to the smartGL wiki! #

Here are some advanced uses of smartGL library.

## Animated Sprite Textures ##

It is possible to create animated textures for sprites, like gif. The idea is to create a big texture including all images of the animation, and then create frames with some parts of that texture.

Let's animate a medusa! We will create a png with 3 images, and create 4 frames with several durations (the middle position is played twice).

- frame 1: left picture for 1.25 seconds
- frame 2: middle picture for 0.25 seconds
- frame 3: right picture for 0.50 seconds
- frame 4: middle picture for 0.10 seconds
(then it will cycle).

![](https://github.com/smart-fun/smartGL/raw/master/extras/medusa_ani.png?raw=true)


Your sprite must inherit from AnimatedSprite. You will be then able to call addFrame on it.

addFrame(float duration, float uStart, float vStart, float uStop, float vStop)


```java
public class Medusa extends AnimatedSprite {

    public Medusa(int width, int height) {
        super(width, height);

        addFrame(1.25f, 0/3f,0, 1/3f, 1);
        addFrame(0.25f, 1/3f,0, 2/3f, 1);
        addFrame(0.50f, 2/3f,0, 3/3f, 1);
        addFrame(0.10f, 1/3f,0, 2/3f, 1);
    }
```

Note: if you don't want to set a duration for a frame, just put 0 for durartion, and manually call setFrame(int frameNumber) when you want to display a given frame.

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