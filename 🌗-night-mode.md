# 🌗Night Mode

*[[react](https://react.dev/)](https://react.dev/), [[tailwindcss](https://tailwindcss.com/)](https://tailwindcss.com/)*



### 🎯 configurer le night mode:

1. Faire l'animation sur After Effect

2. Exporter avec [[Bodymovin](https://aescripts.com/bodymovin/)](https://aescripts.com/bodymovin/)

3. importer le fichier "name.json" dans /src

4. Faire un component "nightmode.jsx"

   ```react
   import React, { useRef } from "react";
   import Lottie from "lottie-react";
   import './style.css';
   import testAnim from './assets/name.json';
   
   export default function LottieAnimation() {
       const lottieRef = useRef(); // permet d'appeller l'animation
       var animDirection = -1; // définit si l'animation se joue en avant(1) ou en arrière(-1)
   
       function blackTheme() { // change le css en fonction du thème
           var switchDarkMode = document.documentElement;
           switchDarkMode.classList.toggle('dark');
       }
   
       const playAnimationNow = () => {
           animDirection *= -1; // permet à l'animation de se jouer en avant une fois sur 2
           lottieRef.current.setDirection(animDirection); // définit la direction de l'animation
           lottieRef.current.play(); // joue l'animation
       }
   
       const handleLottieClick = () => { // appelle les deux fonctions --> react ne peut pas avoir 2 onClick sur le même item
           playAnimationNow();
           blackTheme();
       }
   
       return (
           <>
               <Lottie onClick={handleLottieClick} autoplay={false} lottieRef={lottieRef} className="w-24 display: block ml-auto my-0 mr-0" animationData={testAnim} loop={false} />
           </>
       );
   }
   
   ```

   

5. Inclure dans "App.jsx"

   ```react
   import LottieAnimation from "./lottieAnimation"
   
   
   export default function App(){
   	
      {/* code */}
   
     return <>
       <LottieAnimation />
    	{/* code */}
   }
   ```





#### 🔗 useful Links:

- [[react docs](https://react.dev/)](https://react.dev/)
- [[tailwindcss](https://tailwindcss.com/)](https://tailwindcss.com/)
- [[npm lottie-react](https://www.npmjs.com/package/lottie-react)](https://www.npmjs.com/package/lottie-react)
- [[lottie-react docs](https://lottiereact.com/)](https://lottiereact.com/)