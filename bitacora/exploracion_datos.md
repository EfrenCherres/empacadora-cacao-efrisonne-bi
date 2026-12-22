## MAESTRO_PROVEEDORES
- Qué es una fila: un proveedor de cacao
- Filas: 187 (183 proveedores distintos)
- Columnas (10): Codigo_Proveedor, Nombre, Tipo, Canton, Provincia, Variedad_Principal, Hectareas, Certificacion, Georreferenciado, Estado
- Clave: Codigo_Proveedor (se repite: hay que resolverlo antes de usarla en el modelo)
- Me llamó la atención:
    - Codigo_Proveedor duplicado: 4 códigos aparecen 2 veces. Copias exactas: PRV-0021 y PRV-0078. Con datos distintos: PRV-0035 (cambia Hectareas: 10.8 / 31 y Estado: Activo / Inactivo) y PRV-0121 (cambia Hectareas: 420.8 / 2.2)
    - Nombre: 183 distintos; los repetidos son los mismos 4 del código
    - Tipo: son 3 tipos escritos de distintas formas, p. ej. ASOC., Asociacion, Prod., PRODUCTOR
    - Canton: son 6 cantones escritos de distintas formas, p. ej. C.A. Vinces, LA MANA, Quininde
    - Provincia: 4, sin novedad
    - Variedad_Principal: son 2 variedades escritas de distintas formas, p. ej. CCN51, ccn 51, Arriba, Nacional Arriba, Ramilla y Fino de aroma
    - Hectareas: 32 vacíos, todos de proveedores tipo Intermediario (también escrito "Comerciante"). Compran y revenden, no tienen finca propia; no se rellena. Confirmar con el cliente que Comerciante = Intermediario
    - Certificacion: "Ninguna" aparece también como "-", N/A, ninguna y vacío
    - Georreferenciado: Sí/No escrito de varias formas (NO, N, S, X) y vacíos. Preguntar al cliente: ¿vacío es "No" o "no se sabe"?
    - Estado: 2 distintos (Activo e Inactivo). PRV-0035 aparece con los dos

## COMPRAS_RECEPCION
- Qué es una fila: un ticket de compra de cacao
- Filas: 28.557 (28.494 tickets distintos)
- Columnas (16): N_Ticket, Fecha, Centro_Acopio, Codigo_Proveedor, Variedad, Estado_Grano, Peso_Bruto, Tara, Peso_Neto, Humedad_pct, Impurezas_pct, Precio_USD_qq, Total_USD, Forma_Pago, Lote_Proceso, Observaciones
- Clave: N_Ticket (se repite: quitar 63 copias exactas antes de usarla)
- Me llamó la atención:
    - N_Ticket: 63 repetidos. Son copias exactas de la fila completa, de 3 días: 17/05/2023, 10/09/2025 y 18/03/2026. Posible causa: esos días se cargaron dos veces
    - N_Ticket migrados: 47 compras del 27 al 29/06/2024 están dos veces: como T- en quintales y como REC-24-M en kilos (Observaciones = MIGRADO). Inflan las compras en USD 322.225,73. Quitar duplicados no las detecta porque cambian el ticket y la unidad. Se eliminan las REC-24-M
    - N_Ticket anulados: 64 filas terminan en -A y dicen "anulado" en Observaciones (escrito de 3 formas), pero siguen sumando USD 303.776,03. La compra buena existe con el mismo ticket sin -A. Se excluyen
    - Fecha: escrita de distintas formas, p. ej. 03/01/2022, 03-ene-22, 2022-01-04
    - Fecha imposible: 7 con año 2052 o 2062 (el año correcto está en el ticket REC-AA) y 4 con 31/06/2023, día que no existe
    - Centro_Acopio: son 6 centros escritos de distintas formas, p. ej. LA MANA, La Mana, VINCES, Qvdo, C.A. Quevedo
    - Codigo_Proveedor: escrito de 5 formas: PRV-0163, PRV0038, prv-92, 0119 y con espacio al final. 8.447 filas fuera de formato (29,6 %). Sin limpiar se cuentan 930 proveedores; al estandarizar quedan 186
    - Codigo_Proveedor sin registro en el maestro: PRV-0141 (94 compras), PRV-0152 (121) y PRV-0167 (101). En total 316 compras por USD 598.506,87 (preliminar, antes de quitar duplicados). No se borran: la compra existe, falta la ficha. Preguntar al cliente quiénes son
    - Variedad: son 2 variedades escritas de distintas formas, p. ej. CCN51, ccn 51, Ramilla, Arriba, Nacional Arriba, Fino de aroma
    - Estado_Grano: son 3 estados (Seco, Semiseco, Baba) escritos de distintas formas, p. ej. SECO, Semi seco, 1/2 seco, En baba, Fresco. Confirmar con el cliente que Fresco = Baba
    - Peso_Bruto, Tara y Peso_Neto: cambio de unidad. Los tickets T- están en quintales y los REC- en kilos, desde el 01/07/2024. Prueba: Peso_Neto ÷ (Total_USD ÷ Precio_USD_qq) da 1 en T- y 45,36 en REC-. Hay que convertir todo a kg antes de sumar (1 qq = 45,36 kg). Confirmar con el cliente
    - Peso_Neto: 85 negativos y 190 vacíos. Se recuperan con Peso_Bruto - Tara
    - Humedad_pct: valores que no son medidas: 205 "S/D", 196 en 0 y 123 en 99,9
    - Impurezas_pct: sin novedad
    - Precio_USD_qq: 14 precios con un dígito de más (×10), de 479,8 a 3.299. El Total_USD está bien, así que se recalculan con Total_USD ÷ quintales. No se detectan a simple vista: 458,86 es real y 479,8 no
    - Total_USD: sin negativos ni vacíos; sirve para comprobar pesos y precios
    - Forma_Pago: son 3 formas de pago escritas de distintas maneras, p. ej. EFECTIVO, Efect., TRANSF, Transf., CHQ
    - Lote_Proceso: escrito de distintas formas, p. ej. L22-0003, LOTE 22-0001, L22-3, L220010. 195 vacíos: 64 son los anulados y 131 son compras de noviembre de 2026 que todavía no se procesaban (no es error)
    - Observaciones: "-", ok, s/n y vacío no aportan información; ANULADO y MIGRADO sí, y se usan para excluir filas

## PROCESO_LOTES
- Qué es una fila: 
- Filas: 
- Columnas (14): 
- Clave: 
- Me llamó la atención:

## ANALISIS_CALIDAD
- Qué es una fila: 
- Filas: 
- Columnas (13): 
- Clave: 
- Me llamó la atención:

## KARDEX_BODEGA
- Qué es una fila: 
- Filas: 
- Columnas (7): 
- Clave: 
- Me llamó la atención:

## CONTRATOS_VENTA
- Qué es una fila: 
- Filas: 
- Columnas (12): 
- Clave: 
- Me llamó la atención:

## EMBARQUES
- Qué es una fila: 
- Filas: 
- Columnas (13): 
- Clave: 
- Me llamó la atención:

## GASTOS_OPERATIVOS
- Qué es una fila: 
- Filas: 
- Columnas: 
- Clave: 
- Me llamó la atención:

## PRECIO_BOLSA
- Qué es una fila: 
- Filas: 
- Columnas (2): 
- Clave: 
- Me llamó la atención:
