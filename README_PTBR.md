# WineDroid

Aplicativo Android independente derivado do projeto WaylandDroid. Esta distribuição inclui o módulo Gradle `:common-core` dentro do próprio repositório.

## Estrutura
- `:app` — aplicativo WineDroid (Ubuntu/PRoot, shell, protótipo de compositor, controles e integração existente).
- `:common-core` — contratos de servidor llamafile e catálogo de modelos compartilháveis.

O app depende do módulo com `implementation(project(":common-core"))`. Não é necessário instalar outro APK.

## Regras do projeto
- O WineDroid também mantém suporte a llamafile.
- O servidor llamafile existente deve ser preservado durante refatorações.
- O Grifo Agent é um projeto separado para PC/Linux, em Rust, com SQLite próprio.
- A evolução Wayland/Vulkan é incremental: o código C atual ainda é um protótipo, não um compositor Wayland completo.

## Build local
Requer JDK 17, Gradle 8.10.2 ou compatível, Android SDK 35, NDK 27.0.12077973 e CMake 3.22.1. Execute `gradle :app:assembleDebug`.

O workflow `.github/workflows/build-apk.yml` instala as ferramentas e gera o APK no GitHub Actions.

> Observação: este ZIP não contém `gradlew`/Gradle Wrapper. O workflow do GitHub instala Gradle diretamente. Para build local, use Gradle instalado. Não foi possível compilar APK nesta preparação.
