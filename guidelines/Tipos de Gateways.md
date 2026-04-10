- Elementos de modelação para controlar o fluxo de sequencia enquyanto convergem e divergem dentro do processo
- Existem 4 tipos de gateways
	- Gateway Paralelo
	- Gateway Inclusivo
	- Gateway Exclusivo
	- Gateway baseado em Eventos
![[Pasted image 20260408174439.png]]

### Gateways paralelos
- A task2 e task3 serao as duas executadas ao mesmo tempo quando uma condicao especificada no filtro ocorrer
- O filtro aceitará a sequencia multipla de fluxo e esperará pela chegada de todas elas antes de prosseguir em apenas uma direçãoD
![[Pasted image 20260408175030.png]]

**Exemplo**:
![[Pasted image 20260408175158.png]]

### Gateways Inclusivos (OR)
- Apoiam decisoes onde mais do que um resultado é possível no ponto de decisao
- Incluem todas as possibilidades
- Cria 1 ou mais caminhos quando tem vários fluxos de sequencia 
- PELO MENOS UMA TEM DE SER VERDADEIRA
![[Pasted image 20260408175637.png]]![[Pasted image 20260408175649.png]]

**Exemplo**:
![[Pasted image 20260408175835.png]]


### Gateways Exclusivos (XOR)
- Pode ser representado tanto por um losango com um X como sem o X
- Baseado em condições logicas que determinam qual o caminho que deve ser seguido
- Direciona o caminho para UMA UNICA SAÍDA
- Se nenhuma condicao for atendida o fluxo pode seguir um caminho padrão ou gerar um erro
![[Pasted image 20260408180008.png]]
![[Pasted image 20260408180015.png]]

Exemplo:
![[Pasted image 20260408180051.png]]![[Pasted image 20260408180132.png]]


### Gateways Exclusivos (XOR)
- Utiliza logica semelhante a exclusivo
- Em vez de um dado ou informacao o que determina a sequencia do fluxo é a ocorrência de um evento
- Deve ser utilizado quando os próximos passos dependem de eventos distintos
	- Por exemplo, achegada de uma mensagem OU uma condição que se torne verdadeira OU um determinado prazo atingido. O primeiro evento a ocorrer será o que dará sequencia no fluxo do processo
- Nunca é usado para sincronização, NUNCA, caso tenha de haver sincronizacao usa-se gateway exclusivo para unificar os caminhos

**Exemplo**:
![[Pasted image 20260408180502.png]]
