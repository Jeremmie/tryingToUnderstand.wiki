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

![image-20230727183630260](C:\Users\Jérémie\AppData\Roaming\Typora\typora-user-images\image-20230727183630260.png)

*le log 'value' est appelé 4x*



On peut ensuite appeler 'index':

```react
    const tempArray = [...Array(someting)]
    
    tempArray.map((value, index) =>{
        console.log(value, index)
    })
```

![image-20230727183948064](C:\Users\Jérémie\AppData\Roaming\Typora\typora-user-images\image-20230727183948064.png)

------

