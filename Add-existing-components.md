To add existing components to the app, use the following file `/client/src/components/experiment/'EXPERIMENTNAME'`

## Adding already used components to the experiment
1. Insert the name of the component at the end for the `componentList`
2. Copy the the code of the desired already used component from `{props.selected` to `/>)}`
3. Insert the code at the desired position (preferably at the bottom, i.e. before `</div>`)
4. Edit the properties of the component:
> * Chnage the `title` (appears at the top of the component window)
> * Adjust the element of the `componentList` to change the id
> * `top` and `left` properties can be set indidually (is important for the placement of the window within the app)
> * `roatation` properties should be set to 0
5. That's it for this file!