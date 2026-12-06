# Contribuir

## Contribuciones externas

Las contribuciones externas son bienvenidas. Solo se pueden presentar pull requests sin aprobación previa para corregir errores en funcionalidades existentes o resolver issues etiquetados como `good first issue`, respetando su alcance.

Las nuevas funcionalidades, mejoras, refactorizaciones, cambios arquitectónicos, modificaciones de APIs públicas y nuevas dependencias deben proponerse mediante un issue, discutirse con el equipo mantenedor y contar con su aprobación explícita antes de comenzar la implementación. Un issue abierto no implica aprobación.

Los pull requests deben limitarse al alcance acordado y evitar cambios no relacionados. El equipo mantenedor podrá cerrar pull requests que no cumplan esta política sin una revisión técnica detallada. La aprobación de una propuesta no garantiza que se incorpore su implementación. Siguen vigentes los requisitos de contribución, pruebas y seguridad del proyecto.


## Preparación

Necesitas PHP 7.4 o posterior, Composer 2 y `make`:

```bash
make install
make check
```

## Criterios

- Código, APIs, comentarios, docblocks y mensajes internos en inglés.
- README, guías y ADR en español.
- `declare(strict_types=1)` en cada fichero PHP.
- PSR-12, PHPStan al nivel máximo y pruebas para cada cambio observable.
- Sin dependencias de frameworks en el núcleo.
- Sin criptografía, validación de firmas ni persistencia documental.

Los cambios de protocolo, almacenamiento o límites de seguridad necesitan una
prueba de conformidad y un ADR nuevo. Los ADR aceptados son históricos: se
sustituyen mediante otro ADR, no se reescriben.

## Pull requests

Incluye una explicación del cambio, su impacto, las pruebas ejecutadas y
cualquier consideración de seguridad. No mezcles cambios ajenos al objetivo del
PR.
