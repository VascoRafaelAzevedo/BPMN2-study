- Objetos de dados (data Objects)
	- não são objetos de fluxo mas proporcionam informacao sobre quais os documentos dados e outros objetos que sao utilizados e atualizados nos processos
- Anotações de Texto
	- São anotacoes realizadas no diagrama para facilitar a sua leitura
- Grupos
	- Proporcionam o mecanismo visual para organizar atividades e para as agrupar
	- Criam subgrupos para entendimento da complexidade do processo
	- Podem servir para associação funconal de um subgrupo de tarefas
- Data Stores
	- sao containers de **objetos de dados** que precisam de ser guardados para alem da duracao do processo
	- atividades do processo podem ler e escrever objetos de dados no data store
- Associations
	- sao usadas para ligar artefactos como data objects e data stores aos flow objects
![[Pasted image 20260408183010.png]]![[Pasted image 20260408183014.png]]

#### Tipos de Data Objects
- Data objects
	- sao mecanismos para mostra como os dados sao necessarios ou produzidos por atividades
	- representao input e output de process activity
- Collection Data Object
	- Representa uma colecao de informacao
	- Ex.: lista de item de uma encomenda
- Data Input
	- Input externo DO PROCESSO
	- Não confundir com Data Object que pode servir de input dentro do processo
- Data Output
	- Output para fora DO PROCESSO
	- mesma coisa, nao confundir

**Exemplo**:
Sem artefactos
![[Pasted image 20260408183527.png]]
Com artfactos
![[Pasted image 20260408183534.png]]