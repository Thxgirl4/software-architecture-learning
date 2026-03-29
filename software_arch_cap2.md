# CAPITULO 2 - PENSAMENTO ARQUITETÔNICO

## Analisando Trade-Offs

* Tudo na arquitetura é um trade-off, a resposta para tudo no universo da arquitetura de software é "depende"

* Depende do ambiente de implementação, das motivações comerciais, da cultura da empresa, dos orçamentos, dos intervalos de tempo, das habilidades dos desenvolvedores e dezenas de outros fatores.

* Não existe respostas certas nem erradas na arquitetura, apenas trade-offs

### Exemplo
![alt text](image.png)

* *Figura 1* - Exemplo de trade-off do sistema de leilão: filas ou tópicos

* O serviço **Quem da o lance** gera um lance a partir do proponente, então envia a quantia do lance para os serviços **Capturar lance**, **Rastrear lance** e **Analisar lance**

* Fila de messageria de ponto a ponto OU messageria publish and subscribe?

![alt text](image-1.png)