# Simple Mail

[![Licencia: MIT o Apache-2.0](https://img.shields.io/badge/licencia-MIT%20o%20Apache--2.0-blue)](#licencia)
[![Rust 1.95+](https://img.shields.io/badge/rust-1.95%2B-orange?logo=rust)](https://www.rust-lang.org)
![Estado: base sin publicar](https://img.shields.io/badge/estado-base%20sin%20publicar-lightgrey)

Gestor de correo, calendario y contactos para la familia de aplicaciones Simple. Usa como base [MailCraft](https://github.com/UCSLabs/mailcraft), un cliente libre escrito en Rust con un manejo parecido al de Outlook.

**English:** Simple Mail is the mail, calendar and contacts client of the Simple app family. It is a fork of [MailCraft](https://github.com/UCSLabs/mailcraft), which we use as its base. There are no releases yet. See [the original README](README-MAILCRAFT.md) for features and build steps.

## Estado

El código es el de MailCraft 0.20.0-rc.1 (commit [`0996fb4`](https://github.com/UCSLabs/mailcraft/commit/0996fb418507639c1a57109738ec4cc73c8a6a62)). De momento solo cambian este README, la ventana «Acerca de» y los logos de UCS Labs, que se han retirado.

No hay instaladores. Antes de publicar el primero hay que cambiar el nombre en todo el programa, registrar el acceso propio a Microsoft y Google y separar las actualizaciones, que hoy se buscan en el repositorio original.

## Qué queremos añadir

1. El aspecto de Simple: Geist, base gris y cristal en barras y menús, con las listas y la lectura sobre fondo sólido.
2. Permisos claros para agentes de IA por MCP: qué pueden hacer solos, qué necesita un sí y un registro de lo que han hecho.
3. Una comprobación formal de esa regla de permisos con [Rattle](https://github.com/anthropics/rattle), el lenguaje de Anthropic, que acepta un dialecto de Rust.

```mermaid
flowchart LR
  U[Persona] --> V[Ventana]
  IA[Agentes de IA] -->|MCP| P{Permisos}
  P -->|leer y ordenar| M[Motor de correo]
  P -->|enviar o borrar| C[Confirmación]
  C --> M
  V --> M
  M --> S[Outlook, Gmail e IMAP]
```

## Cómo se trabaja con el original

El remoto `upstream` apunta a MailCraft y sus cambios se traen con una fusión. Las correcciones que no son propias de Simple se proponen primero allí.

Para compilarlo y probarlo con un buzón inventado:

```
cargo run --release -p mailcraft -- --sample
```

## Licencia

MIT o Apache-2.0, a elegir, igual que MailCraft: [LICENSE-MIT](LICENSE-MIT), [LICENSE-APACHE](LICENSE-APACHE). La autoría original se conserva en [NOTICE](NOTICE) y [ATTRIBUTION.md](ATTRIBUTION.md).

«MailCraft» y «UCS Labs» son marcas de UCS Care Group Limited. Simple Mail es un proyecto independiente, sin relación con ellos ni con Microsoft. Más detalle en [TRADEMARKS.md](TRADEMARKS.md).
