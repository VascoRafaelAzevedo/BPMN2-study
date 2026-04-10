- Uma Pool é uma swimlane e um contentor para particionar um conjkunto de atividades de outras piscinas, normalmente no contexto de situações B2B
- A lane é uma subpartição dentro de uma Pool e estende-se por todo o comprimnento  da pool seja vertical ou horizontal
![[Pasted image 20260408181149.png]]
#### Pools - Black Box
- Se uma pool nao contêm nenhum processo é uma caixa negra porque nao mostra o que se passa dentro dessa pool
![[Pasted image 20260408181141.png]]

#### Lanes
- Representa geralmente funcoes da organizacao 
	- Gestor
	- Professor
	- Paciente
	- Estudante
	- etc
	- podem representar qualuqer classificação desejada
		- tecnologia subjacente
		- departamentos organizacionais 
		- produtos da empresa
		- etc
- Fluxos de sequência pode atravessar os limites da Lane
- Fluxos de mensagens não são utilizados dentro ou entre as Lanes de uma Pool (apenas entre Pools)
![[Pasted image 20260408181403.png]]

**Exemplo**:
![[Pasted image 20260408182150.png]]
