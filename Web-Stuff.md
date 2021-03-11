## What is a Promise ?

Une Promise est la transformation d'une fonction asynchrone en un objet (au sens JavaScript du terme) afin de faciliter la manipulation de ladite fonction asynchrone. Dans le domaine de la programmation, cette transformation d'une fonction en un objet est parfois appelée réification. C'est d'ailleurs un design pattern puissant.

[Tutorial using async await](https://blog.bitsrc.io/keep-your-promises-in-typescript-using-async-await-7bdc57041308)

[Carl Rippon - fetch Tutorial with TypeScript async await](https://www.carlrippon.com/fetch-with-async-await-and-typescript/)

## How to properly clone an object in TypeScript ?

Different ways depending if we want to deep clone (with or without functions) or shallow clone.
[StackOverflow answer on that](https://stackoverflow.com/questions/28150967/typescript-cloning-object)

## What are the different import ways ? Why minify things ?

[Material UI Official Guide](https://material-ui.com/guides/minimizing-bundle-size/)

## What is CORS?

Cross-Origin Resource Sharing (CORS) is a mechanism to secure the cross-origin request and data transfer between the browser and the server. By default, Azure Functions do not allow all the cross-origin requests, which means if you call the Azure Function API from another domain, it will block the request. To allow other domains to access the function, we need to register those domains in allowed origins entry in the Azure Function. This can be done through Azure Portal.

[How to handle CORS in Azure Functions](https://www.c-sharpcorner.com/article/handling-cors-in-azure-function/)

[More details on CORS on Medium](https://medium.com/@baphemot/understanding-cors-18ad6b478e2b)

## How to check if a value is null or undefined ?

You can just check if the variable has a truthy value or not. That means :

```
if( value ) {
}
```

will evaluate to true if value is not:
* null
* undefined
* NaN
* empty string ("")
* 0
* false

The above list represents all possible falsy values in ECMA-/Javascript. Find it in the specification at the ToBoolean section.

[StackOverflow source](https://stackoverflow.com/questions/5515310/is-there-a-standard-function-to-check-for-null-undefined-or-blank-variables-in)

## What is webpack ?

## What is Babel ?

## Why use a CDN ?


