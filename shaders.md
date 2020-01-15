The method should run externally compiled shader/program on an AcceleratedImage. Before it should ensure that image has been uploaded. 

```go
shader := opengl.CompileShader("color=vec4(1.,1.,1.,1.)")
selection := opengl.NewImage(16,16).WholeImageSelection()
selection.ModifyAll(shader)
```

```go
shader := opengl.CompileShaderWithParams("color=vec4(red,green,blue,alpha)",
                                               {"red": opengl.Float,
                                               "green": opengl.Float,
                                               "blue": opengl.Float,
                                                "alpha": opengl.Float})
selection := opengl.NewImage(16, 16).WholeImageSelection()
selection.ModifyAll(shader, 1, 1, 1, 1)
```

The Compile method signature should be simple because there will be external packages using it for compiling shaders (package providing functions like Blend, Clear etc.) and we don't want to make them directly dependent on `opengl` package and just on an abstraction defined in those packages (there is a chance that for Vulkan these shader will work too).

The first step will be the change the `image` package:
- [ ] create a new abstraction `AcceleratedSelection`. Move `Download` and `Upload` methods from `AcceleratedImage` to `AcceleratedSelection`. `Upload` and `Download` should have a new (second) parameter called `stride` of type int. We want a new abstraction because this way it will be easy to optimise how much data is sent to the video card before executing a shader. Also We want to execute program on texture fragments.
- [ ] add method `AcceleratedImage.Selection(x,y,w,h int) AcceleratedSelection` which will return a selection
- [ ] implement `Selection.ModifyAll(shader func(params ...{}interface), params ...{}interface)`. This function should first add AcceleratedSelection of receiver to the parameters list and then convert all parameters by replacing Selection with AcceleratedSelection. It should then upload all the AcceleratedSelections being parameters (if necessary), execute the shader and then set some data telling that image has been modified by GPU
- [ ] when image has been modified by GPU the next time pixel is set or get by CPU it should be downloaded from video card first

The second step is to change the `opengl` package:
- [ ] create a new struct implementing AcceleratedSelection. Use `UNPACK_ROW_LENGTH` for setting stride.
- [ ] add shader compiler supporting named parameters
- [ ] shader compiler should return a function which can be executed by `image.Selection`. Some pseudo code:
```
func Run(params []{}interface) error {
  for _, param := range params {
    if param is AcceleratedSelection {
      textureId, ok := textureIds[param.AcceleratedImage]
      if !ok {
        return errors.New("AcceleratedImage has not been created by this OpenGL instance") 
      }
      bindTexture(textureId)
      set uniforms x, y, w, h
    }
    if param is int {
      set uniform param
    }
  }
  runProgram()
  swapTexture()
}
```
Another part is optimise image.Selection how much data is uploaded/downloaded after in-RAM modification or after video card modification. But this topic is huge and should be a part of different task.