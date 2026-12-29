<p align="center">
  <img src="assets/bootcamp-header.svg" alt="Bootcamp JavaScript ES2023" width="800">
</p>

<p align="center">
  <a href="https://github.com/ergrato-dev/bc-javascript-es2023-cf/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-CC%20BY--NC--SA%204.0-lightgrey.svg" alt="License CC BY-NC-SA 4.0"></a>
  <a href="#"><img src="https://img.shields.io/badge/semanas-34-yellow.svg" alt="34 Semanas"></a>
  <a href="#"><img src="https://img.shields.io/badge/horas-272-orange.svg" alt="272 Horas"></a>
  <a href="#"><img src="https://img.shields.io/badge/JavaScript-ES2023-F7DF1E?logo=javascript" alt="JavaScript ES2023"></a>
</p>

<p align="center">
  <a href="README_EN.md"><img src="https://img.shields.io/badge/🇺🇸_English-0969DA?style=for-the-badge&logoColor=white" alt="English Version"></a>
</p>

---

> 🚧 **En construcción: 10 de 34 semanas publicadas.** Hoy están disponibles las semanas 01 a 10; el resto está pendiente y su temario puede cambiar.

## 📋 Descripción

Bootcamp intensivo de **34 semanas (~8.5 meses)** enfocado en el dominio de JavaScript moderno (ES2023). Diseñado para llevar a estudiantes de cero a desarrollador JavaScript Junior, con énfasis en código limpio, mejores prácticas y proyectos del mundo real.

> 🏛️ **Política de Dominios Únicos (Anticopia)**: Cada aprendiz trabaja sobre un dominio de negocio único asignado por el instructor (Biblioteca, Farmacia, Gimnasio, etc.). Esto garantiza implementaciones originales y previene la copia entre compañeros.

### 🎯 Objetivos

Al finalizar el bootcamp, los estudiantes serán capaces de:

- ✅ Dominar las características modernas de JavaScript (ES2023)
- ✅ Trabajar con programación asincrónica (Promises, async/await)
- ✅ Manipular el DOM y gestionar eventos de manera efectiva
- ✅ Consumir y trabajar con APIs REST usando Fetch API
- ✅ Aplicar programación funcional y patrones modernos
- ✅ Escribir tests automatizados con Jest
- ✅ Implementar clean code y mejores prácticas
- ✅ Construir aplicaciones completas y complejas con JavaScript puro

### 🚀 ¿Por qué JavaScript Moderno?

> **JavaScript moderno desde el día 1** - Sin historia pre-ES2023, solo las mejores prácticas actuales.

Este bootcamp se enfoca exclusivamente en JavaScript ES2023 y características modernas. No perdemos tiempo en sintaxis antigua o patrones obsoletos. Los estudiantes aprenden directamente las herramientas y técnicas que usarán en el mundo profesional.

---

<!-- uso-ia:inicio -->
## 🤖 Uso de IA e integridad académica

> [!IMPORTANT]
> **Puedes usar IA, pero es obligatorio declararla y citarla.** Toda entrega incluye un archivo
> `USO-IA.md`, también si no usaste IA. Sin esa declaración, la entrega no se evalúa. Ocultar el uso de
> IA se trata como plagio.

- 📜 [Política de uso de IA](docs/uso-de-ia.md): qué se declara, cómo se cita y cómo afecta la evaluación.
- 📝 [Plantilla `USO-IA.md`](docs/plantillas/USO-IA.md): cópiala en cada entrega.

Este material se elaboró con asistencia de IA generativa. El autor del bootcamp responde por su contenido.
<!-- uso-ia:fin -->

---

## 🗓️ Estructura del Bootcamp

|                   Etapa                   | Semanas | Horas | Temas Principales                                                                  |
| :---------------------------------------: | :-----: | :---: | ---------------------------------------------------------------------------------- |
| **Etapa 0** — Fundamentos de Programación |  1–10   |  80h  | console.log, tipos, variables, condicionales, bucles, funciones, arrays, objetos   |
|     **Etapa 1** — Fundamentos ES2023      |  11–22  |  96h  | Destructuring, clases, módulos ES, métodos modernos de array, Proxies, Generadores |
|    **Etapa 2** — Intermedio + Avanzado    |  23–34  |  96h  | Async/Await, Fetch API, DOM, Testing con Jest, Patrones de diseño, Clean Code      |

**Total: 34 semanas** | **~272 horas** de formación intensiva

---

## 📚 Contenido por Semana

Cada semana incluye:

```
bootcamp/week-XX/
├── README.md                 # Descripción y objetivos
├── rubrica-evaluacion.md     # Criterios de evaluación
├── 0-assets/                 # Imágenes y diagramas
├── 1-teoria/                 # Material teórico
├── 2-practicas/              # Ejercicios guiados
├── 3-proyecto/               # Proyecto semanal
├── 4-recursos/               # Recursos adicionales
│   ├── ebooks-free/
│   ├── videografia/
│   └── webgrafia/
└── 5-glosario/               # Términos clave
```

### 🔑 Componentes Clave

- 📖 **Teoría**: Conceptos fundamentales con ejemplos del mundo real
- 💻 **Práctica**: Ejercicios progresivos y proyectos hands-on
- 📝 **Evaluación**: Evidencias de conocimiento, desempeño y producto
- 🎓 **Recursos**: Glosarios, referencias y material complementario

---

## 🛠️ Stack Tecnológico

| Tecnología  | Versión | Uso                         |
| ----------- | ------- | --------------------------- |
| JavaScript  | ES2023  | Lenguaje principal          |
| Jest        | 29+     | Testing y TDD               |
| ESLint      | 8+      | Linting y calidad de código |
| Prettier    | 3+      | Formateo de código          |
| Live Server | -       | Desarrollo local            |
| Git         | 2.30+   | Control de versiones        |

**Gestores de paquetes**: `pnpm` o `yarn` (❌ NO usar npm)

---

## 🚀 Inicio Rápido

### Prerrequisitos

- **Node.js** 24 LTS (recomendado para herramientas de desarrollo)
- **Git** para control de versiones
- **VS Code** (recomendado) con extensiones incluidas
- Navegador moderno (Chrome, Firefox, Edge)

### 1. Clonar el Repositorio

```bash
git clone https://github.com/ergrato-dev/bc-javascript-es2023-cf.git
cd bc-javascript-es2023-cf
```

### 2. Instalar Extensiones de VS Code

```bash
# Abrir en VS Code
code .

# Las extensiones recomendadas aparecerán automáticamente
# O ejecutar: Ctrl+Shift+P → "Extensions: Show Recommended Extensions"
```

### 3. Navegar a la Semana Actual

```bash
cd bootcamp/week-01
```

### 4. Seguir las Instrucciones

Cada semana contiene un `README.md` con instrucciones detalladas.

---

## 📊 Metodología de Aprendizaje

### Estrategias Didácticas

- 🎯 **Aprendizaje Basado en Proyectos (ABP)**
- 🧩 **Práctica Deliberada**
- 🔄 **Coding Challenges**
- 👥 **Code Review entre pares**
- 🎮 **Live Coding**

### Distribución del Tiempo (8h/semana)

- **Teoría**: 2-2.5 horas
- **Prácticas**: 3-3.5 horas
- **Proyecto**: 2-2.5 horas

### Evaluación

Cada semana incluye tres tipos de evidencias:

1. **Conocimiento 🧠** (30%): Cuestionarios y evaluaciones teóricas
2. **Desempeño 💪** (40%): Ejercicios prácticos en clase
3. **Producto 📦** (30%): Entregables evaluables (proyectos funcionales)

**Criterio de aprobación**: Mínimo 70% en cada tipo de evidencia

---

## 🤝 Forks Educativos

Este contenido se distribuye bajo **CC BY-NC-SA 4.0**: puedes usarlo, adaptarlo y redistribuirlo libremente con fines educativos, siempre que:

- Des crédito al autor original
- No lo uses con fines comerciales
- Compartas cualquier derivado bajo la misma licencia

Para reportar errores o sugerencias: [GitHub Issues](https://github.com/ergrato-dev/bc-javascript-es2023-cf/issues)

---

## 📞 Soporte

- 📧 Email: [tu-email@ejemplo.com](mailto:tu-email@ejemplo.com)
- 💬 Discussions: [GitHub Discussions](https://github.com/ergrato-dev/bc-javascript-es2023-cf/discussions)
- 🐛 Issues: [GitHub Issues](https://github.com/ergrato-dev/bc-javascript-es2023-cf/issues)

---

## 📄 Licencia

Este proyecto está bajo la licencia **Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)** — ver el archivo [LICENSE](LICENSE) para más detalles.

[![CC BY-NC-SA 4.0](https://licensebuttons.net/l/by-nc-sa/4.0/88x31.png)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

## 🏆 Agradecimientos

- [MDN Web Docs](https://developer.mozilla.org/) - Por la mejor documentación de JavaScript
- [JavaScript.info](https://javascript.info/) - Por tutoriales excelentes
- [TC39](https://tc39.es/) - Por evolucionar JavaScript
- Comunidad JavaScript - Por los recursos y ejemplos
- Todos los contribuidores

---

## 📚 Documentación Adicional

- [🤖 Instrucciones de Copilot](.github/copilot-instructions.md)
- [📖 Plan de Estudios](docs/plan-estudios.md)
- [📋 Guía de Desarrollo de Contenidos](docs/guia-desarrollo-contenidos.md)

---

## ⚠️ Exención de Responsabilidad

Este repositorio y todo su contenido se proporcionan **"tal cual"** con fines **exclusivamente educativos**.

- El material de este bootcamp es de carácter formativo. El autor y los colaboradores **no garantizan** resultados específicos de aprendizaje, empleo o desempeño profesional derivados del uso de este contenido.
- Los ejemplos de código incluidos tienen propósito didáctico. **No deben usarse directamente en entornos de producción** sin la revisión y adaptación adecuadas.
- Las referencias a herramientas, librerías, servicios externos o recursos de terceros se incluyen únicamente como orientación. El autor **no se responsabiliza** por cambios, interrupciones o contenidos de dichos recursos externos.
- El autor **no asume ninguna responsabilidad** por daños directos, indirectos, incidentales o consecuentes derivados del uso o la imposibilidad de uso de este material.
- El uso de este repositorio implica la aceptación de los términos de la [licencia CC BY-NC-SA 4.0](LICENSE) bajo la cual se distribuye.

> Este proyecto es independiente y **no está afiliado, patrocinado ni respaldado** por ninguna empresa tecnológica mencionada en el contenido (Mozilla, Google, Microsoft, etc.).

---

<p align="center">
  <strong>🎓 Bootcamp JavaScript Moderno (ES2023)</strong><br>
  <em>De cero a desarrollador JavaScript Junior en ~8.5 meses</em>
</p>

<p align="center">
  <a href="bootcamp/week-01-que-es-programar">Comenzar Semana 1</a> •
  <a href="docs">Ver Documentación</a> •
  <a href="https://github.com/ergrato-dev/bc-javascript-es2023-cf/issues">Reportar Issue</a>
</p>

<p align="center">
  Hecho con ❤️ para la comunidad de desarrolladores
</p>
