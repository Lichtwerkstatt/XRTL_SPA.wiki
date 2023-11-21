* Within the XRTL project, a control element corresponds to the content of a component window that is imported into the corresponding window in the assembly folder 
* A control element can consist of several elements in the form of templates from the Template folder. 
* Within the CtrlUnits classes, the positioning, styling and fusion of the templates, if several are required for the control of the component, is defined.
* If anything is unclear, here is also a link to an [excample](https://github.com/Lichtwerkstatt/XRTL_SPA/blob/MichelsonSimple/client/src/components/UI/CtrlUnits/LaserCtrl.js).

## Structure of a Control Element
* The following code must be inserted into the newly created file with the extension .js in the CtrlUnits folder
* More information about [useState](https://react.dev/reference/react/useState)
* More information about [useEffect](https://react.dev/reference/react/useEffect)
* More information about [prop-types]( https://github.com/facebook/prop-types) 

```
import { useSocketContext } from "../../../services/SocketContext";
import { ThemeProvider } from '@mui/material/styles';
import { useState, useEffect } from "react";
import { theme } from '../templates/Theme.js';
import propTypes from "prop-types";
//Import all required templates from the template folder here

/**
 * NEWCOMPONENT component
 * 
 * @description // Write a short decription about the control element
 * 
 * @param {string} component - controlId 
 * // Define all transferred props and a short description of what the transferred variable is needed for.
 * 
 * @returns {React.ReactElement} // In short, what does the React component give back
 */
const NEWCOMPONENT = (props) => {
  // Definition of all variables in the following From 
  const [state, setState] = useState(initialState);

  // Necessary for sending server commands
  const socketCtx = useSocketContext();

  // To synchronize this component with an external system
  useEffect(() => {
    // Sets the status of the variable
    const status = (payload) => {
      if (payload.controlId === props.component) {
        // Important for activating the control elements in the component windows, as receiving the status indicates that the component is connected to the server and can be operated.
        setOnlineStatus(true)

        // Insert your defined variables here and assign them the corresponding value from the payload (coming from server) 
        // For excample like: 
        // setState(payload.newValue)
      }
    }

    // Sends a server command requesting the status
    socketCtx.socket.emit("command", {
      userId: socketCtx.username,
      controlId: props.component,
      getStatus: true
    })

    // Sends a server command requesting the footer of the component (received footer content is set within Window.js)
    socketCtx.socket.emit('getFooter', props.component)

    // When new status is received, the status function (see line 28) is called
    socketCtx.socket.on("status", status);

    // Within this clean up function, all event listeners must be closed, i.e. all those that start socketCtx.socket.on
    return () => {
      socketCtx.socket.removeAllListeners('status', status)
    }
    //Comment needed to prevent a warning
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, [socketCtx.socket])

  // Returns what should be displayed at the end within the component window
  return (
    // Themeprovider is important for adapting the individual templates to the predefined style 
    <ThemeProvider theme={theme} >
      // Inserting the imported control element(s) and transferring the required parameters
    </ThemeProvider>
  )
}

// PropTypes is used to check the data types of the with props transmitted data. 
// In the event of an error message, these appear within the browser console.
NEWCOMPONENT.propTypes = {
  component: propTypes.string.isRequired,
  // Definition of all props variables and assignment of the associated data type that the variable should have when it is transferred to this Recat component
}

export default NEWCOMPONENT

```

***


## Customisation of the Control Element 
* In the following, all the lines where changes have to be made in the code are listed once again, as well as a short explanation of them.
> * 
