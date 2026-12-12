# AWS CloudFormation

Este é um dos projetos que fiz durante meu MBA em Engenharia de Cloud Computing.

Objetivo: criação de Infraestrutura com CloudFormation

O template criado contem a seguinte estrutura:

* VPC (Virtual Private Cloud);
* Subnet pública no VPC;
* Internet Gateway conectado ao VPC;
* Tabela de rotas contendo:
  * Uma rota default direcionada para o Internet Gateway;
  * Associação da subnet pública à tabela de rotas;
* Security Group configurado para permitir acesso externo via HTTP;
* Instância EC2 com uma pequena aplicação de teste acessível via HTTP;


Além disso, o template deve gerar as seguintes saídas (outputs):

* ID da Instância
* ID do VPC
* ID do Security Group