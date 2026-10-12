# Treino

![Treino](images/screenshots/pt-PT/training.jpg)

Ensina a um modelo uma pessoa, um objeto ou um estilo a partir das suas imagens e produz uma nova LoRA.

1. Dê um **Nome** à LoRA. É criada uma **palavra-gatilho** a partir do nome (por exemplo `paper_cranes_zqx`); pode
   alterá-la.
2. **Modelo base do treino**: SDXL (runtime Diffusers), FLUX.2 [klein] ou Krea 2 (runtime MLX).
3. **Imagens**: 10–30 boas imagens bastam. Utilize **Adicionar imagens** ou **Adicionar uma pasta**. Com uma pasta, os
   ficheiros `.txt` com o mesmo nome de uma imagem são utilizados como a respetiva legenda. Cada legenda começa com a
   palavra-gatilho. Descreva nas legendas o que *não* deve ser aprendido, como o fundo ou a roupa.
4. **Predefinição**: *Teste rápido* (100 passos), *Padrão* (500), *Completo* (1200). Também pode definir os passos
   (10–5000), a resolução (512/768/1024), o rank (8/16/32) e a taxa de aprendizagem.
5. **Iniciar o treino**. Primeiro, cada imagem passa pelo filtro de conteúdo, tal como os resultados (*A verificar as
   imagens*; com Permitir nudez desativado, nenhuma nudez); as suas imagens são apenas examinadas, nunca alteradas nem
   removidas. Se alguma não passar, o treino não começa e o painel indica as imagens a retirar. As legendas e a
   palavra-gatilho são verificadas como um prompt. Depois, o painel mostra a fase, o passo, a curva de perda e o tempo
   restante. O Mac não entra em repouso, e a geração fica em pausa durante o treino.

Quando termina, **Comparar intensidades** abre a nova LoRA na comparação. Tempos aproximados num M2: SDXL cerca de
2,5 s por passo a 768 px, FLUX.2 [klein] 4B cerca de 15 s, 9B cerca de 30 s, Krea 2 cerca de 45 s.
