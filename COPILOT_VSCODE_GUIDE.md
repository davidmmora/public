# 🤖 GitHub Copilot en VS Code — Guía de referencia

> Guía rápida para sacarle el máximo provecho a GitHub Copilot Pro+ en VS Code y reducir el consumo de premium requests.

---

## ⌨️ Atajos esenciales

| Atajo | Para qué sirve |
|-------|---------------|
| `Ctrl+I` | Chat inline — pregunta sobre el código seleccionado |
| `Ctrl+Shift+I` | Panel de chat lateral — como un asistente con contexto del repo |
| `Tab` | Aceptar sugerencia de autocompletado |
| `Alt+\` | Forzar sugerencia manualmente |
| `Ctrl+Enter` | Ver múltiples sugerencias a la vez |
| `Esc` | Rechazar sugerencia actual |

---

## 💬 Comandos de chat

| Comando | Para qué sirve |
|---------|---------------|
| `/fix` | Arregla el error del código seleccionado |
| `/doc` | Genera documentación del código seleccionado |
| `/tests` | Genera tests del código seleccionado |
| `/explain` | Explica qué hace el código seleccionado |
| `/new` | Crea un nuevo archivo o proyecto |
| `/newNotebook` | Crea un nuevo Jupyter Notebook |

---

## 🏷️ Participantes de chat (@menciones)

| Mención | Para qué sirve |
|---------|---------------|
| `@workspace` | Copilot entiende todo el contexto de tu proyecto |
| `@vscode` | Preguntas sobre la configuración y features de VS Code |
| `@terminal` | Ayuda con comandos de terminal |
| `@github` | Preguntas sobre GitHub (PRs, issues, repos) |

### Ejemplos prácticos
```
@workspace ¿cómo está estructurado este proyecto?
@workspace ¿dónde se maneja la autenticación?
@workspace explícame el flujo principal de la app
@terminal cómo puedo ver los logs del servidor
@vscode cómo configuro el linter
```

---

## 🆓 Modelos gratuitos vs premium (¡importante para no gastar!)

| Modelo | Costo | Ideal para |
|--------|-------|-----------|
| **GPT-4o** | ✅ Gratis | Código del día a día, preguntas generales |
| **GPT-4.1** | ✅ Gratis | Código, refactoring, explicaciones |
| **GPT-4o mini** | ✅ Gratis | Tareas simples y rápidas |
| **Claude Sonnet 4.5** | ❌ Premium request | Tareas complejas que lo requieran |
| **Claude Opus** | ❌ Premium request | Solo cuando es estrictamente necesario |

### ¿Cómo cambiar el modelo en VS Code?
1. Abre el chat (`Ctrl+Shift+I`)
2. Haz clic en el nombre del modelo (parte inferior del chat)
3. Selecciona **GPT-4o** o **GPT-4.1** para no gastar premium requests ✅

---

## 📦 Tu plan actual: Copilot Pro+

| Detalle | Valor |
|---------|-------|
| **Plan** | Copilot Pro+ |
| **Premium requests incluidos** | 1,500 / mes |
| **Costo extra por request adicional** | $0.04 USD |
| **Presupuesto extra configurado** | $10.00 (stop usage: Yes) |
| **Se reinicia** | Día 1 de cada mes |

> 💡 **Tip:** Usa modelos gratuitos (GPT-4o) para el 90% de tus tareas y reserva los premium requests (Claude) para cuando realmente necesites más potencia.

---

## 🏢 Actions minutes por cuenta

Cada cuenta y organización tiene sus propios minutos de GitHub Actions **independientes**:

| Cuenta | Minutos incluidos/mes |
|--------|-----------------------|
| davidmmora (personal) | 3,000 min |
| WeHubs-io (Team) | 3,000 min |
| Otras orgs (Team) | 3,000 min c/u |

> 💡 **Tip:** Crea y mantén tus repos dentro de las organizaciones para consumir los minutos de esas orgs en lugar de los personales.

---

## 🔥 Tips para ahorrar premium requests

1. **Usa VS Code** para preguntas de código → consume menos que hablar en github.com
2. **Cambia a GPT-4o** como modelo default en VS Code → gratis
3. **Usa `@workspace`** para dar contexto en vez de pegar código manualmente
4. **Usa `/fix`, `/doc`, `/tests`** en lugar de escribir el prompt completo
5. **Habla en github.com** solo para preguntas de estrategia, billing o configuración
6. **Activa "Auto Model Selection"** en VS Code → descuento del 10% en multiplicador

---

## 🔗 Links útiles

- [Billing y presupuestos](https://github.com/settings/billing/budgets)
- [Configuración de Copilot](https://github.com/settings/copilot)
- [Premium request analytics](https://github.com/settings/billing/premium_requests)
- [Documentación oficial de Copilot en VS Code](https://docs.github.com/en/copilot/using-github-copilot/using-github-copilot-in-visual-studio-code)

---

*Última actualización: Marzo 2026*