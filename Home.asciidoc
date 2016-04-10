# mp-mansory.js
_A jQuery plugin to create mansory galleries using twitter bootstrap gridsystem_

## How to use

1.create the HTML structure:
   <div id="my-gallery">
     <div class="item">
       <p>an item</p>
     </div>
   </div>

2.apply jquery plugin:
    $('#my-gallery').mpmansory({
        childrenClass: 'item', // by default it gets children divs
        columnsClasses: 'padding' // classes to add to the columns
        breakpoints: {
           lg: 4,
           md: 4,
           sm: 6,
           xs: 12
       },
       distributeBy: {
         order: true/false // distribute by order of writing
         height: true/false // append to the column with the lowest height,
         attr: 'data-order', //distribute by attribute value,
         attrOrder: 'asc'/'desc' // ascending or descending order
       },
       onload: function ( items ) {
           //do something with the item after gallery is created
       }
    });