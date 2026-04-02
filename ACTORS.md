# Actors

Este documento define os atores do MVP do Beauty, seus objetivos, permissões e limites de atuação dentro da plataforma.

---

## 1. Customer

### Descrição
Usuário final que acessa o subdomínio de um tenant para visualizar serviços, realizar agendamentos e gerenciar seus próprios agendamentos.

### Objetivos principais
- acessar o tenant pelo subdomínio
- autenticar-se com número de telefone e código SMS
- completar cadastro com nome completo quando for o primeiro acesso
- visualizar os serviços disponíveis do tenant
- selecionar um serviço
- visualizar datas e horários disponíveis
- confirmar um agendamento
- acessar a área de meus agendamentos
- cancelar um agendamento
- reagendar um agendamento

### Permissões
- acessar apenas a experiência pública do tenant que está visitando
- visualizar apenas serviços ativos do tenant
- visualizar apenas seus próprios agendamentos
- cancelar ou reagendar apenas seus próprios agendamentos

### Regras do MVP
- autenticação por telefone + código SMS
- nome completo é solicitado apenas se o telefone ainda não estiver cadastrado naquele tenant
- a sessão do cliente é contextual ao tenant acessado
- o cliente pode acessar a home do tenant com branding e catálogo de serviços
- o cliente deve ter acesso ao botão e à área de meus agendamentos
- o cliente pode cancelar ou reagendar seus próprios agendamentos

### Fora do escopo atual
- conta global compartilhada entre múltiplos tenants
- autenticação por e-mail
- login social
- escolha de profissional pelo cliente
- gerenciamento avançado de perfil do cliente

---

## 2. Tenant Admin

### Descrição
Usuário responsável por administrar um tenant da plataforma, configurando serviços, agenda operacional e informações institucionais do estabelecimento.

### Objetivos principais
- autenticar-se na área administrativa do tenant
- acessar a home administrativa do tenant
- criar serviços
- editar serviços
- ativar serviços
- inativar serviços
- definir duração de cada serviço
- definir o preço de cada serviço
- visualizar os agendamentos do tenant
- configurar horário de funcionamento
- definir fechamento do estabelecimento em dias inteiros
- configurar nome do tenant
- configurar logo do tenant
- configurar telefone comercial
- configurar mensagem de boas-vindas

### Permissões
- acessar apenas a área administrativa do próprio tenant
- criar, editar, ativar e inativar serviços do próprio tenant
- visualizar agendamentos do próprio tenant
- configurar horários de funcionamento do próprio tenant
- editar configurações institucionais do próprio tenant

### Regras do MVP
- autenticação por e-mail + senha
- não existe dashboard analítico complexo no MVP
- a entrada após login será uma home administrativa simples
- o serviço deve conter nome, duração, preço e status
- o preço do serviço é obrigatório
- serviços podem ser ativados e inativados
- a duração do serviço impacta diretamente a disponibilidade apresentada ao cliente final
- o tenant admin pode configurar dias e horários padrão de funcionamento
- no MVP inicial, o tenant admin pode apenas fechar a loja o dia inteiro
- não haverá bloqueio de horários específicos dentro de um dia nesta primeira versão
- o tenant pode configurar logo, nome, telefone comercial e mensagem de boas-vindas

### Fora do escopo atual
- dashboard com métricas e gráficos
- bloqueio manual de horários específicos
- múltiplos usuários administrativos por tenant
- gestão financeira
- gestão de profissionais
- edição manual avançada de agendamentos
- permissões internas por cargo dentro do tenant

---

## 3. Platform Admin

### Descrição
Usuário interno da plataforma responsável pelo gerenciamento dos tenants do Beauty.

### Objetivos principais
- autenticar-se na área administrativa global da plataforma
- criar novos tenants
- inativar tenants existentes
- reativar tenants quando necessário

### Permissões
- acessar a área administrativa global da plataforma
- criar tenants
- alterar o status de tenants

### Regras do MVP
- o escopo do Platform Admin é exclusivamente operacional sobre tenants
- não haverá dashboard analítico global no MVP
- não haverá billing no MVP
- o Platform Admin não gerencia a operação diária do tenant
- o Platform Admin não gerencia agendamentos de tenants
- o status inicial de tenant será tratado de forma simples, com pelo menos:
  - active
  - inactive

### Fora do escopo atual
- cobrança e assinatura
- relatórios globais
- impersonation de usuários
- suporte operacional avançado
- gestão de planos
- gestão de campanhas
- gestão de múltiplos operadores internos

---

## Resumo dos atores do MVP

| Actor | Tipo | Responsabilidade principal |
|---|---|---|
| Customer | Usuário final | Agendar, cancelar e reagendar serviços |
| Tenant Admin | Usuário do tenant | Configurar serviços, operação e identidade do tenant |
| Platform Admin | Usuário interno da plataforma | Criar, inativar e reativar tenants |

---

## Sistemas externos relacionados

### SMS Provider
Serviço externo responsável pelo envio do código de autenticação por SMS para o Customer.

#### Papel no MVP
- enviar código de verificação por SMS
- permitir a validação do acesso do Customer

#### Observação
Este não é um actor humano, mas é um sistema externo relevante para os fluxos do MVP.