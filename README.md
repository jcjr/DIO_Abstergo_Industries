# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

Data: 22/06/2026  
Empresa: Abstergo Industries  
Responsável: José Carlos Júnior 

## Introdução
Este relatório apresenta o processo de implementação de ferramentas na empresa Abstergo Industries, realizado por José Carlos Júnior. O objetivo do projeto foi elencar 3 serviços AWS, com a finalidade de realizar diminuição de custos imediatos.

## Descrição do Projeto
O projeto de implementação de ferramentas foi dividido em 3 etapas, cada uma com seus objetivos específicos. A seguir, serão descritas as etapas do projeto:

Etapa 1: 
- Ferramenta: Amazon EC2 (Elastic Compute Cloud)
- Foco: Fornecer infraestrutura computacional
- Descrição de uso: As empresas necessitam de computadores, rede e softwares para seu funcionamento e o EC2 foi criado com a finalidade de economizar na infraestrutura física de clientes que irão iniciar um negócio ou mesmo grandes clientes que possuem infraestruturas enormes e gastam muito dinheiro na manutenção de hardwares e softwares. A ferramenta EC2 fornece uma infraestrutura completa de TI (Virtual) para empresas com acesso à nuvem, além da praticidade e facilidade em usar o EC2 o cliente paga apenas por uso, ou seja, dependendo da expansão do negócio, pode-se solicitar mais ou menos recurso da ferramenta (Computadores virtuais, memória, armazenamento, etc), usando apenas para atender a necessidade desejada naquele momento e evitando gastos desnecessário com uso da ferramenta. A infraestrutura EC2 é acessada de qualquer computador ligado a internet, neste caso a infraestrutrura é global, podendo ser montado uma rede corporativa gerenciável em qualquer lugar do mundo e acessível apenas com um clique.

Etapa 2: 
- Ferramenta: Amazon VPC (Virtual Private Cloud)
- Foco: Criação de redes corporativas privadas
- Descrição de uso: Os maiores problemas de TI hoje é segurança da informação. Os dados empresariais valem muito no mercado, e com isso, ocorre a multiplicação de invasões de servidores com a intenção de rapto dos dados e exigência de pagamento para resgate, isto está se tornando constante. A VPC funciona como uma rede privada virtual e detalhe mais importante que funciona internamente na infraestrutra da Amazon, na qual gerencia o fluxo de dados que entra e sai pela internet e o sistema da empresa. A ferramenta permite criar redes virtuais internas públicas e privadas, criando barreiras entre ambas, evitando o tráfego de dados não autorizados. Pode-se criar uma rede pública com acesso geral para todos os usuários, e através de protocolos de segurança internos da VPC acessar a rede privada. Há diversas camadas de segurança podem ser configuradas para cada caso, mostrando a flexibilidade da ferramenta. Outro ponto importante é a empresa economizar em gastos com equipamento de rede e infraestrutura para operação, bem como a compra de sistemas de proteção como firewall e antivírus para proteger sua rede de ataques ou invasões.

Etapa 3: 
- Ferramenta: Amazon RDS (Amazon Relational Database Service)
- Foco: Armazenamento e gerenciamento de banco de dados
- Descrição de uso: As empresa precisam de sistema com banco de dados para organizar e gereciar suas operação. A ferramenta RDS serve como entrada para seu sistema e funciona com bancos de dados mais utilizados no mercado como MySQL, Postgre, Orcale e outros. Na utilização dos bancos de dados mencionados, será necessário uma equipe TI para configuração do banco e seriam os gestores, na qual ficariam encarregados dos backups de segurança, manutenção e correção no caso de falhas no banco de dados. O RDS também funciona com o pagamento por demanda conforme utiliza, mas os casos apresentados a empresa teria total controle sobre o que aconteceria com o banco de dados. A Amazon disponibiliza a ferramenta Aurora, que possui um sistema gerenciador de banco de dados semelhante ao Postgree e MySQL, e nele o cliente não precisa se precocupar com backups ou qualquer outra coisa relacionado à infraestrura, pois a Amazon se encarrega bastando apenas o cliente configurar conforme deseja.  


## Conclusão

A implementação de ferramentas na empresa Abstergo Industries representa um avançado sistema de informática incluindo computadores, infraestrura de rede e gerenciamento de banco de dados, impactando diretamente nos custos diretos e criando uma infraestrura mais inteligente e futurista. Com a EC2 é possível dimensionar o porte da empresa conforme deseja, aumentando ou diminuindo o poder computacional e quantidade máquinas desejada. O VPC ajuda na proteção dos dados, criando políticas de segurança de dados e tráfego de informações na infraestrutura criada pelo cliente, possuindo um avançado sistema de gerenciamento de permissões e acessos. O RDS oferece um pacote completo de gerenciamento e organização dos dados da empresa, usando os melhores banco de dados relacionais do mercado e na falta deste, utiliza o Aurora que substitui facilmente a infraestrura de banco de dados. O mais importante dos serviços da Amazon são constantes avanços tecnológicos que acontecem e são implementados na infraestrutura sem um adicional na fatura do cliente.


## Anexos

### Planilha: Serviços da Amazon

| Empresa       | Serviço AWS | Benefícios Adquiridos                                                                                                  | Link                                                              |
| ------------- | ----------- | ---------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| Netflix       | Amazon EC2  | Escalabilidade global para suportar milhões de usuários simultâneos e alta disponibilidade da plataforma de streaming. | https://aws.amazon.com/solutions/case-studies/netflix/            |
| Airbnb        | Amazon EC2  | Provisionamento rápido de infraestrutura, crescimento global e redução do esforço operacional.                         | https://aws.amazon.com/solutions/case-studies/innovators/airbnb/  |
| Acquia        | Amazon EC2  | Melhoria de desempenho das aplicações e capacidade de expansão sob demanda.                                            | https://aws.amazon.com/ec2/customers/                             |
| Expedia Group | Amazon VPC  | Isolamento seguro da infraestrutura, maior controle de rede e comunicação segura entre serviços.                       | https://aws.amazon.com/solutions/case-studies/innovators/expedia/ |
| Capital One   | Amazon VPC  | Ambiente de rede seguro para aplicações financeiras, conformidade regulatória e segmentação de recursos.               | https://aws.amazon.com/solutions/case-studies/capital-one/        |
| FINRA         | Amazon VPC  | Proteção de dados críticos, controle avançado de tráfego e segurança da infraestrutura corporativa.                    | https://aws.amazon.com/solutions/case-studies/finra/              |
| Intuit        | Amazon RDS  | Administração simplificada de banco de dados, backups automáticos e alta disponibilidade.                              | https://aws.amazon.com/solutions/case-studies/intuit/             |
| Samsung       | Amazon RDS  | Escalabilidade do banco de dados e redução das atividades de manutenção operacional.                                   | https://aws.amazon.com/solutions/case-studies/samsung/            |
| Lyft          | Amazon RDS  | Gerenciamento simplificado de bancos relacionais e suporte ao crescimento acelerado da plataforma.                     | https://aws.amazon.com/solutions/case-studies/lyft/               |

# Serviços da Amazon

## Amazon EC2 (Elastic Compute Cloud)

Serviço de computação em nuvem que fornece servidores virtuais escaláveis sob demanda para hospedar aplicações, APIs, sistemas corporativos, microsserviços e ambientes de desenvolvimento.

### Benefícios

- Escalabilidade automática.
- Alta disponibilidade.
- Redução de custos com infraestrutura física.
- Suporte para aplicações Java, Spring Boot, PHP, .NET, Node.js e Python.
- Integração com Load Balancer e Auto Scaling.

### Site Oficial

https://aws.amazon.com/ec2/

---

## Amazon VPC (Virtual Private Cloud)

Serviço que permite criar uma rede privada virtual isolada dentro da AWS, fornecendo controle total sobre endereçamento IP, sub-redes, tabelas de roteamento e políticas de segurança.

### Benefícios

- Isolamento seguro dos recursos.
- Controle granular do tráfego de rede.
- Integração com VPN corporativa.
- Segmentação entre ambientes de desenvolvimento, homologação e produção.
- Maior segurança para aplicações críticas.

### Site Oficial

https://aws.amazon.com/vpc/

---

## Amazon RDS (Relational Database Service)

Serviço gerenciado de banco de dados relacional que suporta MySQL, PostgreSQL, MariaDB, Oracle e SQL Server, eliminando a necessidade de administração manual da infraestrutura do banco.

### Benefícios

- Backups automáticos.
- Alta disponibilidade.
- Replicação Multi-AZ.
- Atualizações automatizadas.
- Monitoramento integrado.
- Redução do esforço operacional.

## Site Oficial

https://aws.amazon.com/rds/


# Assinatura do Responsável pelo Projeto: 

## José Carlos Júnior