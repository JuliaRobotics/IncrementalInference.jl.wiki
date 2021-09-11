

```julia
using Cairo
using Gadfly
using Images

pl = gadfly.plot(y=rand(10), Geom.path)

io = IOBuffer()
# https://github.com/GiovineItalia/Gadfly.jl/blob/423f170cc5fa4966f1dfc31640464e02c2e4e588/src/Gadfly.jl#L961-L962
draw(PNG(io), pl) 
# https://juliaimages.org/stable/function_reference/#FileIO.save
im = load(Stream{format"PNG"}(io))

# see the result
using ImageView
imshow(im)
```


------

Separately, https://juliaio.github.io/VideoIO.jl/stable/writing/