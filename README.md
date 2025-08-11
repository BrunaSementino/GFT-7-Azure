# GFT-7-Azure
Entendendo O Desafio — Máquinas Virtuais No Azure
Este repositório documenta minha experiência no lab da DIO, consolidando conhecimentos de Máquinas Virtuais (VMs) no Microsoft Azure e registrando o processo de criação, acesso, validação e limpeza de recursos, além do uso do GitHub para versionar a documentação.

Objetivos De Aprendizagem
Aplicar os conceitos aprendidos em um ambiente prático (Azure VMs).

Documentar processos técnicos de forma clara e estruturada.

Utilizar o GitHub para compartilhar a documentação do lab.

O Que Foi Feito
Criação de Resource Group dedicado.

Provisionamento de VM Windows pelo Azure Portal (imagem Windows Server).

Configuração de rede: VNet, Subnet, Public IP e NSG com porta RDP (3389).

Conexão RDP para validação de acesso.

(Opcional) Instalação do IIS e liberação da porta 80 para teste via navegador.

Encerramento do lab com remoção do Resource Group (limpeza de custos).

Passo A Passo (Resumo)
Criar Resource Group na região desejada.

Criar Virtual Machine (Windows) no Portal: imagem, tamanho, usuário/senha e RDP habilitado.

Conectar via RDP utilizando o Public IP.

(Opcional) Instalar IIS e liberar HTTP (80) no NSG para teste web.

Ao finalizar, excluir o Resource Group para encerrar custos.

Evidências (Opcional)
Adicione prints na pasta /images:

Criação do Resource Group

Tela de criação da VM (abas Basics/Networking)

Regras do NSG (3389 e, se usado, 80)

Conexão RDP e/ou página do IIS

O Que Eu Aprendi
Como provisionar e acessar uma VM no Azure via Portal.

Configurações essenciais de rede/NSG e boas práticas de custos (parar/deallocate e limpeza).

Organização e publicação de documentação técnica usando GitHub.

Dúvidas E Dificuldades
Nenhuma. Todo o processo ocorreu conforme planejado.
