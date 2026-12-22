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
- Qué es una fila: 
- Filas: 
- Columnas (16): 
- Clave: 
- Me llamó la atención:
    - 

## PROCESO_LOTES
- Qué es una fila: 
- Filas: 
- Columnas (14): 
- Clave: 
- Me llamó la atención:
    - 

## ANALISIS_CALIDAD
- Qué es una fila: 
- Filas: 
- Columnas (13): 
- Clave: 
- Me llamó la atención:
    - 

## KARDEX_BODEGA
- Qué es una fila: 
- Filas: 
- Columnas (7): 
- Clave: 
- Me llamó la atención:
    - 

## CONTRATOS_VENTA
- Qué es una fila: 
- Filas: 
- Columnas (12): 
- Clave: 
- Me llamó la atención:
    - 

## EMBARQUES
- Qué es una fila: 
- Filas: 
- Columnas (13): 
- Clave: 
- Me llamó la atención:
    - 

## GASTOS_OPERATIVOS
- Qué es una fila: 
- Filas: 
- Columnas: 
- Clave: 
- Me llamó la atención:
    - 

## PRECIO_BOLSA
- Qué es una fila: 
- Filas: 
- Columnas (2): 
- Clave: 
- Me llamó la atención:
    -
