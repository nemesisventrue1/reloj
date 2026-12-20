ASTRONOMICAL WATCH — ASSETS PARA EL WIDGET
=========================================

17 imágenes PNG independientes de 1024 × 1024 px, con canal alfa.
Diseño original inspirado en la relojería astronómica de lujo, sin marcas.

PROPUESTA DE MONTAJE (de abajo hacia arriba)
1. Astronomical-Watch-Dial.png: esfera de aventurina y órbitas.
2. Gear-Train.png: zona mecánica visible; ajustar tamaño y posición.
3. Sun.png y los ocho planetas: cada uno en un nodo independiente.
4. Tourbillon.png: módulo mecánico independiente, animable como conjunto.
5. Clock-Subdial.png: reloj analógico en una posición excéntrica.
6. Hour-Hand.png y Minute-Hand.png: manecillas superpuestas con pivote común.
7. Zodiac-Ring.png: anillo decorativo independiente, opcional.
8. Rose-Gold-Bezel.png: bisel exterior en primer plano.

MANECILLAS Y ANIMACIÓN
Las dos manecillas apuntan hacia las 12; no rotarlas alrededor del centro de
toda la imagen. Alinear el centro del orificio de su base al centro del
subdial. Transform-origin aproximado del archivo original:
Hour-Hand.png: 50% 88%.
Minute-Hand.png: 50% 92%.
Ajustar visualmente estos pivotes y escalar la horaria más corta que la minutera.
En CSS/Canvas: grados de la minutera = 6 × minutos + 0.1 × segundos.
Grados de la horaria = 30 × (hora mod 12) + 0.5 × minutos + segundos / 120.

PLANETAS
Posicionar cada sprite sobre su órbita con coordenadas polares y animar su
ángulo alrededor del centro de la esfera. Los tamaños de archivo son iguales,
no representan escalas físicas. Ajustar tamaños de forma estética y conservar
todo el ancho de Saturno para evitar cortar sus anillos. No es una simulación
astronómica física a menos que se implementen efemérides reales.

NOTA
Las piezas son ilustraciones independientes generadas, no fotografías de
un reloj desmontado ni planos de relojería. Usar la referencia para componer
el widget, manteniendo una apariencia propia y sin reproducir un logo.
