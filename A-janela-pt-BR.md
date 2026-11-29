# A janela

| Parte | O que faz |
| --- | --- |
| **Barra de navegação** (esquerda) | Agrupa as páginas, cada grupo com um tom próprio: *Início*; *Criar* (imagens novas): Texto, Imagem, Tela, Vídeo, Ilusão; *Editar* (uma imagem que você já tem): Inpainting, Melhorar, Ampliar, Restaurar, Digitalizar, Revelar; *Ferramentas*: Pose, LoRA, Treino; *Biblioteca*: Modelos, Histórico, Favoritos, Dicas. Numa janela baixa demais para eles, a barra fica mais larga e mostra os grupos em duas colunas. Os ícones na parte de baixo abrem Ajustes, Registros, Novidades, Licenças e Sobre. |
| **Área de trabalho** (centro) | A entrada da página (prompt, imagem, tela) e, abaixo dela, os resultados desta página. Um resultado cujo arquivo foi apagado ou movido aparece como *Arquivo ausente*; <img src="images/icons/x.svg" width="14" height="14" alt="×"> o remove da lista. |
| **Painel de ajustes** (direita) | Modelo, estilo, tamanho e tudo o mais que molda o resultado. |
| **ⓘ** e **!** | Pequenos selos laranja cujo texto abre quando o ponteiro está sobre eles: **ⓘ** (um anel) é informação simples; **!** (preenchido) avisa que o app faz algo diferente do padrão, por ex. valores que diferem da sugestão do modelo ou um modelo que roda com streaming do SSD. |
| **Barra de tarefas** (embaixo) | A tarefa em andamento: progresso, tempo restante, segundos por passo e **Cancelar**. Quatro chips mostram o que o Mac está fazendo: a memória ocupada pelo VulKara e seus motores, a CPU e a GPU como medidores de nível, e os caches de streaming do SSD com o espaço restante no disco deles (laranja abaixo de 20 GB). Um clique neles abre **Hardware**. **Fila** abre a lista de todas as tarefas. |

As páginas continuam ativas quando você alterna entre elas. Um prompt escrito pela metade continua lá quando você
volta, assim como uma tela ou uma pose. Cada página de geração também lembra seus ajustes depois de reiniciar.

### A fila

- As tarefas rodam **uma de cada vez**, na ordem em que foram adicionadas. Você pode adicionar mais tarefas enquanto
  uma está rodando.
- **Imagens** > 1 adiciona uma tarefa por imagem. As seeds contam a partir da seed escolhida, ou de uma aleatória, então
  cada imagem de uma série pode ser feita de novo.
- No painel da fila, **Cancelar** para a tarefa em andamento e **Remover** tira da lista uma tarefa em espera ou
  concluída. **Limpar concluídas** esvazia a lista de tarefas concluídas.
- Quando a última tarefa em espera termina, o Mac toca um som curto. Você pode desativar isso em Ajustes → Conteúdo →
  *Tocar um som quando a fila terminar*.
- Nenhuma tarefa começa enquanto uma LoRA está em treinamento.
- Fechar a janela não para as tarefas: o VulKara continua rodando com seu ícone na barra de menus (a tarefa em
  andamento, o progresso e quantas aguardam; **Abrir VulKara**, **Monitor**, **Verificar atualização…**, **Ajustes**). **Sair do VulKara** (⌘Q, ou
  no menu do ícone) encerra o app e seus motores; com o acesso remoto ligado, a interface web remota continua
  acessível até lá, e o menu do ícone avisa. **Ajustes…** no menu do app tem ⌘, .
