# Lucky One Block — Minecraft Java 26.3

Mod Fabric **somente para o servidor**. Os jogadores podem entrar usando o cliente vanilla, sem instalar este mod.

## O que foi ajustado nesta revisão

- Estrutura Gradle corrigida: classes Java em `src/main/java` e `fabric.mod.json` em `src/main/resources`.
- Workflow do GitHub Actions movido para `.github/workflows/build.yml`, local que o GitHub reconhece.
- Dependências atualizadas para as versões recomendadas pelo Fabric para 26.3.
- Dependências Fabric declaradas com `modImplementation`.
- Configuração agora grava também a dimensão do Lucky Block; assim, o bloco não é procurado sempre no Overworld.
- Execução dos comandos agora usa o jogador como entidade de origem (`@s`), em vez de montar um `execute as` com UUID.
- Criação da pasta de configuração antes de salvar o JSON.
- O mod declara `environment: "server"` e não inclui código de cliente.

## Como usar

1. Instale Fabric Loader e Fabric API 26.3 no servidor.
2. Coloque o JAR do mod na pasta `mods` do servidor.
3. Inicie o servidor e entre como operador.
4. Fique sobre o local desejado e execute `/onelucky set`.
5. Use `/onelucky count` para ver quantos eventos foram carregados.
6. Use `/onelucky test <n>` para testar um evento específico.

Os jogadores não precisam instalar o mod no cliente.

## Compilar

Requer JDK 25 e Gradle 9.6.0. Na pasta do projeto, execute:

```bash
gradle build
```

O JAR de distribuição será gerado em `build/libs/`.

Também há um workflow pronto: envie o conteúdo deste projeto para um repositório GitHub. Em **Actions**, execute **Build Lucky One Block** e baixe o artefato `luckyoneblock-26.3`.

## Configuração

O arquivo `config/luckyoneblock.json` é criado automaticamente depois de `/onelucky set`. Ele guarda as coordenadas, a dimensão e o ID do bloco visual. Projetos antigos sem a propriedade `dimension` continuam sendo carregados no Overworld.

## Observação importante

Esta revisão corrige problemas estruturais e de lógica identificados no código. Não foi possível executar a compilação nem testar dentro do Minecraft neste ambiente, então o JAR ainda precisa ser compilado e testado com JDK 25 e as dependências 26.3. Alguns eventos individuais usam formatos de dados/comandos que podem ter mudado no Minecraft recente; se algum falhar, o servidor registra o evento e o comando no `latest.log`.
