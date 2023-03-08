* The aim of this page is to add a new component to the experiment. 
* This component is already a part of the mesh file.

***
# Instruction
1. Create a new file in `/src/components/assembly` and give it a name with the extension .js.
2. Copy the following code into the newly created file:

```
import COMPONENTfrom '../UI/CtrlUnits/COMPONENTZ';
import Window from '../UI/experimentUI/Window';

const COPONENTCLASS = (props) => {
  return (
    <Window
      id={props.id} //OR {props.controlId} -> use props.id if your component has more than one controlId, else props.id
      componentList={[props.controlId]} //OR {[props.controlId, props.controlId2]} -> insert all the controlIds into the list
      header={props.title}
      top={props.top}
      left={props.left}
      height='240px'
      width='250px'
    >
      <COMPONENT
        component={props.controlId}
        led={props.LED}
        top='20'
        left='160'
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

6. Navigate into the experiment file, which can be found in `/src/componeents/experiment/EXPERIMENT`
7. Insert there the new component with the help of the following code:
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
8. Create a new file in the directory `/src/components/UI/CtrlUnits` and give it a name with the extension .js.
9. The following code can be seen as a base for developing a new component. Some templates for example for sliders, buttons etc. are already programmed and can be found the the `/src/components/UI/CtrlUnits` directory.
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
10. After adjusting the window to your requirements/needs, it should appear when you click on the component. 
  If not check if the controlId is consistent. 
