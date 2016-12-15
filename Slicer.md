Implements functions to use the integrated Slicer.

#### Slice
Slice an object with the integrated slicer of The Element. Select model file, slice profile, material and printer.

- modelfile: file id.
- sliceprofile: slice profile id.
- material: material id.
- printer: printer id.

```
Formide.slicer().slice(modelfile, sliceprofile, material, printer, (function(err,response){
        if(err)
        {
            console.log("Error",JSON.stringify(err))
        }
        if(response)
        {
            console.log("Response",JSON.stringify(response))
        }
    });
```