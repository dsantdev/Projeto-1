Projeto 1

Gerenciador de Tarefas

Aplicação web para cadastrar, acompanhar, filtrar e excluir tarefas. Os dados ficam salvos no próprio navegador, então não se perdem ao atualizar a página ou fechar o navegador. Projeto prático do curso de Desenvolvimento Front-end.

Autora: Daniele Sant'Anna Vaz

Funcionalidades:
- Cadastro de tarefas com descrição, categoria, prioridade e data de conclusão
- Validação do formulário, com mensagem indicando o que precisa ser corrigido
- Lista de tarefas atualizada na hora, sem recarregar a página
- Conclusão de tarefas, com opção de desfazer e mudança visual (texto riscado e indicação "Concluída")
- Exclusão de tarefas com confirmação
- Filtros por situação (todas, pendentes e concluídas) e por categoria
- Pesquisa por texto na descrição das tarefas
- Ordenação das tarefas por data de conclusão
- Botão para excluir todas as tarefas concluídas, com confirmação
- Indicadores de total, pendentes, concluídas e atrasadas, atualizados automaticamente
- Tarefas salvas no navegador e mantidas ao atualizar a página
- Cores diferentes para cada nível de prioridade
- Mensagem exibida quando não há tarefas cadastradas

Como funciona:

Todas as tarefas ficam em um array no JavaScript. Sempre que o usuário adiciona, conclui ou exclui uma tarefa, o array é alterado, salvo no localStorage (convertido em texto com JSON) e a tela é redesenhada a partir dele. Ao abrir a página, o script lê o que está salvo e carrega as tarefas na interface.

Os filtros, a pesquisa e a ordenação alteram apenas o que é exibido. Os dados armazenados e os indicadores não são afetados por eles. Uma tarefa é considerada atrasada quando está pendente e sua data de conclusão é anterior à data de hoje.


Tecnologias:

HTML
CSS
JavaScript (DOM, eventos, arrays, funções e localStorage)
Estrutura do projeto: gerenciador-tarefas/

index.html
style.css
script.js
Como executar: Baixe ou clone este repositório. Abra o arquivo index.html no navegador.

Não é necessário instalar nada nem ter conexão com a internet.