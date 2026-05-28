# Calculadora de Neto · Independientes Colombia 2026

Calculadora web para estimar el salario neto de trabajadores independientes en Colombia bajo contrato de **prestación de servicios / honorarios**.

🔗 **Demo:** [calculadora-independientes.vercel.app](https://calculadora-independientes.vercel.app/)

---

## ¿Qué calcula?

Dado un valor de honorarios mensuales, calcula en tiempo real:

- **Seguridad Social** — Salud (12.5%) y Pensión (16%) sobre el IBC (40% del ingreso bruto, mínimo 1 SMMLV)
- **Retención en la fuente** — Tarifa plana 11% (declarante) / 10% (no declarante), o tabla progresiva del **Artículo 383 ET** donde los primeros 95 UVT van al 0%
- **ARL** — 5 clases de riesgo (0.522% al 6.960%) sobre el IBC
- **4 × 1000 (GMF)** — Gravamen a movimientos financieros
- **ReteICA** — Configurable en ‰ según municipio y código CIIU

### Deducciones adicionales (opcionales)

| Concepto | Límite |
|---|---|
| Medicina prepagada | Máx. 16 UVT/mes ($837.984) |
| Intereses crédito de vivienda | Máx. 100 UVT/año |
| Dependientes | 10% del ingreso · máx. 32 UVT/mes |
| AFC + Pensión voluntaria | Máx. 30% del ingreso |
| Exención 25% laboral (Art. 206 ET) | Máx. 65.8 UVT/mes · solo con Art. 383 |

---

## Valores de referencia 2026

| Indicador | Valor | Norma |
|---|---|---|
| UVT | $52.374 | Resolución 000238 dic. 2025 |
| SMMLV | $1.750.905 | Decreto 1469/2025 |
| Auxilio de transporte | $249.095 | Decreto 1470/2025 |

---

## Tecnología

HTML + CSS + JavaScript vanilla. Sin dependencias ni frameworks. Un solo archivo.

---

## Uso local

```bash
# Clonar
git clone https://github.com/ingamartinez/calculadora-independientes.git
cd calculadora-independientes

# Servir (requiere Python 3)
python3 -m http.server 8080 --bind 0.0.0.0
```

Luego abrí `http://localhost:8080` en tu navegador.

---

> **Aviso:** Esta calculadora es informativa. Los resultados son estimados. Consultá un contador público para tu caso específico.
