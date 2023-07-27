# ♾️Loop



**🎯[[comment écrire une loop avec react](https://threejs-journey.com/lessons/first-react-application#loop)](https://threejs-journey.com/lessons/first-react-application#loop):**

Il faut faire un array :

```react
const tempArray = [...Array(someting)]
```



Pour ensuite pouvoir le passer dans un '.map()'

```react
    const tempArray = [...Array(clickersCount)]
    
    tempArray.map(() =>{
        console.log('value')
    })
```



------