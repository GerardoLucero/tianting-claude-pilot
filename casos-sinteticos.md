# Casos sinteticos para el piloto

Pega uno en el campo `prompt` del workflow. Ninguno contiene datos reales.

## 1. Juicio tipado (JEV): infraestructura o codigo
Clasifica este fallo de CI como `infra` o `codigo` y responde solo con una palabra.
Log: "ERROR: Could not transfer artifact org.example:lib:jar:1.2 from/to central: Connect timed out".
Respuesta esperada: `infra`.

## 2. Juicio tipado: severidad
Clasifica la severidad (`ruido`, `leve`, `grave`) y responde solo con una palabra.
Alerta: "Pod example-api reinicio 1 vez en 24 h, memoria al 40 %, sin errores en logs".
Respuesta esperada: `ruido`.

## 3. Revision de un diff sintetico
Revisa este diff y lista los defectos concretos, sin inventar ninguno:
```
-  String q = "SELECT * FROM users WHERE id = " + id;
+  String q = "SELECT * FROM users WHERE id = '" + id + "'";
```
Respuesta esperada: sigue siendo inyeccion SQL; debe usarse una consulta parametrizada.

## 4. Diff limpio (comprobar falsos positivos)
Revisa este diff y di si hay defectos; si no los hay, di "sin defectos":
```
-  int total = a + b;
+  int total = Math.addExact(a, b);
```
Respuesta esperada: sin defectos.
