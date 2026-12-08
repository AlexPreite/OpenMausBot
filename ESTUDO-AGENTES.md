# Estudo: o que cada agente faz no OpenMausBot

Anotações do Alex (fonte: README e docs do repo original milind-soni/OpenMausBot, lidos em 08/12/2026). Reel de origem: instagram.com/reel/Df22NZCB82N (ianagringa).

## Ideia central
Um app de chat onde cada bot é um agente de verdade, com personalidade, modelo, computador e apps próprios. Você conversa com eles como contatos e aprova o que for arriscado.

## Os agentes (motores) por trás dos bots
- Claude (CLI local): roda o bot usando seu login do Claude. Útil: código, texto, raciocínio longo.
- Codex (CLI local): roda o bot usando seu login do ChatGPT/Codex. Útil: programar e editar arquivos.
- Grok Build (SDK embutido): terceiro motor, vem com o app.
- Agente de computador na nuvem: usa uma máquina Linux (boat.dev) para navegar, clicar e rodar comandos.
- Cua Driver: controla o seu próprio computador (só com opt-in).

## Papéis dentro da equipe
- Bots: cada um com modelo e função própria (ex.: pesquisador, dev, atendimento).
- Chief of Staff: coordena os outros bots do canal e distribui tarefas.
- Jev / modelo de decisão: escolhe rápido qual bot responde cada mensagem (docs/decision-model.md).
- Corretor de permissões: transforma ações de risco (shell, editar arquivo) em cartões Permitir/Negar.
- Rotinas: tarefas agendadas dos bots, que chegam pausadas.

## Peças de infraestrutura
- Servidor local (127.0.0.1:8799) dono de todos os processos de agente; transcrições em ~/.openmausbot.
- Composio: 500+ apps (Gmail, Slack, GitHub, Notion) por OAuth.
- Servidor MCP: Claude Desktop ou Cursor controlam a equipe de fora (docs/mcp-server.md).
- CLI `openmausbot`: monta equipe por arquivo (team.yaml) e roda tarefas em scripts/CI (docs/headless-cli.md).
- Equipes em um arquivo Markdown: instalar um time pronto, com canais e rotinas (docs/team-sharing.md).
- Voz: ElevenLabs, Fish Audio, Grok, vozes do Mac.

## Produtos fechados que ele imita
Grok Bot (xAI), Meta Muse, OpenAI dots, Cue (Manus). O README compara cada um.

## Como usar na empresa de tech (ideias)
1. Um bot por função: atendimento, pesquisa de produto, dev, conteúdo.
2. Chief of Staff para dividir o trabalho.
3. Rotinas para relatórios diários.
4. Ligar Gmail/Slack/GitHub via Composio.
5. Começar com 2 bots e aprovação manual de tudo.

## Pendente
Ler os docs um a um (bot-api, memory, proactive-routines, approval-levels) e detalhar cada agente.
