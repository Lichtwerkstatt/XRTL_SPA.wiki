* This article describes how to create a new component window and link it to the corresponding 3D component and hitbox of the 2D model.
* The basis for the successful creation and linking of a component window is that the control element(s) it contains have already been created in the CtrlUnits folder, if not, do this by following the instructions in the following [article](https://github.com/Lichtwerkstatt/XRTL_SPA/wiki/Creation-of-a-new-Control-Element).

***
###  I. Creating a New Component Window File 
1. Create a new file in `/src/components/assembly` and give it a name with the extension `.js`.
2. Copy the following code into the newly created file and adjust the respective imports in lines 1, 3. The name of the class must be adjusted in lines 5 and 30.

```javascript
import COMPONENT from '../UI/CtrlUnits/COMPONENT'; // Change the name of the component
import Window from '../UI/experimentUI/Window';
import BACKGROUND from './media/ComponentOutline.png'; // Only required if the window should have a background image.

const COPONENTCLASS = (props) => { //Change the name of the class
  return (
    <Window
      id={props.id} //OR {props.controlId} -> use props.id if your component has more than one controlId, else props.id
      componentList={[props.controlId]} //OR {[props.controlId, props.controlId2]} -> insert all the controlIds into the list
      header={props.title}
      top={props.top}
      left={props.left}
      height='240px'
      width='250px'
      {/* background={BS_Background} */} // Adjust if necessary
    >
      <COMPONENT // Change the name to match that of the imported class
        component={props.controlId}
      />
//Insert here more components if necessary
   {/*<COMPONENT_2
        component={props.controlId2}
        led={props.LED}
        top='50'
        left='160'
      /> */}
    </Window>
  );
};
export default COPONENTCLASS; // Change the name of the class here as well

```
* If the image is to have a background image in the form of an outline of the component, line 15 must be commented out and replaced with the imported image.
* In line 17, the imported control must be specified and if necessary other parameters must be passed (e.g. top, left, etc.).
* If the window is to contain other controls, these are inserted in line 21 as shown.

***
### II. To link the Newly Created Component Window in the Experiment File
1. Open the experiment file located under the path `/src/components/experiment/EXPERIMENT`.
2. Import the new component at the top of the file as shown below and change the component name accordingly:
`import COMPONENT from "../../assembly/COMPONENT";`
3. Insert the following code block before the `<\div>` at the end of the file and replace the three dots with your parameters/values. It is important that the controlId assigned here matches those within the 3D and 2D model.
``` javascript
{props.selected.has('CONTROLID') && (
<COMPONENT
    title="..." // Text with to be displayed in the window header
    controlId={'CONTROLID'}
    footer={footer}
    top={...} // For the positioning of the window 
    left={...} //For the positioning of the window 
/>
)}
```

***

### III. Adaptation of the controlId within the 3D Model
* The controlIds assigned to the component in the experiment file must match those in the 3D model.
* The 3D model file should usually be located under the following path `client/src/components/experiment/YourExperiment`, whereby `YourExperiment` must be adapted accordingly.
* The 3D model is usually created with Blender, integrated and made interactive, how exactly this is done is explained in this [article](https://github.com/Lichtwerkstatt/XRTL_SPA/wiki/Integration-Virtual-3D-Setup).
* The example below shows a section of the mesh file. You can see code framed by `<group>`. To adjust the controlId, the 5 and 22 lines in the example need to be adjusted. This means that you must first find the correct `<group>` within your mesh file and then simply adjust the `controlId` in `props.toggleSelect("CONTROLID");`.

```javascript
<group
  name="Mirror1"  //Name of group
  onPointerDown={(e) => { // important for the user interaction by clicking on the model of the component
    e.stopPropagation();
    props.toggleSelect("CONTROLID");  // Change here the controlId
  }}
>
  {props.showTags && ( // For the display of the labels and description
    <DescriptiveTag
      position={[-0.53, 0.9, 0.94]} //Position (x,y,z)
      title="Some title"
      description="A short component description "
    />
  )}
  <mesh // Styling settings
    name="SideMirrorMesh"
    castShadow
    receiveShadow
    geometry={nodes.SideMirrorMesh.geometry}
    material={materials.BlackParts}
  >
    {props.selected.has("CONTROLID") ? ( // If component window is open, then the color of the component changes
      <meshStandardMaterial color="#00ff00" transparent opacity={0.7} />
    ) : (
      <meshStandardMaterial color="#222222" opacity={1.0} />
    )}
  </mesh>
 ...
</group>

```

***
### IV. Adaptation of the controlId within the 2D Model
* The controlIds assigned to the component in the experiment file must match those in the 2D model.
* The 2D model file should usually be located under the following path `client/src/components/experiment/2DYourExperiment`, whereby `2DYourExperiment` must be adapted accordingly.
* The 2D model is usually created by using an image or image stream as a background, on which hit boxes are placed. This is explained in more detail [here](https://github.com/Lichtwerkstatt/XRTL_SPA/wiki/Create-and-Integrate-a-2D-VirtualLayer-with-Hitboxes).
* To link the component window to the 2D model, simply change the `controlId` within the `MAP` dictionary as shown below.

```javascript
// Definition of all hitboxes by specifying the controlId, the shape, the coordinates (x_start, y_start, x_end, y_end) and the text to be displayed when hovering over the box.
let MAP = {
  name: "imagemap",
  areas: [
    // Define here all hitboxes in form of the example giving below
    // The controlIds have to match be the one used within the experiment file
    { controlId: "CONTROLID", shape: "rect", coords: [380, 0, 1100, 100], desc: 'DECRIPTION' },
  ]
};
```