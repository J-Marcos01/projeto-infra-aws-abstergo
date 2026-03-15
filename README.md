RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS
Data: 15 de março de 2026
Empresa: Abstergo Industries
Responsável: João Marcos

Introdução
Este relatório apresenta o processo de implementação de ferramentas na empresa Abstergo Industries, realizado por João Marcos. O objetivo do projeto foi elencar 3 serviços AWS, com a finalidade de realizar diminuição de custos imediatos e modernizar a infraestrutura da farmácia virtual.

Descrição do Projeto
O projeto de implementação de ferramentas foi dividido em 3 etapas, cada uma com seus objetivos específicos. A seguir, serão descritas as etapas do projeto:

Etapa 1:

Nome da ferramenta: AWS Lambda

Foco da ferramenta: Computação Serverless (Execução baseada em eventos).

Descrição de caso de uso: Substituir servidores ligados 24/7 para processamento de tarefas em segundo plano, como o envio de e-mails de confirmação de pedido e geração de PDFs de notas fiscais. O custo é reduzido drasticamente pois paga-se apenas pelo tempo de execução (milissegundos), eliminando o desperdício de recursos ociosos.

Etapa 2:

Nome da ferramenta: Amazon Aurora Serverless (ou Amazon RDS)

Foco da ferramenta: Gerenciamento de Banco de Dados Relacional.

Descrição de caso de uso: Armazenar o catálogo de medicamentos e dados de clientes. Ao utilizar a opção Serverless, o banco de dados escala automaticamente conforme a demanda de acessos ao site e "pausa" durante períodos de inatividade (como de madrugada), reduzindo custos operacionais de manutenção e hardware.

Etapa 3:

Nome da ferramenta: Amazon S3 (Simple Storage Service)

Foco da ferramenta: Armazenamento de objetos de alta durabilidade e baixo custo.

Descrição de caso de uso: Hospedagem do front-end estático da plataforma e armazenamento de imagens dos produtos (medicamentos). Isso elimina a necessidade de um servidor web robusto para servir arquivos estáticos, reduzindo custos de tráfego e latência ao integrar com o CloudFront.

Conclusão
A implementação de ferramentas na empresa Abstergo Industries tem como esperado a redução de gastos com infraestrutura subutilizada e a eliminação de custos de manutenção de servidores físicos. A arquitetura proposta permite que a farmácia virtual pague apenas pelo que consome, o que aumentará a eficiência e a produtividade da empresa. Recomenda-se a continuidade da utilização das ferramentas implementadas e a busca por novas tecnologias que possam melhorar ainda mais os processos da empresa.

Anexos
Manual de configuração de permissões IAM.

Diagrama de arquitetura Serverless.

Planilha de estimativa de custos via AWS Pricing Calculator.

Assinatura do Responsável pelo Projeto:

João Marcos