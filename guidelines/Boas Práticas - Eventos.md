1. Evitar utilizar mais de um evento de inicio no processo 
2. Inicios de processo em alto nivel podem ser iniciados com qualquer tipo de evento, a depender do "trigger" que deu inicio ao processo
3. Quando ha varias possibilidades de inicio do processo utilizar o objeto evento de inicio multiplo
	1. ![[Pasted image 20260408160028.png]]
4. todos eventos devem ser nomeados com verbo no participio passado
5. eventos intermédios de link no reuso de chamada de atividade para visualizar melhor processo (eventos de aceitar e rejeitar devem ter o mesmo nome)
6. Eventos intermédis de link só podem ser utilizados dentro de um mesmo processo
7. Processo pode ter um ou mais eventos FINAIS. Recomenda-se uso de nomes diferentes correspondentes ao estado final
8. Eventos do tipo final somente devem ser utilizados para interromper processos/ subprocessos em que haja fluxos ocorrendo em paralelo
9. Quando utilizamos o evento do tipo timer na borda de uma tarefa, estamos a indicar o trempo para finalização da execucao dessa tarefa. Caso nao ocorra a finalizavao da tarefa no tempo indicado deve ser criado um fluxo de exceçao para representar essa situação
