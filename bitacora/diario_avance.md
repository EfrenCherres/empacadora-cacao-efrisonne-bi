# Diario de avance

Registro fechado del trabajo: qué hice, qué encontré y **por qué** tomé cada decisión. Una entrada por sesión.

---

## 2026-12-22 · Fase 1: exploración de proveedores y compras

**Objetivo de hoy:** entender las dos primeras hojas del archivo antes de abrir Power Query.

**Lo que hice:**

- Publiqué el repositorio con la estructura del caso y el brief del cliente.
- Exploré MAESTRO_PROVEEDORES (187 filas) y COMPRAS_RECEPCION (28.557 filas) en Excel, columna por columna.
- En cada hoja respondí lo mismo: qué es una fila, cuál es la clave, si se repite y qué columnas vienen sucias.
- Dejé los hallazgos en [exploracion_datos.md](exploracion_datos.md).

**Lo que encontré:**

- **Cambio de unidad:** los pesos están en quintales hasta junio de 2024 y en kilos desde el 01/07/2024, en la misma columna.
- **Compras contadas de más:** 174 filas por USD 854.511,48. Son 63 copias exactas, 47 compras migradas entre sistemas y 64 tickets anulados.
- **Código de proveedor escrito de 5 formas:** sin limpiar se cuentan 930 proveedores; en realidad son 186.
- **Tres proveedores venden y no están en el maestro:** PRV-0141, PRV-0152 y PRV-0167, con 316 compras.
- **Cuatro códigos repetidos en el maestro:** dos son copias exactas y dos tienen datos distintos.

**Decisiones y por qué:**

- **Convertir todos los pesos a kilos** (1 qq = 45,36 kg). Lo comprobé con Total ÷ Precio: la relación da 1 en los tickets T- y 45,36 en los REC-.
- **Excluir las compras migradas (REC-24-M) y las anuladas (-A).** Quitar duplicados no las detecta, porque cambian el ticket o la unidad.
- **No borrar las compras de los 3 proveedores sin ficha.** La compra existe; lo que falta es el registro.
- **No rellenar las 32 hectáreas vacías.** Son intermediarios: compran y revenden, no tienen finca.
- **Recalcular 14 precios con un dígito de más** usando el total, y no cortar a ojo: 458,86 es real y 479,8 no.

**Preguntas para el cliente:**

- ¿Confirma que los pesos pasaron de quintales a kilos el 01/07/2024?
- ¿Quiénes son PRV-0141, PRV-0152 y PRV-0167?
- En Georreferenciado, ¿vacío significa "No" o "no se sabe"?
- ¿"Comerciante" es lo mismo que "Intermediario", y "Fresco" lo mismo que "Baba"?
- ¿Cuáles son los datos correctos de PRV-0035 y PRV-0121?

**Pendiente para la próxima sesión:**

- [ ] Explorar PROCESO_LOTES
- [ ] Explorar ANALISIS_CALIDAD
