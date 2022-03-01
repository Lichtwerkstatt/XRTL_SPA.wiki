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