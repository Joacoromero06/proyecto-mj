# System Timing
Analisis de herramientas CLI para explorar el estado del sistema en general analizando metricas temporales que nos dispone Linux.

---

## /proc/pressure
Mide time-lost-waiting (tiempo perdido esperando un recurso), metrica: PSI

El sistema calcula la metrica en archivos separados en el directorio `pressure`

| nro-linea | File: io | 
| :--- | ---: |
| 1 | some avg10=x.xx avg60=x.xx avg300=x.xx total=y |
| 2 | full avg10=x.xx avg60=x.xx avg300=x.xx total=y |

---

some: "al menos una tarea fue estancada"
full: "todas las tareas no-idle (activas) estuvieron estancadas al mismo tiempo"
avgTIME: "porcentaje de tiempo estancado dentro de los ultimos TIME segundos"
total: "microseconds acumulados desde el inicio"

--- 

## /proc/schedstat

| nro-linea | File: io | 
| :--- | ---: |
| 1 | some avg10=x.xx avg60=x.xx avg300=x.xx total=y |
| 2 | full avg10=x.xx avg60=x.xx avg300=x.xx total=y |



