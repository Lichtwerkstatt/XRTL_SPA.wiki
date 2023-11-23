# Experimental Setup
### Experiment File
* Create a new file with the extension `.js` under the path X `components/experiment/YourExperiment`
* First import all component windows from the `assembly` folder
* Paste the following code below 

```javascript
const YourExperiment= (props) => {
  let footer = "Initializing..."
  
  return (
    <div>
       \\ Initialise in this container the component windows as followed
        {props.selected.has('') && (
        <KOMPONENTNAME
          title="" \\ Insert here the title in the header of the component window
          id={} \\ Insert here the unique controlId , which should match the one used within the 3D & 2D layer
          controlId={}
          top={} \\ To position the window
          left={} \\ To position the window
        />
      )}
        
    </div>
  );
};
export default YourExperiment;

```

* Add the blender file into the folder `components/experiment/` 
* Import react components for assemblies from `components/assembly`
* Link React component in `components/UI/experimentalUILayer`