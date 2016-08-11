## => Arrow functions

```javascript

// ES6
'() => exp'

// ES5
function(){return exp;}

```


```javascript

// example data

let cats = [ 'Frollo', 'Miles', 'Shelly' ];

```


### one parameter -> no need parentheses

```javascript

//----------------------------------------------------------
//
// param => simple expression
//
//----------------------------------------------------------

cats.map(name => name);

```

### more than one parameter -> parentheses

```javascript

//----------------------------------------------------------
//
// (param1, param2) => simple expression
//
//----------------------------------------------------------

cats.filter((item, index) => index % 2 === 0);

```


### multiple statements

```javascript

//----------------------------------------------------------
//
// param1 => {
//      expression 1;
//      expression 2;
// }
//
//----------------------------------------------------------

cats.some(name => {
  if(name === 'Alice'){
    return true;
  }
  return false;
});

```


### No (this) headache

```javascript

//----------------------------------------------------------
//
//  Preserve the context of *this* from its lexical scope
//
//----------------------------------------------------------

function catHouse(cats){
    this.cats = cats;
    this.countCats = function(){
        // you don't need to do var self = this;
        setTimeout( ()=> {
            console.log(this.cats.length);
        }, 300)
    }
}

new catHouse(cats).countCats();

```
