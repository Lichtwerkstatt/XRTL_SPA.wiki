* The aim of this page is to add a new component to the experiment. 
* This component is already a part of the mesh file.

***
# Instruction
1. Create a new file in `/src/components/assembly` and give it a name with the extension .js.
2. Copy the following code into the newly created file:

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
      <Component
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
4. Navigate into the experiemnt file, which can be found in `/src/componeents/experiment/EXPERIMENT`
5. Insert there the new component with the help of the following code before `<\div>`:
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
6. Create a new file in the directory `/src/components/UI/CtrlUnits` and give it a name with the extension .js.
7. The following code can be seen as a base for delevoping a new component. Some templates for sliders, buttons etc. are already programmed and can be found the the `/src/components/UI/CtrlUnits` directory.
```
import { createTheme, ThemeProvider} from '@mui/material';
import { useSocketContext } from "../../../services/SocketContext";
import { useEffect } from "react";


const COMPONENTCtrl = (props) => {
 //Define variables here

    const socketCtx = useSocketContext();

    const theme = createTheme({
        palette: {
            mode: 'dark',
            primary: {
                light: '#01bd7d',
                main: '#01bd7d',
                dark: '#01bd7d',
                contrastText: '#01bd7d',
            },
        }
    })
   
    useEffect(() => {
        const status = (payload) => {
            if (payload.controlId === props.component) {
                //Handle of the status of switches, sliders,...
            }
        }

        //For setting the footer of a window
        const footer = (payload) => {
            if (payload.controlId === props.component) {
                props.newStatus(String(payload.status))
            }
        }

        //Sends a command to the server to get the current footer
        const getFooter = (payload) => {
            if (payload.controlId === props.component) {
                setOnlineStatus(payload.online)
                props.newStatus(String(payload.status))
            }
        }

         //Sends a command to the server to get the current status
        socketCtx.socket.emit("command", {
            userId: socketCtx.username,
            controlId: props.component,
            getStatus: true
        })

        socketCtx.socket.emit('getFooter', props.component)

        socketCtx.socket.on("status", status);

        socketCtx.socket.on('footer', footer)

        socketCtx.socket.on('getFooter', getFooter);

        //Reduce the server trafic
        return () => {
            socketCtx.socket.removeAllListeners('status', status)
            socketCtx.socket.removeAllListeners('footer', footer)
            socketCtx.socket.removeAllListeners('getFooter', getFooter)
        }
        //Comment needed to prevent a warning
        // eslint-disable-next-line react-hooks/exhaustive-deps
    }, [socketCtx.socket]);

    if (setting) {
        return (
            <ThemeProvider theme={theme}>
                {/* Write here your html code for designing the window of a component */}
            </ThemeProvider>
        )
    }
}
export default COMPONENTCtrl;
```
8. After adjusting the window to your requirements/needs, it should appear when you click on the component. 
  If not check if the controlId is consistent. 
