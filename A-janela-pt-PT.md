# A janela

| Parte | O que faz |
| --- | --- |
| **Barra de navegação** (esquerda) | Agrupa as páginas, cada grupo com um tom próprio: *Início*; *Criar* (imagens novas): Texto, Imagem, Tela, Vídeo, Ilusão; *Editar* (uma imagem que já tem): Inpainting, Melhorar, Ampliar, Restaurar, Digitalizar, Revelar; *Ferramentas*: Pose, LoRA, Treino; *Biblioteca*: Modelos, Histórico, Favoritos, Dicas. Numa janela demasiado baixa para todos, a barra alarga e mostra os grupos em duas colunas. Os ícones na parte de baixo abrem Definições, Registos, Novidades, Licenças e Acerca. |
| **Área de trabalho** (centro) | A entrada da página (prompt, imagem, tela) e, por baixo, os resultados desta página. Um resultado cujo ficheiro foi apagado ou movido aparece como *Ficheiro em falta*; <img src="images/icons/x.svg" width="14" height="14" alt="×"> remove-o da lista. |
| **Painel de definições** (direita) | Modelo, estilo, tamanho e tudo o resto que dá forma ao resultado. |
| **ⓘ** e **!** | Pequenos selos laranja cujo texto abre quando o cursor está sobre eles: **ⓘ** (um anel) é informação simples; **!** (preenchido) avisa que a app faz algo diferente do habitual, por ex. valores que diferem da sugestão do modelo ou um modelo que é executado com streaming do SSD. |
| **Barra de tarefas** (em baixo) | A tarefa em curso: progresso, tempo restante, segundos por passo e **Cancelar**. Quatro chips mostram o que o Mac está a fazer: a memória ocupada pelo VulKara e pelos seus motores, a CPU e a GPU como medidores de nível, e as caches de streaming do SSD com o espaço restante no respetivo disco (laranja abaixo de 20 GB). Um clique neles abre **Hardware**. **Fila** abre a lista de todas as tarefas. |

As páginas continuam ativas quando alterna entre elas. Um prompt escrito a meio continua lá quando regressa, tal como
uma tela ou uma pose. Cada página de geração também se lembra das suas definições depois de reiniciar.

### A fila

- As tarefas são executadas **uma de cada vez**, pela ordem em que foram adicionadas. Pode adicionar mais tarefas
  enquanto uma está a ser executada.
- **Imagens** > 1 adiciona uma tarefa por imagem. As seeds contam a partir da seed escolhida, ou de uma aleatória, pelo
  que cada imagem de uma série pode ser refeita.
- No painel da fila, **Cancelar** para a tarefa em curso e **Remover** retira da lista uma tarefa em espera ou
  concluída. **Limpar concluídas** esvazia a lista de tarefas concluídas.
- Quando a última tarefa em espera termina, o Mac reproduz um som curto. Pode desativá-lo em Definições → Conteúdo →
  *Reproduzir um som quando a fila terminar*.
- Nenhuma tarefa começa enquanto uma LoRA está a ser treinada.
- Fechar a janela não para as tarefas: o VulKara continua a correr com o seu ícone na barra de menus (a tarefa em
  curso, o progresso e quantas esperam; **Abrir VulKara**, **Monitor**, **Verificar atualização…**, **Definições**). **Sair do VulKara** (⌘Q, ou no
  menu do ícone) termina a app e os seus motores; com o acesso remoto ligado, a interface web remota continua
  acessível até lá, e o menu do ícone avisa. **Definições…** no menu da app tem ⌘, .
