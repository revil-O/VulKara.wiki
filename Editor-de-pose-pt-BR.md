# Editor de pose

![Editor de pose](images/screenshots/pt-BR/pose.jpg)

Monta esqueletos de pose (OpenPose: corpo, mãos e rosto) para o controle *Pose* em Texto para imagem.

- **Arraste** um ponto para movê-lo. **⇧ + arrastar** move a pessoa inteira, ou só a mão ou o rosto que foi pego. Mover
  um pulso move a mão dele; mover o nariz move o rosto.
- **Clique duas vezes** num ponto para ocultá-lo, por exemplo para uma mão atrás das costas. Pontos ocultos aparecem
  tracejados, e outro clique duplo os mostra de novo.
- **Pessoas**: Pessoa 1…n. **Predefinição** oferece poses de corpo inteiro (Em pé, Pose em T, Braços para cima,
  Andando, Correndo, Sentado, Modelo, Passarela, Virando, Inclinado, Pensativo, Ajoelhado, De quatro, Deitado,
  Reclinado) e retratos (sorrindo, mão no queixo, mãos no rosto, acenando, sinal de paz …). **Adicionar** adiciona uma
  pessoa com a predefinição, **Aplicar** dá a predefinição à pessoa selecionada, **Espelhar** a espelha, **Remover** a
  apaga.
- **Mãos**: Aberta, Relaxada, Punho, Apontando, Paz, Polegar para cima, OK, Plana, fechada, Indicador na bochecha,
  Levemente dobrada.
- **Rosto**: Neutro, Sorriso, Boca aberta, Surpreso, Triste, Olhos fechados.
- **Girar e tamanho**: ±15° e ×1,1 / ÷1,1, para a pessoa ou a parte selecionada.
- **De uma foto**: detecta as pessoas numa foto. Isso precisa do runtime Diffusers. *Mostrar a foto* coloca a foto
  sob os esqueletos.
- **Usar em Texto para imagem** envia o esqueleto como imagem de controle de pose, junto com o tamanho. **Salvar PNG**
  o salva como arquivo.

As poses funcionam com SD 1.5 (só o corpo), SDXL e FLUX.1. Remova o rosto de uma pessoa cujo rosto ficará coberto.
