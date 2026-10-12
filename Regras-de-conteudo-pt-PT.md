# Regras de conteúdo

As licenças dos modelos proíbem, entre outras coisas, conteúdo sexual que envolva menores e imagens íntimas de pessoas
reais sem o respetivo consentimento. O VulKara garante-o:

1. **Verificação do prompt**: um prompt que combine termos sexuais com termos para menores (em inglês e alemão,
   incluindo idades abaixo dos 18) é recusado antes de qualquer cálculo.
2. **Pergunta de consentimento**: um prompt sexual combinado com uma imagem de entrada pergunta se as pessoas mostradas
   deram o seu consentimento: **Sim, continuar** envia a tarefa, **Não, cancelar** descarta-a.
3. **Verificação do resultado**: cada resultado é verificado antes de ser mostrado, e a verificação é fail-closed: um
   resultado que não pode ser verificado não é mostrado. A nudez juntamente com um provável menor é sempre bloqueada.
   Enquanto *Permitir nudez* estiver desativado, qualquer nudez é bloqueada. Um resultado bloqueado é apagado, e a
   tarefa indica o motivo. Nos vídeos, são verificados fotogramas por amostragem.
4. **Marcação de IA**: as imagens levam metadados XMP (`trainedAlgorithmicMedia`, ferramenta criadora *VulKara*,
   modelo), e os vídeos levam um comentário.

Os modelos de filtro (cerca de 330 MB cada) são transferidos na primeira vez em que são necessários.
