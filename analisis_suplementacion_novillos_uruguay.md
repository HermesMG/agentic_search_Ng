# Suplementación de novillos en campo natural (norte de Uruguay, agosto) — Análisis y auditoría del reporte generado por la app

## 1. Pregunta original

> Quiero saber, si, en agosto, en un campo natural del norte de Uruguay, con novillos de 330 kgs, es más conveniente suplementar con un complemento proteico (22% de proteína, 25% de cloruro de sodio, consumo estimado 0.25% del PV/día) o con afrechillo de arroz al 0.7% diario promedio en suministro semanal.

## 2. Pregunta ampliada (con precios)

> He leído el informe, y la frase clave parece ser: "The optimal strategy depends on pasture quality, supplement prices, and production goals." Con pastura de disponibilidad y calidad media, precio el afrechillo de arroz de 250 dólares por tonelada y del suplemento proteico de 410 dólares por tonelada, y como objetivo maximizar la ganancia diaria (con suministro tal como se describió: el suplemento proteico con consumo limitado por la sal, y el afrechillo de arroz en suplemento semanal equivalente al 0.7% del peso vivo), ¿cuál de los dos es más ventajoso?

---

## 3. Respuesta correcta (verificada por Claude Opus 4.8, vía fallback desde Fable)

**El afrechillo de arroz es la opción más ventajosa para maximizar ganancia diaria**, dada una pastura de calidad media y los precios indicados.

### Cálculo paso a paso

| | Complemento proteico | Afrechillo de arroz |
|---|---|---|
| Tasa de consumo | 0.25% PV/día | 0.7% PV/día |
| Consumo/día (330 kg) | 0.0025 × 330 = **0.825 kg** | 0.007 × 330 = **2.31 kg** |
| Consumo/semana | — | 2.31 × 7 = **16.17 kg/semana** |
| Precio | 410 USD/tonelada | 250 USD/tonelada |
| Precio/kg | 410/1000 = **$0.41** | 250/1000 = **$0.25** |
| Costo/día | 0.825 × 0.41 ≈ **$0.34** | 2.31 × 0.25 ≈ **$0.58** |

Diferencia: el afrechillo cuesta **≈ $0.24/día más** (≈ $1.68/semana más).

### Por qué el afrechillo gana pese al mayor costo

- El 25% de NaCl en el complemento proteico **no es alimento**, es un limitador de ingesta: de los 0.825 kg/día, **0.206 kg/día son sal pura**. El alimento efectivo es solo ~0.62 kg/día, con ~0.18 kg de proteína cruda suplementaria/día.
- El afrechillo, a 2.31 kg/día (~13% PC, ~2.6 Mcal EM/kg), aporta **más proteína total** (~0.30 kg PC/día) **y varias veces más energía** (~6 Mcal/día vs. ~1–1.5 Mcal/día del complemento).
- En pastura de **calidad media**, la energía —no la proteína— suele ser el nutriente primero limitante para ganancia de peso. Los "proteinados" con sal como limitador de consumo rinden mejor en forraje muy pobre/dormido, donde la proteína sí es limitante.
- Cubrir el sobrecosto de $0.24/día del afrechillo requiere solo un incremento marginal de ganancia (con un valor de kg vivo de referencia ~$1.6–2.5, el punto de equilibrio ronda 0.10–0.15 kg/día adicionales) — umbral que su mayor aporte energético debería superar con holgura.

### Limitación honesta

El propio informe original **no da ADG (ganancia diaria) para ninguna de las dos opciones de forma utilizable**: cita "hasta 28 kg sobre controles sin suplementar" para el afrechillo, pero **sin especificar el período de tiempo**, y no da ninguna cifra de performance para el complemento proteico. La conclusión anterior asume una duración de invierno plausible y un precio de referencia del kg vivo — supuestos razonables, no datos directos de las fuentes citadas.

---

## 4. Auditoría de errores en el reporte original generado por la app

1. **Nunca hace el cálculo que la pregunta requiere.** La frase "*The optimal strategy depends on pasture quality, supplement prices, and production goals*" es un esquive — no hay kg/día, costo/kg, ni costo/día en ningún lugar del reporte.

2. **El dato "28 kg" es inutilizable tal como está citado.** No tiene período de tiempo asociado, por lo que no puede convertirse en ganancia diaria — y aun así se usa como la evidencia central de la performance del afrechillo.

3. **Numeración de citas contradictoria.** El texto cita a Clariget et al. (2016) como fuente "[5]" y la describe como revisada por pares, pero en la lista de referencias Clariget es en realidad **[2]**, y **[5]** es un artículo de Engormix (blog, no revisado por pares). El reporte confunde ambas fuentes repetidamente.

4. **La fuente de Clariget no corresponde al caso.** Es un estudio sobre **vacas de carne** (no novillos de 330 kg) y evalúa afrechillo de arroz **combinado con glicerina cruda** — no afrechillo solo, como pide la pregunta. El reporte nunca señala este desajuste.

5. **Nunca resta la sal del complemento proteico.** Trata los 0.825 kg/día como si fueran alimento completo, cuando el 25% (0.206 kg/día) es cloruro de sodio puro, lo que sobreestima el aporte nutricional real del complemento.

6. **Contradicción de manejo.** El reporte describe el afrechillo como suministrado vía "autoconsumo" (regulado por el comportamiento del animal), cuando la pregunta especifica un **suministro fijo semanal equivalente al 0.7% PV/día promedio** — un manejo controlado, no autorregulado.

7. **Conclusión que evade su propia evidencia.** El reporte dice que el afrechillo es mejor "cuando la energía es limitante" y el complemento proteico "cuando la proteína es limitante", pero nunca establece cuál condición aplica a pastura de calidad media en agosto — dejando la decisión sin resolver pese a tener, en sus propias fuentes, evidencia que apunta al afrechillo.

8. **Referencias recicladas y título cortado.** La misma fuente (Cozzolino 2000) aparece como [1], [6] y [9], y su título aparece truncado a media frase ("*Los suplementos utilizados en el Uruguay - para su empleo en*").

9. **Valor energético sin respaldo ni comparabilidad.** Se da "~2.6 Mcal/kg" para el afrechillo sin aclarar si es integral o desgrasado (difieren sustancialmente), y la energía del complemento proteico queda como "Variable" — es decir, el nutriente más relevante para la pregunta (energía, ligada a ganancia) nunca se cuantifica para ninguna de las dos opciones.

---

## 5. Por qué esta app comete este tipo de error (arquitectura del pipeline)

1. **Ningún agente tiene calculadora ni ejecución de código.** `research_agent` solo cuenta con `tavily_search_tool`, `arxiv_search_tool` y `wikipedia_search_tool`; `writer_agent` y `editor_agent` **no tienen ninguna tool**. Toda la aritmética (conversión % PV → kg, precio/tonelada → precio/kg, costo/día) se genera como texto libre en una sola pasada del modelo — exactamente donde los LLMs, sobre todo los económicos, cometen errores.

2. **Modelos deliberadamente baratos.** El pipeline usa `gpt-4.1-mini` (research/writer/editor) y `o4-mini` (planner) — la propia interfaz de la app lo advierte: *"two lower-cost openAI models that are not as powerful as the latest OpenAI, Anthropic, or Gemini models... your mileage may vary"*. No están optimizados para razonamiento cuantitativo encadenado con conversiones de unidades.

3. **Ningún prompt exige mostrar el trabajo o verificar cifras.** Ni `research_agent`, ni `writer_agent`, ni `editor_agent` tienen instrucciones tipo "muestra cada paso de cálculo" o "verifica cada cifra antes de incluirla en el texto". El editor solo dice *"verify technical accuracy (to the extent possible based on context)"* — vago, sin checklist de aritmética.

4. **El planificador no contempla un paso de "cálculo".** `planner_agent` fuerza un contrato fijo de pasos (Tavily → arXiv → investigar/redactar/revisar → reporte final markdown), sin ningún tipo de paso dedicado a "resolver la comparación cuantitativa paso a paso, mostrando unidades". Cuando la pregunta exige matemática precisa, ésta nunca se convierte en un paso explícito y verificable — se diluye dentro de la prosa del `writer_agent`.

5. **Sin validación cruzada de citas ni de correspondencia fuente-pregunta.** El pipeline confía ciegamente en lo que devuelve `research_agent`, sin ningún paso que verifique que la numeración de citas en el texto coincida con la lista de referencias, ni que la población/tratamiento del estudio citado (vacas vs. novillos, con/sin glicerina) corresponda realmente a la pregunta.

6. **Sin bucle de corrección.** Aunque el editor "notara" un problema numérico o de citas, la arquitectura no tiene un paso de retroalimentación hacia `writer_agent` para recalcular o corregir — el flujo es estrictamente lineal, según la lista fija de pasos generada por el planificador al inicio.

**En síntesis:** es un pipeline diseñado para síntesis narrativa de investigación (no para resolver problemas de optimización numérica), construido sobre modelos económicos sin herramientas de cálculo ni verificación cruzada — por diseño, no por accidente, falla en preguntas como ésta que exigen aritmética precisa y verificación de fuentes.

---

*Documento generado a partir de: reporte original de la app (task `c12cc33f-1306-4b10-be11-be5a3c2b43a1`), auditoría de cálculo y respuesta correcta por Claude Opus 4.8 (fallback desde Claude Fable 5, que rechazó la solicitud por clasificación de seguridad), y análisis de arquitectura del pipeline (`main.py`, `src/planning_agent.py`, `src/agents.py`, `src/research_tools.py`).*
