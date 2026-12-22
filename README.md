# Cacaotera Efrisonne — De datos sucios a decisiones

> **Caso práctico de Business Intelligence** · ETL en Power Query · Modelado en Power BI · Dashboard ejecutivo
> Autor: **Efren Cherres Bowen, Mgtr.** · ECHB Consulting & Think Analytics
> *"Calidad que se mide. Datos que mejoran."*

![Estado](https://img.shields.io/badge/estado-en%20progreso-orange) ![Power BI](https://img.shields.io/badge/Power%20BI-PBIP-F2C811) ![Power Query](https://img.shields.io/badge/Power%20Query-M-217346)

> ⚠️ **Sobre los datos.** Los datos son simulados: empresa, personas, clientes, navieras y precios son ficticios. En proyectos con clientes, la información operativa y financiera es confidencial y no se publica; por eso este caso usa una empacadora simulada que reproduce los problemas de una operación real. El proceso, las decisiones y la documentación son los mismos que se aplican con un cliente.

## Avance del proyecto

| Fase | Estado | Evidencia |
|---|---|---|
| 0. Preparación del repo y proyecto | 🔄 En curso | [Diario](bitacora/diario_avance.md) |
| 1. Entender el negocio y los datos | ⬜ Pendiente | [Brief del cliente](bitacora/brief_cliente.md) · [Exploración de datos](bitacora/exploracion_datos.md) |
| 2. Conexión y cuadre de carga | ⬜ Pendiente | [Bitácora de calidad](bitacora/bitacora_calidad.md) |
| 3. Limpieza (staging) | ⬜ Pendiente | [Log de calidad](bitacora/Log_Calidad.xlsx) |
| 4. Modelo y relaciones | ⬜ Pendiente | [Relaciones](modelo/relaciones.md) |
| 5. Medidas DAX | ⬜ Pendiente | [Medidas](modelo/medidas_dax.md) |
| 6. Dashboard en Power BI | ⬜ Pendiente | [dashboard/](dashboard/README.md) |
| 7. Insights | ⬜ Pendiente |  |

---

## 1. El problema del negocio

Cacaotera Efrisonne es una empacadora y exportadora simulada de cacao en grano. Compra a productores, asociaciones e intermediarios en 6 centros de acopio, seca, limpia y ensaca en su planta de Durán, y exporta a 7 clientes. Entre 2022 y 2026 el precio internacional se movió con fuerza, y la gerencia vio años de muchas ventas y poca ganancia sin poder explicar por qué. Contexto completo en el [brief del cliente](bitacora/brief_cliente.md).

**Preguntas que el dashboard debe responder:**
1. ¿En qué años y contratos se ganó o se perdió dinero, y por qué?
2. ¿Dónde se pierde peso entre el centro de acopio, la planta y el saco exportable?
3. ¿Qué proveedores y centros entregan mejor cacao por cada dólar pagado?
4. ¿Qué parte de lo exportado a Europa cumple con cadmio y origen georreferenciado?
5. ¿Quién paga tarde y cuánto dinero está pendiente de cobro?

## 2. Los datos de origen

Un libro de Excel (`CacaoteraEfrisonne_BD_2022-2026.xlsx`) con 9 hojas:

| Hoja | Contenido | Filas | Columnas |
|---|---|---|---|
| MAESTRO_PROVEEDORES | Catálogo de proveedores: tipo, cantón, variedad, hectáreas, certificación, georreferencia | 187 | 10 |
| COMPRAS_RECEPCION | Un ticket de compra por entrega en el centro de acopio: pesos, humedad, precio, total y lote | 28.557 | 16 |
| PROCESO_LOTES | Secado, limpieza y ensacado de cada lote en planta: entrada, salida, merma, secadora | 2.947 | 14 |
| ANALISIS_CALIDAD | Laboratorio: humedad, fermentación, moho, cadmio y grado | 3.177 | 13 |
| KARDEX_BODEGA | Ingresos y salidas de sacos por lote, con el embarque al que salieron | 6.963 | 7 |
| CONTRATOS_VENTA | Contratos de exportación: cliente, toneladas, precio de bolsa y diferencial | 215 | 12 |
| EMBARQUES | Un contenedor exportado: fechas, puerto, peso, factura y cobro | 1.085 | 13 |
| GASTOS_OPERATIVOS | Reporte contable de gastos por centro de costo, rubro y mes | 209 | 15 |
| PRECIO_BOLSA | Precio de referencia internacional del cacao por día (simulado) | 1.349 | 2 |

## 3. Calidad de datos: hallazgos principales

*Se completa en la Fase 3 con el resumen de la [bitácora de calidad](bitacora/bitacora_calidad.md).*

| # | Hallazgo | Filas afectadas | Decisión |
|---|---|---|---|
| 1 | | | |

## 4. Proceso ETL (Power Query)

Las consultas están organizadas en grupos y exportadas en [`power-query/`](power-query/):

- **01_Origen**: conexión a los archivos, sin transformar
- **02_Staging**: limpieza y estandarización por tabla
- **03_Final**: tablas listas para el modelo (hechos y dimensiones)
- **QA**: consultas de control (inventario, duplicados, conciliaciones)

## 5. Modelo de datos

*Se completa en la Fase 4.*

## 6. Dashboard

*Se completa en la Fase 6.*

## 7. Insights y recomendaciones

*Se completa en la Fase 7.*

## 8. Cómo reproducirlo

1. Clonar el repositorio.
2. Abrir `pbip/CacaoteraEfrisonne.pbip` con Power BI Desktop.
3. Cambiar el parámetro `RutaArchivo` a la carpeta local de `data/raw/`.
4. Actualizar.

## Estructura del repositorio

```
├── bitacora/        brief, exploración, bitácora de calidad y diario de avance
├── dashboard/       documentación y capturas del dashboard
├── data/raw/        datos sucios originales
├── img/             imágenes de apoyo
├── modelo/          diagrama, relaciones y medidas DAX
├── pbip/            proyecto Power BI (formato PBIP)
└── power-query/     consultas M exportadas (.pq)
```
