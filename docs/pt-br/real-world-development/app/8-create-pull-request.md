---
title: "Lição 8 - Crie e faça o merge da PR do recurso"
description: "Revise a filtragem, as instruções, a atualização da skill, o perfil de QA e os testes; depois, crie uma PR e use o Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

A implementação da filtragem, as atualizações das instruções, a atualização da skill, o perfil de garantia de qualidade (QA) e os testes estão salvos em uma única branch. Agora é hora de revisar tudo e abrir uma pull request. Você fez o merge da PR de avaliações por estrelas manualmente; desta vez, permitirá que o **Agent Merge** gerencie o processo.

> [!NOTE]
> Normalmente, dividiríamos o recurso, as atualizações das instruções, a atualização da skill e o agente de QA em algumas PRs separadas. Para simplificar o workshop, mantivemos todo o fluxo de filtragem e qualidade em uma sessão e branch, e incluiremos tudo nesta PR.

Nesta lição, você vai:

- aprender o que é o Agent Merge e como ele automatiza o ciclo de vida do merge.
- inspecionar toda a PR do recurso e as evidências de verificação.
- autorizar o Agent Merge somente depois da revisão e confirmar que a PR foi integrada.

## Cenário

Durante o fluxo de trabalho da filtragem, você usou o Copilot para planejar, implementar e verificar um recurso. Agora a Tailspin Toys quer automatizar o trabalho restante da PR, mantendo a autorização do merge sob controle do desenvolvedor.

## Apresentação do Agent Merge

O **Agent Merge** automatiza o trabalho restante para integrar uma pull request no aplicativo GitHub Copilot. Quando ativado, a sessão do aplicativo lê a PR e resolve o que estiver bloqueando o merge — corrigindo verificações de integração contínua (CI) com falha, respondendo aos comentários de revisão e fazendo rebase quando necessário — e faz o merge assim que o GitHub permite. Ele trabalha em segundo plano, continua funcionando após reinicializações do aplicativo e se desativa automaticamente quando a pull request é integrada.

Até agora, você selecionou **Merge pull request** manualmente. O Agent Merge pode assumir essa responsabilidade, mas sua capacidade de editar código e fazer merge ainda exige autorização explícita. Revise as ações permitidas e o trabalho antes de conceder permissão para fazer o merge.

## Use o Agent Merge para gerenciar a PR

Com todo o código pronto e revisado, vamos permitir que o Agent Merge gerencie o processo da PR.

1. Use o seletor de agentes para selecionar **Default agent**.
2. Selecione a lista suspensa ao lado de **Create PR**.
3. Selecione **Agent Merge**. O botão mudará para **Agent Merge**.
4. Selecione o botão **Agent Merge** para iniciar o processo. Selecionar a opção no menu suspenso, por si só, não inicia o processo.

O processo do Agent Merge começa. Ele vai:

- criar a pull request com título e descrição.
- se a sessão tiver sido iniciada a partir de uma issue, incluir uma referência à issue relacionada no corpo da descrição.
- fazer rebase ou tratar possíveis conflitos de merge com a branch de destino.
- monitorar o processo de CI para garantir que todas as verificações sejam aprovadas.
- monitorar a PR em busca de feedback de outras pessoas desenvolvedoras ou da revisão de código do Copilot e fazer alterações para resolver os comentários.
- opcionalmente, fazer o merge automático da PR quando tudo for aprovado.

Vamos permitir que o Agent Merge também faça o merge da PR quando todas as verificações forem aprovadas.

5. Revise o diff da PR e as evidências de verificação antes de conceder permissão para fazer o merge.
6. Selecione a lista suspensa ao lado de **Agent Merge**.
7. Confirme se há uma marca ao lado de **Merge pull request**.
8. Peça explicitamente ao agente que faça o merge:

    ```plaintext
    Merge the PR once all required checks and approvals pass. Do not bypass repository protections.
    ```

9. Acompanhe o progresso e resolva os bloqueios informados. Antes de continuar, confirme que o status da PR é **Merged**; a permissão de merge habilitada ou um agente em execução não confirma que o merge foi concluído.

> [!IMPORTANT]
> O Agent Merge não ignora as proteções do repositório nem permissões ausentes. Resolva esses bloqueios antes de continuar.

## Resumo e próximos passos

Você automatizou várias partes do desenvolvimento, incluindo a geração, o teste e a validação do código e o processo da pull request. Você:

- aprendeu o que é o Agent Merge e como ele automatiza o ciclo de vida do merge.
- inspecionou toda a PR do recurso e as evidências de verificação.
- autorizou o Agent Merge somente depois da revisão e confirmou que a PR foi integrada.

Em seguida, você [usará um canvas existente e criará um canvas de triagem][next-lesson] para explorar uma forma mais completa de inspecionar, planejar e visualizar o trabalho com o agente.

## Recursos

- [Gerenciar issues e pull requests com o aplicativo GitHub Copilot][managing-issues-prs]
- [Sobre o aplicativo GitHub Copilot][about-copilot-app]

[next-lesson]: ../9-canvases/
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
