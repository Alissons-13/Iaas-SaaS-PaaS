# Iaas-SaaS-PaaS
Aprendendo sobre as formas de negócios.
IaaS, PaaS e SaaS na Azure

IaaS (infraestrutura como serviço)
Infraestrutura como  serviço, como cliente eu me envolvo mais com configurações, servidores e armazenamento, como firewalls, segurança, datacenter. o serviço de nuvem mais flexível, você configura e gerencia o hardware para seu app. Maior gestão

PaaS (Plataforma como serviço)
Envolve todas a parte de IaaS, mais sistemas operacionais, ferramentas para dev's e para analises de negócios, focado no desenvolvimento de app e gerenciamento de plataforma pelo provedor nuvem. Média gestão 

Saas (Software como serviço)
Conforme o modelo de licença, você configura conforme a necessidade da organização, os usuários se conectam e usam app com base em nuvem pela internet, ex: Microsoft 365, email etc. Modelo de preço conformo uso, usuários pagam pelo software que utilizam em modelo de assinatura. Menor gestão

O básico — definições rápidas

IaaS (Infrastructure as a Service)
Fornece infraestrutura virtual: máquinas (VMs), storage, redes e firewall — você monta o resto.
Ex.: AWS EC2, Azure VMs, Google Compute Engine.

PaaS (Platform as a Service)
Oferece plataforma pronta para desenvolvimento/execução (runtime, banco gerenciado, deploy), você traz a aplicação e o código.
Ex.: Heroku, Azure App Service, Google App Engine.

SaaS (Software as a Service)
Software pronto usado via web; o provedor cuida de tudo (infra, plataforma, manutenção). Usuário só usa.
Ex.: Office 365, Google Workspace, Salesforce.

Diferença prática (quem faz o quê)

IaaS → você gerencia SO, runtime, apps; provedor gerencia hardware, virtualização, rede.

PaaS → provedor gerencia SO e runtime; você gerencia o código da aplicação.

SaaS → provedor gerencia tudo; você só usa e configura no nível do usuário/tenant.

Quando escolher qual

IaaS → precisa de controle total, aplicações legadas, ambientes customizados, ou cargas muito específicas.

PaaS → quer acelerar desenvolvimento/devops, focar em código, sem gerenciar infra (bom pra microservices, APIs).

SaaS → quer solução pronta (email, CRM, produtividade) sem manutenção.

Vantagens / Desvantagens (resumido)

IaaS: + flexível / - mais gerenciamento e patching.

PaaS: + rápido pra desenvolver / - menos controle e possível lock-in.

SaaS: + sem manutenção / - customização limitada e depende do provedor.

Custos e modelo de cobrança

IaaS: por VM, CPU, RAM, IOPS — pay-as-you-go; dá pra otimizar com reserved instances, spot instances.

PaaS: costuma cobrar por instância de app/consumo (runtime) ou por número de requests/execuções.

SaaS: licenças por usuário/assento ou por camada de serviço.

Segurança e responsabilidade (Shared Responsibility)

IaaS: provedor cuida da infra física; você cuida de SO, patches, apps, identidade.

PaaS: provedor cuida de infra + runtime; você cuida da app e dados.

SaaS: provedor cuida quase de tudo; você responde por configurações, usuários e dados.
