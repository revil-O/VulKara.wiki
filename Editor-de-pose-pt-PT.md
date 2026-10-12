# Editor de pose

![Editor de pose](images/screenshots/pt-PT/pose.jpg)

Monta esqueletos de pose (OpenPose: corpo, mãos e rosto) para o controlo *Pose* em Texto para imagem.

- **Arraste** um ponto para o mover. **⇧ + arrastar** move a pessoa inteira, ou só a mão ou o rosto que foi agarrado.
  Mover um pulso move a respetiva mão; mover o nariz move o rosto.
- **Clique duas vezes** num ponto para o ocultar, por exemplo para uma mão atrás das costas. Os pontos ocultos aparecem
  tracejados, e outro duplo clique volta a mostrá-los.
- **Pessoas**: Pessoa 1…n. **Predefinição** oferece poses de corpo inteiro (De pé, Pose em T, Braços para cima,
  A andar, A correr, Sentado, Modelo, Passerelle, A virar-se, Inclinado, Pensativo, Ajoelhado, De gatas, Deitado,
  Reclinado) e retratos (a sorrir, mão no queixo, mãos no rosto, a acenar, sinal de paz …). **Adicionar** acrescenta
  uma pessoa com a predefinição, **Aplicar** dá a predefinição à pessoa selecionada, **Espelhar** espelha-a,
  **Remover** apaga-a.
- **Mãos**: Aberta, Descontraída, Punho, A apontar, Paz, Polegar para cima, OK, Plana, fechada, Indicador na bochecha,
  Ligeiramente dobrada.
- **Rosto**: Neutro, Sorriso, Boca aberta, Surpreendido, Triste, Olhos fechados.
- **Rodar e tamanho**: ±15° e ×1,1 / ÷1,1, para a pessoa ou a parte selecionada.
- **De uma foto**: deteta as pessoas numa fotografia. Isto precisa do runtime Diffusers. *Mostrar a foto* coloca a
  foto por baixo dos esqueletos.
- **Usar em Texto para imagem** envia o esqueleto como imagem de controlo de pose, juntamente com o tamanho. **Guardar PNG**
  guarda-o como ficheiro.

As poses funcionam com SD 1.5 (só o corpo), SDXL e FLUX.1. Remova o rosto de uma pessoa cujo rosto vá ficar tapado.
