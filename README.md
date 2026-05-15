# Criando um prototipo EC2-AWS
    Entrega do Protótipo EC2 AWS
<img width="791" height="511" alt="Protótipo de Arquitetura AWS" src="https://github.com/user-attachments/assets/05f8998a-cb8f-4083-94b8-c4063f69c0bf" />


    Descrição do Projeto
O protótipo de arquitetura AWS acima descreve a jornada do usuário operando a Cloud bem como a programação das funções da mesma e seus comportamentos. 

Note que o Usuário ao acessar a AWS, terá a sua disposição EC2 (Virtual Machine) operando uma EBS que rodará o Sistema. 
Enquanto o EBS trabalha com os dados do sistema, o S3 recebe e armazena os Logs, midias e arquivos estáticos. Esses arquivos permanecerão em fácil acesso por até 90 dias, sendo transferidos para o S3 Glacier por meio de processamento automatizado executado pelo Amazon Lambda. 
Para auxiliar esse processo de busca de dados, estará rodando o DynamoDB minimizando o tempo de resposta e auxiliando na escalabilidade do serviço. 
