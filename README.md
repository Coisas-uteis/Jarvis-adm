# JARVIS ADM

Esqueleto inicial do app Android nativo (Kotlin + Jetpack Compose), com:

- Tela principal: esfera de energia (pequena em modo texto, cresce em modo voz),
  saudação, lista de mensagens, campo de entrada e botão de microfone.
- Navegação inferior: Início, Histórico, Arquivos, Configurações (as três últimas
  ainda são telas provisórias).
- Workflow de CI (`.github/workflows/build-apk.yml`) que compila o APK de debug
  automaticamente a cada `push` na branch `main`.

Isto é o **ponto de partida visual/estrutural**, ainda sem conexão real com o
backend híbrido (motor nuvem/local, agentes, memória) do OpenJarvis — isso entra
na próxima etapa, em `ChatViewModel.kt` (já marcado com `TODO`).

## 1. Subir para o GitHub (pelo celular, pelo navegador)

1. Crie uma conta em https://github.com (se ainda não tiver).
2. Crie um repositório novo (público ou privado, sua escolha).
3. No próprio navegador do celular, use a opção **"Upload files"** (em
   `github.com/SEU_USUARIO/SEU_REPO/upload/main`) e arraste todos os arquivos
   e pastas deste projeto, preservando a estrutura de pastas (incluindo a pasta
   oculta `.github/`).
4. Faça o commit direto na branch `main`.

## 2. Baixar o APK gerado

1. No repositório, abra a aba **Actions**.
2. Espere o workflow "Build APK" terminar (ícone verde).
3. Abra a execução concluída → role até **Artifacts** → baixe
   `jarvis-adm-debug-apk`.
4. Dentro do `.zip` baixado está o `app-debug.apk`, pronto para instalar no
   celular (ative "Instalar de fontes desconhecidas" quando o Android pedir).

Esse é um **APK de debug**: funciona perfeitamente para testar, mas não é
assinado para distribuição/loja. Para gerar uma versão assinada de release,
veja o passo 3.

## 3. (Quando quiser) gerar um APK assinado de release

Isso exige uma chave de assinatura só sua — ninguém mais deve ter acesso a ela,
nem eu. Ela não pode ser recriada se for perdida, então guarde com cuidado.

1. No computador (ou usando o próprio GitHub Codespaces, pelo navegador),
   gere a chave uma única vez:
   ```
   keytool -genkeypair -v -keystore jarvis-release.keystore \
     -alias jarvis -keyalg RSA -keysize 2048 -validity 10000
   ```
2. No repositório GitHub, vá em **Settings → Secrets and variables → Actions**
   e crie os secrets:
   - `KEYSTORE_BASE64` (o keystore acima, convertido para base64)
   - `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`
3. Me avise quando tiver isso pronto que eu adiciono um segundo job ao
   workflow (`assembleRelease` assinado) usando esses secrets.

## Próximas etapas (em ordem)

1. Conectar `ChatViewModel` ao backend real (servidor do OpenJarvis adaptado,
   streaming de respostas).
2. Implementar captura de áudio real (`onAudioAmplitude`) ligada ao microfone,
   para a esfera reagir ao volume de fala de verdade.
3. Portar memória, segurança e roteador híbrido nuvem/local do OpenJarvis.
4. Implementar as telas de Histórico, Arquivos e Configurações.
