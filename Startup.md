# Get Started
## Main.cs
```cs
public class Main : Game
{
    private readonly Painter painter;

    public Main()
    {
        painter = new();
    }
    protected override void Render(GameTime gameTime)
    {
        GL.ClearColor(Color4.CornflowerBlue);
        GL.Clear(ClearBufferMask.ColorBufferBit);
    }
}
```
So, we declare a variable of the Painter class. Basically, this class will be responsible for all the graphic content in our window. Then, in the `Render` method, we redraw our window every frame. Let's draw a rectangle in our window:
```cs
painter.ReadyPrimitive();
painter.DrawRectangle(new(100, 100), new(200, 100), Color4.Blue);
```

![test](https://github.com/xR1q/gameflow-2d/assets/102534177/ae5a8b16-d91a-42aa-b132-0541b88b0e9b)

Thus, we prepare our canvas for drawing. Then we draw a primitive. The method takes the values of position, size, color, offset and angle.