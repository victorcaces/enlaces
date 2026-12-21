# Enlaces

Herramienta para armar ejercicios de armonía a cuatro voces de 16 compases, acorde por acorde, y escucharlos mientras se construyen. Se eligen los acordes en una paleta, el programa enlaza las voces y escribe el bajo cifrado, y el resultado se puede tocar al piano como ejercicio de bajo continuo. Material didáctico en español.

▶ **Vista previa (úsalo en el navegador):** https://victorcaces.github.io/enlaces/

[![Captura de Enlaces: ejercicio de 16 compases a cuatro voces con bajo cifrado, grados y colores de las armonías](captura.jpg)](https://victorcaces.github.io/enlaces/)

*Haz clic en la imagen para abrir la herramienta.*

**Autor:** Víctor Caces Riquelme · victorcaces@gmail.com · Licenciado en Ciencias y Artes Musicales, PUCV (Chile)
**Versión:** 1.11 (21-12-2026)
**Desarrollo:** con asistencia de Claude (Anthropic) en la programación.
**Herramienta hermana:** [Acordes alterados](https://github.com/victorcaces/acordes-alterados) ([abrir](https://victorcaces.github.io/acordes-alterados/)) (antes «Cadencias alteradas»), con 48 frases ya escritas.

## Armar la armonía

Tú eliges el grado y la inversión de cada acorde, y el programa calcula cómo pasa cada voz al acorde siguiente. Los acordes, su cifrado en grados y las reglas de enlace siguen el *Manual de armonía* de María Soledad Morales Quintana. Cada ejercicio tiene tres puntos fijos: empieza en el I grado, llega a una semicadencia en el V en el compás 8 y termina en los compases 13 a 16 con la cadencia que elijas (napolitano, sextas aumentadas o modulación enarmónica). El resto lo decides tú.

## El bajo cifrado para tocar al piano

Al marcar **Ejercicio** se oculta parte de la partitura para practicar en el teclado. En **Bajo continuo** queda solo el bajo con sus números y se tocan las otras tres voces. En **Bajo y soprano (Morris)** quedan el bajo cifrado y la melodía, y se completan contralto y tenor, como en los ejercicios de R. O. Morris en *Figured harmony at the keyboard*. Al desmarcar la casilla reaparece la versión escrita, para comparar. El botón **¿Qué es esto?** abre una explicación breve para quien empieza.

**Ejercicios guiados.** Hay 48 cadencias finales, ocho por bloque como en Acordes alterados, incluidas ocho modulaciones enarmónicas (sexta alemana = V7, VII°7 reinterpretado hacia la, mi♭, fa♯ y mi, III+ = V+). La herramienta trae 48 ejercicios ya armados, uno por cada cadencia final, ocho por bloque (napolitano, sextas italiana, francesa y alemana, sextas sobre el VII y modulación enarmónica), igual que las frases de Acordes alterados, en distintas tonalidades de ambos modos. Al elegir uno aparecen el bajo cifrado y la soprano; se tocan al piano la contralto y el tenor, y con **Ver solución** se compara con la realización completa. Están escritos al estilo de los ejercicios de Morris y comprobados con el verificador del programa; no son transcripciones de su libro.

**Qué es un bajo cifrado.** Es la forma en que se escribía el bajo continuo en la música barroca: una sola línea de bajo con números. Los números indican qué intervalos tocar sobre cada nota del bajo, y quien acompañaba armaba los acordes a partir de ellos. En la herramienta, esos números van bajo el bajo y, debajo de ellos, el análisis en grados, que indica qué función cumple cada acorde en la tonalidad. Se puede elegir ver el bajo cifrado, los grados o ambos.

## Detalle técnico

- **Paleta de acordes:** grados como tríada y tétrada en todas sus inversiones, dominantes secundarias, intercambio modal, acordes alterados y tríada aumentada; en blanca (dos acordes por compás) o en redonda.
- **Semáforo de la paleta:** antes de elegir, cada acorde se colorea en verde si se puede enlazar correctamente con lo anterior (y con el acorde fijo siguiente, cuando lo hay), en ámbar si solo es posible con aviso y en gris si no existe una disposición correcta.
- **Conducción de voces:** cada cambio recalcula el ejercicio buscando la disposición de menor movimiento que cumple las reglas del verificador (paralelas, saltos, intervalos aumentados, duplicaciones, sensibles, séptimas, quintas aumentadas, sexta aumentada y ♭2). La soprano la elige el programa y se puede cambiar con Soprano ▲▼.
- **Quintas de Mozart:** se sigue a Morales Quintana, que las considera inevitables y permitidas. Si hay otra disposición casi igual de buena sin ellas, el programa la prefiere; si no, las deja y las marca aparte, sin contarlas como error. Morris (p. 43) prefiere resolver la sexta alemana a través de la I6/4.
- **Bajo cifrado al estilo inglés de Morris:** intervalos sobre el bajo; una alteración sola se refiere a la 3ª; ♮ cancela la armadura. Sextas aumentadas y napolitano según el apartado 10 de Morris (♯6, ♯6 4 3, ♯6 5, ♭6); la tríada aumentada se cifra ♯5.
- **Adornos en la soprano** (notas de paso, bordaduras, retardos, síncopas, tresillos), verificados contra paralelas, cruces e intervalos aumentados.
- **Audio:** coro, clavecín, piano, campanas o violín; se escucha desde el inicio, desde cualquier compás o un solo acorde.
- **Guardar y exportar:** favoritos con nombre (en el navegador), descarga y carga de favoritos en un archivo, imagen PNG y PDF de la partitura, e impresión.
- **Colores de las armonías:** una propuesta de color para cada acorde (tono según la fundamental; claridad y saturación según la calidad), con sus fuentes. Es un apoyo para estudiar, no un dato: ningún estudio midió colores de acordes aislados.
- Los ejercicios se guardan en el navegador, por tonalidad y tipo de cadencia.

## Cómo se usa

1. Elige modo, tonalidad y cadencia final.
2. Agrega acordes desde la paleta; toca un acorde de la partitura para cambiarlo o escucharlo.
3. Usa **Completar al azar** si quieres un ejercicio de partida.
4. O elige uno de los **Ejercicios guiados** y usa **Ver solución** para comparar.
5. Activa **Ejercicio** y elige **Bajo continuo** o **Bajo y soprano (Morris)** para practicar; elige también si ves bajo cifrado, grados o ambos.

## Derechos

© 2026 Víctor Caces Riquelme. Todos los derechos reservados.
Puedes ver y usar la herramienta en línea. No está permitido copiar, modificar ni redistribuir el código, los textos ni el diseño sin autorización escrita del autor.

## Referencias y material de terceros

- **Referencia principal:** Morales Quintana, M. S. (2000). *Manual de armonía* (3.ª ed.). Universidad de Chile, Facultad de Artes, Departamento de Música y Sonología. Primera y segunda edición: Ediciones Musicales INTEM, 1989 y 1993.
- **Método de los ejercicios:** Morris, R. O. (1933). *Figured harmony at the keyboard* (Partes 1–2). Oxford University Press. Se imita el tipo de ejercicio; no se copió ninguno del libro.
- **Colores:** Itoh, K. y cols. (2017). Musical pitch classes have rainbow hues in pitch class-color synesthesia. *Scientific Reports*. PMC5736759. Palmer, S. E., Schloss, K. B., Xu, Z. y Prado-León, L. R. (2013). Music–color associations are mediated by emotion. *PNAS*, 110(22), 8836–8841. PMC3670360.
- **Notación:** [VexFlow](https://github.com/0xfe/vexflow) 4.2.3, de Mohit Muthanna Cheppudira y colaboradores, licencia MIT, cargado desde jsDelivr.
- **Muestras de piano** (`piano/*.mp3`): [Salamander Grand Piano V3](https://sfzinstruments.github.io/pianos/salamander), de Alexander Holm, licencia [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/). Recortadas y convertidas a mono; siguen bajo su licencia original.
- **Violín:** muestras «Solo Violin, Arco Vib» y, bajo el sol3, «Cello Section, susvib» de VSCO 2 Community Edition, Versilian Studios (CC0 1.0).
- **Coro, clavecín y campanas:** sintetizados en el navegador (campanas con parciales inarmónicos); formantes de vocal y el método de cuerda pulsada de Karplus, K. y Strong, A. (1983), «Digital Synthesis of Plucked-String and Drum Timbres», *Computer Music Journal*, 7(2), 43–55.
- **Tipografía:** Cinzel y Libre Franklin, cargadas desde Google Fonts, licencia SIL Open Font License.
