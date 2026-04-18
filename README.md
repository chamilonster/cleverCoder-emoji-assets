# cleverCoder-emoji-assets

Sets de emojis empaquetados y distribuidos para [CleverCoder](https://github.com/chamilonster/CleverCoder) — descargables vía GitHub Releases para que la aplicación los use sin depender de los emojis del sistema operativo del usuario.

## Por qué este repo existe

En Windows 10 y versiones anteriores, los emojis Unicode se renderizan como cuadraditos o con estilos inconsistentes cuando la fuente del sistema no los soporta. Este repo aloja sets de emojis redistribuibles que CleverCoder descarga en la primera apertura del Icon Picker y guarda localmente, garantizando que todos los usuarios vean los mismos emojis sin importar la versión de Windows.

## Sets disponibles

| Set | Estilo | Formato | Cobertura | Licencia |
|---|---|---|---|---|
| **Twemoji** | Redondo, plano, look social media (Twitter/Discord/WhatsApp Web) | SVG | ~3800 emojis, Unicode 15.1 + ZWJ + banderas + tonos de piel | CC-BY 4.0 |
| **Noto Color** | Plano, look Google/Android | PNG 72px | ~3600 emojis | Apache 2.0 / OFL 1.1 |
| **Noto Mono** | Silueta blanco y negro | SVG | ~3600 emojis | Apache 2.0 / OFL 1.1 |
| **Fluent Flat** | Plano con contorno, look Microsoft | SVG | ~1500 emojis | MIT |

## Cómo se usa desde CleverCoder

La aplicación descarga el zip del set seleccionado desde GitHub Releases en la primera apertura del Icon Picker, lo descomprime en `Resources/Emoji/<set>/` y verifica integridad. Descargas posteriores solo ocurren al actualizar de versión.

## Atribuciones

### Twemoji

© Twitter, Inc. and contributors. Licensed under [CC-BY 4.0](https://creativecommons.org/licenses/by/4.0/).

Fuente original: https://github.com/twitter/twemoji (archivado). Mantenido por la comunidad en: https://github.com/jdecked/twemoji.

### Noto Color Emoji / Noto Emoji

© Google LLC. Licensed under [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0) (iconos) y [SIL Open Font License 1.1](https://scripts.sil.org/ofl) (fuentes).

Fuente: https://github.com/googlefonts/noto-emoji.

### Fluent Emoji

© Microsoft Corporation. Licensed under the [MIT License](https://opensource.org/licenses/MIT).

Fuente: https://github.com/microsoft/fluentui-emoji.

---

Este repo contiene **únicamente assets redistribuibles**. El código fuente de CleverCoder es privado.
