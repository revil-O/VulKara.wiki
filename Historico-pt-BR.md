# Histórico

![Histórico](images/screenshots/pt-BR/history.jpg)

Todas as tarefas concluídas, as mais recentes primeiro, com todos os ajustes. Uma imagem que não está mais onde foi
salva (outro disco, uma pasta movida) é encontrada de novo pelo nome na pasta `pictures` do histórico ou na pasta de
imagens; o histórico passa a guardar o novo caminho (resultados e favoritos; o arquivo anterior fica como
`entries.jsonl.before-repair-<data>`).

- **Buscar** encontra palavras em prompts, nomes de modelos e rótulos.
- **Selecionar**: um clique seleciona um item, ⌘ + clique adiciona ou remove um, ⇧ + clique seleciona um intervalo, ⌘A
  seleciona tudo e Esc limpa a seleção.
- **Abrir**: clique duplo, ↩ ou Espaço abre a visualização grande.
- **⌫** move os itens selecionados **para a Lixeira**, junto com os arquivos, depois de uma confirmação.

O painel de um item mostra a imagem grande (até metade da largura da janela; uma imagem em retrato só tão alta quanto uma quadrada) e, abaixo dela, no terço esquerdo,
todos os seus botões, um embaixo do outro: **Favorito**, **Salvar como**, **Mostrar no Finder**, **Compartilhar** e **Copiar imagem** para cada
imagem, depois os três botões do item. Ao lado, separados por uma linha, ficam os ajustes e depois o prompt e o prompt negativo, cada um com seu título. Eles continuam
ali enquanto a visualização grande está aberta. **Tempo de geração** mostra quanto a tarefa levou (com o carregamento) e
seus segundos por passo (itens a partir da 0.7.10): uma imagem muito mais lenta que as anteriores chama a atenção.

- **Usar estes ajustes** devolve prompt, modelo, estilo, tamanho, seed, LoRAs e todos os outros ajustes à página de
  onde a tarefa veio. O modelo é encontrado mesmo quando a pasta dele foi movida.
- **Remover item** tira o item do histórico; os arquivos ficam.
- **Mover para a Lixeira** remove o item e move os arquivos dele para a Lixeira do macOS.

**Compartilhar** abre o menu de compartilhamento do macOS: Mail, Mensagens, AirDrop e todo app que se oferece ali,
como WhatsApp ou Telegram. **Copiar imagem** coloca a imagem na área de transferência para colá-la em qualquer app,
também no Signal ou no Threema.

O histórico fica em uma pasta própria, que pode ser alterada em Ajustes.

### Favoritos

![Favoritos](images/screenshots/pt-BR/favorites.jpg)

Toda imagem tem um pequeno **coração** no canto superior esquerdo, nos resultados das páginas e no histórico. Ele
aparece quando o ponteiro está sobre a imagem; um clique marca a imagem como favorita e o coração fica, preenchido.
Outro clique tira a marca. Quando uma tarefa gerou várias imagens, cada uma é marcada separadamente; no painel do
histórico, cada imagem tem seu próprio botão **Favorito**.

A página **Favoritos**, um item próprio na *Biblioteca* da barra de navegação, mostra só as imagens marcadas, as mais recentes primeiro, e funciona como o histórico:
busca, seleção, visualização grande e painel são iguais. Uma imagem cujo coração é desmarcado sai da página.
As marcas ficam guardadas com o histórico, então um item removido leva seus favoritos junto.
