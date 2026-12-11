# Proyecto SCY1102: Red Metropolitana · Prototipo de laboratorio

**Estado a diciembre de 2026:** un prototipo educativo reproducible con datos **100 % sintéticos**, NO un piloto validado por la Red Metropolitana de Movilidad. La captura de Streamlit muestra ejecución local. No se dispone de GPS ni validaciones bip! reales, ni actas de aceptación de cliente.

## Enlaces de trabajo del equipo

- [Repositorio GitHub](https://github.com/sutherlandfoncho/ev3-Gestion)
- [Tablero Trello: 17 tareas WBS](https://trello.com/b/047F8r72/scy1102-red-metropolitana-ep5-ep6)

Estos enlaces fueron proporcionados por el equipo; pueden requerir permisos y cambiar con el tiempo. La fotografía del tablero no prueba un historial de seguimiento semanal.

## Ejecución reproducible en Windows

1. Instalar Python 3.10+.
2. Abrir una terminal en esta carpeta e instalar dependencias: `python -m pip install -r requirements.txt`.
3. Regenerar la demostración: `python ejecutar_demo.py`.
4. Revisar el dashboard HTML en `resultado/Dashboard_DEMO_Abrir.html`.
5. Abrir la app interactiva: `python -m streamlit run app_streamlit.py`.
6. Ejecutar pruebas: `python -m unittest discover -s tests -v`.

También se incluye `INICIAR_EN_WINDOWS.bat`, opcional. El requisito <2 h es una meta para lotes futuros; la rapidez de este ejemplo no demuestra escalabilidad real.

## Evidencia verificable

- Datos: 5.792 observaciones ficticias; 4.608 para entrenamiento y 1.184 posteriores para prueba.
- Semilla fija: `1102`; periodos de datos sintéticos de enero a junio de 2026.
- Tres alternativas comparadas: horario programado, regresión Ridge y Random Forest.
- MAE programado: **4,490 min**; MAE Ridge: **1,615 min**; MAE Random Forest: **1,722 min**.
- RMSE Ridge: **2,030 min**; RMSE Random Forest: **2,153 min**.
- Brecha relativa Centro-Periferia simulada: Ridge **21,29 %**, Random Forest **18,88 %**.
- Alertas calculadas con RF: **426** (`resultado/alertas_SIMULADAS.csv`); las **457** alertas Ridge son solo una comparación calculada, no el archivo emitido por la aplicación.
- **8/8 tests aprobados** en nueva ejecución, registros en `resultado/pruebas_consola.txt`.
- Capturas originales del equipo en `../05_Evidencias/Captura_Streamlit_Equipo.png` y `../05_Evidencias/Captura_Trello_Equipo.png`.

**Precaución de interpretación:** las reglas que generan los datos también son aprendibles; esta precisión no prueba que los modelos generalicen a buses reales. La variable objetivo es *duración de viaje simulada*, no ETA en vivo de un pasajero. El umbral de MAE ≤3 minutos y el tope de brecha ≤20 % son **criterios propuestos, no aprobados**.

## Estructura del proyecto

- `ejecutar_demo.py`: ejecuta generador, preparación/modelado y dashboard.
- `src/`: generación, entrenamiento/evaluación y visualización.
- `app_streamlit.py`: dashboard Streamlit local.
- `tests/`: ocho pruebas unitarias y de consistencia.
- `datos/`: dos tablas sintéticas, no datos de personas reales.
- `resultado/`: predicciones, alertas, estadísticas, JSON y HTML.
- `EDA_Datos_SIMULADOS.ipynb`: análisis exploratorio del material ficticio.

## Antes de usar datos verdaderos

Autorizar las fuentes y finalidad; documentar sus permisos y esquema; evaluar calidad GPS, cobertura y equidad territorial; precisar la definición de ETA; ejecutar prueba temporal contra línea base; revisar medidas de privacidad y seguridad; realizar pruebas con usuarios y registrar aprobación formal. La Ley 19.628 rige actualmente y la Ley 21.719 entrará en vigencia el 15 de octubre de 2027 (fecha modificada por la Ley 21.855). Fuente: https://www.bcn.cl/leychile/Navegar?idNorma=1230520 .
