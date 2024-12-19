# 1. Pseudocódigo del Método Principal.

![Captura](https://github.com/user-attachments/assets/ed54f950-10e9-4093-9d74-86bb5d406245)

# 2. Variables Identificadas.
Se identificaron las siguientes variables relevantes para las pruebas:

- **estadoSalud** (boolean): Si el usuario cumple con los requisitos de salud para participar en 
actividades
- **temperatura** (float): Temperatura en grados Celsius
- **humedad** (int): Humedad relativa en porcentaje.
- **precipitaciones** (boolean): indica si hay lluvia o nieve.
- **nublado** (boolean): indica si el clima está nublado
- **aforoPermitido** (boolean): Si el lugar tiene espacio suficiente para las actividades
- **restriccionesLocales** (boolean): Si hay restricciones locales como confinamiento


# 3. Valores de Pruebas Identificados.

![Captura](https://github.com/user-attachments/assets/7893875b-a5b5-4453-bd63-9449e045570f)

# 4. Cálculo del Número Máximo de Casos de Prueba
Se calcularon las combinaciones posibles usando diferentes estrategias:

- **Each-use:**
   - Para garantizar la cobertura de cada uso, tomamos el máximo número de valores que puede asumir una variable, de modo que combinemos todos los valores al menos una vez.
   - **Resultado:** 12 casos de prueba
     - En este caso, la variable con el mayor número de valores es **Temperatura**, por lo que se combinan todos sus valores en 12 casos de prueba.
 - **Pairwise (Combinación por Pares):**
   - En **Pairwise**, tomamos los dos máximos números de valores de dos variables y los multiplicamos para determinar el número de casos de prueba.
   - **Resultado:** 12 * 8 = 96 casos de prueba
     - Este enfoque cubre todas las combinaciones posibles de pares de valores entre las variables, probando interacciones entre ellas.

- **N-wise (Combinación N-veces):**
   - En **N-wise**, se considera la multiplicación de los números totales de valores de cada variable para obtener el número máximo de casos de prueba.
   - **Resultado:** 3 * 12 * 8 * 3 * 3 * 3 * 3 = 23,328 casos de prueba
     - Este método genera el mayor número de combinaciones, cubriendo todas las posibles interacciones entre las variables, lo que da lugar a una gran cantidad de casos de prueba.


# 5. Conjunto de Casos de Prueba para Each-Use.

![Captura](https://github.com/user-attachments/assets/66957ba6-d1a4-408d-977f-5f2510bd6002)

# 6. Conjunto de Casos de Prueba para Pairwise.

![Captura](https://github.com/user-attachments/assets/8017aea0-6fc5-4ae2-a46c-d4252c7bee17)

# 7. Conjunto de Casos de Prueba para Cobertura de Decisiones

![Captura](https://github.com/user-attachments/assets/c6b0a0f3-1a9a-45eb-b9e2-829977a4a97a)
![Captura](https://github.com/user-attachments/assets/2e84055f-b763-4917-832b-761c268ff8d3)
![Captura](https://github.com/user-attachments/assets/031435be-1eb8-41ab-8ba3-1b5ad7d877a3)
![Captura](https://github.com/user-attachments/assets/cc11544f-f87a-4875-81db-4e08be008611)
![Captura](https://github.com/user-attachments/assets/fee355f7-6203-4748-80ae-08991450b216)
![Captura](https://github.com/user-attachments/assets/82fd70a5-24df-49c1-a9f7-3cf03f97514d)
![Captura](https://github.com/user-attachments/assets/9f416dfc-c3bd-497b-ae36-a461c5366827)
![Captura](https://github.com/user-attachments/assets/dffc1c35-cb37-483a-a399-5620fed40f2a)


# 8. Conjunto de Casos de Prueba para Cobertura MC/DC

![Captura](https://github.com/user-attachments/assets/0ec0c3a5-28b3-4f64-8253-8062cf0b2f1e)
![Captura](https://github.com/user-attachments/assets/999a9596-d82b-4154-9aa9-cd96e5220623)


# 9. Análisis de Cobertura Alcanzada.

 - **Combinatoria total (N-wise = 23,328 casos):**
   - El enfoque **N-wise** cubre todas las combinaciones posibles de los valores de las variables.
   - **Cobertura alcanzada:** Completa
     - Este método asegura que todas las interacciones posibles entre las variables sean probadas, lo que permite detectar errores derivados de combinaciones complejas de múltiples variables.
     - Aunque la cobertura es total, el número elevado de casos de prueba (23,328) puede hacer que las pruebas sean muy costosas y llevar mucho tiempo.

- **Each-use = 12 casos:**
   - En el enfoque **Each-use**, se seleccionan un conjunto reducido de pruebas donde cada valor de cada variable se utiliza al menos una vez.
   - **Cobertura alcanzada:** Parcial
     - Asegura que todas las clases de equivalencia y límites individuales sean probadas, pero no contempla combinaciones entre valores de diferentes variables. 
     - La cobertura es limitada, pero optimiza la cantidad de pruebas necesarias, lo que lo convierte en un enfoque más eficiente en cuanto a tiempo y recursos.

- **Pairwise = 96 casos:**
   - El enfoque **Pairwise** genera combinaciones de pares de valores entre las variables, asegurando que cada par de valores se pruebe al menos una vez.
   - **Cobertura alcanzada:** Moderada
     - Detecta errores derivados de interacciones entre dos variables, pero no cubre interacciones más complejas que involucran tres o más variables.
     - Ofrece una cobertura intermedia entre **Each-use** y **N-wise**, siendo más eficaz que **Each-use** en términos de interacciones, pero menos exhaustivo que **N-wise**.

