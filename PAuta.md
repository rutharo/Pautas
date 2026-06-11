# Pregunta 1
## a)  Explique los conceptos de densidad de potencia, factor de transferencia de calor y de solidificación ($f1$ y $f2$), compare estos valores con los procesos de soldadura al arco con varilla, de soldadura láser y soldadura al punto.
El factor f1  y f2 son factores de "eficiencia " en el uso de potencia en soldadura
F1 representa la eficiencia de transferencia de potencia desde la boquilla del elemento soldador hasta el material, y el factor F2, refresenta cuanta de la potencia entrante al material es usado en fundir.

- F1 depende principalmente des sistema de soldadura
- F2 depende del material principlamente (y en menor medida de la densidad de potencia de la maquina)

**F1 arco << F1 laser  << F1 Punto**
**F2 depende principalmente del material** 
(pero lo mas probable es que F2 arco < F2 Punto < F2 laser ya que el laser tiene una densidad de potencia mayor) (si los alumnos puedne no saber esto ultimo  / no importa)
![imagenes F 1 y F2](fs.png)

## b) ¿Que es y como se define la zona térmicamente afectada?

La zona térmicamente afectada representa **el limite en el cual hubo un cambio microestructural importante en el material**, en Acero esto puede ser fácilmente reconocido por la temperatura hipoeutectoide.  (punto entre 3 y el 4 de la figura)

![ZTA](ZTA.png)
---
## c) Explique el principio de funcionamiento de las soldaduras en estado sólido
Las soldaduras en estado solidos se logran cuando las superficie de los metales están limpias de impurezas y óxidos. Y se logra un contacto intimo entre metales. Para lograr esto generalmente se utiliza alta presión y temperatura en las superficies. Estas generalmente se limpian a través de algún movimiento relativo que quema, elimina o eyecta las capas superficiales que evitan la unión, una vez limpias las superficies estas se sueldan.
![Capas superficiales](SES.png)

## d) ¿Cuáles son las ventajas y desventajas de los procesos de deformación en caliente y en frío?

| Caliente | Frio |
|----------|--------|
| Menores fuerzas y potencias +  | Mayores Fuerzas y potencias -  |
| Mala terminación superficial - | buena siempre que esten limpios + |
| ueden quedar inclusiones dentro del material - | Si se lamina limpio no deberia ser un problema +  |
| termina recuperada o recristalizada +- | Termina endurecida en frio|
| Isotropica + | Anositropica-|
|Mala precision | Buena precision dimensional|
|PErdida de material por oxidacion de capas| Conservacion de Volumen|

## e) Desarrolle una ecuación para estimar el aumento de temperatura durante procesos de deformación.

Aca lo mismo que el ejercicio pasado, trabajo de deformacion se va a temperatura
 - trabajo de deformacion:  $\approx\sigma*\varepsilon*Vol$
 -Aumento de temperatura por un cantidad de energia: $C_p*\rho*Vol*\Delta T$
 Asi que nos quedamos con  $\Delta T \approx \frac{\sigma*\varepsilon*\rho}{C_p}$
(Ahora las fuentes de calor son el trabajo usado en deformacion y el roce, tambien pueden considerar eso, si lo hacen de otra manera y tiene sentido entonces esta bien denle todo el puntaje si le ponen mas color tambien maximo puntaje)

## f) Describa el efecto que tienen la temperatura y la tasa de deformación en el esfuerzo para lograr deformación plástica.
El esfuerzo de fluencia o de flujo baja con temperatura debido al aumento de mobilidad de las dislocaciones y aumenta con tasa de deformacion

## g) Deduzca la condición de mordedura que determina la reducción máxima en los procesos de laminación.
Aca en el ejercicio les dije que tenien que saber de donde venia nomas, asi que si no desarrollan la ecuacion, igual esta bien.
lo que deben incluir es que la condicion de mordedura ocurre cuando el arrastre del material debido al roce y a la fuerza normal del material contra el rodillo es mayor que su empuje por la fuerza normal, esto, depende de $\mu$ de el angulo de entrada (o cambio de espesor, que estan relacionadoas) y del radio del rodillo
![Mordedura](MOrd.png)


Entonces segun las imagenes, la condicion de mordedura es :  $$P_r*sin(\alpha)< F*cos(\alpha)$$
 Sabemos que: $$F=\mu P_r$$
 Por lo tanto : $$\mu > tan(\alpha)$$
Debido a que nadie le gusta depender de $\alpha$, eliminemoslo por trogonometria

$$tan(\alpha)=\frac{L_c}{R- \frac{\Delta h}{2}}$$
Pitagorazo
$$R^2={L_c}^2+{R -\frac{\Delta h}{2}}^2$$
$$ {L_c}^2= R^2 - (R^2 - R \Delta h + \frac{{\Delta h}^2}{4} ) $$
$\Delta h<< R$ por lo tanto
$$L_c\approx\sqrt{R \Delta h}$$

Si volvemos:
$$\mu > tan(\alpha)=\frac{L_c}{R- \frac{\Delta h}{2}}\approx\frac{\sqrt{R \Delta h}}{R- \frac{\Delta h}{2}}=\sqrt{\frac{R \Delta h}{{(R- \frac{\Delta h}{2})}^2}}$$
$$\mu > \sqrt{\frac{R \Delta h}{R^2 - \cancel{R \Delta h} + \cancel{\frac{{\Delta h}^2}{4}}}}$$
ya que $\Delta h<< R$  por lo tanto
$$\mu > \sqrt{\frac{\Delta h}{R}}$$
$${\mu}^2 R > \Delta h$$

## h) Explique la necesidad del roce entre las matrices y la pieza en un proceso de forja cerrada.

En una matriz cerrada el roce permite aumentar drasticamente la presion interna cuando se forma la rebaba, logrando asi llenar la cavidad interna a cabalidad, el material preferirá deformarse dentro de la cavidad que deformar la rebaba, generando una buena fidelidad dentro del molde

---

# Pregunta 2
Estime el tiempo de proceso y cantidad de varillas para la soldadura en la Figura 1.
Considere que la máquina de soldadura (SMAW) disponible tiene un factor de transferencia de $0.7$ y el material (Acero AISI 1030) tiene un factor de fundición de $0.6$ y un $U_m= 10.6 (J/mm3)$. Además considere que el área de cordón máximo que puede lograr de manera estable tiene un área transversal de $50mm2$.

La soldadora además tiene la siguiente descripción de corriente y voltajes a distintos ciclos de trabajo.
- 200A / 28V @ 40\%
- 163A / 26,5V @ 60\%
- 126A / 25V @ 100\%

El ciclo de trabajo, es el porcentaje de tiempo de al arco activado vs tiempo total, por ejemplo en un ciclo de trabajo de 20\%, el arco esta activo por 2 minutos seguido de 8 minutos de enfriamiento de la máquina. Para el numero de varillas, seleccione componentes del mercado nacional.

![Soldadura](Welding2.PNG)

## Solucion
 **Lo primero es entender la simbologia**
  La soldadura es de filete en $45^\circ$ y tiene un pie de $12mm$ esto es el ancho y alto del filete.
 Por cada lado hay $5$ filetes de soldadura de $50mm$ de largo espaciados cada $100mm$ desde el inicio de cada filete.
Los datos que tenemos
-$f1=0.7$
-$f2=0.6$
-$U_m= 10.6 (J/mm3)$
-Area de cordon maximo=$50mm2$
**Notar que el area del filete $12mm*12mm/2=72mm2$ es mayor que el area de cordon maximo, por lo cual vamos a tirar 3 cordones por filete, cada uno de $24mm2$**
(*los alumnos puedes elegir usar otro numero de cordones, depende  de ellos, 3 me parecio adecuado*)
![Soldadura](lineas.png)
Considerando las ecuaciones vistas en clase sabemos que
$$v=\frac{f1*f2*Pot}{U_m*A}$$
Potencia es tan solo $V*I$ calculemos para cada caso:

| Amp | V |DutyCycle|Pot[W]|
|----------|--------|--------|--------|
|200|28|40\%|5600|
|163|26.5|60\%|4320|
|126|25|100\%|3150|

Ahora hay que asumir valores segun sentido comun.
- Calcularemos el tiempo efectivo de soldadura por cordon $t_c$
- Hay un tiempo de reposicionamiento para el siguente cordon y un tiempo de limpieza de escoria $t_{e1}=15seg$
- El calculo de espera por dutycycle lo hare en base al timepo efectivo de soladura de cada filete y esperare entre filete (no cada cordon, esto es por decicion mia nomas) $t_{eDC}=3*DC*t_c$ 
- Ademas esta el timepo de reposicion entre cada filete, lo asumire como 10 segundos, este tiempo es en paralelo entre $t_{eDC}$ por lo tanto el tiempo en terminar un filete y el siguinete es $t_{e2}=MAX(10 seg,t_{eDC})$
- Tiempo entre el inicio de cada filete entonces es $t_f=3*t_c+2*t_{e1}+t_{e2}$
- Para el tiempo totla, voaya simplifcar y solo multiplicar el tiempo entre filetas por la cantidad de filetas (10 filetes) lo dejare en minutos redondeado hacia arriba

| Amp | V |DutyCycle|Pot[W]|Velocidad[$mm/s$]|$t_c$[seg]|$t_eDC$[seg]|$t_e2$[seg]|$t_f$[seg]|$t_{total}$[min]|
|----------|--------|--------|--------|--------|--------|--------|--------|--------|--------|
|200|28|40\%|5600|9.2|5.4|8.1|10|56| 10|
|163|26.5|60\%|4320|7.1|7.0|4.6|61|45| 11|
|126|25|100\%|3150|5.2|9.6|0|69|48| 12|

**No hay mucha diferencia debido a los altos tiempos de espera**

---
Para las varillas elegi elegi 6011 de 1/8 (3.2mm de diametro)  el largo maximo que se le puede sacar es 300mm (ya que el largo total es de 350mm)

Por lo tanto cada varilla tiene:

$$A=3.2*3.2*pi/4= 8mm2$$ con $$L=300mm$$ por lo tanto

$Vol_v=2400 mm 2 $ 

Ojo que el area del cordon es $24mm2*50mm=1200mm3$
Por lo tanto una varilla  podría (en teoría) soldar 2 cordones. 
En total hay que soldar 30 coordones, (para los 10 filetes)  se necesitan por lo menos 15 varillas
Una manera mas conservadora de verlo con 2 varillas por filete, por lo tanto 20 varillas
Asumiendo que el tiempo de cambio de varilla es de 15 segundos, se agregan 300 segundos extra  o aproximadamente 5 min al proceso

![Soldadura](indura.png)

---

# Pregunta 3

Usted tiene necesita producir laminas de cobre de 300x300x9mm a partir de planchas recocidas de 180x180x25mm. Para esto usted cuenta con una laminadora que de  40 kW de potencia con una eficiencia mecánica de 80\%, con diámetros de rodillo de 240mm (120mm de radio) la cual gira a 8 RPM.  Describa los pasos necesarios para lograr esta laminación y calcule el esfuerzo de fluencia de la lamina obtenida. Considere que el roce entre el acero del rodillo y el cobre es de 0,3 y que el cobre tiene un coeficiente de resistencia y un exponente de endurecimiento K=300 MPa y  $n=0.5$, respectivamente . Puede asumir laminaciones sin distorsiones y de ancho constante.



## Solucion
Lo primero a revisar en el ejercicio es el volumen de material

$$300*300*9=810.000mm3$$

$$180x180x25=810000mm3$$
 
Por lo tanto no se puede perder nada de material, y habra que extender cada lado de la lamina de 180mm a 300mm
 Esto nos da una limitacion extra en cunato tenemos que laminar para obtener dimensiones. Por lo tanto en este ejercicio, estamos limitados por:

1. Condicion de mordedura
2. no superar la potencia maxima
3. no laminar mas de lo necesario (largo maximo es de 300mm)
 
Como la condicion de mordedura no depende ni del endurecimiento ni de las dimensiones, se calcula cuanto es el maximo
$$\Delta h_{max}= \mu^2 R = 0.3*0.3*120mm=10.8mm$$
No podemos pasarnos de ese valor, 
En la primera direccion:
 
$$180*180*25  \rightarrow 300*180*(h1)$$
 
Si el el ancho se mantiene y tenemos que "estirar" un lado de 180mm a 300mm podemos calcualr el espesor cuando este totalmente estirado en esta primera direccion, ya que  tenemos el volumen, total. 
Cuando terminemos este paso se tendran 180mm de ancho y 300mm de largo, por lo que le espesor sera de 
$$h1=810.000 / (180*300) =15mm$$
Considerando de que partimos de 25mm y tenemos que llegar a 15, nuesto DH es 10mm (menor a la condición de mordedura, **por lo que podemos ver si la potencia es capaz de soportarlo, de no ser asi, deberan ser 2 Laminados**

Luego de obtener el espesor deseado, se lamina en la siguinte direccion considerando las mismas restricciones.

Adjunto Excel con solucion.
[Link](https://1drv.ms/x/c/ce558cd9f7215dbc/IQBAYE7AAayfSq0GYUKaZhJVAZmFaQlzJ1r3ZKnJJQsLmaU?e=EM2hQc)

---

# Pregunta 4

El proceso de recalcado para cabezas de pernos de brida hexagonales se hace por forja progresiva en frío en 4 estaciones de deformación como muestra la figura. Se producirán pernos de Acero 4140. Calcule la fuerza y la potencia que debe tener la prensa martillo si esta se mueve a una velocidad de $100mm/s$. Asuma que el roce es de 0.35 y que el factor intensificador de fuerzas en la última etapa es de $K_3=1.5$. En la ultima etapa puede considerar que solo se deforma la cabeza hexagonal.
(Acero 4140 $\sigma_y=455\varepsilon^{0.17}\dot{\varepsilon}^{0.22} [MPa]$)

![forja](Forja.png)

## Solucion
Este es mas directo, lo dejo en el Excel
LAs consideraciones principales, en la prensa de la brida y en el hexagono de la cabeza
La formacion de la similar a una forja cerrada, y el endurecimiento se debe considerar en esa zona solamente
En la cabeza hexagonal, solo se deforma esa area, y la tasa de deformacion tambien es en esa area.




[Link](https://1drv.ms/x/c/ce558cd9f7215dbc/IQD0-gKY1aNBRY7eXOtosmlfATOnf45N0l1T-G_SNHulDqM?e=JEibHK)