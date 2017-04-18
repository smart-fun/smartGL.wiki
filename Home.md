# Welcome to the smartGL wiki! #

Here are some advanced uses of smartGL library.

* [Animated Sprite Textures](https://github.com/smart-fun/smartGL/wiki/Animated-Sprite-Textures)
* [Texts as Textures](https://github.com/smart-fun/smartGL/wiki/Texts-as-Textures)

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

## Collisions with Sprites ##

It can be useful to detect if 2 sprites collide, for example if a missile touches a space ship.

Collisions are computed using simplified shapes: **CollisionCircle** or **CollisionRectangle**. Note that for the moment **rectangles cannot be rotated** so don't use them with sprites that rotate.

You can define collision zone with **custom types**. For examples zones that kills (nose of the missile), and zones that are fragile (middle of the spaceship).

Note that **collisions are static**, which means they don't take the speed into account. If your missile is on the left of the spaceship in one frame, and on the right the frame just after, no collision will be detected.



```java

// somewhere
public static final int KILL_TYPE = 1;
public static final int FRAGILE_TYPE = 2;

public class SpaceShip extends Sprite {

    public SpaceShip(int width, int height) {
        super(width, height);

        // x%, y%, radius%
        CollisionCircle collision = new CollisionCircle(this, 0.5f, 0.5f, 0.5f);
        addCollision(FRAGILE_TYPE, collision);
    }
}

public class Missile extends Sprite {

    private CollisionCircle mCollision;

    public Missile(int width, int height) {
        super(width, height);

        // x%, y%, radius%
        mCollision = new CollisionCircle(this, 0.75f, 0.5f, 0.25f);
        addCollision(KILL_TYPE, mCollision);
    }
    
    @Override
    public void tick(OpenGLRenderer renderer) {
        super.tick(renderer);
        
        ArrayList<Collision> shipCollisions = mSpaceShip.getCollisions(FRAGILE_TYPE);
        for(Collision collision : shipCollisions) {
            if (collision.collide(mCollision)) {
                mSpaceShip.killed();
                break;
            }
        }
    }
    
}
```

It is possible to **see the collisions** in a debug mode. Just call setDebugMode() on the smartGLRenderer.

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