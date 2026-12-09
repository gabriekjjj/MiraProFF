# MIRA PRO FF — Android

Aplicativo independente para organizar sugestões de sensibilidade do Free Fire.

## Compilação automática na nuvem (GitHub Actions)

O projeto inclui um workflow que compila o APK automaticamente no GitHub.

1. Entre em https://github.com e crie uma conta, se ainda não tiver.
2. Crie um repositório novo, por exemplo `MiraProFF`.
3. Envie **todo o conteúdo desta pasta** para a raiz do repositório. Inclua a pasta oculta `.github`.
4. Abra a aba **Actions** do repositório.
5. Se necessário, confirme **I understand my workflows, go ahead and enable them**.
6. O workflow **Build MIRA PRO FF APK** será iniciado ao enviar para `main`/`master`. Também pode iniciar manualmente em **Actions > Build MIRA PRO FF APK > Run workflow**.
7. Quando terminar com sucesso, abra a execução e baixe o artefato **MIRA-PRO-FF-debug-apk** na seção **Artifacts**.
8. Extraia o ZIP baixado. Dentro estará `app-debug.apk`, que pode ser transferido para o Android e instalado.

## Compilação local

1. Abra a pasta no Android Studio.
2. Aguarde a sincronização do Gradle.
3. Selecione **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
4. O APK de depuração ficará em `app/build/outputs/apk/debug/app-debug.apk`.

## O que o protótipo faz

- Sliders de sensibilidade de 0 a 200.
- Sugestões iniciais por faixa de aparelho.
- Salva os valores localmente no celular.
- Permite restaurar valores de referência.

## Limites e segurança

O app não se conecta ao Free Fire nem altera arquivos, memória, controles ou configurações do jogo. Os valores são sugestões para inserir manualmente nas configurações do jogo. Não existe configuração universal: teste e ajuste aos poucos.

O workflow gera um APK **debug** para testes; não é uma versão assinada para publicação na Play Store. O artefato fica disponível por 14 dias no GitHub Actions.
