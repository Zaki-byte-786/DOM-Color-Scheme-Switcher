# Solution code

## Project 1

``` 
console.log("Zaki")
const buttons = document.querySelectorAll('.button');
const body = document.querySelector('body');

buttons.forEach(function(val){
    console.log(val);
    val.addEventListener('click', function(e){
        console.log(e);
        console.log(e.target);
        if(e.target.id === 'grey'){
            body.style.backgroundColor = e.target.id;
        }
        else if(e.target.id === 'green'){
            body.style.backgroundColor = e.target.id;
        }
        else if(e.target.id === 'blue'){
            body.style.backgroundColor = e.target.id;
        }
        else body.style.backgroundColor = 'yellow';
    });
})



```