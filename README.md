# Calc by PRESIONLAB · instalador para PC

Herramientas de cálculo para CCTV e IT. Versión para computadora (Windows y Linux): se abre en su propia ventana. El analizador WiFi necesita una computadora con WiFi.

Necesitas el **código de acceso** que te entrega PRESIONLAB. El asistente lo pide, lo comprueba e instala Calc.
Si ya está instalado, te ofrece actualizarlo, repararlo o desinstalarlo.

## Windows 10 y 11

Abre **PowerShell** (no hace falta como administrador) y pega:

```powershell
irm https://raw.githubusercontent.com/indigo2121/calc-instalar/main/windows.ps1 | iex
```

Queda en el menú Inicio y en el escritorio.

## Debian, Ubuntu, Arch y derivados

En una terminal, como tu usuario (sin `sudo`), pega:

```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/indigo2121/calc-instalar/main/linux.sh)"
```

Queda en el menú de aplicaciones.

---

Para actualizar: en Calc → **Ajustes → Actualizaciones** (también avisa sola cuando hay versión nueva), o pega la
misma línea otra vez. 

Uso solo con autorización de PRESIONLAB. © 2026 PRESIONLAB. Todos los derechos reservados.
