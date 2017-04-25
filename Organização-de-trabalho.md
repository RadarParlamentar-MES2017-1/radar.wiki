
Metodologia de trabalho
***
A partir do contato realizado com a equipe responsável pelo Radar, foi identificada como prioridade a necessidade de realizar a migração da versão do Python para a versão 3, de acordo com a issue [#366](https://github.com/radar-parlamentar/radar/issues/366). Portanto a equipe decidiu trabalhar com essa issue, realizando a migração, que se dará da seguinte forma: 

- Como trata-se de uma issue extensa que demandará tempo e esforço da equipe, os módulos do Radar (analise, exportadores, importadores, modelagem, plenaria e radar_parlamentar) serão divididos entre as sprints do projeto no semestre de 01/2017;
- Em uma sprint, um módulo será atribuído a uma dupla da equipe (composta por 6 integrantes), afim de realizar pareamento para trabalhar neste módulo; 
- A sprint será divida em duas fases, sendo que na primeira será realizada a migração da versão do Python, e na segunda (últimos 3 dias da cada sprint) será realizada a revisão do trabalho realizado pelas duplas. Para a fase de revisão/validação, cada dupla revisará o módulo que foi refatorado por outra dupla;
- Tratando-se da issue de migração da versão do Python, uma branch será criada para cada módulo refatorado. Mas para outras issues a serem trabalhadas, uma branch será criada para cada uma dessas issues; 
- Na realização da migração dos módulos, o funcionamento dos mesmos será verificado através dos testes. Portanto as duplas devem refatorar (atualizara versão do Python) primeiro os testes do módulo que estiver trabalhando, e em seguida trabalhar com a refatoração do módulo por completo.
- Para facilitar a revisão da equipe do radar, foi solicitada a criação de uma branch no repositório original, para receber os PR de cada módulo migrado para python 3.