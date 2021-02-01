**NOTE: already outdated, to be updated**

You can create a component with that:
```zig
pub fn update(allocator: *Allocator, component: *Component, gameObject: *GameObject, delta: f32) !void {
  std.debug.warn("Do camera movement and rotation here (using some global Input object)", .{});
}

const CameraController = ComponentType(.CameraController, struct {}, .{
  .updateFn = update
});

const allocator = ...
const camera = ...
camera.gameObject.addComponent(try CameraController.new(allocator));
```

Here we first create a `update` function: it's the update function which is called a few times per second (depending on the `updateTarget` field of the `Application` struct)

Then we create a component type, which is a `CameraController`, we set `struct {}` for the Data field as we don't have any data to store, and then we do
```zig
.{
  updateFn = update
}
```
to say that the update function is the `update` we declared earlier.

And then we can just create a new instance of the component for every game object we want to add it, we'll use the `new(*Allocator)` function, so with `CameraController` it'll give `CameraController.new(allocator)`

To create a component with data it's as simple as:
```zig
const CameraControllerData = struct {
  myData: u8
};
const CameraController = ComponentType(.CameraController, CameraControllerData, .{
  .updateFn = update
});

const camera = ...
camera.gameObject.addComponent(try CameraController.newWithData(allocator, .{
  .myData = 123
}));
```
You can see we replaced `CameraController.new` with `CameraController.newWithData` that allows to set our data in the function instead of leaving it undefined.

We also declared the data struct as a separate declaration in order to access it in our update function, which is also now updated to:
```zig
pub fn update(allocator: *Allocator, component: *Component, gameObject: *GameObject, delta: f32) !void {
  const data = component.getData(CameraControllerData);
  std.debug.warn("The variable is {}", .{data.myData});
}
```
Notice we reuse the `CameraControllerData` type for the function, it's because due to the fact that components need to be stored equal in a game object, they can't host a compile time value like a type in the current system, so you have to convert manually the address to a data struct (but hopefully it is easy).