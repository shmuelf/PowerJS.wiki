Welcome to the PowerJS wiki!
examples of use power.js along:

`$(obj).watch('prop1', function(e, propName, oldVal, newVal) { 
    alert('property'+propName+' has changed from ' + oldVal + ' to ' + newVal); 
});`

`waitObjectProp(obj, 'prop1', function(e, val) { alert(val); });`