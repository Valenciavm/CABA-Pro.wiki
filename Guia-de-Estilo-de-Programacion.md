# 🎨 Guía de Estilo de Programación - CABA Pro

Para garantizar consistencia y calidad en el código de **CABA Pro**, seguimos las siguientes reglas de estilo:

---

## ✅ Estándar seleccionado
Referencia **Google Java Style Guide** con ajustes específicos para nuestro proyecto.

- Indentación de **1 tab**.  
- Líneas de máximo **150 caracteres**.  
- Nombres de clases en **UpperCamelCase**.  
- Nombres de métodos y variables en **lowerCamelCase**.   
- Evitar el uso de variables globales.  
- Seguir principios SOLID.
- Templates kappa-case
---


## 📌 Ejemplo de código

```java
public class PartidoController {

  private final PartidoService partidoService;

  public PartidoController(PartidoService partidoService) {
    this.partidoService = partidoService;
  }

  /** 
   * Crea un nuevo partido en el sistema.
   */
  public Partido crearPartido(PartidoRequest request) {
    return partidoService.crearPartido(request);
  }
}
