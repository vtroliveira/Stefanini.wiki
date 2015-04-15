# Stefanini Bob Dashboard
Repositório de projetos e provas de conceito da equipe Cross da consultoria Stefanini.

- Requerimentos da aplicação
Sistema Operacional: Windows
Linguagem: Java
Application Server: GlassFish 4.1
Banco de dados: PostgreSQL
Estrutura: Copiar a pasta resources para ${GLASS_FISH_DOMAIN_HOME}/docroot
Estutura: Criar uma estrutura de pastas em C:\dashboard\uploads

- Tecnologias envolvidas
Front-End: HTML 5 + CSS 3 + Java Script + JQuery
Back-End: JSF 2.2 + CDI + JPA + Apache Deltaspike

- Testes Funcionais
A aplicação utiliza HSQLDB para testes locais e o PostgreSQL para testes
de produção. Para chavear entre estes testes, antes de realizar o build
altere o arquivo "apache-deltaspike.properties" localizado em src/main/resources.

Ao logar na aplicação o usuário disponível com o perfil administrador é
User: admin
Senha: qwe123!@#
