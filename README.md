# Kyoz

Temas oscuro y claro para [Zed](https://zed.dev): modernos, con contraste
equilibrado y una paleta moderada para sesiones prolongadas.

## Variantes

| Tema           | Apariencia | Fondo     |
| -------------- | ---------- | --------- |
| **Kyoz**       | Oscuro     | `#24252B` |
| **Kyoz Light** | Claro      | `#ECEAE4` |

## Paleta

| Rol            | Kyoz      | Kyoz Light |
| -------------- | --------- | ---------- |
| Fondo          | `#24252B` | `#ECEAE4`  |
| Editor         | `#292A30` | `#F4F2EC`  |
| Texto          | `#D0D0CB` | `#46464B`  |
| Texto atenuado | `#A09BAD` | `#74767D`  |
| Acento         | `#AA9BD6` | `#655B9F`  |
| Palabra clave  | `#C292B5` | `#986F89`  |
| Función        | `#8FBA9A` | `#4E7959`  |
| Cadena         | `#C7B982` | `#806E43`  |
| Tipo           | `#8FAEC8` | `#4D6D91`  |
| Comentario     | `#9693A1` | `#77758B`  |
| Error          | `#D18F8B` | `#AD5C54`  |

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

Para seguir la apariencia del sistema:

```json
{
  "theme": {
    "mode": "system",
    "dark": "Kyoz",
    "light": "Kyoz Light"
  }
}
```

## Desarrollo

- Los temas se definen en `themes/kyoz.json` según el
  [esquema de Zed](https://zed.dev/schema/themes/v0.2.0.json).
- Tras editarlos, reconstruye la extensión desde `zed: extensions`
  (menú `⋯` → **Rebuild**).
