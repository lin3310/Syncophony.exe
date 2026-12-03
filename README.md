# Syncophony

English · 繁體中文 · 简体中文 · Español

Syncophony is an early Windows audio prototype that combines physically different microphones into one virtual microphone input. It includes a desktop application and an audio engine; a custom virtual audio driver is under development.

## Status

This is an experimental prototype, not production-ready software. Long-duration operation and ultrasound-related features have not been tested.

## Public repository and downloads

This repository is the public release landing page for Syncophony. The rebuilt Windows x64 v1.0.0 app archive is `Syncophony-v1.0.0-win-x64.zip`. SHA-256: `10B779E689B63C338C15C677CB005E92AF5EF2BE5C3A9807980FE299003018D9`.

The framework-dependent app requires the x64 .NET 10 Desktop Runtime and Python 3.10 or later. From the extracted folder, run `python -m pip install -r requirements.txt` to install `numpy`, `scipy`, and `sounddevice`. Keep `Syncophony.exe`, `engine.py`, and `engine_core/` together. Set `SYNCOPHONY_PYTHON` to the full path of the intended `python.exe` if the app selects another Python installation. The app does not require administrator privileges. The ZIP does not include the full C# application source or a driver.

### Developer driver bring-up (test use only)

The published driver source is unsigned and uninstalled. There is no signed catalog/package or install script, and endpoint enumeration and WASAPI round-trip tests are not complete. Do not install the current source build.

Maintainers need Visual Studio 2022 C++ Build Tools (MSVC v143 with the required x64/x86 Spectre-mitigated libraries) and a matching Windows SDK/WDK. The source notes mention SDK 26100.6584 and a successful 10.0.26100.0 build; verify the exact project configuration and matching kit before building. Current `SignMode=Off` and `EnableTestSign=false` settings produce unsigned output, not a loadable driver.

Any future bring-up must use a reviewed, test-signed package in an isolated, disposable test VM, following current Microsoft driver-signing guidance and applicable security policy. **Never disable Secure Boot, Memory integrity, HVCI, or other protections, and do not bypass enforcement.** If the test environment cannot meet its requirements without weakening those protections, stop; do not test on a daily-use or production system. This is not a general-user installation path.

If you use Syncophony without its custom driver, a compatible third-party virtual audio device may be needed. That is a separate product and is not included here.

## Source and licenses

The application and engine source are maintained in the private development repository, [lin3310/Syncophony](https://github.com/lin3310/Syncophony). This public repository contains the driver source published for inspection. The project is licensed under MIT; see [LICENSE](LICENSE) and [NOTICE](NOTICE), along with the retained third-party notices in `driver-source/`.

---

## 繁體中文

Syncophony 是一個 Windows 音訊早期原型，可將不同型態的實體麥克風合併為一個虛擬麥克風輸入。專案包含桌面應用程式與音訊引擎；自製虛擬音訊驅動仍在開發中。

### 目前狀態

這是實驗性原型，尚未達到正式產品品質；長時間運作與超音波相關功能尚未測試。

### 公開儲存庫與下載

本儲存庫是 Syncophony 的公開發布頁面。重建後的 Windows x64 v1.0.0 主程式封存檔為 `Syncophony-v1.0.0-win-x64.zip`。SHA-256：`10B779E689B63C338C15C677CB005E92AF5EF2BE5C3A9807980FE299003018D9`。

此依賴執行環境的主程式需要 x64 .NET 10 Desktop Runtime 及 Python 3.10 以上版本。請在解壓資料夾執行 `python -m pip install -r requirements.txt`，安裝 `numpy`、`scipy`、`sounddevice`。請讓 `Syncophony.exe`、`engine.py` 與 `engine_core/` 保持在一起。若程式選到其他 Python，請將 `SYNCOPHONY_PYTHON` 設為指定 `python.exe` 的完整路徑。主程式不需系統管理員權限；ZIP 不含完整 C# 應用程式原始碼或驅動程式。

### 開發者啟動驅動（僅供測試）

目前公開的驅動原始碼尚未簽署、未安裝；沒有已簽署的目錄檔／套件或安裝指令碼，端點列舉與 WASAPI 音訊往返測試也未完成。請勿安裝目前的原始碼建置結果。

維護者需要 Visual Studio 2022 C++ Build Tools（MSVC v143 及所需的 x64/x86 Spectre 緩解程式庫），以及版本相符的 Windows SDK/WDK。來源說明提到 SDK 26100.6584，並記錄曾以 10.0.26100.0 成功建置；建置前請核對專案設定並使用相符套件。目前 `SignMode=Off`、`EnableTestSign=false` 會產生未簽署輸出，不能載入為驅動。

未來若要啟動測試，只能由維護者在隔離、可丟棄的測試 VM 中使用完成審查的測試簽署套件，並遵循 Microsoft 最新驅動簽署指引及適用的安全政策。**不得停用 Secure Boot、記憶體完整性、HVCI 或其他防護，也不得繞過系統強制措施。** 若測試環境無法在不削弱防護的情況下符合要求，請停止；不得在日常或正式使用的電腦上測試。這不是一般使用者的安裝方式。

若不使用 Syncophony 自製驅動，可能需要相容的第三方虛擬音訊裝置；該裝置為獨立產品，不包含於本儲存庫。

### 原始碼與授權

應用程式與音訊引擎原始碼維護於私人開發儲存庫 [lin3310/Syncophony](https://github.com/lin3310/Syncophony)。本公開儲存庫提供驅動程式原始碼供檢視。專案採 MIT 授權，詳見 [LICENSE](LICENSE)、[NOTICE](NOTICE) 及 `driver-source/` 中保留的第三方授權資料。

---

## 简体中文

Syncophony 是一个 Windows 音频早期原型，可将不同类型的实体麦克风合并为一个虚拟麦克风输入。项目包含桌面应用和音频引擎；自制虚拟音频驱动仍在开发中。

### 当前状态

这是实验性原型，尚未达到正式产品质量；长时间运行和超声波相关功能尚未测试。

### 公开仓库与下载

本仓库是 Syncophony 的公开发布页。重建后的 Windows x64 v1.0.0 主程序压缩包为 `Syncophony-v1.0.0-win-x64.zip`。SHA-256：`10B779E689B63C338C15C677CB005E92AF5EF2BE5C3A9807980FE299003018D9`。

此依赖运行环境的主程序需要 x64 .NET 10 Desktop Runtime 和 Python 3.10 或更高版本。请在解压目录运行 `python -m pip install -r requirements.txt`，安装 `numpy`、`scipy`、`sounddevice`。请将 `Syncophony.exe`、`engine.py` 和 `engine_core/` 放在一起。如果程序选择了其他 Python，请将 `SYNCOPHONY_PYTHON` 设置为目标 `python.exe` 的完整路径。程序不需要管理员权限；ZIP 不含完整 C# 应用源代码或驱动。

### 开发者启动驱动（仅供测试）

当前公开的驱动源代码尚未签名、未安装；没有已签名的目录文件/软件包或安装脚本，端点枚举与 WASAPI 音频往返测试也未完成。请勿安装当前源码的构建结果。

维护者需要 Visual Studio 2022 C++ Build Tools（MSVC v143 及所需的 x64/x86 Spectre 缓解库）和版本匹配的 Windows SDK/WDK。源说明提到 SDK 26100.6584，并记录曾以 10.0.26100.0 成功构建；构建前请核对项目配置并使用匹配套件。当前 `SignMode=Off`、`EnableTestSign=false` 会生成未签名输出，不能作为可加载驱动。

未来若要启动测试，只能由维护者在隔离、可丢弃的测试 VM 中使用已审查的测试签名软件包，并遵循 Microsoft 最新驱动签名指南及适用安全政策。**不得禁用 Secure Boot、内存完整性、HVCI 或其他保护，也不得绕过系统强制措施。** 如果测试环境无法在不削弱这些保护的情况下满足要求，请停止；不得在日常或正式用途的电脑上测试。这不是一般用户的安装方式。

如果不使用 Syncophony 自制驱动，可能需要兼容的第三方虚拟音频设备；该设备是独立产品，不包含在本仓库中。

### 源代码与许可

应用和音频引擎源代码维护在私人开发仓库 [lin3310/Syncophony](https://github.com/lin3310/Syncophony)。本公开仓库提供驱动源代码供查看。项目采用 MIT 许可，详见 [LICENSE](LICENSE)、[NOTICE](NOTICE) 及 `driver-source/` 中保留的第三方许可资料。

---

## Español

Syncophony es un prototipo inicial de audio para Windows que combina micrófonos físicos diferentes en una sola entrada de micrófono virtual. Incluye una aplicación de escritorio y un motor de audio; el controlador de audio virtual propio sigue en desarrollo.

### Estado

Es un prototipo experimental, aún no apto para producción. No se han probado el funcionamiento prolongado ni las funciones relacionadas con ultrasonidos.

### Repositorio público y descargas

Este repositorio es la página pública de lanzamientos de Syncophony. El archivo reconstruido de la aplicación Windows x64 v1.0.0 es `Syncophony-v1.0.0-win-x64.zip`. SHA-256: `10B779E689B63C338C15C677CB005E92AF5EF2BE5C3A9807980FE299003018D9`.

La aplicación, dependiente del framework, requiere .NET 10 Desktop Runtime x64 y Python 3.10 o posterior. Desde la carpeta extraída, ejecute `python -m pip install -r requirements.txt` para instalar `numpy`, `scipy` y `sounddevice`. Mantenga juntos `Syncophony.exe`, `engine.py` y `engine_core/`. Si la aplicación selecciona otra instalación de Python, configure `SYNCOPHONY_PYTHON` con la ruta completa al `python.exe` deseado. No requiere privilegios de administrador. El ZIP no incluye el código C# completo ni un controlador.

### Preparación del controlador para desarrolladores (solo pruebas)

El código fuente público del controlador no está firmado ni instalado. No hay un catálogo/paquete firmado ni un instalador, y las pruebas de enumeración de endpoints y de audio WASAPI no se han completado. No instale el resultado de compilar el código actual.

Los mantenedores necesitan Visual Studio 2022 C++ Build Tools (MSVC v143 con las bibliotecas x64/x86 Spectre requeridas) y versiones compatibles de Windows SDK/WDK. Las notas mencionan SDK 26100.6584 y una compilación correcta con 10.0.26100.0; compruebe la configuración exacta del proyecto y use kits compatibles antes de compilar. La configuración actual `SignMode=Off` y `EnableTestSign=false` produce archivos sin firmar, no un controlador cargable.

Cualquier prueba futura debe realizarse únicamente por mantenedores, con un paquete de prueba revisado y firmado, en una VM aislada y desechable, siguiendo la documentación vigente de Microsoft sobre firma de controladores y las políticas de seguridad aplicables. **No desactive Secure Boot, Integridad de memoria, HVCI ni otras protecciones, y no eluda la aplicación de políticas.** Si el entorno no puede cumplir los requisitos sin debilitar esas protecciones, deténgase; no pruebe en un equipo de uso diario o de producción. Esta no es una vía de instalación para usuarios generales.

Si utiliza Syncophony sin su controlador propio, puede necesitar un dispositivo de audio virtual de terceros compatible. Es un producto independiente y no se incluye aquí.

### Código fuente y licencias

El código fuente de la aplicación y del motor de audio se mantiene en el repositorio privado de desarrollo [lin3310/Syncophony](https://github.com/lin3310/Syncophony). Este repositorio público ofrece el código fuente del controlador para su consulta. El proyecto utiliza la licencia MIT; consulte [LICENSE](LICENSE), [NOTICE](NOTICE) y los avisos de terceros conservados en `driver-source/`.
