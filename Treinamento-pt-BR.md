# Treinamento

![Treinamento](images/screenshots/pt-BR/training.jpg)

Ensina a um modelo uma pessoa, um objeto ou um estilo a partir das suas imagens e produz uma nova LoRA.

1. Dê um **Nome** à LoRA. Uma **palavra-gatilho** é criada a partir do nome (por exemplo `paper_cranes_zqx`); você pode
   alterá-la.
2. **Modelo base do treinamento**: SDXL (runtime Diffusers), FLUX.2 [klein] ou Krea 2 (runtime MLX).
3. **Imagens**: 10–30 boas imagens bastam. Use **Adicionar imagens** ou **Adicionar uma pasta**. Com uma pasta,
   arquivos `.txt` com o mesmo nome de uma imagem são usados como legenda dela. Toda legenda começa com a
   palavra-gatilho. Descreva nas legendas o que *não* deve ser aprendido, como fundo ou roupas.
4. **Predefinição**: *Teste rápido* (100 passos), *Padrão* (500), *Completo* (1200). Você também pode definir passos
   (10–5000), resolução (512/768/1024), rank (8/16/32) e taxa de aprendizado.
5. **Iniciar o treinamento**. Primeiro, cada imagem passa pelo filtro de conteúdo, como os resultados (*Verificando as
   imagens*; com Permitir nudez desativado, nenhuma nudez); suas imagens são só examinadas, nunca alteradas ou
   removidas. Se uma não passar, o treinamento não começa e o painel indica as imagens a retirar. As legendas e a
   palavra-gatilho são verificadas como um prompt. Depois, o painel mostra a fase, o passo, a curva de perda e o tempo
   restante. O Mac fica acordado, e a geração é pausada durante o treinamento.

Quando termina, **Comparar intensidades** abre a nova LoRA na comparação. Tempos aproximados num M2: SDXL cerca de
2,5 s por passo a 768 px, FLUX.2 [klein] 4B cerca de 15 s, 9B cerca de 30 s, Krea 2 cerca de 45 s.
