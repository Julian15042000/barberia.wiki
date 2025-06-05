# Personalización Visual

La apariencia de la aplicación está definida en los archivos ubicados en `res/values`:

## Colores

- **Archivo:** `colors.xml`
- Define la paleta de colores principal de la app: color primario, acento, fondo, etc.

## Dimensiones

- **Archivo:** `dimens.xml`
- Espaciados, márgenes y tamaños de textos y botones.

## Strings

- **Archivo:** `strings.xml`
- Todos los textos de la interfaz. Fácil de traducir para internacionalización.

## Estilos

- **Archivo:** `styles.xml`
- Temas y estilos para botones y textos.

## Ejemplo de personalización

Para cambiar el color principal:
1. Abre `colors.xml`
2. Modifica el valor de `<color name="colorPrimary">`

Para agregar un nuevo string:
1. Abre `strings.xml`
2. Añade una nueva línea:
   ```xml
   <string name="nuevo_texto">Texto aquí</string>
   ```
