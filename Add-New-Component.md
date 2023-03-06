* If you want to add a new component to your experiment that should contain an already existing unit or units, then follow the description below.

* If you want to add a completely new component to your experiment, follow the description below this link.


***
## Description 
1. Create a new file in `/src/components/assembly` and give it a name with the extension .js.
2. Copy the following code into the newly created file.

```
import { useSocketContext } from '../../services/SocketContext';
import { usePopUpContext } from '../../services/PopUpContext';
import { useAppContext } from '../../services/AppContext';
import COMPNENT from '../UI/CtrlUnits/COMPONENT';
import Window from '../UI/experimentUI/Window';
import { useState } from 'react';

const COMPONENTCLASS = (props) => {
  const [lastChange, setLastChange] = useState(['', '', '']);
  const [alertType, setAlertType] = useState('info');
  const [footer, setFooter] = useState(props.footer);
  var [alert, setAlert] = useState(false);

  const appCtx = useAppContext();
  const socketCtx = useSocketContext();
  const popupCtx = usePopUpContext();

  const handleCloseWindow = () => {
    appCtx.toggleSelectedComp(props.id)
  }

  const handleChangeFooter = (newFooter) => {
    var time = new Date();
    setLastChange([time.getHours(), time.getMinutes(), time.getSeconds(), time.getDay(), time.getMonth()])
    setFooter(newFooter);
  };

  const handleReset = () => {
    socketCtx.socket.emit('command', {
      userId: socketCtx.username,
      controlId: props.controlId,
      reset: true
    })
  }

  const handleInfo = () => {
    var timeNow = new Date();
    let difH, difMin, difSec = 0;
    alert = '';

    timeNow = [timeNow.getHours(), timeNow.getMinutes(), timeNow.getSeconds(), timeNow.getDay(), timeNow.getMonth()]
    if (lastChange[0] === '') {
      alert = 'No last change detected!'
    } else if (timeNow[0] > lastChange[0]) {
      difH = timeNow[0] - lastChange[0];
      alert = 'Last change is more than ' + difH + ' h ago!'
    } else if (timeNow[0] === lastChange[0] && timeNow[1] === lastChange[1] && timeNow[2] > lastChange[2]) {
      difSec = timeNow[2] - lastChange[2]
      alert = 'Last change is ' + difSec + ' s ago!'
    } else if (timeNow[0] === lastChange[0] && timeNow[1] > lastChange[1]) {
      difMin = timeNow[1] - lastChange[1]
      alert = 'Last change is more than ' + difMin + ' min ago!'
    } else if (timeNow[3] > lastChange[3] || timeNow[4] > lastChange[4]) {
      alert = 'Last change is more than 24 h ago!'
    } else {
      alert = 'No last change detected!'
    }

    setAlert(alert);
    setAlertType('info');
    popupCtx.toggleShowPopUp(alert, alertType);
  }

  return (
    <Window
      header={props.title}
      top={props.top}
      left={props.left}
      width='1000px'
      height='430px'
      onClose={handleCloseWindow}
      onReset={handleReset}
      onInfo={handleInfo}
      footer={footer}
      newStatus={handleChangeFooter}
    >
      <**Component**
        component={props.controlId}
        led={props.LED}
        footer={footer}
        newStatus={handleChangeFooter}
      />

    </Window>
  );
};
export default COMPONENTCLASS;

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

6. Then go into the experiment file in the directory `/src/componeents/experiment/EXPERIMENT`.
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
> You want to change a window of a component, then you have to change inside the `<group>` of a component the string behind ` props.toggleSelect();`
* If you only want to change the window of a component, the string behind the `props.toggleSelect()` commands must be updated within `<group>` of a component.
* If you want to add a brand new component then follow the instructions here.