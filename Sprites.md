# Sprites
## Content Manager
We will upload assets through the Content Manager.

![test](https://github.com/xR1q/gameflow-2d/assets/102534177/fad3bcf5-0f06-4136-8b50-47b052ab0eb1)

Click the "Add" button and select the images for the folder you want to upload. Then, go to the build folder and create a new "Content" folder there, copy the path. Click the "Pack All" button and select the copied path.
## Rendering
To render an image, we need to load it into a texture. Then we prepare our canvas and draw:
```cs
private Texture2D texture;

protected override void LoadContent()
{
    texture = Resources.LoadImage("Content\\sprite");
}

protected override void Render(GameTime gameTime)
{
    GL.ClearColor(Color4.CornflowerBlue);
    GL.Clear(ClearBufferMask.ColorBufferBit);

    painter.Ready();
    painter.Draw(texture, new(), Color4.White);
}
```
![test](https://github.com/xR1q/gameflow-2d/assets/102534177/71cc7d21-7d27-4f48-8229-eb6804e598b5)