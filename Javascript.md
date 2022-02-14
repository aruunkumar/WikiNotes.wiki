**Destructuring** -
  * Its used to simplify references to object & array variables. Instead of using book.publisher.name we can use as below;
```javascript
  const book = {
    name: 'React book',
    author: 'Andrew Mead',
    publisher: {
      name: 'Oriley'
    }
  }   
  const {name: publisherName = 'self published'} = book.publisher; // Colon syntax is to rename the destructured object. In this case name is renamed to publisherName.
  console.log(publisherName);
```
  * Defaults can be setup as shown above.
  * Array restructuring is similar . example below...
    `const [item1, item2, ,item4] = arrayName`
  * While passing objects to a function we can use destructuring like this;
    i.e. If a function is passed an object but it needs only a specific field of an obj, instead of receiving the whole obj and then picking the specific field we can use destructuring to take in only what we need and also set default values or rename the field as needed by the function.
```javascript
  incrementCount(obj); // calling the function.

//Func definition:
  const incrementCount = ({ incrementBy = 1 }) => { //use this way instead of assigning it to an object and then referncing it
    //....
  }
```
   We can also set defaults right here. i.e. setting it to 1.
