# KUCHIKI IA — Android Beta 0.1

Projeto Android mínimo com WebView e workflow do GitHub Actions para gerar um APK de depuração.

## Importante
Esta versão é um protótipo instalável da interface. Ainda NÃO possui integração real com a OpenAI.
Não coloque uma chave de API dentro do APK ou do repositório. A próxima etapa é criar um backend privado.

## Gerar APK no GitHub
1. Crie um repositório GitHub vazio.
2. Envie todos os arquivos e pastas deste projeto para a raiz do repositório.
3. Abra a aba Actions.
4. Se necessário, habilite GitHub Actions.
5. Execute "Build KUCHIKI IA APK" com Run workflow.
6. Ao concluir, abra a execução e baixe o artefato KUCHIKI-IA-Beta-0.1-APK.
7. Extraia o ZIP do artefato para obter app-debug.apk.

O APK debug serve para testes. Para distribuição pública, será necessário gerar uma versão release assinada com chave de assinatura protegida.
