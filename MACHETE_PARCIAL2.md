# Machete — 2º parcial ERI (Unidades VI, VII, VIII y X)

## Mapa
| Problema | ¿Qué no se sabe? | ¿Cuándo? | ¿Quién mueve primero? |
|---|---|---|---|
| Info simétrica (VI) | nada | — | P |
| Riesgo moral (VII) | lo que A **hace** (acción) o lo que **aprende** después (info oculta) | **después** de firmar | P |
| Selección adversa (VIII) | **quién es** A (tipo) | **antes** | P, con un **menú** |
| Señalización (sólo concepto) | el tipo del informado | **antes** | **el informado**, con algo costoso (más barato para el bueno) |

**Verificable** = observable **y** probable ante un juez. Sólo eso va en un contrato → la asimetría genera **mercados incompletos**.
**PC** = que acepte (≥ Ū). **IC** = que haga lo que quiere P. **Siempre se maximiza el beneficio del principal** (con P neutral y esfuerzo fijo = minimizar E[w]).

---

## Unidad VI — Información simétrica
**Borch:** B′(x − w)/u′(w) = λ **igual en todos los resultados** → el que no le teme al riesgo lo carga.

| Caso | Contrato | Fórmula |
|---|---|---|
| P neutral, A averso | **salario fijo** | w = (Ū + v(e))² con u = √w |
| A neutral, P averso | **franquicia** w = x − k | k = E[x] − Ū − v(e) |
| Ambos aversos (CARA) | lineal w = c + bx | b = r_P/(r_P + r_A) = T_A/(T_A + T_P) |

- **PC con igualdad** (P tiene todo el poder: si le sobra algo al agente, se lo saca).
- **Elegir esfuerzo:** beneficio = E[x] − w; comparar. Continuo: p_S′(x_S − x_F) = v′/u′(w); suficiente p_S″ ≤ 0.
- **Franquicia** da incentivos sin verificar (el agente se queda con todo el resultado marginal), pero exige salarios negativos.
- **Contrato laboral = seguro:** firma neutral asegura al trabajador averso → salario fijo ante shocks → no iguala la productividad marginal en cada estado (sólo en promedio) → **rigidez salarial**.
- **Seguro (6.3):** q = L. Monopolio: u(W − P) = Ū → **P = πL + prima de riesgo**. Competencia: **P = πL**.

---

## Unidad VII — Riesgo moral
**Trade-off seguro vs. incentivos:** el salario fijo asegura pero no da incentivos; pagar según el resultado da incentivos pero el averso carga riesgo → **prima de riesgo**. Dos costos: pagar la prima **o** renunciar a e_H.

**Receta (u = √w), PC e IC con igualdad:**
- PC: pᴴu_S + (1 − pᴴ)u_F = Ū + v(e_H)
- IC: (pᴴ − pᴸ)(u_S − u_F) = Δv → **u_S − u_F = Δv/(pᴴ − pᴸ)**
- Resolver, **elevar al cuadrado**, E[w] **con pᴴ**, comparar con e_L (salario fijo simétrico).
- **Costo = E[w] − (Ū + v(e_H))² = (Δv)²/χ²**, con χ² = Σ(pᴴ − pᴸ)²/pᴴ.
- **Valor de X:** los salarios no cambian; despejar el umbral simétrico y con riesgo moral → rango ineficiente entre ambos.

**Cociente de verosimilitud r = pᴸ/pᴴ:** 1/u′(w) = λ + µ(1 − r). r < 1 premio, r > 1 castigo. Se paga lo que el resultado **informa**, no lo que vale (salario creciente sólo con MLRP).
**Holmström:** una señal extra vale **sii es informativa** sobre el esfuerzo (supervisor, clima, evaluación relativa); si no, sólo agrega riesgo.
**Señal perfecta** (pᴴ = 0 < pᴸ): castigo ahí → óptimo simétrico; el castigo nunca se aplica.
**Responsabilidad limitada** (ambos neutrales, w ≥ 0): **w_F = 0**, **w_S = Δv/(pᴴ − pᴸ)** (de la IC), la PC sobra → **renta**. Trade-off **renta vs. incentivos**.
**Info oculta:** A se entera después de firmar → estado bueno eficiente, malo distorsionado, renta en el bueno.
**Crédito:** R̂ = (p_aX_a − p_bX_b)/(p_a − p_b); por encima, proyecto riesgoso → el banco no sube la tasa → **racionamiento**; garantías alinean incentivos.
**Holmström–Milgrom:** e = B, **B\* = 1/(1 + rσ²)** (por incentivos, no por riesgo).

---

## Unidad VIII — Selección adversa
**Limones:** a precio P venden θ ≤ P, calidad media P/2. Con θ + c: **P = 2c**, venden todos si **c ≥ ½**. Con βθ: **todo o nada**, intercambio sii **β ≥ 2** (P = β/2). Lo malo expulsa a lo bueno.

**Menú con dos tipos (un principal):**
- No autoseleccionables: **el bueno imita al malo**.
- **Principio de revelación:** alcanza un contrato por tipo en el que cada uno elija el suyo.
- Se saturan **PC del malo** e **IC del bueno**.
- w_B = costo de B; w_G = costo de G + **renta** (= w_B − costo de G con e_B).
- **Sin distorsión en la cima** (e_G eficiente); **e_B < eficiente** para achicar la renta.
- Pérdida = q·renta + (1 − q)·ineficiencia. q → 0: sin distorsión; q → 1: e_B → 0.

**Competencia en seguros (Rothschild–Stiglitz):**
- Miente el **malo**. **No hay agrupador.**
- Malo: cobertura completa a su prima justa. Bueno: cobertura **parcial** con beneficio cero **y** malo indiferente.
- Si hay muchos buenos y la agrupadora le gusta más al bueno → **no hay equilibrio**.

**Instituciones correctoras:** garantías, marcas, cadenas, certificaciones, informes, franquicia voluntaria (la eligen los de bajo riesgo), seguro obligatorio (corta la espiral).

---

## Unidad X — Subastas
| Formato | Paga | Equivale a |
|---|---|---|
| Inglesa | donde se retira el penúltimo | 2º precio (valores privados) |
| Holandesa | lo que acepta | 1º precio (siempre) |
| 1º precio | su oferta | holandesa |
| 2º precio | la segunda | inglesa |

- **2º precio:** ofertar v es débilmente dominante (la oferta decide si gana, no cuánto paga).
- **1º precio (uniforme):** b = (N − 1)/N · v.
- **Recaudación esperada** = (N − 1)/(N + 1) en ambos; ganancia del ganador 1/(N + 1). (Truco: N valores dividen [0, 1] en N + 1 partes iguales.)
- **Equivalencia de la recaudación:** valores privados independientes, neutrales, simétricos, gana el que más valora, el más bajo paga 0. Falla con aversión al riesgo (gana 1º precio), asimetrías, valores correlacionados (inglesa ≥ 2º ≥ 1º), colusión.
- Vendedor averso prefiere **1º precio** (menos varianza).
- **Reserva:** extrae renta, a veces no se vende (ineficiente). r − (1 − F)/f = v₀ (uniforme: r = (1 + v₀)/2).
- **Valor común / maldición del ganador:** gana el que más sobreestimó; sobreestimación (N − 1)/(N + 1)·a; ofertar **por debajo**: 2º precio b = x − (N − 2)/N·a; Wilson θ − 1,77s. Más oferentes pueden no subir ofertas.
- **Milgrom–Weber:** publicar siempre la información del vendedor.
- **Equipos:** reparto igual → free riding; principal externo rompe el presupuesto.

---

## Errores que más bajan nota
1. No elevar al cuadrado. 2. pᴴ del lado "no se esfuerza" de la IC. 3. E[w] con pᴸ. 4. No comparar e_H con e_L al final. 5. IC del malo en el menú (es la del bueno). 6. Recalcular salarios con X. 7. Competencia en seguros: el que miente es el **malo**. 8. V o F sin justificar.
