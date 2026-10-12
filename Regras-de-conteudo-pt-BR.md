# Regras de conteúdo

As licenças dos modelos proíbem, entre outras coisas, conteúdo sexual envolvendo menores e imagens íntimas de pessoas
reais sem o consentimento delas. O VulKara garante isso:

1. **Verificação do prompt**: um prompt que combina termos sexuais com termos para menores (em inglês e alemão,
   incluindo idades abaixo de 18) é recusado antes de qualquer cálculo.
2. **Pergunta de consentimento**: um prompt sexual combinado com uma imagem de entrada pergunta se as pessoas mostradas
   consentiram: **Sim, continuar** envia a tarefa, **Não, cancelar** a descarta.
3. **Verificação do resultado**: todo resultado é verificado antes de ser mostrado, e a verificação é fail-closed: um
   resultado que não pode ser verificado não é mostrado. Nudez junto com um provável menor é sempre bloqueada. Enquanto
   *Permitir nudez* estiver desativado, qualquer nudez é bloqueada. Um resultado bloqueado é apagado, e a tarefa diz
   por quê. Em vídeos, são verificados quadros por amostragem.
4. **Marcação de IA**: as imagens levam metadados XMP (`trainedAlgorithmicMedia`, ferramenta criadora *VulKara*,
   modelo), e os vídeos levam um comentário.

Os modelos de filtro (cerca de 330 MB cada) são baixados na primeira vez em que são necessários.
