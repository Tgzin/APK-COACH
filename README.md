# FF Aim Coach — Android starter 1.0

Projeto inicial Android Studio em Kotlin. Package: `com.brr.ffaimcoach`.

## O que está implementado
- Tela inicial simples para iniciar/parar captura de tela.
- Consentimento explícito do Android via MediaProjection.
- Serviço em primeiro plano com notificação persistente.
- ImageReader consome frames localmente; nenhuma imagem é salva ou enviada.
- Estrutura de ponto de extensão para adicionar um detector de visão computacional.

## Limites importantes desta versão
- Não contém APK compilado.
- Não contém modelo treinado para reconhecer personagens/oponentes.
- Não desenha caixas, setas ou indicações sobre adversários em partidas competitivas. O projeto destina-se a captura e análise de treino próprio; assistência visual que destaque oponentes em partida ao vivo pode dar vantagem indevida e violar regras do jogo.
- A captura é um esqueleto funcional, não um produto final de análise.

## Como abrir e compilar
1. Instale Android Studio (versão compatível com Android Gradle Plugin 8.7.3) e JDK 17.
2. Abra a pasta `FFAimCoach` no Android Studio.
3. Aguarde o Gradle Sync.
4. Conecte o telefone com depuração USB ou use um emulador.
5. Execute `app`.
6. Toque em **INICIAR CAPTURA PARA TREINO** e aceite a autorização do Android.

## Próximas etapas técnicas
1. Adicionar tela de calibração de HUD e resolução.
2. Implementar análise de retículo e alvos de treino controlados, sem reconhecimento/realce de adversários reais em partidas competitivas.
3. Criar relatório de consistência, tempo de reação e estabilidade da mira.
4. Testar consumo térmico e de bateria no POCO X7 Pro.


## Gerar o APK sem Android Studio (GitHub Actions)
1. Crie um repositório no GitHub e envie o conteúdo desta pasta.
2. Abra a aba **Actions** e execute o workflow **Build APK** (ou faça um push).
3. Ao final, baixe o artefato **FFAimCoach-debug-apk**, que contém `app-debug.apk`.
4. Copie o APK para o POCO X7 Pro, permita a instalação de apps desconhecidos para o gerenciador de arquivos e instale.

O APK gerado é de depuração (assinado com a chave debug padrão). Para distribuição, é necessário assinar uma versão release com sua própria keystore.

## Privacidade
A captura requer autorização do usuário a cada sessão. O código atual mantém os frames no dispositivo e os descarta imediatamente após recebê-los.
