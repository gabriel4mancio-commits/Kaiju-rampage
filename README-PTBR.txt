KAIJU RAMPAGE — PROJETO ANDROID

Este pacote é o projeto-fonte Android Studio, não um APK compilado.
Não foi possível compilar/testar um APK neste ambiente porque não há Android SDK/Gradle instalado.

COMO GERAR O APK:
1. Instale Android Studio em um computador.
2. Abra a pasta KaijuRampageAndroid (File > Open).
3. Aguarde o Gradle sincronizar e instale o Android SDK solicitado.
4. Use Build > Build Bundle(s) / APK(s) > Build APK(s).
5. O APK de debug ficará em app/build/outputs/apk/debug/app-debug.apk.

O jogo HTML está em app/src/main/assets/index.html e é executado offline dentro de uma WebView em tela cheia.


COMPILAÇÃO AUTOMÁTICA PELO GITHUB:
O projeto inclui .github/workflows/android-apk.yml.
Depois de enviar todos os arquivos para um repositório GitHub, abra Actions,
selecione "Build Kaiju Rampage APK" e toque em "Run workflow".
Quando terminar, abra a execução concluída e baixe o artifact
"Kaiju-Rampage-debug-apk". Dentro do ZIP estará app-debug.apk.
