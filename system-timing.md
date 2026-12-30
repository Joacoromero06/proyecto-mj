# System Timing
Analisis de herramientas CLI para explorar el estado del sistema en general analizando metricas temporales que nos dispone Linux.

---

## /proc/pressure
Mide time-lost-waiting (tiempo perdido esperando un recurso), metrica: PSI

El sistema calcula la metrica en archivos separados en el directorio `pressure`

| nro-linea | File: io-cpu-irq-memory | 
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
CPU y domain-group estaditicas que el kernel computa, para activar: `sysctl kernel.sched_schedstats=1`

| nro-linea | File: schedstat | 
| :--- | ---: |
| 1 | version x # 17 es la actual |
| 2 | timestamp x |  
| 3 | cpu<N> 1 2 3 4 5 6 7 8 9 |
| 4 | domain<N> <name> <cpumask> # indicates over which cpu works # 50 long values |

| estadistica-cpu | significado |
| :--- | ---: |
| 1 | # `sched_yield()` |
| 2 | contador legacy de array expiration en el O(1) scheduler |
| 3 | # schedule() |
| 4 | # schedule() dejo el procesador idle | 
| 5 | # try_to_wake_up() | 
| 6 | # try_to_wake_up() en el procesador local | 
| 7 | +t running in this processor |
| 8 | +t waiting to run tasks |
| 9 | # time slices runned | 

| estadistica-domain | significado (<state> := busy \| idle \| newly idle ) |
| :--- | ---: | 
| 1 | # `sched_balance_rq()` when `<state>` |
| 2 | # `sched_balance_rq()` chequeo y no necesitaba balanceo when `<state>` |
| 3 | # `sched_balance_rq()` intento mover +tasks y fallo when `<state>` |
| 4 | + imbalance de carga when `<state>` |
| 5 | + imbalance de utiliacion when `<state>` |
| 6 | + imbalance debido a #tasks when `<state>` |
| 7 | + imbalance debido a misfit when `<state>` |
| 8 | # `detach_task()` when `<state>` |
| 9 | # `detach_task()` a pesar de que la task era *cache-hot* when `<state>` |
| 10 | # `sched_balance_rq() no encontro *rq-busier* while `<state>` | 
| 11 | # encontro una *rq-busier* while `<state>`, pero no un *group-busier* |



