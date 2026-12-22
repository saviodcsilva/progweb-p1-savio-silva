# Relatório de avaliação heurística — Loja Esportiva

Sávio da Costa Silva · Programação Web · UEPB

Avaliei o painel local de clientes e pedidos em http://127.0.0.1:5500, no Chrome 159 para Windows, em janela anônima.

## Lighthouse — Acessibilidade, Desktop

Antes das correções — **100/100**

![Auditoria inicial da Loja Esportiva](docs/s6/lighthouse-antes.webp)

Depois das correções — **100/100**

![Auditoria após as duas correções](docs/s6/lighthouse-depois.webp)

A nota permaneceu em 100/100. O teste manual mostrou duas mudanças que a pontuação não registrou. O aviso de erro desapareceu ao iniciar a edição e o foco ficou visível após a exclusão.

## Teste do teclado e atualização da página (SPA)

- **Cadastro** — Consegui cadastrar um cliente usando apenas o teclado.
- **Edição** — O botão Editar recebeu foco visível. Ao iniciar a edição, o foco passou para o campo Nome. Depois da correção, o alerta de e-mail duplicado desapareceu ao entrar nesse modo.
- **Exclusão** — Na captura inicial, a linha sumiu sem um indicador de foco visível. Ao repetir a remoção com Tab e Enter após a correção, vi o contorno no título Clientes.
- **Carregamento** — Quando a conexão com a API falhou, o painel exibiu uma mensagem e a opção “Tentar de novo”. O código prevê os avisos “Carregando clientes…” e “Carregando pedidos…” enquanto as consultas estão pendentes.
- **Mensagens** — Os avisos de cadastro, erro e remoção aparecem no topo. A região usa `role="status"` e `aria-live="polite"`. O teste visual não confirma a leitura em voz alta.

## Achados antes das correções

A gravidade varia de 0 (sem problema) a 4 (problema crítico).

### Problema 1 — Subtítulo técnico

- Onde — Cabeçalho.
- Observação — Abaixo do nome da loja aparecem detalhes de JavaScript, Bootstrap e API que não ajudam a cadastrar clientes ou registrar pedidos.
- Heurística 8 — Estética e design minimalista.
- Gravidade — 1. O texto ocupa espaço sem impedir a tarefa.
- Correção proposta — Retirar a descrição técnica do cabeçalho e mantê-la no README.

![Subtítulo técnico abaixo do nome da loja](docs/s6/p1.webp)

### Problema 2 — Confirmação sem o nome do cliente

- Onde — Aviso de sucesso após o cadastro.
- Observação — O formulário fica vazio e o aviso mostra apenas “Cliente cadastrado”. Para conferir qual registro entrou, é preciso procurá-lo na tabela.
- Heurística 1 — Visibilidade do estado do sistema.
- Gravidade — 1. A tabela permite conferir o resultado.
- Correção proposta — Incluir no aviso o nome devolvido pela API.

![Mensagem genérica acima do cadastro e da tabela](docs/s6/p2.webp)

### Problema 3 — Erro distante do campo de e-mail

- Onde — Formulário de clientes.
- Observação — Ao repetir um e-mail, o aviso no topo explica o conflito. Junto ao campo, não há indicação do erro nem orientação sobre como resolver o conflito.
- Heurística 9 — Reconhecimento e recuperação de erros. Acessibilidade — Compreensível.
- Gravidade — 2. É preciso relacionar o aviso ao campo e voltar a ele.
- Correção proposta — Mostrar uma orientação junto ao e-mail, usar aria-invalid e aria-describedby e levar o foco ao campo quando houver duplicidade.

![E-mail repetido e aviso separado do campo](docs/s6/p3.webp)

### Problema 4 — Alerta antigo durante a edição

- Onde — Transição do cadastro para edição de cliente.
- Observação — Depois de uma tentativa de cadastro com e-mail repetido, selecionei Editar. O botão mudou para “Salvar alterações”, mas o aviso anterior permaneceu na tela antes mesmo de eu salvar qualquer alteração.
- Heurística 1 — Visibilidade do estado do sistema. SPA — Atualização de mensagens.
- Gravidade — 2. O aviso pode ser interpretado como erro na edição atual.
- Correção proposta — Limpar o aviso anterior ao entrar na edição.

![Aviso de duplicidade ainda visível durante a edição](docs/s6/p4.webp)

### Problema 5 — Falta de referência visual após remover um cliente

- Onde — Lista de clientes, após a exclusão.
- Observação — O botão Remover desapareceu com a linha. A mensagem “Cliente removido.” apareceu, mas nenhum elemento da página ficou visivelmente destacado para continuar a navegação.
- Heurística 1 — Visibilidade do estado do sistema. Acessibilidade — Operável. SPA — Foco após atualização da lista.
- Gravidade — 3. Quem usa o teclado pode perder a referência de onde continuar.
- Correção proposta — Após atualizar a lista, mover o foco para o título Clientes e exibir um contorno visível.

![Tabela após a remoção sem foco aparente](docs/s6/p5.webp)

## Correções feitas

| Problema | Alteração | Commit |
|---|---|---|
| 4 | Limpeza do aviso anterior ao entrar na edição de cliente. | `f0285c7` |
| 5 | Foco programático e contorno no título Clientes após a remoção. | `4b329ee` |

## Resumo

Dos 5 problemas identificados, 2 foram corrigidos e 3 ficaram para o Projeto 2. Um recebeu gravidade 3 e nenhum recebeu 4. Dois envolvem acessibilidade (3 e 5) e dois envolvem a atualização da SPA (4 e 5). O problema 5 pertence às duas categorias.

### Prioridades para o Projeto 2

1. Problema 3 — Facilitar a correção do e-mail diretamente no formulário.
2. Problema 2 — Permitir a conferência do nome sem percorrer a tabela.
3. Problema 1 — Destacar as tarefas da loja no cabeçalho.
