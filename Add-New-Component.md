* If you want to add a new component to your experiment that should contain an already existing unit or units, then follow the description below.

* If you want to add a completely new component to your experiment, follow the description below this link.


***
## Instruction
1. Create a new file in `/src/components/assembly` and give it a name with the extension .js.
2. Copy the following code into the newly created file.

```
import COMPONENTfrom '../UI/CtrlUnits/COMPONENTZ';
import Window from '../UI/experimentUI/Window';

const COPONENTCLASS = (props) => {
  return (
    <Window
      id={props.id} //OR {props.controlId} -> use props.id if your component has more than one controlId, else props.id
      componentList={[props.controlId]} //OR {[props.controlId, props.controlId2]} -> insert all the controlIds into the lsit
      header={props.title}
      top={props.top}
      left={props.left}
      height='240px'
      width='250px'
      background={KM100_Background}

    >
      <RotaryCtrl
        rotation={props.rotationTop}
        component={props.controlIdTop}
        led={props.LED}
        top='20'
        left='160'
      />
      <RotaryCtrl
        rotation={props.rotationBottom}
        component={props.controlIdBottom}
        led={props.LED}
        top='50'
        left='160'
      />
    </Window>
  );
};
export default COPONENTCLASS;

```

3. Change **COMPONENTCLASS** to the function name you want (don't forget to change the name of the export function in the last line).
4. Import the control unit(s) from `/src/components/UI/CtrlUnits` as follows: 
`import COMPONENT from '../UI/CtrlUnits/COMPONENT';`
5. Then, in the return statement, change the component or add a new one. 
```
<Component     //change the name into the imported component name
   component={props.controlId}
   led={props.LED}
   footer={footer}
   newStatus={handleChangeFooter}
/>
//add here further components 
//components must come before </Window>
```

6. Then go into the experiment file in the directory `/src/components/experiment/EXPERIMENT`.
7. Import the new component into the file as follows:
`import COMPONENT from "../../assembly/COMPONENT";`
8. Insert the following codeblock before `<\div>` and exchange the three dots with your settings 
``` 
{props.selected.has('...') && (
<COMPONENT
    title="..."
    controlId={'...'}
    LED={'..'}
    footer={footer}
    top={...}
    left={...}
/>
)}
```
9. Last but not least, you need to go into the mesh file that is in the same folder as the experiment.
* If you only want to change the window of a component, the string behind the `props.toggleSelect()` commands must be updated within `<group>` of a component.
* If you want to add a brand new component then follow the instructions here.