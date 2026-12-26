# Casto Gil

**Backend & Full Stack Developer Jr.** · Buenos Aires, Argentina (UTC−3) · Disponible para trabajo remoto

[Portfolio en español](https://casto-gil-portfolio.vercel.app/es) · [Portfolio in English](https://casto-gil-portfolio.vercel.app/en) · [LinkedIn](https://www.linkedin.com/in/castogil) · [Correo](mailto:casto782@gmail.com)

Desarrollo **APIs REST e integraciones** con Java, Spring Boot, Node.js y TypeScript. Automatizo flujos con n8n e integro IA local con Ollama. Trabajo en proyectos freelance para clientes de ingeniería y consultoría mientras curso la Tecnicatura Universitaria en Programación en la UTN.

## Proyectos destacados

### [WhatsApp Lead Qualification Bot](https://github.com/CastoGil/whatsapp-lead-qualification-bot) · IA local y automatización

¿Cómo resumir una consulta sin compartir toda la conversación con un modelo? El bot registra el avance en **nueve estados**. Un proceso en segundo plano envía a **n8n** solo dos opciones del menú. **Ollama** ejecuta Qwen 2.5 en CPU y devuelve un resumen y una pregunta que el asesor revisa en React. Si la respuesta no pasa la validación, el panel muestra una plantilla identificada.

**Node.js · TypeScript · MongoDB · React · Ollama · n8n · Docker Compose · GitHub Actions**

Verifiqué **19 pruebas automatizadas** y una prueba adicional con Docker Compose que confirmó la persistencia de una respuesta real de Ollama en MongoDB. La demo usa datos ficticios y funciona sin claves de APIs pagas. Pendiente de producción.

[Ver caso técnico](https://casto-gil-portfolio.vercel.app/es/proyectos/whatsapp-lead-qualification-bot) · [Ejecutar la demo local](https://github.com/CastoGil/whatsapp-lead-qualification-bot#readme) · [Ver pruebas e integración](https://github.com/CastoGil/whatsapp-lead-qualification-bot/actions/runs/51985924171)

### [Contraplano](https://github.com/CastoGil/contraplano) · Control de cambios en obra

Cuando dos personas editan una observación sobre un plano, ¿cómo se evita que una sobrescriba el trabajo de la otra? La API compara la versión recibida con la guardada. Si la edición quedó desactualizada, responde con `HTTP 409` para que el usuario recargue los cambios.

**Java 25 · Spring Boot · JPA · MySQL · React · JUnit**  
Proyecto freelance en desarrollo. Se ejecuta localmente. [Ver caso técnico](https://casto-gil-portfolio.vercel.app/es/proyectos/contraplano)

### [E-commerce End-to-End](https://github.com/CastoGil/ecommerce-end-to-end) · Pagos y calidad de API

Conecté autenticación por roles, carrito persistente y Stripe Checkout. Documenté la API con OpenAPI y escribí pruebas para usuarios, productos y carrito.

**Node.js · Express · MongoDB · Passport · JWT · Stripe**  
Proyecto formativo. [Ver pruebas](https://github.com/CastoGil/ecommerce-end-to-end/tree/main/test) · [Ver caso técnico](https://casto-gil-portfolio.vercel.app/es/proyectos/ecommerce-end-to-end)

## Cómo trabajo

- **Calidad.** Pruebo APIs con Postman, JUnit y MockMvc en Java, y con Mocha, Chai y Supertest en Node.js.
- **IA en el desarrollo.** Uso ChatGPT para analizar requisitos y depurar código. Exploro Claude para revisar alternativas de diseño. Verifico los cambios con pruebas y revisión propia.
- **En formación.** Estudio cómo evaluar respuestas de modelos de lenguaje y diseñar agentes.

<details>
<summary><strong>English profile</strong></summary>

I'm a junior backend and full-stack developer based in Buenos Aires, open to remote work. I build REST APIs and integrations with Java, Spring Boot, Node.js and TypeScript while studying programming at UTN.

- [WhatsApp Lead Qualification Bot](https://github.com/CastoGil/whatsapp-lead-qualification-bot) uses n8n and Ollama to generate advisor briefs from two menu selections. GitHub Actions verified 19 automated tests and a Docker Compose integration check with MongoDB. Local demo, pending production launch. [Test run](https://github.com/CastoGil/whatsapp-lead-qualification-bot/actions/runs/51985924171)
- [Contraplano](https://casto-gil-portfolio.vercel.app/en/proyectos/contraplano) protects construction drawing annotations from stale edits. In development, running locally.
- [E-commerce End-to-End](https://casto-gil-portfolio.vercel.app/en/proyectos/ecommerce-end-to-end) combines role-based access, Stripe Checkout, OpenAPI documentation and API tests.

I use AI tools to support debugging and code review, then verify changes with tests. I’m studying model evaluation and agent design.

</details>

<details>
<summary>Otros repositorios · More work</summary>

[Autenticación con GitHub OAuth](https://github.com/CastoGil/auth-github-jwt-cookie) · [API REST en Java](https://github.com/CastoGil/rest-api-java) · [Prácticas web de la UTN](https://github.com/CastoGil/programacion-web-practicas-utn) · [Food Store](https://github.com/CastoGil/food-store-programacionIII)

</details>
