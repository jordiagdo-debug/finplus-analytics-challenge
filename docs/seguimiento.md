# Seguimiento técnico — FinPlus Analytics Challenge (`entorno`)

## 1. Estado de ramas y PRs
- `lucas-etl` (`notebooks/01_ETL.ipynb`): mergeado en `develop` (verificado en `entorno` tras `712fdc9..e165673`).
- `javier-eda` (`notebooks/02_EDA.ipynb`): mergeado en `develop` (verificado en `entorno` tras `712fdc9..e165673`).
- `pablo-ml` (`notebooks/03_Machine_Learning.ipynb`): mergeado en `develop` (verificado en `entorno` tras `712fdc9..e165673`).
- `entorno` (`README.md`, `docs/seguimiento.md`): actualizada con `origin/develop`; pendiente PR de cierre hacia `develop`.

## 2. Controles realizados y resultados comprobados
- **Volumen y join (ETL):** revisar salidas ejecutadas en `01_ETL.ipynb` (referencia: 162.977 filas en `CLIENTS`, 1.724.854 en `BEHAVIOURAL` y 162.977 clientes únicos tras el `left join`).
- **Calidad y esquema:** comprobar renombrado de `CREDICT_CARD_BALANCE` a `CREDIT_CARD_BALANCE`, duplicados exactos, nulos y anti-join (`0` esperados).
- **Rutas Docker:** verificar `DATA_PATH = "/home/jovyan/data/"` en los tres notebooks.
- **Variable objetivo (ML):** comprobar reparto en `03_Machine_Learning.ipynb` (referencia: `0` = 149.741 / 91,88 %; `1` = 13.236 / 8,12 %).
- **Seguridad del repositorio:** confirmar ausencia de CSV originales, Parquet generados, credenciales o datos identificativos.

## 3. Incidencias encontradas
- [Rellenar con nulos relevantes, duplicados, discrepancias con `Data_Dictionary.xlsx` o fallos al reproducir].

## 4. Decisiones del equipo
- No versionar CSV originales ni Parquet derivados en GitHub; regenerarlos desde `01_ETL.ipynb`.
- Conservar nulos en `PAGO_MEDIO` y `SALDO_MEDIO` tras el `left join` (ausencia de registro ≠ importe cero).
- Revisar disponibilidad temporal de `DATE` frente a `NON_COMPLIANT_CONTRACT` antes de entrenar modelos para evitar fuga de datos.

## 5. Tareas pendientes
- Confirmar codificación exacta de `NON_COMPLIANT_CONTRACT` en `Data_Dictionary.xlsx` y validar ausencia de leakage temporal.
- Ejecutar la fase de Machine Learning (baseline, validación y métricas — Checkpoint 5).
- Desarrollar el dashboard ejecutivo (mínimo 4 KPIs y 5 visualizaciones — Checkpoint 6) y preparar la defensa de 10 minutos (Checkpoint 7).

## Checkpoint 5 - Machine Learning

| Tarea | Responsable | Estado |
|---|---|---|
| Preparación de datos para ML | Lucas | Completada |
| Entrenamiento de modelos | Pablo | Completada |
| Evaluación de modelos | Pablo | Completada |
| Interpretación de resultados | Javier | Completada |
| Revisión e integración | Jordi | Completada |
| Dashboard | Jordi | Completada |
| Entrega final | Todos | Pendiente |