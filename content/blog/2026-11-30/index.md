+++
title = "Efemérides: Lectura de mi tesis"
date = 2026-11-30
[taxonomies]
tags = ["web","iearobotics"]
+++

![Foto de mi tesis en papel, junto a los robots modulares desarrollados](Tesis-robots-modulares.jpg)

Este mes de noviembre se han cumplido **18 años** desde la lectura de mi **tesis doctoral** titulada: [Robótica modular y Locomoción: Aplicación a Robots Ápodos](https://obijuan.github.io/iearobotics-site/wiki/Juan_Gonzalez_Tesis.html), donde estudié la **locomoción de los robots modulares** de tipo gusano/serpiente, y la implementé en un prototipo que bauticé como [Hypercube](https://obijuan.github.io/iearobotics-site/wiki/Hypercube.html)

Los resultados más importantes se resumen en este **vídeo de youtube**, donde un robot modular de 8 módulos, de tipo cabeceo-viraje (Hypercube) se desplaza en un plano utilizando 5 **modos de caminar** diferentes

[![Click to see the youtube video](http://img.youtube.com/vi/RJL-buxNiD4/0.jpg)](https://www.youtube.com/watch?v=RJL-buxNiD4)
[Vídeo en Youtube](https://www.youtube.com/watch?v=RJL-buxNiD4)

También estudié el problema de las **configuraciones mínimas**. Si bien cuantos más módulos tenga el robot, mayor es el espacio de posibles movimientos y formas que puede adoptar, sólo son necesarios **3 módulos** para realizar la locomoción en el plano, usando también 5 modos de caminar. A este robot lo denominé [Minicube](https://obijuan.github.io/iearobotics-site/wiki/MiniCube.html)

[![Click to see the youtube video](http://img.youtube.com/vi/SpLH-hHXigg/0.jpg)](https://www.youtube.com/watch?v=SpLH-hHXigg)
[Vídeo en Youtube](https://www.youtube.com/watch?v=SpLH-hHXigg)

Lo interesante del modelo usado para la locomoción, es su bioinspiración: se utilizan señales sinusoidales para emular los **generadores centrales de patrones** (CPGs) que incorporan los seres vivos. Estableciendo correctamente los parámetros de sus amplitudes, diferencias de fase y frecuencias, se consiguen los movimientos mostrados en los vídeos

Este modelo permite su fácil implementación tanto en microcontroladores de gama baja (8 bits) como en **FPGAs** (implementaciones hardware)

Por aquel entonces utilicé el **simulador físico** ODE y me hice mis propios programas en C utilizando **algoritmos genéticos** para encontrar los diferentes modos de caminar

[![Click to see the youtube video](http://img.youtube.com/vi/_3IfJaMWs_o/0.jpg)](https://www.youtube.com/watch?v=_3IfJaMWs_o)
[Vídeo en Youtube](https://www.youtube.com/watch?v=_3IfJaMWs_o)


Todo lo que generé está publicado bajo una **licencia libre**, para que cualquiera lo pueda estudiar, replicar o mejorar: documentación, planos mecánicos, resultados científicos...

Me encataría sacar tiempo para repetir estos resultados utilizando herramientas modernas, casi 20 años depués. Como por ejemplo con el simulador Mujoco, y entrenamiento de redes neuronales. Lo dejo apuntado en mi TO-DO


[Obijuan](https://obijuan.github.io/)

