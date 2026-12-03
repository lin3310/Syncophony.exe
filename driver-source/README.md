# Syncophony Windows Virtual Audio Driver Source

English · 繁體中文 · 简体中文 · Español

## Overview

This WDM/WaveRT source builds a playback endpoint (`Syncophony Audio Input`) and a microphone endpoint (`Syncophony Microphone`). It is development source, not a driver package.

The WaveRT endpoints and render-to-capture buffer pipeline are adapted from MicDeck VAD 0.3. See [LICENSE.md](LICENSE.md) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md); the upstream license and attribution are retained.

## Driver bring-up (development/testing only)

**Current state:** this source is unsigned and uninstalled. No signed catalog/package or install script is provided, and endpoint enumeration and WASAPI audio round-trip validation are incomplete. Do not install the current build. No driver package is planned for v1.0.0; confirm the final application archive before publication.

**Build requirements:** Visual Studio 2022 C++ Build Tools, MSVC v143 with the required x64/x86 Spectre-mitigated libraries, and a matching Windows SDK/WDK. The source notes list SDK 26100.6584 and record a successful build with 10.0.26100.0; verify the exact project configuration and use a matching kit. Open `SyncophonyVad.sln`, select x64 Debug, and build for source inspection. Current `SignMode=Off` and `EnableTestSign=false` settings intentionally produce unsigned output; a successful build is not an installable driver.

**To test a future signed build:** only a maintainer should prepare and review a test-signed package, then validate it in an isolated, disposable Windows test VM with a clean snapshot and no sensitive data. Follow current Microsoft driver-signing guidance and applicable security policy. **Never disable Secure Boot, Memory integrity, HVCI, or other protections, and do not bypass enforcement.** If the supported test environment cannot meet its requirements without weakening those protections, stop; do not test on a daily-use or production system. This is not a general-user installation path.

No driver binary, test certificate, install script, or signed package is included here.

---

## 繁體中文

### 概要

此 WDM/WaveRT 原始碼可建置播放端點（`Syncophony Audio Input`）與麥克風端點（`Syncophony Microphone`），但它是開發原始碼，不是驅動套件。

WaveRT 端點及 render-to-capture 緩衝管線改編自 MicDeck VAD 0.3。詳見 [LICENSE.md](LICENSE.md) 與 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)；上游授權與來源標示均予保留。

### 驅動啟用（僅限開發／測試）

**目前狀態：** 此原始碼尚未簽署或安裝；沒有已簽署的目錄檔／套件或安裝指令碼，端點列舉與 WASAPI 音訊往返驗證也尚未完成。請勿安裝目前的建置結果。v1.0.0 目前沒有規劃驅動套件；發布前仍須核對最終主程式封存檔。

**建置需求：** Visual Studio 2022 C++ Build Tools、MSVC v143 及所需的 x64/x86 Spectre 緩解程式庫，以及版本相符的 Windows SDK/WDK。來源說明列出 SDK 26100.6584，並記錄曾以 10.0.26100.0 成功建置；請先核對專案設定並使用相符套件。可在 Visual Studio 開啟 `SyncophonyVad.sln`，選擇 x64 Debug 建置以檢視原始碼。現有 `SignMode=Off`、`EnableTestSign=false` 設定刻意產生未簽署輸出；建置成功不代表驅動可安裝。

**未來測試已簽署版本：** 僅限維護者準備並審查測試簽署套件，再於隔離、可丟棄且具乾淨快照的 Windows 測試 VM 中驗證，且不得放入敏感資料。遵循 Microsoft 最新驅動簽署指引及適用安全政策。**不得停用 Secure Boot、記憶體完整性、HVCI 或其他防護，也不得繞過系統強制措施。** 若支援的測試環境無法在不削弱防護的情況下符合要求，請停止；不得在日常或正式使用的電腦上測試。這不是一般使用者的安裝方式。

本目錄不含驅動二進位檔、測試憑證、安裝指令碼或已簽署套件。

---

## 简体中文

### 概述

此 WDM/WaveRT 源代码可构建播放端点（`Syncophony Audio Input`）和麦克风端点（`Syncophony Microphone`），但它是开发源代码，不是驱动程序包。

WaveRT 端点和 render-to-capture 缓冲管线改编自 MicDeck VAD 0.3。详见 [LICENSE.md](LICENSE.md) 和 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)；上游许可证和来源声明均予以保留。

### 驱动启用（仅限开发／测试）

**当前状态：** 此源代码尚未签名或安装；没有已签名的目录文件/软件包或安装脚本，端点枚举与 WASAPI 音频往返验证也尚未完成。请勿安装当前构建结果。v1.0.0 目前未计划提供驱动包；发布前仍须核对最终主程序压缩包。

**构建要求：** Visual Studio 2022 C++ Build Tools、MSVC v143 及所需的 x64/x86 Spectre 缓解库，以及版本匹配的 Windows SDK/WDK。源说明列出 SDK 26100.6584，并记录曾以 10.0.26100.0 成功构建；请先核对项目配置并使用匹配套件。可在 Visual Studio 中打开 `SyncophonyVad.sln`，选择 x64 Debug 构建以检查源代码。当前 `SignMode=Off`、`EnableTestSign=false` 设置会刻意生成未签名文件；构建成功不表示驱动可安装。

**未来测试已签名版本：** 仅限维护者准备并审查测试签名软件包，再在隔离、可丢弃且有干净快照的 Windows 测试 VM 中验证，且不得放入敏感数据。请遵循 Microsoft 最新驱动签名指南及适用安全政策。**不得禁用 Secure Boot、内存完整性、HVCI 或其他保护，也不得绕过系统强制措施。** 如果受支持的测试环境无法在不削弱这些保护的情况下满足要求，请停止；不得在日常或正式用途的电脑上测试。这不是一般用户的安装方式。

此目录不含驱动二进制文件、测试证书、安装脚本或已签名的软件包。

---

## Español

### Descripción

Este código fuente WDM/WaveRT puede compilar un endpoint de reproducción (`Syncophony Audio Input`) y uno de micrófono (`Syncophony Microphone`), pero es código de desarrollo, no un paquete de controlador.

Los endpoints WaveRT y la canalización de búfer render-to-capture están adaptados de MicDeck VAD 0.3. Consulte [LICENSE.md](LICENSE.md) y [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md); se conservan la licencia y la atribución originales.

### Puesta en marcha del controlador (solo desarrollo/pruebas)

**Estado actual:** el código fuente no está firmado ni instalado. No se proporciona catálogo/paquete firmado ni instalador, y no se han completado la enumeración de endpoints ni la validación de audio de ida y vuelta WASAPI. No instale la compilación actual. El plan actual para v1.0.0 no incluye un paquete de controlador; confirme el archivo final de la aplicación antes de publicarlo.

**Requisitos de compilación:** Visual Studio 2022 C++ Build Tools, MSVC v143 con las bibliotecas x64/x86 Spectre requeridas y versiones compatibles de Windows SDK/WDK. Las notas mencionan SDK 26100.6584 y registran una compilación correcta con 10.0.26100.0; compruebe la configuración del proyecto y use kits compatibles. Abra `SyncophonyVad.sln` en Visual Studio, seleccione x64 Debug y compile para inspeccionar el código. La configuración actual `SignMode=Off` y `EnableTestSign=false` genera deliberadamente archivos sin firmar; compilar correctamente no produce un controlador instalable.

**Para probar una futura versión firmada:** solo un mantenedor debe preparar y revisar un paquete de prueba firmado y validarlo en una VM de pruebas Windows aislada y desechable, con una instantánea limpia y sin datos sensibles. Siga la documentación vigente de Microsoft sobre firma de controladores y las políticas de seguridad aplicables. **Nunca desactive Secure Boot, Integridad de memoria, HVCI u otras protecciones, ni eluda los controles de seguridad.** Si el entorno de prueba admitido no cumple los requisitos sin debilitar esas protecciones, deténgase; no pruebe en un equipo de uso diario o de producción. Esta no es una vía de instalación para usuarios generales.

Este directorio no incluye binarios del controlador, certificado de prueba, instalador ni paquete firmado.
