Toda a linha de acesso da Control iD, funciona de forma bem parecida, seja o controlador de acesso iDAccess, iDFit, iDBox, a catraca iDBlock, e o iDFlex, por isso ao falarmos de Acesso, ou iDAccess, subtende-se que serve para qualquer tipo de controlador, e quando houver as particularidades, estas serão citadas.

Em nosso site oficial, na página de cada um de nossos produtos, na parte de download há o link para os guia rápido, e o link da [documentação da API](https://www.controlid.com.br/suporte/api_idaccess_V2.6.8.html)

* [iDAccess](https://www.controlid.com.br/produtos/controlador-de-acesso)
* [iDFit](https://www.controlid.com.br/produtos/controle-de-acesso-4x2)
* [iDBox](https://www.controlid.com.br/produtos/placa-controladora-de-acesso-idbox)
* [iDBlock](https://www.controlid.com.br/produtos/catraca-idblock)
* [iDFlex](https://www.controlid.com.br/produtos/idflex)

A comunicação com o equipamento, que é feita totalmente via HTTP, ou HTTPS usando dados estruturados em formato JSON, veja mais em:

* [JSON na Wikipedia](https://pt.wikipedia.org/wiki/JSON)
* [HTML na Wikipedia](https://pt.wikipedia.org/wiki/HTML)

Hoje em dia a maioria das linguagens dão suporte nativo ou por meio de componentes conhecidos a comunicação HTTP e JSON, assim embora a maioria dos exemplos sejam em C#, o objetivo principal é demostrar como devem ser criada as strings de dados para que sejam enviado aos equipamentos, e estes funcionarem da forma esperada

Assim ao ser citado "API" entende-se que se trada da comunicação JSON que deve ocorrer com o equipamento, independente da linguagem usada.

Neste repositório há o exemplo de uma SDK em C# que implementa todas as chamadas de API, para fácil utilização em sistemas .Net, também há um projeto de testes unitários que exemplifica como usar essa SDK.

A integração com nosso REP iDClass é bem parecida, e também usa HTTP e JSON. Há muito material que também pode ser útil também para o acesso, como é o caso do exemplo do Leitor Futronic FS-80, que implementa as chamadas para cadastrar biometria para REP e Acesso, veja mais em https://github.com/controlid/RepCid/tree/master/test-CS-Futronic