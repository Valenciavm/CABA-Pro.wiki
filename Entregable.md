# Equipo Victus

## Logo
<img src="https://github.com/Valenciavm/CABA-Pro/blob/main/src/main/resources/images/Logo.png" alt="Logo" width="150"/>


# Modelo Verbal — CABA Pro

## Propósito
CABA Pro es un sistema web para **planear, asignar y administrar partidos** de baloncesto, **gestionar árbitros** (perfiles, escalafón y especialidades), **organizar canchas** y **controlar la asignación** del equipo arbitral requerido por partido (principal y auxiliares).  
Incluye **registro e inicio de sesión**, **roles y permisos**, y **vistas administrativas** para operar el calendario y las designaciones como la generación de sus tarifas. Este sistema busca centralizar y automatizar el proceso de creación de partidos y torneos, aumentando su eficiencia y colocando todo lo que necesita una dministrador para un buen partido o torneo de basketball.

---

## Actores
1. **Administrador (ADMIN)**  
   - Crea/edita/elimina usuarios, árbitros y canchas.  
   - Programa partidos.  
   - Asigna árbitros a cada partido (principal / 1er auxiliar / 2º auxiliar).  
   - Supervisa agenda y disponibilidad.  

2. **Árbitro (ARBITRO)**  
   - Inicia sesión y gestiona su **perfil** (datos personales, escalafón, especialidades, contacto).  
   - Consulta **asignaciones** y estado de sus partidos.  
   - Consulta sus tarifas y genera su pago


---

## Entidades
- **Usuario**: credenciales (correo/usuario, contraseña), datos básicos (nombre, apellido), **rol** (ADMIN/ARBITRO).  
- **Rol**: define permisos de acceso.  
- **Árbitro**: perfil vinculado a un `Usuario`. Incluye **escalafón**, **especialidades**, teléfono y estado.  
- **Cancha**: ubicación y características de la sede.  
- **Partido**: fecha/hora, **cancha**, estado (`PROGRAMADO | EN_CURSO | FINALIZADO | CANCELADO`).  
- **Partido-Árbitro (Asignación)**: relación entre un `Partido` y un `Árbitro`, con **rol de asignación** (principal, auxiliar 1, auxiliar 2). 
- **Torneos** Conjunto de partidos creado por el administrador
- **Tarifas** Entidad para tener un registro de los pagos de los árbitros
- **DTOs**: `RegistroForm`, `PartidoDTO`, `AsignacionPartidoDTO`.

---

## Relaciones
- Un **Usuario** tiene **un** **Rol** (1..1).  
- Un **Árbitro** está asociado a **un** **Usuario** (1..1).  
- Una **Cancha** puede albergar **muchos** **Partidos** (1..N).  
- Un **Partido** puede tener **hasta tres** **Asignaciones**.  
- Un **Árbitro** puede estar en **muchos** **Partidos** (N..M). 
- Un **Árbitro** puede tener **muchas** **tarifas** (1..N).


---

## Casos de Uso
1. **Registro e inicio de sesión**  
   - Invitado completa `RegistroForm`.  
   - Se crea `Usuario` y se autentica con Spring Security.  

2. **Gestión de árbitros (ADMIN)**  
   - Crear árbitro vinculado a un `Usuario`.  
   - Definir **escalafón** y **especialidades**.  

3. **Gestión de canchas (ADMIN)**  
   - Alta/edición de **Cancha**.  

4. **Programación de partidos (ADMIN)**  
   - Crear **Partido** con fecha/hora y **Cancha**.  

5. **Asignación de terna arbitral (ADMIN)**  
   - Para cada **Partido**, asignar árbitro principal y dos auxiliares.  

6. **Consulta de asignaciones (ARBITRO)**  
   - Árbitro autenticado consulta sus partidos.  

7. **Actualización de estados (ADMIN)**  
   - Cambiar partido a `FINALIZADO` o `CANCELADO`. 

9. ** Ver las tarifas (ARBITRO) **
   - Puede ver que pagos de sus partidos finalizados ha hecho

10. ** Aceptar partidos (Arbitro) **
   - Puede aceptar o rechazar los partidos que se han hecho 



## Seguridad
- **Autenticación**: Spring Security con formulario de login.  
- **Autorización**:  
  - **ADMIN**: CRUD completo.  
  - **ARBITRO**: acceso a perfil y asignaciones.  
- **Manejo de sesión**: limpieza de errores post-login y redirecciones por rol.  

---

## Vistas y Flujo (Thymeleaf)
- **Registro/Login**: formularios con validaciones.  
- **Panel ADMIN**:  
  - Gestión de árbitros.  
  - Gestión de canchas.  
  - Programación de partidos y asignación de terna.  
- **Perfil ARBITRO**: muestra escalafón y agenda.  

---

## Datos Derivados
- **Agenda por árbitro**.  
- **Ocupación de canchas**.  
- **Cumplimiento de terna**.  
- **Histórico por árbitro**.  
- **Gastos de los partidos**





## Diagramas C4

### Diagrama de contexto
![alt](https://github.com/Valenciavm/CABA-Pro/blob/main/src/main/resources/images/Context_Diagram.drawio.png)

### Diagrama de contenedores

![alt](https://github.com/Valenciavm/CABA-Pro/blob/main/src/main/resources/images/Container_Diagram_CABA.drawio.png)

### Diagrama de componentes

![alt](https://github.com/Valenciavm/CABA-Pro/blob/main/src/main/resources/images/Components_diagram_CABA.drawio.png)


### Diagrama dde clases

![alt](https://github.com/Valenciavm/CABA-Pro/blob/main/src/main/resources/images/Clases_Diagram_CABA.drawio.png)