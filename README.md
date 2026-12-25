# FB Downloader — Android starter (0.1.0)

Projeto inicial em Kotlin + Jetpack Compose.

## O que já funciona
- Campo para colar um link.
- Recebimento de links pelo menu Compartilhar do Android.
- Validação básica de domínios Facebook e fb.watch.
- Classificação heurística de Reels, Watch, grupos e vídeos.
- Abertura da publicação no app/navegador instalado.
- Processamento local: nenhuma URL é enviada a um servidor deste projeto.

## Limitação importante
Um link de publicação do Facebook não é necessariamente uma URL direta de arquivo de vídeo. Esta versão **não** extrai streams, não coleta cookies, não automatiza login e não contorna DRM ou controles de acesso. O login integrado deverá ser implementado por fluxo oficial OAuth em navegador seguro/Custom Tabs, conforme as regras atuais da Meta; não embuta a tela de senha do Facebook em WebView.

## Abrir no Android Studio
1. Extraia o ZIP.
2. Abra a pasta `FBDownloader` no Android Studio.
3. Aguarde a sincronização do Gradle.
4. Use JDK 17 e Android SDK 35.
5. Execute em um aparelho Android 8.0 ou superior.

## Próximas etapas
1. Configurar um aplicativo no Meta for Developers e validar quais permissões/revisões estão disponíveis.
2. Implementar OAuth oficial (sem coletar senha) caso o caso de uso e as permissões aprovadas permitam.
3. Adicionar download via `DownloadManager`/MediaStore para URLs diretas e autorizadas de mídia.
4. Adicionar histórico local com Room e fila de tarefas com WorkManager.
5. Testar com conteúdo próprio ou cujo download foi autorizado.

## Estrutura
- `MainActivity.kt`: UI e fluxo inicial.
- `DownloaderViewModel`: estado e análise local.
- `LinkAnalysis`: resultado de classificação.


## Gerar APK automaticamente pelo GitHub Actions
1. Crie um repositório GitHub e envie todos os arquivos desta pasta.
2. Abra a aba **Actions** do repositório.
3. Execute **Build Android APK** (ou faça push na branch `main`).
4. Quando terminar, abra a execução e baixe o artefato `FB-Downloader-debug`.
5. Extraia o ZIP do artefato: dentro estará `app-debug.apk`.

O APK debug é para instalação/teste. Esta configuração de CI compila o projeto; ela não adiciona extração de vídeos do Facebook.
