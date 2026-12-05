# Kyoz

Dos variantes oscuras para [Zed](https://zed.dev), inspiradas en la paleta de
Dracula Pro: una de fondo profundo con acentos suaves para habitaciones tenues
y otra de fondo más claro con acentos vivos para espacios iluminados.

## Variantes

| Tema          | Apariencia | Fondo     |
| ------------- | ---------- | --------- |
| **Kyoz**      | Oscuro     | `#22212C` |
| **Kyoz Día**  | Oscuro     | `#322F3C` |

## Paleta

| Rol            | Kyoz      | Kyoz Día   |
| -------------- | --------- | ---------- |
| Fondo          | `#22212C` | `#322F3C`  |
| Editor         | `#282630` | `#3B3946`  |
| Texto          | `#D4D2DC` | `#E2DFEB`  |
| Texto atenuado | `#A49CBE` | `#A79FD0`  |
| Acento         | `#A997E5` | `#AFA0FF`  |
| Palabra clave  | `#D49BB8` | `#FF8FC9`  |
| Función        | `#99C58F` | `#8AFF80`  |
| Propiedad      | `#87C7BD` | `#7FFFE8`  |
| Cadena         | `#D7C980` | `#FFF98C`  |
| Tipo           | `#A8B5DD` | `#93B5FF`  |
| Comentario     | `#A49CBE` | `#A79FD0`  |
| Error          | `#D8968B` | `#FF9B86`  |

## Instalación

1. Abre `zed: extensions` y busca **Kyoz**.
2. Pulsa **Install**.
3. Elige el tema con `theme selector: toggle` (`cmd-k cmd-t` / `ctrl-k ctrl-t`).

### Extensión de desarrollo

Para probar cambios localmente:

1. Clona el repositorio.
2. En `zed: extensions`, pulsa **Install Dev Extension** y elige la carpeta del
   repositorio.

## Uso

Para usar Kyoz Día como tema oscuro predeterminado:

```json
{
  "theme": {
    "mode": "dark",
    "dark": "Kyoz Día"
  }
}
```

## Desarrollo

- Los temas se definen en `themes/kyoz.json` según el
  [esquema de Zed](https://zed.dev/schema/themes/v0.2.0.json).
- Tras editarlos, reconstruye la extensión desde `zed: extensions`
  (menú `⋯` → **Rebuild**).
