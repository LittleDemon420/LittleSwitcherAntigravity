<div align="center">

# ⚡ Antigravity Switcher — Little Suite

**Aplicación de escritorio nativa para Windows construida en C# (.NET Framework 4.8 / WPF) diseñada para alternar perfiles de Google en Antigravity IDE, administrar tokens con cifrado de seguridad y monitorear cuotas en tiempo real sin dependencias externas.**

<p align="center">
  <a href="https://square-union-8bc2.littleldemon420.workers.dev/" target="_blank">
    <img src="https://raw.githubusercontent.com/LittleDemon420/LittleDemon420/main/assets/little-suite-btn.svg" alt="Visitar Little Suite - Web Oficial" width="460" />
  </a>
</p>

<p align="center">
  
<img width="1024" height="682" alt="01-dashboard" src="https://github.com/user-attachments/assets/bf18046a-1243-4ba9-8767-e5e836be7724" />
  
<img width="1024" height="687" alt="02-ajustes" src="https://github.com/user-attachments/assets/818ec588-7db4-4e08-8dd8-67568c79e936" />
  
<img width="1024" height="575" alt="03-modo-transparente" src="https://github.com/user-attachments/assets/b1c5ebc3-0d96-4312-aa7a-88400ecd9fc6" />


</p>

</div>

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
- **6 Temas de Fondo Oscuro + Modo Cristal Transparente**:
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
