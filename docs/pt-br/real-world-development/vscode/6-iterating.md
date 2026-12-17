---
title: "Exercício 6 - Iterar no trabalho do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
next: false
---

| [← Lição anterior: Monitorar e gerenciar agentes][previous-lesson] |
| :-- |

## Revise o trabalho

Durante este laboratório, você trabalhou com o GitHub Copilot em várias tarefas para melhorar a experiência do usuário. Usou o modo agente para adicionar filtragem no cliente e no servidor, o servidor MCP do Playwright para testar esse trabalho manualmente no navegador e, depois, um agente personalizado para implementar recursos de acessibilidade — controles de alto contraste e tema claro — e orientar a sessão em andamento para ampliar o trabalho. Agora é hora de publicar o trabalho local e revisá-lo da mesma forma que sua equipe faria.

### Cenário

Os fundamentos do design de software e do DevOps não mudam com a adição da IA generativa. Você ainda precisa de um ciclo de revisão real para tudo o que o Copilot produz. Com isso em mente, vamos enviar as alterações de acessibilidade do codespace ao repositório, abrir uma pull request e examinar o diff antes de envolver o restante da equipe.

## Publique os recursos de acessibilidade

Os controles de alto contraste e tema claro implementados com o agente personalizado de acessibilidade nos [Exercícios 4][exercise-4] e [5][exercise-5] estão no codespace como alterações já registradas em commits. Vamos enviá-las para uma branch e abrir uma pull request para que o restante da equipe possa revisar.

1. Volte ao codespace.
2. Abra a visualização **Source Control** no VS Code.
3. Confirme se as alterações de acessibilidade foram registradas em commits. Se houver alterações do Exercício 5 ainda sem commit, prepare-as e faça um commit agora, com uma mensagem descritiva, como `Add high-contrast and light-mode toggles`.
4. Publique a branch selecionando **Publish Branch** (ou use o menu **...** → **Push**).
5. O VS Code oferecerá a opção de abrir a nova branch no github.com. Aceite a solicitação ou acesse o repositório manualmente e selecione **Compare & pull request** no banner da branch.
6. Defina um título claro (por exemplo, `Add high-contrast and light-mode toggles`) e uma descrição curta que resuma o que foi feito e por quê.
7. Selecione **Create pull request**.
8. Depois que a PR estiver aberta, selecione a guia **Files changed** para revisar o trabalho de ponta a ponta. Preste atenção especial a:
   - os componentes de interface para alternar entre os modos.
   - o uso do armazenamento local para persistir as preferências.
   - as alterações de CSS ou de estilo para os modos de alto contraste e claro.
   - os atributos de acessibilidade, como rótulos ARIA e navegação pelo teclado.
   - o código JavaScript/TypeScript que gerencia a alternância entre os modos.

9. Volte à guia **Conversation**.
10. Se houver fluxos de trabalho aguardando aprovação, selecione **Approve and run workflows**.

    ![Aprovar e executar fluxos de trabalho](../../../_images/shared-approve-workflows.png)

11. Aguarde a conclusão dos fluxos de trabalho. Se tudo correr bem, eles deverão ser aprovados.

> [!TIP]
> Quer uma segunda opinião sobre o trabalho de acessibilidade? Mencione `@copilot` em um comentário da PR com uma solicitação como "revise este PR em busca de outros problemas relacionados às WCAG" ou "sugira melhorias para a navegação pelo teclado". O Copilot iniciará uma nova sessão para responder ao comentário.

## Exercício opcional - continue explorando localmente

Trabalhar de forma iterativa com um agente no IDE é uma habilidade, e a única forma de desenvolvê-la é praticando. Algumas ideias para próximas sessões que você pode executar no VS Code:

- Adicione um formulário de interesse para apoiadores na página de detalhes do jogo.
- Implemente paginação na lista de jogos.
- Adicione validação de entrada e tratamento de erros aos helpers de acesso a dados em `src/lib/`.
- Amplie o escopo do agente de acessibilidade — por exemplo, audite a ordem de foco do teclado em todo o site.

## Resumo

Parabéns — você concluiu o fluxo do VS Code! Neste laboratório, você:

- **Usou o MCP do Playwright para testar manualmente o recurso.** Adicionou o servidor MCP do Playwright e pediu ao Copilot que controlasse um navegador para verificar a filtragem antes de abrir uma pull request.
- **Orientou o modo agente em alterações coordenadas na stack.** Adicionou um recurso de filtragem que envolveu o cliente, o servidor e os testes em uma única sessão.
- **Usou um agente personalizado.** Selecionou o agente personalizado de acessibilidade e acompanhou a implementação do modo de alto contraste no repositório.
- **Gerenciou e orientou uma sessão de agente.** Revisou as alterações propostas diretamente no editor, aceitou as desejadas e ampliou a sessão com um pedido de tema claro.
- **Concluiu o fluxo com uma pull request.** Publicou o trabalho local e o revisou de ponta a ponta da mesma forma que sua equipe faria.

## Revisão e próximos passos

Este é o fim do fluxo obrigatório do VS Code. Se quiser, você pode encerrar o workshop aqui.

Para conhecer outros recursos de agentes do Copilot, os demais fluxos abordam cenários relacionados em ambientes diferentes:

- 💻 **[Fluxo da CLI](../../cli/)** — entregue duas alterações revisadas no terminal usando os modos Plan e Autopilot, skills, um agente personalizado de QA, MCP do Playwright, Agent Merge e transferências com reconhecimento de contexto.
- ☁️ **[Fluxo do agente na nuvem](../../cloud/)** — concentre-se em atribuir issues ao agente na nuvem, monitorar sessões pela página de agentes e iterar de forma assíncrona em pull requests.

Você também pode continuar desenvolvendo o que começou aqui. O [awesome-copilot][awesome-copilot] é uma ótima fonte de arquivos de instruções, agentes personalizados e skills que você pode adaptar aos seus projetos.

Como extensão opcional, [Opcional: Incorporar o Foundry][exercise-7] usa o VS Code e o Microsoft Foundry Toolkit para preparar um modelo, implantar um Backer Concierge e conectá-lo ao site.

## Recursos

- [GitHub Copilot][github-copilot]
- [Copilot Chat no VS Code][copilot-chat-vscode]
- [Usar o modo agente][agent-mode]

---

| [← Lição anterior: Gerenciar agentes][previous-lesson] |
|:--|

[previous-lesson]: ../5-managing-agents/
[exercise-4]: ../4-custom-agents/
[exercise-5]: ../5-managing-agents/
[exercise-7]: ../7-foundry-toolkit/
[github-copilot]: https://github.com/features/copilot
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
[awesome-copilot]: https://github.com/github/awesome-copilot
