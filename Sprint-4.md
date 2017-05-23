## 1. Data da Sprint

* Início - 11/05/2017
* Término - 18/05/2017

## 2. Issues

Como pendência da sprint 3 o módulo **analise** terá seus testes revisados e a migração será nessa sprint, o módulo da **plenária** na sprint passada teve como pendência um método de teste que dependia da conversão de um unicode para a versão antiga do python para realização do teste, devido a isso o pull request realizado na sprint anterior não foi aceito e o módulo ficou como pendência para essa sprint. De maneira semelhante o módulo **modelagem** também ficou como pendência para a sprint 4 (conclusão dos testes de models.py e utils.py). 

* plenaria_test ([#1](https://github.com/RadarParlamentar-MES2017-1/radar/issues/1)) e plenaria_migration ([#4](https://github.com/RadarParlamentar-MES2017-1/radar/issues/4))

  * Responsáveis: Priscila e Ebenezer

  * Responsáveis pela revisão: Jessica e Luis

* importatodes_migration ([#14](https://github.com/RadarParlamentar-MES2017-1/radar/issues/14)) 
  
  * Responsável: Jessica

  * Responsáveis pela revisão: Time
 

* analise_test ([#9](https://github.com/RadarParlamentar-MES2017-1/radar/issues/9)) e analise_migration ([#10](https://github.com/RadarParlamentar-MES2017-1/radar/issues/10))

  * Responsáveis: Luis e Ebenezer

  * Responsável pela revisão: Priscila

* modelagem_test ([#16](https://github.com/RadarParlamentar-MES2017-1/radar/issues/16)) e modelagem_migration ([#15](https://github.com/RadarParlamentar-MES2017-1/radar/issues/15))

  * Responsável: Priscila 

  * Responsável pela revisão: Pedro

* configurar integração contínua ([#17](https://github.com/RadarParlamentar-MES2017-1/radar/issues/17))

  * Par responsável: Pedro
* migrar django ([#18](https://github.com/RadarParlamentar-MES2017-1/radar/issues/18))

  * Responsável: Time

* executar todo o projeto com python3 ([#19](https://github.com/RadarParlamentar-MES2017-1/radar/issues/19))

  * Responsável: Time

**OBS: A migração do módulo importadores não funcionou em razão da versão de do celery, não ser compatível com a versão do python e do django. Portanto não foi possível executar todo o projeto em python 3. E o coach (David) orientou a mudar a versão do python para a 3.3, pois é compatível com a versão do django 1.4 e com a versão do celery 3.1. Foi dada a sugestão de mudar a versão do python com o "pyenv", porém também não conseguimos rodar o projeto com a versão 3.3 do python.