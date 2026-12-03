# Syncophony v1.0.0 — Draft release notes

> Draft only. The package details below were verified against the rebuilt candidate archive; publish only after the release asset is attached.

## English

Syncophony is an experimental Windows audio prototype that combines physically different microphones into one virtual microphone input.

### Downloads and requirements

- Windows x64 application ZIP: `Syncophony-v1.0.0-win-x64.zip`
- SHA-256: `10B779E689B63C338C15C677CB005E92AF5EF2BE5C3A9807980FE299003018D9`
- v1.0.0 includes no Syncophony driver package.
- Requires x64 .NET 10 Desktop Runtime and Python 3.10 or later. Run `python -m pip install -r requirements.txt` in the extracted folder to install `numpy`, `scipy`, and `sounddevice`.
- Keep `Syncophony.exe`, `engine.py`, and `engine_core/` together. Set `SYNCOPHONY_PYTHON` to the intended `python.exe` path if needed. No administrator privileges are required. The ZIP does not include full C# application source.

### Driver source and test status

The public `driver-source/` tree is development source only. It is unsigned and uninstalled; endpoint enumeration and WASAPI round-trip validation are incomplete. It is not an installer and is not ready for ordinary use. Maintainer-only test bring-up guidance and safety requirements are in the root README and `driver-source/README.md`. Do not lower Windows security protections or use this source as an installable driver.

### Known limitations

- This is an early prototype, not production-ready.
- Long-duration operation and ultrasound-related features have not been tested.
- A compatible third-party virtual audio device may be needed for live audio routing; third-party software is not included.

The application and audio engine are maintained in the private development repository, [lin3310/Syncophony](https://github.com/lin3310/Syncophony). The public repository contains driver source only. Syncophony is licensed under MIT; see [LICENSE](LICENSE), [NOTICE](NOTICE), and the retained third-party notices.

---

## 繁體中文

Syncophony 是一個實驗性的 Windows 音訊原型，可將不同型態的實體麥克風合併為一個虛擬麥克風輸入。

### 下載與需求

- Windows x64 主程式 ZIP：`Syncophony-v1.0.0-win-x64.zip`
- SHA-256：`10B779E689B63C338C15C677CB005E92AF5EF2BE5C3A9807980FE299003018D9`
- v1.0.0 不包含 Syncophony 驅動套件。
- 需要 x64 .NET 10 Desktop Runtime 及 Python 3.10 以上版本。在解壓資料夾執行 `python -m pip install -r requirements.txt` 以安裝 `numpy`、`scipy`、`sounddevice`。
- 請將 `Syncophony.exe`、`engine.py` 與 `engine_core/` 放在一起；必要時以 `SYNCOPHONY_PYTHON` 指定 `python.exe` 完整路徑。不需要系統管理員權限。ZIP 不含完整 C# 應用程式原始碼。

### 驅動原始碼與測試狀態

公開的 `driver-source/` 僅供開發使用；尚未簽署或安裝，端點列舉與 WASAPI 音訊往返驗證也尚未完成。它不是安裝程式，也不適合一般使用。僅限維護者的測試啟動說明與安全要求，請見根目錄 README 與 `driver-source/README.md`。請勿降低 Windows 安全防護，也勿將此原始碼當成可安裝驅動。

### 已知限制

- 這是早期原型，尚未達正式產品品質。
- 長時間運作與超音波相關功能尚未測試。
- 即時音訊回送可能需要相容的第三方虛擬音訊裝置；本專案不包含第三方軟體。

應用程式與音訊引擎維護於私人開發儲存庫 [lin3310/Syncophony](https://github.com/lin3310/Syncophony)。公開儲存庫僅提供驅動原始碼。Syncophony 採 MIT 授權，詳見 [LICENSE](LICENSE)、[NOTICE](NOTICE) 與保留的第三方告示。

---

## 简体中文

Syncophony 是一个实验性的 Windows 音频原型，可将不同类型的实体麦克风合并为一个虚拟麦克风输入。

### 下载与要求

- Windows x64 主程序 ZIP：`Syncophony-v1.0.0-win-x64.zip`
- SHA-256：`10B779E689B63C338C15C677CB005E92AF5EF2BE5C3A9807980FE299003018D9`
- v1.0.0 不包含 Syncophony 驱动包。
- 需要 x64 .NET 10 Desktop Runtime 和 Python 3.10 或更高版本。在解压目录运行 `python -m pip install -r requirements.txt` 安装 `numpy`、`scipy`、`sounddevice`。
- 请将 `Syncophony.exe`、`engine.py` 和 `engine_core/` 放在一起；必要时用 `SYNCOPHONY_PYTHON` 指定 `python.exe` 的完整路径。程序不需要管理员权限。ZIP 不含完整 C# 应用源代码。

### 驱动源代码与测试状态

公开的 `driver-source/` 仅供开发使用；尚未签名或安装，端点枚举与 WASAPI 音频往返验证也尚未完成。它不是安装程序，也不适合普通使用。仅限维护者的测试启用说明和安全要求，见根目录 README 与 `driver-source/README.md`。请勿降低 Windows 安全保护，也不要把此源代码当作可安装驱动。

### 已知限制

- 这是早期原型，尚未达到正式产品质量。
- 长时间运行和超声波相关功能尚未测试。
- 实时音频回送可能需要兼容的第三方虚拟音频设备；本项目不包含第三方软件。

应用程序和音频引擎维护在私人开发仓库 [lin3310/Syncophony](https://github.com/lin3310/Syncophony)。公开仓库仅提供驱动源代码。Syncophony 采用 MIT 许可，详见 [LICENSE](LICENSE)、[NOTICE](NOTICE) 和保留的第三方声明。

---

## Español

Syncophony es un prototipo experimental de audio para Windows que combina micrófonos físicos diferentes en una sola entrada de micrófono virtual.

### Descargas y requisitos

- ZIP de la aplicación Windows x64: `Syncophony-v1.0.0-win-x64.zip`
- SHA-256: `10B779E689B63C338C15C677CB005E92AF5EF2BE5C3A9807980FE299003018D9`
- v1.0.0 no incluye un paquete del controlador Syncophony.
- Requiere .NET 10 Desktop Runtime x64 y Python 3.10 o posterior. Ejecute `python -m pip install -r requirements.txt` en la carpeta extraída para instalar `numpy`, `scipy` y `sounddevice`.
- Mantenga juntos `Syncophony.exe`, `engine.py` y `engine_core/`. Si hace falta, configure `SYNCOPHONY_PYTHON` con la ruta completa del `python.exe` deseado. No requiere privilegios de administrador. El ZIP no incluye el código C# completo de la aplicación.

### Código fuente y estado de pruebas del controlador

El árbol público `driver-source/` es solo código de desarrollo. No está firmado ni instalado; no se han completado la enumeración de endpoints ni la validación de audio de ida y vuelta WASAPI. No es un instalador y no está listo para uso general. La guía de pruebas exclusiva para mantenedores y sus requisitos de seguridad están en el README raíz y en `driver-source/README.md`. No reduzca las protecciones de Windows ni use este código como controlador instalable.

### Limitaciones conocidas

- Es un prototipo inicial, no está listo para producción.
- No se han probado el funcionamiento prolongado ni las funciones relacionadas con ultrasonidos.
- El enrutamiento de audio en tiempo real puede requerir un dispositivo virtual de terceros compatible; no se incluye software de terceros.

La aplicación y el motor de audio se mantienen en el repositorio privado de desarrollo [lin3310/Syncophony](https://github.com/lin3310/Syncophony). El repositorio público solo contiene el código fuente del controlador. Syncophony utiliza la licencia MIT; consulte [LICENSE](LICENSE), [NOTICE](NOTICE) y los avisos de terceros conservados.
