## Prepare 3D-Model
- build 3D Model of your experiment
- Group selectable Meshs each into one Object
- Cleanup Materials 
- Apply Rotation and Scale Transforms
- Export as *.glb
- use npm component [gltfjsx](https://github.com/pmndrs/gltfjsx) to build React JSX component based on GLB File  
`npx gltfjsx model.glb -k -s`

## Integration into SPA
- copy model.js file into `src/components/experiment/MyNewExperiment`
- copy model.glb file into `public/model`
- add `/model/`in front of path in GLTF loader of model.js file
- add model.js file as component import in `components/UI/experimentUI/VirtualLayer`
- add react component into JSX of 'VirtualLayer'
- continue with integration of experimental UI layer 

## Make Virtual Experiment interactive
- add pointerDown method into `<group>` of object  
```javascript
<group
 onPointerDown={(e) => {
   e.stopPropagation();
   props.toggleSelect("My_Element_1");
 }}
>
```
- open `<mesh>` tag and integrate highlight-material if the element is selected  
```javascript
{props.selected.has("My_Element_1") ? (
  <meshStandardMaterial color="#00ff00" transparent opacity={0.7} />
  ) : (
  <meshStandardMaterial color="#222222" opacity={1.0} />
  )}
```
- add a descriptive tag into object `<group>`
```javascript
<group>
{props.showTags && 
 <DescriptiveTag
   position={[0, 1, 0]}
   title="My Element"
   description="Description of My Element"
 />
}
...
</group>
```

