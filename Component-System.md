You can create a component with that:
```zig
pub fn update(allocator: *Allocator, component: *Component, gameObject: *GameObject, delta: f32) !void {
  std.debug.warn("Do camera movement and rotation here (using some global Input object)", .{});
}

const CameraController = ComponentType(.CameraController, struct {}, .{
  .updateFn = update
});

const camera = ...
camera.gameObject.addComponent(CameraController.new())
```

Here we first create a `update` function: it's the update function which is called a few times per second (depending on the `updateTarget` field of the `Application` struct)

Then we create a component type, which is a `CameraController`, we set `struct {}` for the Data field as we don't have any data to sotre, and then we do
```zig
.{
  updateFn = update
}
```
to say that the update function is the `update` we declared earlier.

And then we can just create a new instance of the component for every game object we want to add it, we'll use the `new()` function, so with `CameraController` it'll give `CameraController.new()`

To create a component with data it's as simple as:
```zig
const CameraControllerData = struct {
  myData: u8
};
const CameraController = ComponentType(.CameraController, CameraControllerData, .{
  .updateFn = update
});
```
We declared the data struct as a separate declaraction in order to access it in our update function, which is also now updated to:
```zig
pub fn update(allocator: *Allocator, component: *Component, gameObject: *GameObject, delta: f32) !void {
  const data = @intToPtr(*CameraControllerData, component.data)
  std.debug.warn("Our variable is {}", .{data.myData});
}
```
Notice the use of `@intToPtr()`, it's because due to the fact that components need to be stored equal in a game object, they can't host a comptime value like a type (well they could, but that'd make the system more complex), so you have to convert manually the address to a data struct (but hopefully as you saw, it's easy).