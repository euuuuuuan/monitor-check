# Herramienta de revisión de pantallas (Monitor Check)

[English](README.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [简体中文](README.zh-CN.md) · [हिन्दी](README.hi.md) · **Español** · [Français](README.fr.md) · [العربية](README.ar.md) · [বাংলা](README.bn.md) · [Português](README.pt.md) · [Русский](README.ru.md) · [اردو](README.ur.md) · [Bahasa Indonesia](README.id.md)

Una herramienta HTML de un solo archivo para revisar monitores, teléfonos y tabletas **antes de que termine el plazo de devolución**. No requiere instalación, cuenta ni solicitudes externas; los resultados se guardan solo en el navegador actual.

**▶ [Abrir Monitor Check](https://euuuuuuan.github.io/monitor-check/)**

## Modos de prueba

Cambia la pantalla que vas a revisar en la parte superior. El progreso y las fechas de cada modo se guardan por separado.

- **Monitor de PC — 14 pasos:** píxeles muertos, fugas de luz, RGB y colores mixtos, uniformidad de grises, degradados, cuadrícula, texto y movimiento
- **Móvil — 15 pasos:** patrones comunes más negro al 5% para OLED, guías de bordes/muesca y una cuadrícula táctil de 12×18
- **Seis comprobaciones manuales por modo:** cables, puertos, USB-C PD, exterior, calor, garantía, multitáctil, brillo, frecuencia variable, rotación, protector y política de quemado

Los registros de PC de `monitor-check-v2` se migran automáticamente al modo PC de `monitor-check-v3` en el primer inicio.

## Idiomas

La aplicación y el README están disponibles en 13 idiomas. La aplicación recuerda el idioma elegido. Si el idioma principal del navegador no es compatible, usa el primero compatible de la lista de preferencias. Árabe y urdu cambian toda la página a lectura de derecha a izquierda.

## Lo que el navegador puede y no puede comprobar

El navegador puede medir o ayudar con el tamaño de pantalla × `devicePixelRatio`, la API de pantalla completa, la orientación, una frecuencia aproximada y la variación de fotogramas mediante `requestAnimationFrame`, y la llegada de eventos a las 216 celdas táctiles. En dispositivos de puntero grueso, el paso se marca automáticamente como correcto cuando responden todas las celdas.

Una página web en el mismo dispositivo **no puede fotografiar ni leer el panel físico**. Los píxeles muertos, fugas, mura OLED, quemado, diferencias de color y estelas reales requieren inspección visual o una cámara/medidor externo calibrado. Una celda vacía también puede haberse omitido: vuelve a recorrer la cuadrícula antes de declarar un fallo.

## Uso

1. Elige **Monitor de PC** o **Móvil** y selecciona un idioma.
2. Limpia la pantalla y desactiva brillo automático, HDR, True Tone, Night Shift y ajustes similares.
3. Deja calentar el monitor unos 20 minutos y fija el zoom del navegador en 100%.
4. Pulsa **Iniciar prueba a pantalla completa** y marca cada patrón como correcto o problema.
5. En móvil, pinta todas las celdas táctiles y revisa los huecos.
6. Completa las seis comprobaciones manuales, introduce las fechas y copia el informe.

| Tecla | Acción |
|---|---|
| <kbd>→</kbd> / <kbd>Space</kbd> | Pantalla siguiente |
| <kbd>←</kbd> | Pantalla anterior |
| <kbd>P</kbd> / <kbd>1</kbd> | Registrar correcto y continuar |
| <kbd>F</kbd> / <kbd>2</kbd> | Registrar problema y continuar |
| <kbd>H</kbd> | Mostrar u ocultar instrucciones |
| <kbd>Esc</kbd> | Terminar la prueba |

El panel de instrucciones se oculta después de cuatro segundos para no tapar el patrón. Selecciona la pantalla para volver a mostrarlo.

## Funciones principales

- Resultados, comprobaciones y fechas separados para PC y móvil
- Estados correcto / problema / no aplicable y reanudación del paso pendiente
- Fecha de decisión segura entre la recepción y el límite confirmado por el vendedor
- Tarjeta de veredicto e informe copiable en el idioma actual
- Controles de teclado y táctiles, diseño adaptable y alternativa a pantalla completa
- Sin dependencias, analítica, fuentes externas ni envío al servidor

## Datos y uso sin conexión

Idioma, modo, resultados y fechas permanecen solo en `localStorage` del navegador actual. Descarga el repositorio y abre `index.html` para usarlo sin conexión.

```bash
python3 -m http.server 4173
```

## Licencia

MIT
