# Instrucciones para Claude Code · SR Gestoría · Caja y Mesa Central

Autor del proyecto: **Maldonado Jorge Matias** · JMM Gestiones & Tecnología.

## Reglas del proyecto
- Todo en **español**: código, comentarios, interfaz, mensajes de commit y documentación.
- Nunca subir al repositorio datos personales (padrones, DNI, teléfonos, listas de personal o de clientes), contraseñas ni claves secretas.
- Librerías externas: versión exacta, con `integrity` (SRI) y `crossorigin="anonymous"`. Si se agrega una, sumarla también a `CDN` en el `sw.js` de esa app y subir la versión de `CACHE`.
- Agregá acá las reglas propias de este proyecto.

## Al terminar cada sesión de trabajo
Actualizá **`ESTADO.md`** (es lo que lee Jarvis para informar cómo va el proyecto).
Si no existe, crealo copiando la plantilla de
https://github.com/jorgematiasmaldonado-lab/J.A.R.V.I.S/blob/main/docs/plantillas/ESTADO.md
1. **Última actualización:** fecha de hoy.
2. **Avance:** porcentaje y fase actual, con el formato `**NN %** · **Fase N — Nombre.**`
3. **Último trabajo hecho:** 3 a 6 viñetas concretas de esta sesión.
4. **Pendientes:** tildar lo terminado (`- [x]`), agregar lo nuevo (`- [ ]`).
5. **Problemas conocidos:** agregar o quitar.
6. **Próximos pasos:** lo siguiente que conviene hacer.
Escribilo en frases cortas que se entiendan leídas en voz alta.
No pongas en ESTADO.md datos personales, contraseñas, claves ni datos de clientes.
