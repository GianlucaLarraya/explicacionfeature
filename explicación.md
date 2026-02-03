# Re-generacion Automatica del Analisis AI — Explicacion No Tecnica

## El problema

Hoy, cuando un usuario se registra en Dishboard, se genera un analisis AI de sus reviews una sola vez. Despues de eso, el restaurante sigue recibiendo reviews nuevas (por Google, TripAdvisor, y el QR), pero el analisis nunca se actualiza. El usuario no tiene razon para volver a la app porque siempre ve lo mismo.

## La solucion

Vamos a hacer que el analisis se actualice solo cuando se acumulan suficientes reviews nuevas. Ademas, le avisamos al usuario por email para que vuelva a ver los nuevos insights.

---

## Como funciona paso a paso

### 1. Todas las noches se corre un proceso automatico

Todos los dias a las 20:00 (hora Argentina) se ejecuta un proceso automatico que hace lo siguiente para cada restaurante conectado:

1. **Sincroniza reviews nuevas** de Google y TripAdvisor
2. **Procesa respuestas automaticas** (si el restaurante tiene esa funcion activada)
3. **Evalua si hay suficientes reviews nuevas** para justificar un nuevo analisis

### 2. El "umbral" de reviews nuevas

No regeneramos el analisis con cada review nueva — eso seria excesivo y costoso. En cambio, esperamos a que se acumulen suficientes reviews nuevas con texto (las reviews que son solo estrellas sin comentario no cuentan).

La regla es: **se necesitan al menos 15 reviews nuevas con texto, o el 15% del total de reviews del restaurante (lo que sea mayor)**.

Ejemplo: si un restaurante tiene 200 reviews con texto, necesita 30 reviews nuevas (200 x 15%) para disparar una actualizacion. Si tiene 50 reviews, el minimo de 15 aplica.

### 3. Cuando se cumple el umbral, se regenera el analisis

El sistema corre el mismo proceso de analisis que se corre durante el registro inicial: lee las reviews, las analiza con IA, identifica al staff mencionado, genera insights, y guarda todo actualizado.

Hay un limite de 300 reviews enviadas a la IA por analisis (las mas recientes). Esto es para controlar costos y mantener la calidad del analisis.

### 4. Se le avisa al usuario por email

Despues de una actualizacion exitosa, el usuario recibe un email diciendo algo como:

> "Tu restaurante recibio 35 reviews nuevas. Tu analisis fue actualizado con los nuevos insights."

Con un boton/link para entrar al dashboard.

Para no ser spam, se envia **maximo 1 email por semana** por restaurante.

### 5. El dashboard muestra la "frescura" del analisis

En el panel principal, el usuario va a ver una indicacion de cuando fue la ultima vez que se actualizo su analisis (ej: "Analisis actualizado hace 2 dias") y cuantas reviews se usaron.

Si el analisis se esta regenerando en ese momento, vera un mensaje de "Actualizando analisis...".

---

## Protecciones incluidas

- **No se pisan analisis entre si:** Si por alguna razon dos procesos intentan regenerar el analisis del mismo restaurante al mismo tiempo, solo uno lo hace. El otro se salta.
- **Si algo falla, no se pierde nada:** Si la regeneracion falla (por ejemplo, la IA no responde), el analisis anterior se mantiene intacto. Se envia un email de alerta al admin para investigar.
- **El primer analisis siempre es manual:** El proceso automatico solo actualiza analisis que ya existen. El primer analisis se genera durante el onboarding como hasta ahora.
- **Hay un tope de restaurantes por corrida:** El proceso nocturno procesa hasta 8 restaurantes por noche. Si hay mas, los restantes se procesan la noche siguiente (no se pierden, solo se retrasan un dia).

---

## Que cambia para el usuario

| Antes | Despues |
|---|---|
| El analisis se genera una vez y nunca cambia | El analisis se actualiza automaticamente cuando hay suficientes reviews nuevas |
| No hay razon para volver a la app | Recibe un email cuando hay nuevos insights |
| No sabe si el analisis esta vigente | Ve en el dashboard cuando fue la ultima actualizacion |

---

## Que NO incluye esta version

- El usuario no puede forzar una regeneracion manualmente desde el dashboard
- No se actualiza en tiempo real (si el usuario tiene la app abierta durante la regeneracion, tiene que recargar la pagina para ver el analisis nuevo)
- No se cobran creditos al usuario por las regeneraciones automaticas
- El usuario no puede configurar cada cuanto quiere que se regenere

---

## Resumen en una oracion

Dishboard va a re-analizar automaticamente las reviews de un restaurante cuando se acumulen suficientes nuevas, y le avisa al usuario por email para que vuelva a ver sus insights actualizados.
