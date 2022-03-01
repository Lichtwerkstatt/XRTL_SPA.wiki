## Prepare 3D-Model
- build 3d Model of your experiment
- Group selectable Meshs each into one Object
- Cleanup Materials 
- Apply Rotation and Scale Transforms
- Export as *.GLB
- use npm component [gltfjsx](https://github.com/pmndrs/gltfjsx) to build React JSX component based on GLB File  
`npx gltfjsx model.glb -k`

## Integration into SPA
- copy js file into `src/components/experiment/YourNewExperiment`
- copy glb file into `public/model`
- add `/model/`in front of path in GLTF loader of js file (two times)
- add js file as component import in `components/UI/VirtualLayer`
- add react component into JSX of 'VirtualLayer'
- continue with integration of experimental UI layer 

## Make Virtual Experiment interactive
- add pointerDown method into `<group>` of object  
```javascript
onPointerDown={(e) => {
  e.stopPropagation();
  props.toggleSelect("KM100_1");
}}
```
- open `<mesh>` tag and integrate highlight-material if element is selected  
```javascript
{props.selected.has("KM100_1") ? (
  <meshStandardMaterial color="#00ff00" transparent opacity={0.7} />
  ) : (
  <meshBasicMaterial color="#222222" opacity={1.0} />
  )}
```
- add descriptive tag into object `<group>`
```javascript
{props.showTags && <DescriptiveTag position={[0, 1, 0]} title="Reference Mirror" description="KM100 Double Rotary Control" />}
```

