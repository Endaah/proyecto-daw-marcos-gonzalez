# 02 · Diseño de mi proyecto (RA2)

> **Plantilla.** Se entrega con **H2, el 21-ene-2027**. La rellenas en dos semanas: apartados **1 a 4** y el **contexto** del 8 (26-nov a 3-dic), y el resto (3 a 10-dic).
> Cómo se hace: guía **H2-A** del repositorio del curso. Borra los bloques «Guía» al rellenar.
> Tu repositorio es público: no escribas claves ni datos personales.

## 1. Información recopilada (CE 2a)

| Tema | Qué he averiguado | Enlace | Fecha de acceso | Estado (`leído` / `sin leer`) |
|---|---|---|---|---|
| Cómo se guardan contraseñas de forma segura en SQL | Cómo se suelen guardar las credenciales de los usuarios de forma segura, cómo al principio era todo texto plano, luego se empezaron a guardar pasándolas por un one-way hash como SHA-256 y luego se empezó a añadir "sal" a la generación de hashes para combatir las Rainbow Tables. La página contiene también documentación de métodos y clases para llevar a cabo esos pasos. | https://docs.spring.io/spring-security/reference/features/authentication/password-storage.html | 30-11-2026 | `leído` |
| Cómo se guardan contraseñas de forma segura en SQL | Lista formas de mejorar la seguridad del hashing base, como usar salting o peppering y qué posibles algoritmos existen. Explica en detalle cómo opera cada algoritmo | https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html | 30-11-2026 | `leído` |
| Cómo leer APIs de plataformas y RSS desde Spring Boot | Cómo crear una aplicación que consume un servicio web con REST API | https://spring.io/guides/gs/consuming-rest | 30-11-2026 | `leído` |
| Cómo leer APIs de plataformas y RSS desde Spring Boot | Documentación del framework ROME, que permite usar feeds de RSS y Atom desde Java | https://rometools.github.io/rome/ | 30-11-2026 | `leído` |

## 2. Viabilidad técnica (CE 2b)

| Criterio | Alternativa A: los usuarios registrados añaden fuentes | Alternativa B: lista fija, solo administradores |
|---|---|---|
| ¿La sé usar o la veo en el ciclo? | No la sé usar. Tendría que aprender sobre gestión de usuarios y permisos | No la sé usar. Tendría que aprender sobre gestión de usuarios y roles |
| Coste | Mayor coste de tiempo inicial (tener que crear sistemas de moderación y permisos), menor coste de mantenimiento (no es necesario buscar fuentes ya que las rellenarán los usuarios) | Menor coste de tiempo inicial (los sistemas no necesitan ser tan complejos), mayor de mantenimiento (los administradores deben buscar las fuentes a mano) |
| ¿Cubre mis requisitos? | Cubre RF-02 y RF-03 | Cubre RF-02 y RF-03 |
| Principal riesgo | Usuarios maliciosos podrían vandalizar el sitio introduciendo información erronea a propósito o eliminando fuentes | Siendo un equipo limitado, seguramente muchos juegos quedarían sin fuentes relevantes |

**Decisión y motivo:** Alternativa A. Aunque el coste de crear sistemas de moderación robustos sea mayor inicialmente, es preferible a tener que rellenar la base de datos a mano.

## 3. Partes del proyecto (CE 2c)

| Parte | Qué contiene | Requisitos que cubre |
|---|---|---|
| Registro de fuentes | La base de datos y la lógica | RF-02 guardar fuentes, RF-03 registrar cambios (guardar histórico), en parte RF-04 registrar intereses |
| Frontend | La interfaz web y la interacción con el usuario | RF-01 listar videojuegos, RF-02 visualizar fuentes, en parte RF-04 registrar intereses |
| Moderación | Los sistemas y medidas de moderación para la inserción de fuentes y gestión de usuarios | RF-02 guardar fuentes, RF-03 registrar cambios |

## 4. Objetivos y alcance (CE 2d)

| Objetivo | Cómo se mide |
|---|---|
| OBJ-01 · Guardar al menos 1 fuente de información ligada a un videojuego específico | Una prueba que añada una fuente de información al perfil de un videojuego y compruebe que se ha añadido |
| OBJ-02 · Permitir que cada usuario guarde hasta 20 (valor provisional, 20 en total entre juegos y desarrolladores) juegos y desarrolladores en los que estén interesados | Una prueba que compruebe que se rechaza el número 21 |
| OBJ-03 · Registrar al menos 1 cambio al modificar una fuente para un videojuego | Una prueba que comprueba que ha aparecido un registro nuevo en el histórico al modificar una fuente |
| OBJ-04 · Juntar al menos 10 (valor provisional) fuentes de información generales en un sitio centralizado para usuarios interesados en videojuegos | La cantidad de fuentes recopiladas en el sitio web |

| Entra en el proyecto | No entra (y por qué) |
|---|---|
| OBJ-01, OBJ-02 y OBJ-03 | OBJ-04: no es parte de la funcionalidad de la aplicación y consiste principalmente en recopilar fuentes, de lo que se encargarán los usuarios a lo largo del tiempo |

## 5. Recursos (CE 2e)

*Semana del 3-dic. Recursos materiales y personales, con cantidades.*

## 6. Presupuesto (CE 2f)

*Semana del 3-dic. Presupuesto desglosado y coherente con los recursos.*

## 7. Financiación (CE 2g)

*Semana del 3-dic. Cuánto dinero hace falta para empezar y de dónde sale.*

## 8. Documentación de diseño (CE 2h)

### 8.1 Contexto: quién usa el sistema y con qué se conecta

```mermaid
flowchart LR
    V["Visitante"] -->|"consulta juegos y fuentes"| G["GameFeeds"]
    U["Usuario registrado"] -->|"añade fuentes y guarda intereses"| G
    A["Administrador"] -->|"modera fuentes y usuarios"| G
    G -->|"lee feeds RSS"| R["Feeds RSS (Steam)"]
    G -->|"envía la newsletter"| M["Servicio de correo"]
```

**Cómo leerlo:** Los visitantes y los usuarios registrados usan GameFeeds; los administradores moderan lo que se publica. La aplicación lee los feeds RSS de Steam y envía la newsletter por correo a quien la haya aceptado.

### 8.2 Partes de la aplicación, datos e interfaz

*Semana del 3-dic.*

## 9. Calidad a controlar (CE 2i)

*Semana del 3-dic. Aspectos de calidad (accesibilidad, rendimiento, seguridad...) con su umbral.*
