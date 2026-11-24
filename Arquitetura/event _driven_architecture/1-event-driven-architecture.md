# EDA - Event driven architecture
Eventos:
- Situações que ocorreram no passado
- Normalmente deixa efeitos colaterais: Ex: Porta do carro abriu. Ligar a luz interna
- Trabalha de forma internalizada no software ou externalizada
- Domain events: Eventos de domínio: Mudança no estado interno da aplicação / regra de negócios -> ex: Agreggates

3 Tipos de eventos:
1. Event notification: Forma curta de comunicação {"pedido": 1, "status": "aprovado"}
2. Event carried state transfer: Formato completo para tragefar as informações (stream de dados)
3. Event sourcing: Armazenamento dos eventos baseado em uma linha do tempo. Possibilidade de replay (Ex: Ledger)

