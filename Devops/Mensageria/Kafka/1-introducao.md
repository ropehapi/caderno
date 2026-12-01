# Kafka
## Apresentação
### O que é o Apache Kafka?
O Kafka é uma plataforma deistribuída de streaming de eventos open-source que é utilizada por milhares de empresas para uma alta performance em pipeline de dados, stream de analytics, integração de dados e aplicações de missão crítica.

### O mundo dos eventos
Cada dia mais precisamos processar mais e mais eventos em diversos tipos de plataforma. Desde sistemas que precisam se comunicar, devices para IOT, monitoramento de aplicações, sistemas de alarmes entre outros.

Isso tudo cria algumas perguntas:
- Onde salvar esses eventos?
- Como recuperar de forma rápida e simples de forma que o feedback entre um processo e outro ou mesmo entre um sistema e outro possa acontecer de forma fluida e em tempo real?
- Como escalar?
- Como ter resiliência e alta disponibilidade?

E para todas elas, a resposta é o Kafka. Abaixo, segue uma lista dos super poderes do Kafka

### Kafka e seus super poderes
- Altissimo throughput
- Latência extremamente baixa (2ms)
- Escalável
- Armazenamento
- Alta disponibilidade
- Se conecta com quase tudo
- Bibliotecas prontas para as mais diversas tecnologias
- Ferramentas open-source

## Dinâmica de funcionamento
De forma resumida, um sistema utilizando o Apache Kafka funciona da seguinte maneira:
- Producer produz um evento e envia para o Kafka
- Kafka redireciona esse evento para seu devido tópico
- Um consumer ouvindo esse tópico consome essa mensagem e a processa

Diferente de um sistema de filas, no Kafka, um sistema pode consumir uma mesma mensagem A já consumida por outro consumer.

### Tópicos
Tópico é o canal de comunicação responsável por receber e disponibilizar os dados enviados para o Kafka.

![alt text](topico.png)

### Anatomia de um registro (mensagem)
![alt text](anatomia-de-um-registro.png)

### Partições
Cada tópico pode ter uma ou mais partições para conseguir garantir a distribuição e resiliência de seus dados

![alt text](particoes.png)

A criação das partições agiliza muito o nosso processo de entrega de mensagens, porém tem um efeito colateral, e o efeito colateral é uma pergunta: Como eu vou garantir a ordem das mensagens?

Vamos dar um cenário: Um determinado producer produz uma mensagem de transferência bancária. Porém essa transferência pode ter algum erro que leve o sistema a cancelar a operação e emitir um evento de estorno. Se as mensagens caírem em diferentes partições e forem consumidos por diferentes consumers, pode haver um erro transacional. Só há como garantir a ordem do consumo das mensagens dentro de uma mesma partição. 

Portanto, é necessario que se atribua as "Keys" corretas às mensagens. No cenário citado acima, por exemplo, uma solução seria atribuir uma key "Transação" às mensagens de transferência e estorno. Assim, garantimos que duas ou mais mensagens sejam processadas pela mesma partição.

![alt text](key.png)

### Partições distribuídas
Para ter uma maior disponibilidade de partições, é possível utilizar um `replicator factor` que vai garantir que nossas partições estejam igualmente distribuídas/copiadas entre vários Brokers (máquinas diferentes). Assim, com um replicator factor 2 por exemplo, garantimos que nossa partição estará distribuída em pelo menos dois brokers diferentes; De modo que, caso um caia, ainda haverá replicação, muito semelhante ao sistema de RAIDs de HDs

![alt text](particoes-distribuidas.png)

Essa solução de partições distribuídas exige ainda que haja um conceito chamado "Partition leadership", onde basicamente um dos tópicos entre as replicas nos brokers será eleito o leader, de forma que uma mensagem para aquele tópico sempre terá como prioridade a partição líder.

Caso um broker caia, a próxima partição será designada como a líder.

![alt text](partition-leadership.png)

## Garantia de entrega de mensagens
Para que tenhamos a garantia da entrega de uma mensagem possuímos um sistema de diferentes "acks". Onde o número do ack definirá a forma como o producer lida com a confirmação do recebimento dessas mensagens pelas partitions nos brokers.

- Ack 0 -> O ack mais performático, não há garantia total da entrega da mensagem porém permite uma capacidade de processamento muito maior.
- Ack 1 -> O ack 1 aguarda a confirmação do recebimento da mensagem pelo broker, devolvendo para o producer. Menos performático que o ack 0 porém mais seguro.
- Ack -1 -> O ack mais seguro de todos, porém claramente o menos performático. Esse ack recebe a confirmação do recebimento da mensagem apenas após os brokers receberem a mensagem e replicarem-se entre eles.

Além dos acks, há também os perfis de garantia de entrega:
- At most once: Melhor performance, porém pode perder algumas mensagens
- At least once: Performance moderada, porém pode duplicar mensagens. Pode ser resolvido com tratamentos de idempotência.
- Exactly once: Pior performance, porém exatamente uma vez.

![alt text](at-most-once.png)
![alt text](at-least-once.png)

## Consumers e consumer groups
Um detalhe muito importante sobre a escalabilidade dos tópicos e consumers são os consumer groups. Consumer groups são grupos de consumers designados para consumirem determinados tópicos. Porém, para escalar essa solução, é necessário que se subam consumers proporcionais ao número de partições e vice-cersa, pois senão não haveria ganho de throughput, como no exemplo abaixo.

![alt text](consumer-groups.png)