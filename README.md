# Desafio DIO - Fundamentos de Cloud com AWS

## Descrição

Este repositório foi criado como parte do desafio da DIO referente ao curso **GFT Fundamentos de Cloud com AWS**.

O objetivo foi praticar os conceitos de computação em nuvem utilizando a plataforma AWS, com foco no gerenciamento de instâncias EC2.

---

## Objetivos do Laboratório

* Compreender os conceitos básicos de Cloud Computing.
* Criar e gerenciar instâncias EC2.
* Configurar grupos de segurança (Security Groups).
* Acessar instâncias remotamente.
* Documentar o processo de aprendizado.

---

## Etapas Realizadas

### 1. Criação da Conta AWS

Foi realizada a criação e configuração inicial da conta AWS para utilização dos serviços do laboratório.

### 2. Acesso ao Console AWS

Exploração do Console de Gerenciamento da AWS e identificação dos principais serviços disponíveis.

### 3. Criação de uma Instância EC2

Durante a prática foram definidos:

* Nome da instância
* Sistema operacional (AMI)
* Tipo da instância
* Par de chaves (Key Pair)
* Regras de rede
* Armazenamento

### 4. Configuração do Security Group

Foram configuradas regras para permitir:

* SSH (porta 22)
* Outras portas necessárias para testes

### 5. Conexão com a Instância

Realizado acesso remoto à instância utilizando SSH.

Exemplo:

```bash
ssh -i minha-chave.pem ec2-user@IP_PUBLICO
```

### 6. Encerramento dos Recursos

Após os testes, a instância foi parada ou encerrada para evitar cobranças desnecessárias.

---

## Conceitos Aprendidos

### Cloud Computing

Modelo de fornecimento de recursos computacionais sob demanda através da internet.

### Amazon EC2

Serviço que permite criar servidores virtuais escaláveis na nuvem.

### Security Groups

Firewall virtual responsável por controlar tráfego de entrada e saída das instâncias.

### Key Pair

Par de chaves utilizado para autenticação segura em instâncias Linux.

### Elastic IP

Endereço IP público estático que pode ser associado a uma instância EC2.

---

## Insights Pessoais

- Entendi a diferença entre infraestrutura local e cloud.
- Compreendi a importância dos Security Groups para proteção dos recursos.
- Aprendi o processo de criação e acesso a instâncias EC2.
- Percebi a importância de encerrar recursos para evitar custos desnecessários.

---

## Conclusão

A atividade permitiu compreender o ciclo completo de criação e gerenciamento de uma instância EC2, desde sua configuração inicial até o acesso remoto e gerenciamento de segurança.

O laboratório também reforçou conceitos fundamentais de computação em nuvem e boas práticas de administração de recursos na AWS.
