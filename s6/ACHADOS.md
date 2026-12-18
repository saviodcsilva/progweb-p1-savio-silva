# S6 · Parte A — Achados no painel de clientes

Avaliador: Sávio da Costa Silva

| # | Onde | O que observei | Heurística | Gravidade (0–4) | Conserto |
|---|------|----------------|------------|-----------------|---|
| 1 | Cadastro | A ação de salvar aparece como “POST”. | 2 — Correspondência com o mundo real | 3 | A8 — Salvar cliente |
| 2 | Campos | Depois de preencher os campos, os nomes deles desaparecem. | 6 — Reconhecimento em vez de memorização | 2 | A8 — Rótulos permanentes |
| 3 | Documento | O campo mostra “nr_doc” e não indica qual documento usar nem quantos dígitos preencher. | 5 — Prevenção de erros | 3 | A8 — CPF com instrução de formato |
| 4 | Cabeçalho | O título “SISBANK :: MÓDULO CAD_CLI v0.3” usa siglas técnicas para identificar o cadastro de clientes. | 2 — Correspondência com o mundo real | 2 | A6 — Banco UEPB · Clientes |
| 5 | Cabeçalho | Dados como “req”, “env=dev” e “build” ocupam espaço na tela de cadastro. | 8 — Estética e design minimalista | 1 | A8 — Informações removidas |
| 6 | Lista | As colunas “nm” e “doc” têm títulos abreviados que exigem interpretar os exemplos da tabela. | 2 — Correspondência com o mundo real | 2 | A8 — Nome e CPF |
| 7 | Ações da lista | A edição aparece como “alt” ao lado de um X verde, sem indicação clara do que cada ação faz. | 4 — Consistência e padrões | 3 | A8 — Editar e Remover |
| 8 | Tabela | As letras claras sobre o fundo branco dificultam a leitura dos registros. O Lighthouse também apontou contraste insuficiente. | WCAG — Perceptível | 3 | A7 — Contraste corrigido |
| 9 | Ações da lista | Usando Tab, não consegui chegar às ações de editar e excluir. | WCAG — Operável | 4 | A8 — Consegui acessar os botões de edição e remoção com Tab. |

## Lighthouse (Acessibilidade, Desktop)

- Antes dos consertos: 47/100
- Depois do Passo A6: 93/100
- Depois do Passo A7: 100/100
- Depois do Passo A8: 100/100

## Teste do teclado

- Antes: consegui identificar o foco nos campos e preenchê-los. Na primeira tentativa, usei 12345 no documento e não consegui salvar. Também não consegui alcançar a edição e a exclusão com Tab.
- Depois do A8, consegui cadastrar, editar e excluir um cliente usando apenas o teclado. Após a exclusão, o foco ficou visível no título “Clientes cadastrados”.

## Mensagem após a exclusão

Na primeira tentativa de exclusão, o cliente saiu da lista e restaram os três registros iniciais. Mesmo assim, o painel exibiu “Erro: Cliente não encontrado.”. A mensagem contradiz o resultado visível e deixa dúvida sobre o sucesso da operação. Esse problema de visibilidade do estado do sistema (heurística 1) permaneceu após o A8. Gravidade estimada em 2, pois a tarefa foi concluída e a mensagem obriga o usuário a conferir a lista para verificar o resultado.

## Comparação

A nota chegou a 100 no A7, quando as ações ainda apareciam como “POST”, “alt” e “×”. No A8, a nota permaneceu igual, mas a tela passou a indicar o formato do CPF e a exibir as ações por extenso. A nota automática sozinha não mostra se é possível concluir cada tarefa pelo teclado.
