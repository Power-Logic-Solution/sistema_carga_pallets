# Sistema de carga de pallets

Aplicación web de **Power Logic Solutions** para planificar la carga de pallets en camión.

## Qué hace
- **Nuevo pedido:** se pega el pedido tal como llegó (Excel, WhatsApp o correo; por ejemplo "120 aceite de motor"). Reconoce los productos guardados y solo pide medidas de los productos nuevos.
- **Hoja de armado para los obreros:** cada pallet paso a paso, con el dibujo de cada capa y las cajas numeradas, casilla de "Listo", orden para subir al camión, impresión y copia para WhatsApp.
- **PDF por pallet:** botón "PDF del pedido" (resumen + una página por pallet) y "PDF de este pallet". Cada página trae Encargado/Fecha/Firma, los pasos con casilla para marcar, qué no mezclar, el dibujo de cada capa con las cajas numeradas y la vista de costado.
- **Excel para cada encargado:** botón "Excel del pedido" (resumen con columna Encargado/Listo + una hoja por pallet) y "Excel de este pallet". Cada hoja trae Encargado/Fecha/Firma, los pasos con casilla para marcar, instrucciones de qué no mezclar y el dibujo de cada capa. Lista para imprimir.
- **Cargar listado:** pegar desde Excel o subir un archivo Excel/CSV con los productos (producto, categoría, cantidad, medidas, peso, entrega).
- **Pallets:** calcula cuántas cajas entran por capa y por pallet, arma pallets mixtos solo con productos compatibles y muestra cómo acomodar cada pallet (vista desde arriba y de costado).
- **Qué poner con qué:** muestra qué productos pueden ir juntos y cuáles no.
- **Plan del camión:** ubica los pallets según el cubicaje del camión. La última entrega va al fondo y la primera junto a la puerta.
- **Restricciones:** matriz editable entre categorías con 4 niveles: juntos, otro pallet, separar en el camión, otro camión. Por ejemplo, inflamables con aceites u oxidantes.
- **Transporte disponible (Plan del camión):** se marca qué vehículos hay y cuántos de cada uno (Camión 14 pallets 11,2 t, Tráiler 26 pallets 19,8 t, Tráiler 28 pallets 21,4 t). El sistema elige la menor cantidad de vehículos que alcanza en pallets y peso, y avisa si lo disponible no alcanza.
- **Picking de SAP:** acepta el picking tal como sale (Material, Texto breve, CtdTeórica, Ubic.proc., cliente). Junta las líneas del mismo SKU y muestra código y ubicación en la hoja de armado.
- **Base de SKUs:** en Productos se sube un Excel/CSV con código, largo, ancho, alto (cm, mm o m) y peso por caja. Si falta, se puede simular con medidas estimadas desde la descripción (por ejemplo 12X850ML), marcadas como "estimado".
- **Catálogo cargado:** trae 489 artículos del maestro de cajas (código, medidas, peso, familia y datos del pallet del maestro). En Productos se buscan por nombre, código o familia; en Nuevo pedido se sube el picking de SAP, se agregan artículos por código o nombre, o se genera un pedido de prueba.
- **Camión y pallet:** medidas de camiones y pallets típicos o personalizados.
- **Copia de seguridad:** permite descargar y cargar los datos en un archivo.

Los datos se guardan en el navegador de cada usuario.

> Las restricciones que vienen cargadas y las medidas de los camiones son ejemplos. Verifícalas con la hoja de seguridad (SDS) de cada producto, con la normativa de transporte de mercancías peligrosas que corresponda y con las medidas reales del camión.

## Propuesta comercial
Propuesta para empresas (piloto, implementación, mensualidad y condiciones): [Propuesta-comercial-Sistema-carga-de-pallets.pdf](Propuesta-comercial-Sistema-carga-de-pallets.pdf)
(en la página: https://power-logic-solution.github.io/sistema_carga_pallets/Propuesta-comercial-Sistema-carga-de-pallets.pdf)

## Demostración
En la página pública el sistema funciona como demo durante 7 días en cada navegador. Después muestra un mensaje para contactar a Power Logic Solutions. Se puede activar con un código de activación.

## Guía de uso
Guía en PDF paso a paso: [Guia-uso-Sistema-carga-de-pallets.pdf](Guia-uso-Sistema-carga-de-pallets.pdf)
(en la página: https://power-logic-solution.github.io/sistema_carga_pallets/Guia-uso-Sistema-carga-de-pallets.pdf)

## Uso
Es un solo archivo `index.html`, sin instalación. Se puede publicar con GitHub Pages o abrir directamente en el navegador.

Contacto: Power Logic Solutions · Cel. 73790000
