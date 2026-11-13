# Histórico

![Histórico](images/screenshots/pt-PT/history.jpg)

Todas as tarefas concluídas, as mais recentes primeiro, com todas as definições. Uma imagem que já não está onde foi
guardada (outro disco, uma pasta movida) é encontrada de novo pelo nome na pasta `pictures` do histórico ou na pasta
de imagens; o histórico passa a guardar o novo caminho (resultados e favoritos; o ficheiro anterior fica como
`entries.jsonl.before-repair-<data>`).

- **Pesquisar** encontra palavras em prompts, nomes de modelos e etiquetas.
- **Selecionar**: um clique seleciona um item, ⌘ + clique adiciona ou remove um, ⇧ + clique seleciona um intervalo, ⌘A
  seleciona tudo e Esc limpa a seleção.
- **Abrir**: duplo clique, ↩ ou Espaço abre a vista grande.
- **⌫** move os itens selecionados **para o Lixo**, juntamente com os ficheiros, depois de uma confirmação.

O painel de um item mostra a imagem em grande (até metade da largura da janela; uma imagem ao alto só tão alta como uma quadrada) e, por baixo, no terço esquerdo,
todos os seus botões, uns por baixo dos outros: **Favorito**, **Guardar como**, **Mostrar no Finder**, **Partilhar** e **Copiar imagem** para
cada imagem, depois os três botões do item. Ao lado, separadas por uma linha, ficam as definições e depois o prompt e o prompt negativo, cada um com o seu título. Continuam
lá enquanto a vista grande está aberta. **Tempo de geração** mostra quanto tempo a tarefa demorou (com o carregamento) e
os seus segundos por passo (itens a partir da 0.7.10): uma imagem muito mais lenta do que as anteriores salta à vista.

- **Usar estas definições** devolve o prompt, o modelo, o estilo, o tamanho, a seed, as LoRAs e todas as outras
  definições à página de onde veio a tarefa. O modelo é encontrado mesmo quando a respetiva pasta foi movida.
- **Remover item** retira o item do histórico; os ficheiros ficam.
- **Mover para o Lixo** remove o item e move os respetivos ficheiros para o Lixo do macOS.

**Partilhar** abre o menu de partilha do macOS: Mail, Mensagens, AirDrop e todas as apps que aí se oferecem, como o
WhatsApp ou o Telegram. **Copiar imagem** coloca a imagem na área de transferência para a colar em qualquer app,
também no Signal ou no Threema.

O histórico fica numa pasta própria, que pode ser alterada nas Definições.

### Favoritos

![Favoritos](images/screenshots/pt-PT/favorites.jpg)

Cada imagem tem um pequeno **coração** no canto superior esquerdo, nos resultados das páginas e no histórico. Aparece
quando o cursor está sobre a imagem; um clique marca a imagem como favorita e o coração fica, preenchido. Outro clique
retira a marca. Quando uma tarefa gerou várias imagens, cada uma é marcada separadamente; no painel do histórico, cada
imagem tem o seu próprio botão **Favorito**.

A página **Favoritos**, um item próprio na *Biblioteca* da barra de navegação, mostra só as imagens marcadas, as mais recentes primeiro, e funciona como o histórico:
pesquisa, seleção, vista grande e painel são iguais. Uma imagem cujo coração é desmarcado sai da página.
As marcas ficam guardadas com o histórico, pelo que um item removido leva consigo os seus favoritos.
