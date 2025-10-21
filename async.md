async and await:-
--------------------
async and await are modern features that simplfy working with promises.they enable writing asynchronous code in a more readable,synchronous-like manner.
async function():-
---------------------
A function declared with the async keyword.
Always returns a promise,implicity or explicitly.
If the function returns a value,it resolves to a promise with that value.
If an error is thrown,it rejects the promise with the error.

await Expression:-
--------------------------------------------
Can only be used inside async function.
Pauses the execution of the function until the promise is resolved or rejected.
Resumes the execution and returns the resolved value of the promise.
create async function:
    ----------------------
        to declare an async function, use the async keyboard before the function declaration.

        async function asyncDemo(){
            return "hello,Async !";
        }

        asyncDemo()
        .then((message)=>{
            console.log(message);
        })