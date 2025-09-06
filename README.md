# Projeto Oficina 🚗🔧

Nesta atividade, fui desafiado a construir um esquema conceitual no Workbench sobre uma oficina que realiza manutenções periódicas e reparos em veículos.

Para a realização da atividade, utilizei 10 entidades, sendo 3 delas associativas (ou seja, derivam-se de relacionamentos N-N):

- Cliente;
- Veiculo;
- Ordem de Serviço;
- Equipe;
- Peça;
- Mecanico;
- Serviço;
- Ordem de Serviço & Peça;
- Ordem de Serviço executa Serviço;
- Mecanico tem Equipe;

## Lógica Aplicada 🧠

A tabela 'Ordem de Serviço' recebe as foreign keys de 'Veiculo', 'Cliente' e 'Equipe', pois precisa ser expedida e executada por uma equipe de mecânicos, e com o aval do Cliente, o veículo é liberado. A tabela 'Ordem de Serviço' também recebe os atributos 'Valor', 'Data de Emissão' e 'Data de Entrega', tendo a equipe o dever de entregar o veículo pronto no prazo estipulado. O valor da peça está contido na tabela 'Peça', sendo a sua quantidade contabilizada na sua tabela associativa com a Ordem de Serviço, e o valor da mão de obra está contido na tabela 'Serviço', logo após tudo é somado na tabela 'Ordem de Serviço'.

As tabelas 'Veiculo' e 'Cliente' tem as informaçoes que são inerentemente necessárias para ambos, como 'Placa', 'Modelo', 'Nome' e 'Endereço', por exemplo.

A tabela 'Equipe' tem uma entidade associativa com 'Mecânico', pois uma equipe é composta por vários mecânicos e um mecânico também pode fazer parte de mais de uma equipe.

Creio que o esquema montado irá funcionar muito bem, porém se houver alguma aplicação indevida, entre em contato comigo pelas minhas redes ou via e-mail.

### Connecte-se Comigo 🤝🌐

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/giuliano-ferreira-563823210/)

[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/giuthelink)

[![E-mail](https://img.shields.io/badge/-Email-000?style=for-the-badge&logo=microsoft-outlook&logoColor=007BFF)](mailto:giuliano.br.work@outlook.com)


# Auto Repair Shop Project 🚗🔧

In this activity, I was challenged to build a conceptual schema in Workbench about a Auto Repair Shop that performs periodic maintenance and vehicle repairs.

For this activity, I used 10 entities, 3 of which are associative (derived from many-to-many relationships):

- Cliente  
- Veiculo  
- Ordem de Serviço  
- Equipe  
- Peça  
- Mecanico  
- Serviço  
- Ordem de Serviço & Peça  
- Ordem de Serviço executa Serviço  
- Mecanico tem Equipe  

## Applied Logic 🧠

The 'Ordem de Serviço' table receives the foreign keys from 'Veiculo', 'Cliente', and 'Equipe', since it needs to be issued and carried out by a team of mechanics, and with the client’s approval, the vehicle is released. The 'Ordem de Serviço' table also has the attributes 'Valor', 'Data de Emissão', and 'Data de Entrega', since the team is responsible for delivering the vehicle within the established deadline.

The part’s price is contained in the 'Peça' table, with its quantity recorded in its associative table with the 'Ordem de Serviço'. The labor cost is contained in the 'Serviço' table, and everything is then added up in the 'Ordem de Serviço' table.

The 'Veiculo' and 'Cliente' tables hold the necessary information for both, such as 'Placa', 'Modelo', 'Nome', and 'Endereço'.

The 'Equipe' table has an associative entity with 'Mecanico', since a team is made up of several mechanics, and a mechanic may belong to more than one team.

I believe the schema I designed will work very well, but if there is any misuse, feel free to reach me through my social networks or via email.

---

### Connect with Me 🤝🌐

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/giuliano-ferreira-563823210/)

[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/giuthelink)

[![E-mail](https://img.shields.io/badge/-Email-000?style=for-the-badge&logo=microsoft-outlook&logoColor=007BFF)](mailto:giuliano.br.work@outlook.com)
