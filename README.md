# loginAngular

> Aplicación web de **autenticación de usuarios** desarrollada con **Angular**: registro, inicio de sesión, cierre de sesión y protección de rutas.
> 
![Angular](https://img.shields.io/badge/Angular-DD0031?style=for-the-badge&logo=angular&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
<!-- [VERIFICAR] Añade o quita badges según lo que use realmente el proyecto (Firebase, Node, MySQL, Bootstrap, Material…) -->

---

## 📑 Índice

1. [Descripción](#-descripción)
2. [Demo](#-demo)
3. [Características](#-características)
4. [Tecnologías](#-tecnologías)
5. [Requisitos previos](#-requisitos-previos)
6. [Instalación](#-instalación)
7. [Configuración](#-configuración)
8. [Uso](#-uso)
9. [Estructura del proyecto](#-estructura-del-proyecto)
10. [Rutas de la aplicación](#-rutas-de-la-aplicación)
11. [Flujo de autenticación](#-flujo-de-autenticación)
12. [Scripts disponibles](#-scripts-disponibles)
13. [Tests](#-tests)
14. [Despliegue](#-despliegue)
15. [Solución de problemas](#-solución-de-problemas)
16. [Roadmap](#-roadmap)
17. [Contribuir](#-contribuir)
18. [Licencia](#-licencia)
19. [Autor](#-autor)

---

## 📖 Descripción

**loginAngular** es un proyecto que implementa un sistema de login en Angular. Sirve como **[COMPLETAR: base reutilizable / ejemplo didáctico / módulo de acceso de otra aplicación]**.

Permite a un usuario:

- Crear una cuenta.
- Iniciar y cerrar sesión.
- Acceder a áreas privadas que solo están disponibles si hay sesión activa.

**[COMPLETAR: contexto adicional — por qué se creó, para qué proyectos se usa, si es material para clase, etc.]**

---

## 🌐 Demo

- **Aplicación desplegada:** [COMPLETAR: URL, o eliminar esta sección]
- **Capturas de pantalla:**

| Login | Registro | Área privada |
|:-----:|:--------:|:------------:|
| ![login](docs/img/login.png) | ![registro](docs/img/registro.png) | ![privada](docs/img/privada.png) |

<!-- [COMPLETAR] Crea la carpeta docs/img y sube las capturas, o borra la tabla. -->

---

## ✨ Características

<!-- [VERIFICAR] Deja solo las que existan realmente en el código. -->

- [ ] Formulario de **inicio de sesión** con validación
- [ ] Formulario de **registro** con validación
- [ ] **Guard** para proteger rutas privadas
- [ ] **Interceptor HTTP** para adjuntar el token a las peticiones
- [ ] Persistencia de la sesión (localStorage / sessionStorage / cookies) **[VERIFICAR cuál]**
- [ ] Cierre de sesión
- [ ] Acceso con proveedores externos (Google, etc.) **[VERIFICAR si existe]**
- [ ] Recuperación de contraseña **[VERIFICAR si existe]**
- [ ] Mensajes de error claros para el usuario
- [ ] Diseño responsive

---

## 🛠️ Tecnologías

| Área | Tecnología |
|------|------------|
| Framework frontend | Angular **[VERIFICAR versión en `package.json`]** |
| Lenguaje | TypeScript |
| Formularios | Reactive Forms / Template-driven **[VERIFICAR]** |
| Estilos | **[VERIFICAR: CSS / SCSS / Bootstrap / Angular Material / Tailwind]** |
| Autenticación / backend | **[VERIFICAR: Firebase Auth / API REST propia / JWT…]** |
| Gestión de paquetes | npm |
| Tests | Karma + Jasmine **[VERIFICAR]** |

---

## ✅ Requisitos previos

Antes de empezar, asegúrate de tener instalado:

- [Node.js](https://nodejs.org/) — usa una versión compatible con la de Angular del proyecto **[VERIFICAR versión]**
- [npm](https://www.npmjs.com/) (viene con Node.js)
- [Angular CLI](https://angular.dev/tools/cli)
- [Git](https://git-scm.com/)

```bash
npm install -g @angular/cli
```

Comprueba las versiones:

```bash
node -v
npm -v
ng version
```

---

## 📦 Instalación

1. **Clona el repositorio**

   ```bash
   git clone https://github.com/jsersan/loginAngular.git
   cd loginAngular
   ```

2. **Instala las dependencias**

   ```bash
   npm install
   ```

3. **Configura las variables de entorno** (ver siguiente sección).

4. **Arranca el servidor de desarrollo**

   ```bash
   ng serve
   ```

5. Abre el navegador en **http://localhost:4200/**. La aplicación se recarga automáticamente al modificar el código.

---

## ⚙️ Configuración

<!-- [VERIFICAR] Ajusta esta sección a cómo gestione realmente el proyecto su configuración. -->

La configuración de la aplicación se define en los archivos de entorno:

```
src/environments/environment.ts          # desarrollo
src/environments/environment.prod.ts     # producción
```

Ejemplo (adáptalo a las claves reales del proyecto):

```ts
export const environment = {
  production: false,
  apiUrl: 'http://localhost:3000/api'   // [VERIFICAR] URL del backend, si lo hay
  // firebase: { apiKey: '...', authDomain: '...', projectId: '...' }  // [VERIFICAR] si usa Firebase
};
```

> 🔒 **Seguridad:** no subas claves secretas, contraseñas ni tokens privados al repositorio. Usa archivos de entorno ignorados por Git o variables de entorno del servidor de despliegue.

### Backend

**[COMPLETAR]**: indica si el proyecto necesita un backend (enlace al repositorio, cómo arrancarlo, puerto, endpoints) o si funciona solo con un servicio externo.

---

## 🚀 Uso

1. Accede a la página de **registro** y crea una cuenta nueva.
2. Inicia sesión con tus credenciales en la página de **login**.
3. Una vez autenticado, serás redirigido a **[COMPLETAR: ruta/página tras el login]**.
4. Usa la opción de **cerrar sesión** para terminar la sesión.
5. Si intentas entrar en una ruta privada sin sesión, la aplicación te redirigirá al login.

**Usuario de prueba** (si existe): **[COMPLETAR o eliminar]**

---

## 🗂️ Estructura del proyecto

<!-- [VERIFICAR] Sustituye este árbol por la estructura real (puedes generarla con `tree src/app -L 2`). -->

```
loginAngular/
├── src/
│   ├── app/
│   │   ├── components/        # login, registro, home… [VERIFICAR]
│   │   ├── guards/            # protección de rutas [VERIFICAR]
│   │   ├── interceptors/      # interceptor de token [VERIFICAR]
│   │   ├── models/            # interfaces (User, etc.) [VERIFICAR]
│   │   ├── services/          # servicio de autenticación [VERIFICAR]
│   │   ├── app-routing.module.ts
│   │   ├── app.component.*
│   │   └── app.module.ts
│   ├── assets/
│   ├── environments/
│   ├── index.html
│   ├── main.ts
│   └── styles.css
├── angular.json
├── package.json
├── tsconfig.json
└── README.md
```

---

## 🧭 Rutas de la aplicación

<!-- [VERIFICAR] Rellena con las rutas definidas en el archivo de rutas real. -->

| Ruta | Descripción | Acceso |
|------|-------------|--------|
| `/login` | Formulario de inicio de sesión | Público |
| `/register` | Formulario de registro | Público |
| `/home` | Área privada | Solo usuarios autenticados |
| `**` | Ruta no encontrada / redirección | — |

---

## 🔐 Flujo de autenticación

<!-- [VERIFICAR] Describe el flujo real; este es un esquema genérico. -->

```
Usuario ──► Formulario de login ──► AuthService ──► Backend / Proveedor de autenticación
                                        │
                                        ▼
                              Respuesta (token / sesión)
                                        │
                                        ▼
                         Se guarda la sesión (almacenamiento)
                                        │
                                        ▼
                  Guard permite el acceso a las rutas privadas
```

1. El usuario envía sus credenciales desde el formulario.
2. El servicio de autenticación las valida contra **[COMPLETAR: backend / Firebase / API]**.
3. Si son correctas, se almacena la sesión o el token.
4. El guard comprueba la sesión antes de permitir el acceso a rutas privadas.
5. Al cerrar sesión, se elimina la información almacenada y se redirige al login.

---

## 📜 Scripts disponibles

<!-- [VERIFICAR] Compara con la sección "scripts" de tu package.json. -->

| Comando | Descripción |
|---------|-------------|
| `npm install` | Instala las dependencias |
| `ng serve` | Servidor de desarrollo en `http://localhost:4200/` |
| `ng build` | Compila el proyecto en la carpeta `dist/` |
| `ng build --configuration production` | Compilación optimizada para producción |
| `ng test` | Ejecuta los tests unitarios |
| `ng generate component nombre` | Genera un nuevo componente |

Para más ayuda: `ng help` o la [documentación de Angular CLI](https://angular.dev/tools/cli).

---

## 🧪 Tests

```bash
ng test
```

**[COMPLETAR]**: indica si hay tests unitarios o e2e y qué cubren. Si no existen, puedes dejarlo como mejora pendiente en el [Roadmap](#-roadmap).

---

## ☁️ Despliegue

1. Genera la compilación de producción:

   ```bash
   ng build --configuration production
   ```

2. Sube el contenido de `dist/loginAngular/` **[VERIFICAR el nombre exacto de la carpeta de salida en `angular.json`]** a tu servidor o hosting.

3. Configura el servidor para que todas las rutas devuelvan `index.html` (necesario en una SPA con rutas de Angular). Ejemplo para Apache (`.htaccess`):

   ```apache
   RewriteEngine On
   RewriteCond %{REQUEST_FILENAME} !-f
   RewriteCond %{REQUEST_FILENAME} !-d
   RewriteRule ^ index.html [L]
   ```

4. Si la aplicación se sirve desde una subcarpeta, compila con el `base href` correspondiente:

   ```bash
   ng build --configuration production --base-href /ruta/subcarpeta/
   ```

**Despliegue actual:** **[COMPLETAR: dónde está desplegada, o eliminar]**

---

## 🩺 Solución de problemas

| Problema | Posible causa / solución |
|----------|--------------------------|
| `ng: command not found` | Instala Angular CLI: `npm install -g @angular/cli` |
| Errores al ejecutar `npm install` | Revisa la versión de Node.js y prueba a borrar `node_modules` y `package-lock.json` y reinstalar |
| Error de **CORS** al llamar al backend | Habilita CORS en el servidor para el origen de tu aplicación |
| Al recargar una ruta en producción aparece un 404 | Configura la redirección a `index.html` (ver [Despliegue](#-despliegue)) |
| El login no funciona | Comprueba la URL del backend/servicio en `environment.ts` y la consola del navegador |
| La sesión se pierde al recargar | Revisa dónde se guarda el token y cómo se restaura al iniciar la app |

---

## 🗺️ Roadmap

- [ ] Recuperación de contraseña
- [ ] Verificación de correo electrónico
- [ ] Acceso con Google u otros proveedores
- [ ] Roles de usuario (administrador / usuario)
- [ ] Tests unitarios y e2e
- [ ] Internacionalización (castellano / euskera)

<!-- [VERIFICAR] Deja solo las mejoras que realmente quieras planificar. -->

---

## 🤝 Contribuir

Las contribuciones son bienvenidas.

1. Haz un *fork* del repositorio.
2. Crea una rama para tu mejora:

   ```bash
   git checkout -b feature/nombre-de-la-mejora
   ```

3. Haz *commit* de tus cambios:

   ```bash
   git commit -m "feat: descripción del cambio"
   ```

4. Sube la rama:

   ```bash
   git push origin feature/nombre-de-la-mejora
   ```

5. Abre un *Pull Request* describiendo los cambios.

---

## 📄 Licencia

**[COMPLETAR]** Indica la licencia (por ejemplo, MIT) y añade el archivo `LICENSE` al repositorio. Si no hay licencia, indícalo explícitamente: *«Todos los derechos reservados»*.

---

## 👤 Autor

**José María Serrano Sánchez (Txema)**

- GitHub: [@jsersan](https://github.com/jsersan)
- Portfolio: [txemaserrano.com](https://txemaserrano.com)

---

<p align="center">Hecho con ❤️ y Angular</p>
