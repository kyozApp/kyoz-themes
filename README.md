# Kyoz

Dos variantes oscuras para [Zed](https://zed.dev) sobre el fondo púrpura de
Dracula Pro: **Kyoz** con acentos suaves para habitaciones tenues y **Kyoz Día**
con los acentos vivos de Dracula Pro para espacios iluminados.

## Variantes

| Tema          | Apariencia | Fondo     |
| ------------- | ---------- | --------- |
| **Kyoz**      | Oscuro     | `#22212C` |
| **Kyoz Día**  | Oscuro     | `#22212C` |

## Paleta

| Rol            | Kyoz      | Kyoz Día   |
| -------------- | --------- | ---------- |
| Fondo          | `#22212C` | `#22212C`  |
| Editor         | `#282630` | `#22212C`  |
| Texto          | `#D4D2DC` | `#F8F8F2`  |
| Texto atenuado | `#A49CBE` | `#8C80CC`  |
| Acento         | `#A997E5` | `#AFA0FF`  |
| Palabra clave  | `#D49BB8` | `#FF80BF`  |
| Función        | `#99C58F` | `#8AFF80`  |
| Propiedad      | `#87C7BD` | `#80FFEA`  |
| Cadena         | `#D7C980` | `#FFFF80`  |
| Tipo           | `#A8B5DD` | `#80FFEA`  |
| Comentario     | `#A49CBE` | `#7970A9`  |
| Error          | `#D8968B` | `#FF9580`  |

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
