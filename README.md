# Antigravity Google Account Switcher & Token Manager v4.0.0 (Open Source)

Aplicación de escritorio nativa para Windows construida en **C# (.NET Framework 4.8 / WPF)** diseñada para alternar perfiles de Google en Antigravity IDE, administrar tokens con cifrado de seguridad y monitorear cuotas en tiempo real sin dependencias externas.

---

## 📸 Capturas de Pantalla

### 🖤 Modo Oscuro Sólido
<p align="center">
  <img src="screenshots/01-dashboard.png" alt="Antigravity Switcher - Panel Principal (Modo Oscuro)" width="860" />
</p>

### 🎨 Ajustes y Personalización
<p align="center">
  <img src="screenshots/02-ajustes.png" alt="Antigravity Switcher - Ajustes y Personalización" width="860" />
</p>

### 💎 Modo Transparente (Efecto Cristal)
<p align="center">
  <img src="screenshots/03-modo-transparente.png" alt="Antigravity Switcher - Modo Transparente (Efecto Cristal)" width="860" />
</p>

---

## 🚀 Características Principales

### 1. Monitoreo de Cuotas en Tiempo Real
- Consulta en vivo mediante APIs oficiales de CloudCode:
  - `v1internal:retrieveUserQuotaSummary` (Límites por grupos de modelos: Semanal y 5 horas).
  - `v1internal:loadCodeAssist` (Detección de plan Free vs Pro/Ultra).
  - `v1internal:fetchAvailableModels` (Detalle de todos los modelos disponibles, tokens de entrada/salida y límites).
- Visualización de porcentaje libre restante, fecha de reset y cuenta atrás.

### 2. Seguridad y Cifrado
- **Cifrado Local con DPAPI**: Tokens de sesión (`RefreshToken` y `AccessToken`) cifrados en disco (`profiles.json`) mediante la API de protección de datos de Windows (`ProtectedData.Protect`).
- **Exportación e Importación Protegida con Contraseña**:
  - Exportación cifrada con **AES-256-CBC + HMAC-SHA256**.
  - Clave derivada mediante **PBKDF2** (`Rfc2898DeriveBytes`) con 10.000 iteraciones, sal y vector de inicialización (IV) criptográficamente seguros.
  - Al importar, se solicita la contraseña y se valida la integridad antes de restaurar las cuentas.
- Enmascaramiento visual de tokens en la interfaz para privacidad ante capturas de pantalla.

### 3. Personalización y Temas
- **18 Colores de Acento y Resplandor**: Selector visual de colores vibrantes (Google Blue, Cyan Neón, Esmeralda, Carmesí, Púrpura, etc.) o entrada personalizada en hexadecimal (`#RRGGBB`).
- **6 Temas de Fondo Oscuro**:
  - *Google Material Dark* (`#202124`)
  - *OLED Pitch Black* (`#0A0A0C` - Negro absoluto)
  - *Negro AMOLED* (`#000000` - Negro AMOLED con superficies carbón)
  - *Cyberpunk Night* (`#0D0E17` - Azul noche profundo)
  - *Slate Nord* (`#1C2028` - Gris pizarra nórdico)
  - *Dracula Twilight* (`#1E1F29` - Púrpura oscuro)

### 4. Automatización y Rendimiento
- **Auto-Failover Inteligente**: Conmuta automáticamente a la cuenta con mayor cuota disponible si la cuenta activa agota su límite semanal o de 5 horas.
- **Rendimiento Ultrarrápido**: Conexiones HTTP optimizadas (HTTP Keep-Alive, HTTP Compression GZip/Deflate, consultas asíncronas concurrentes vía `ThreadPool`).
- **Bandeja del Sistema (System Tray)**: Minimización en la bandeja del sistema con notificaciones nativas de Windows.
- **Atajos Globales de Teclado**:
  - `Ctrl + Shift + Q`: Actualización instantánea de cuotas.
  - `Ctrl + Shift + 1..9`: Conmutación directa a cuentas 1 al 9.

---

## 🛠️ Cómo Compilar

El proyecto está diseñado como un único archivo de código fuente sin dependencias externas NuGet. Solo requiere el compilador nativo de Windows `csc.exe` (.NET Framework 4.0/4.8):

```cmd
build.bat
```
O mediante PowerShell:
```powershell
.\build.ps1
```

---

## 🔐 Configuración de Credenciales OAuth (Variables de Entorno)

Por seguridad, esta versión Open Source **no incluye ninguna credencial ni secreto OAuth en el código fuente**. Si deseas habilitar el refresco automático de tokens OAuth, define estas variables de entorno en tu sistema antes de ejecutar la app:

```powershell
$env:ANTIGRAVITY_OAUTH_CLIENT_ID = "tu-client-id.apps.googleusercontent.com"
$env:ANTIGRAVITY_OAUTH_CLIENT_SECRET = "tu-client-secret"
```

---

## 💻 Cómo Ejecutar

1. Compila el proyecto con `build.bat` o `.\build.ps1`.
2. Ejecuta el archivo generado `AntigravitySwitcher.exe`.

---

## 📄 Licencia

Este proyecto está bajo la Licencia **MIT** - consulta el archivo [LICENSE](LICENSE) para más detalles.
