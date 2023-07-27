# ♾️Loop

*[infos](https://threejs-journey.com/lessons/first-react-application#loop)*



Il faut faire un array :

```react
const tempArray = [...Array(4)]
```



Pour ensuite pouvoir le passer dans un '.map()'

```react
    const tempArray = [...Array(4)]
    
    tempArray.map(() =>{
        console.log('value')
    })
```
![](![](https://i.ibb.co/py6vQSw/image-20230727183948064.png))

*le log 'value' est appelé 4x*



On peut ensuite appeler 'index':

```react
    const tempArray = [...Array(someting)]
    
    tempArray.map((value, index) =>{
        console.log(value, index)
    })
```

![](https://i.ibb.co/JkkTgRr/image-20230727183630260.png)

------

