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

![](https://i.ibb.co/JkkTgRr/image-20230727183630260.png)
*le log 'value' est appelé 4x*



On peut ensuite appeler 'index':

```react
    const tempArray = [...Array(someting)]
    
    tempArray.map((value, index) =>{
        console.log(value, index)
    })
```

![](https://i.ibb.co/py6vQSw/image-20230727183948064.png)

Faire une array dans le JSX:

```react
{[...Array(clickersCount)].map((value, index) =>
        <Clicker
            increment={increment}
            keyName="countA"
            color={`hsl(${Math.random() * 360 }deg, 100%, 70%)`}
        />
    )}
```

***!IMPORTANT! pour avoir accès au 'index', il faut obligatoirement suivre l'ordre: 'value, index'***

------

# 🧠useMemo

*[infos](https://threejs-journey.com/lessons/first-react-application#solution-2-with-usememo)*


useMemo permet de ne pas changer des éléments, même si ils sont re-rendus.



ex:

```react
export default function App({clickersCount, children}){

    const [count, setCount] = useState(0)

    return <>

    {/*code*/}

    {[...Array(clickersCount)].map((value, index) =>
        <Clicker
            key={index}
            increment={increment}
            keyName={`count${index}`}
            color={`hsl(${Math.random() * 360 }deg, 100%, 70%)`}
        />
    )}
```

ici, à chaque click, count est re-rendu, et donc change color. Pour empêcher 'color' de changer tout le temps, on peut écrire comme ça:

```react
export default function App({clickersCount, children}){

    const [count, setCount] = useState(0)

     const colors = useMemo(() => {
        const colors = []
        for(let i = 0; i < clickersCount; i++) 
            colors.push(`hsl(${Math.random() * 360 }deg, 100%, 70%)`)

        return colors
    }, [clickersCount])

    return <>

    {/*code*/}

    {[...Array(clickersCount)].map((value, index) =>
        <Clicker
            key={index}
            increment={increment}
            keyName={`count${index}`}
            color={colors[index]}
        />
    )}
```

*tous les éléments dans le [] n'empêcherons pas de re-rendre la fonctions (dans ce cas, clickersCount rechange les couleurs)*

***

# 🪄useEffect()



```react
useEffect(() =>{
        {/*code*/}
    }, [])
```

*si il n'y a rien dans le '[]' la fonction ne se fera qu'au premier rendu*

***

# 💭useRef()

*[infos](https://threejs-journey.com/lessons/first-react-application#references-with-the-useref-hook)*



useRef permet de séléctionner un élément

```react
import { useRef} from "react"

export default function Clicker({keyName, color, increment}){

    const buttonRef = useRef()
    
 {/*code*/}

    return <div>
         {/*code*/}
        <button ref={buttonRef} onClick={ buttonClick }>Click me</button>
    </div>

}
```

*permet d'appeler 'button'* 



***
# 📽️useframe()

[infos](https://threejs-journey.com/lessons/first-r3f-application#animate)



useFrame() permet d'animer des objets

```react
cubeRef = useRef()

useFrame(()=>{
        cubeRef.current.rotation.y += 0.5
    })

return
<mesh ref={cubeRef} position-x={2} rotation-y={Math.PI * 0.25} scale={1.5} > // meme si l'animation est utilisée, on peut 																					définir une rotation à l'objet
      <boxGeometry />
      <meshBasicMaterial color='mediumpurple'/>
</mesh>
```



Pour utiliser Delta time *(l'animation se joue à la même vitesse qu'importe le frame rate de l'écran)* : 

```react
cubeRef = useRef()

useFrame((state, delta)=>{
        cubeRef.current.rotation.y += delta
    })

return
<mesh ref={cubeRef} position-x={2} rotation-y={Math.PI * 0.25} scale={1.5} > // meme si l'animation est utilisée, on peut 																					définir une rotation à l'objet
      <boxGeometry />
      <meshBasicMaterial color='mediumpurple'/>
</mesh>
```



***
