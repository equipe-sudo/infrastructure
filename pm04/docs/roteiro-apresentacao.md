# Roteiro de Apresentação — PM-04 · Smart Construction

> **Equipe SUDO** — Fernanda Andrieli Chini Konzen · João Pedro Pereira dos Santos
> **Sistema:** Smart Construction (Bubikas Holdings)
> **Formato:** gravação de tela (slides + código + demo ao vivo)
> **Duração alvo:** 18–22 minutos
> **Domínio em produção:** https://equipe-sudo.kolpzs.com

---

## Como usar este documento

Este arquivo tem **três partes**:

1. **Parte A** — Visão geral (estrutura, tempo, divisão de falas).
2. **Parte B** — Roteiro de falas, slide a slide, dividido **igualmente** entre João e Fernanda (9 falas cada).
3. **Parte C** — Roteiro de **construção** dos slides (o que colocar em cada tela, sem fazer os slides).

> As falas em **Parte B** são sugestões em linguagem natural — falem com as próprias palavras, sem decorar. O importante é o fluxo e os pontos de evidência.

---

# Parte A — Visão geral

## Estrutura (18 slides · ~20 min)

| # | Slide | Quem fala | Tempo |
|---|---|---|---|
| 1 | Capa + equipe | João | 0:40 |
| 2 | Contexto da demanda | Fernanda | 1:00 |
| 3 | Componentes do sistema | João | 1:10 |
| 4 | Requisitos de infraestrutura | Fernanda | 1:10 |
| 5 | Decisão de provedor (OCI → AWS) | João | 1:10 |
| 6 | Topologia (2 VMs) | Fernanda | 1:10 |
| 7 | Rede + isolamento do banco | João | 1:20 |
| 8 | Visão geral da automação | Fernanda | 1:00 |
| 9 | Terraform (código) | João | 1:20 |
| 10 | Ansible (roles + código) | Fernanda | 1:20 |
| 11 | CI/CD (pipeline) | João | 1:10 |
| 12 | Segurança (HTTPS, segredos, cookies) | Fernanda | 1:20 |
| 13 | **Demo — Cenário 1: criação** | João | 1:30 |
| 14 | **Demo — Cenário 2: atualização** | Fernanda | 1:30 |
| 15 | **Demo — Cenário 3: reexecução (idempotência)** | João | 1:30 |
| 16 | Validação dos critérios de aceite | Fernanda | 1:10 |
| 17 | Custos (FinOps) | João | 1:00 |
| 18 | Encerramento | Fernanda | 0:40 |

**Divisão:** João = 9 falas · Fernanda = 9 falas.

## Pontos de ouro (não podem faltar)

- **2 VMs, banco em VM exclusiva** (requisito 2).
- **Porta 5432 nunca exposta à internet** (requisito 3) — Security Group restrito.
- **HTTPS real no domínio** via Cloudflare Tunnel (requisito 5).
- **Segredos fora do repositório** (requisito 5).
- **3 cenários executados** (criação / atualização / idempotência).
- **Custo $0/mês** (requisito 8).

## Checklist antes de gravar

- [ ] Domínio `https://equipe-sudo.kolpzs.com` no ar (catálogo 200, admin 401).
- [ ] Abrir no navegador: catálogo público, `/api/v1/profissoes`, e a tela de login do admin (401).
- [ ] Ter as abas do GitHub abertas: repo `equipe-sudo/infrastructure` e a aba **Actions** com os runs dos 3 cenários.
- [ ] Ter os arquivos de código abertos no editor (ver slides 9–11).
- [ ] Silenciar notificações / fechar abas que não serão usadas.

---

# Parte B — Roteiro de falas

> Entre colchetes `[ ]` está o que deve aparecer na tela naquele momento.

---

## Slide 1 — Capa + equipe · **João** · 0:40

**[Tela: slide de capa — título "PM-04 · Automação de Infraestrutura", sistema, logo da equipe SUDO, nomes]**

> "Boa noite, pessoal. Eu sou o João, e com a Fernanda formamos a equipe SUDO. Neste projeto, a gente assumiu o papel de especialista em infraestrutura para publicar o **Smart Construction** — uma plataforma da Bubikas Holdings que conecta serviços, materiais e profissionais da construção civil.
>
> O nosso objetivo foi colocar essa aplicação no ar em **HTTPS**, com **banco de dados separado e protegido**, **dados persistentes** e tudo operado por **pipelines de CI/CD**, gastando **zero reais** por mês. A Fernanda continua contando o contexto da demanda."

---

## Slide 2 — Contexto da demanda · **Fernanda** · 1:00

**[Tela: slide com o contexto — "Bubikas Holdings contratou um especialista para publicar o Smart Construction"]**

> "Como o João disse, a Bubikas Holdings — de forma simulada — contratou a nossa equipe para publicar o Smart Construction. O sistema já estava desenvolvido: tem um **frontend em Next.js** com catálogo, busca e formulários de cadastro, uma **API em FastAPI** para autenticação e gestão, e um **banco PostgreSQL**.
>
> O que faltava era **toda a infraestrutura**: escolher o provedor, provisionar servidores, proteger o banco, garantir HTTPS, persistência, backup e colocar tudo isso **automatizado e reproduzível**. É exatamente isso que a gente construiu — e é isso que vamos mostrar."

---

## Slide 3 — Componentes do sistema · **João** · 1:10

**[Tela: slide com a tabela de componentes (Next.js, FastAPI, PostgreSQL, 2× SeaweedFS, Nginx)]**

> "Antes de falar de infraestrutura, é importante entender o que a gente estava publicando. O sistema tem cinco componentes:
>
> - **Next.js** — o frontend, com o catálogo público (93 soluções e 186 materiais) e os formulários de cadastro.
> - **FastAPI** — a API, responsável por autenticação administrativa, profissões, cadastros e aprovação.
> - **PostgreSQL 17** — o banco relacional, com as migrações feitas pelo Alembic.
> - **Dois storages SeaweedFS** — um editorial, público, para as imagens do catálogo; e um privado, para os anexos restritos dos cadastros.
> - E o **Nginx** como gateway — a única porta exposta, que faz o TLS e roteia tudo.
>
> Reparem que já existe uma separação clara entre o que é **público** e o que é **restrito**. A nossa infraestrutura respeita exatamente essa separação."

---

## Slide 4 — Requisitos de infraestrutura · **Fernanda** · 1:10

**[Tela: slide com os 8 requisitos + critérios de aceite resumidos]**

> "Da demanda, a gente extraiu oito requisitos de infraestrutura. Os principais:
>
> 1. Justificar o provedor de nuvem.
> 2. Ter no mínimo **duas VMs**, com o **PostgreSQL em uma VM exclusiva**.
> 3. A API conversando com o banco **por rede privada** — e a porta 5432 **nunca** exposta à internet.
> 4. Distribuir de forma justificada o Next.js, a API, o Nginx e os storages.
> 5. **HTTPS**, origem permitida, cookies seguros, acesso administrativo restrito e **segredos fora do repositório**.
> 6. **Persistência** de dados e imagens, com **backup testado**.
> 7. Pipelines para **provisionar, configurar, atualizar e encerrar**.
> 8. Estimativa mensal de custo.
>
> Ao longo da apresentação, a gente mostra **cada um desses requisitos atendido** — e o João começa pelo primeiro: a escolha do provedor."

---

## Slide 5 — Decisão de provedor (OCI → AWS) · **João** · 1:10

**[Tela: slide com a comparação OCI × AWS + a justificativa da migração]**

> "A nossa primeira escolha foi a **Oracle Cloud (OCI)**, pelo custo zero vitalício do Always Free. Mas na prática a gente esbarrou em dois bloqueios: a região de São Paulo retornou **'out of host capacity'** — ou seja, não havia máquina disponível — e a conta estava **limitada a uma única região**, sem como migrar.
>
> Então migramos para a **AWS**, que tem **Free Tier** com `t3.micro` (750 horas por mês), S3 e egress gratuitos, e é **multi-região**. Com isso, mantemos o **custo zero** para a demonstração e ainda temos **100 dólares de crédito** como margem de segurança. A Fernanda mostra agora como organizamos as duas VMs."

---

## Slide 6 — Topologia (2 VMs) · **Fernanda** · 1:10

**[Tela: slide com o diagrama de topologia — VM app (pública) + VM db (privada)]**

> "A topologia tem **duas VMs `t3.micro`**:
>
> - A **`vm-sc-app`**, em subnet pública, com IP público. Ela roda em Docker o **Nginx, o Next.js, a FastAPI e os dois SeaweedFS**.
> - E a **`vm-sc-db`**, em subnet **privada, sem IP público**, rodando **exclusivamente o PostgreSQL 17**.
>
> Essa separação é o coração do requisito: o banco não tem rota direta para a internet. Ele só é alcançável pela VM de aplicação, pela rede privada. O João detalha como a gente garantiu o isolamento do banco."

---

## Slide 7 — Rede + isolamento do banco · **João** · 1:20

**[Tela: slide com a VPC (10.10.0.0/16), subnets e o Security Group do banco — + trecho do security.tf]**

> "A rede foi desenhada assim: uma **VPC `10.10.0.0/16`**, com duas subnets — uma **pública** `10.10.1.0/24` para a aplicação e uma **privada** `10.10.2.0/24` para o banco.
>
> O ponto crítico é a **porta 5432**. No Security Group do banco, o ingress **só aceita conexão vinda da subnet da aplicação** — nunca de `0.0.0.0/0`. Ou seja, mesmo que alguém tente, o banco não está acessível de fora.
>
> E tem um detalhe de custo: para o banco atualizar pacotes e fazer backup, ele precisa de saída para a internet. Em vez de usar um **NAT Gateway** — que custaria cerca de 32 dólares por mês — a própria VM de aplicação faz o papel de NAT, com **masquerade e roteamento**. Resultado: a mesma funcionalidade, **sem custo extra**."

---

## Slide 8 — Visão geral da automação · **Fernanda** · 1:00

**[Tela: slide com o fluxo — GitHub Actions → Terraform → inventory → Ansible → smoke test]**

> "Toda essa infraestrutura não é feita na mão — ela é **código**, orquestrada por uma pipeline no GitHub Actions.
>
> O fluxo é:
> 1. O **Terraform** faz `init`, `plan` e `apply`, criando VPC, subnets, security groups, as duas EC2 e a chave SSH.
> 2. A pipeline gera o **inventário do Ansible** a partir dos IPs que o Terraform devolve.
> 3. O **Ansible** roda cinco roles para configurar as máquinas.
> 4. E no final, um **smoke test** confirma que a aplicação responde.
>
> Vamos abrir o código agora, começando pelo Terraform, com o João."

---

## Slide 9 — Terraform (código) · **João** · 1:20

**[Tela: editor aberto em `pm04/terraform/compute.tf` e `security.tf`]**

> "Aqui está o coração do Terraform. No `compute.tf`, a gente declara as duas instâncias `t3.micro` — a `app` com `associate_public_ip_address = true` e a `db` com `false`. Reparem no `ignore_changes = [ami]`: isso evita que a instância seja recriada quando a AWS publica uma imagem nova — preservando o disco.
>
> Já no `security.tf`, o security group do banco libera a `5432` **somente para o CIDR da subnet da aplicação**. Esse é o bloqueio que a gente mostrou no diagrama, agora em código.
>
> O **state do Terraform** fica num **bucket S3**, então o estado sobrevive a qualquer execução e não fica preso na máquina de quem roda. A Fernanda mostra agora o Ansible."

---

## Slide 10 — Ansible (roles + código) · **Fernanda** · 1:20

**[Tela: editor em `pm04/ansible/roles/postgres/tasks/main.yml` e `roles/smartapp/tasks/main.yml`]**

> "O Ansible tem **cinco roles**: `nat`, `os_updates`, `docker`, `postgres` e `smartapp`.
>
> No `postgres`, a gente sobe o PostgreSQL 17 num **volume nomeado** — ou seja, se a máquina reiniciar, os dados continuam. E o script cria o banco e os dois usuários: o `smart_migrator`, para as migrações, e o `smart_api`, que a aplicação usa em runtime. Reparem que a **senha nunca aparece no código** — ela é gerada no servidor e guardada em `.secrets`, com permissão `0700`.
>
> No `smartapp`, o Docker Compose sobe o Nginx, o Next.js, a FastAPI e os dois SeaweedFS, com os segredos montados como **arquivos**, nunca como variáveis de ambiente com valor. E o login nas imagens privadas do GHCR é feito na hora, sem expor o token."

---

## Slide 11 — CI/CD (pipeline) · **João** · 1:10

**[Tela: `.github/workflows/pm04-deploy.yml` + a aba Actions do GitHub]**

> "Tudo isso roda numa **pipeline disparada manualmente** — o `workflow_dispatch`. Ela tem seis parâmetros: `environment`, `instance_name`, `instance_type`, `docker_tag`, `update_os` e `extra_packages`.
>
> A pipeline é **reproduzível**: qualquer pessoa da equipe roda com os mesmos segredos — que ficam no **GitHub Secrets**, nunca no código — e obtém o mesmo resultado. Além do deploy, a gente tem o `pm04-destroy` para encerrar tudo e o `pm04-build-images` para publicar as imagens das aplicações.
>
> E agora, o melhor: a **demonstração ao vivo**. A Fernanda e eu vamos executar os **três cenários** que o projeto exige."

---

## Slide 12 — Segurança (HTTPS, segredos, cookies) · **Fernanda** · 1:20

**[Tela: navegador no `https://equipe-sudo.kolpzs.com` mostrando o cadeado + slide de segurança]**

> "Falando de segurança, o acesso é **100% HTTPS**. O domínio `equipe-sudo.kolpzs.com` passa por um **Cloudflare Tunnel**, então o certificado é real, não autoassinado.
>
> A aplicação roda em modo **produção**: os cookies são marcados como **Secure**, a origem permitida é restrita ao domínio, e o **painel administrativo exige login** — se você tentar acessar `/api/v1/admin` sem autenticação, recebe **401**.
>
> E os segredos — chaves do banco, token do túnel, credenciais do storage — ficam **fora do repositório**, no servidor, dentro de um diretório `.secrets` com permissão restrita. O repositório não contém nenhuma credencial."

---

## Slide 13 — Demo · Cenário 1: criação · **João** · 1:30

**[Tela: aba Actions do GitHub → rodar o workflow `0. PM04 Deploy` → mostrar o log do `terraform apply` provisionando e depois o Ansible instalando Docker/subindo contêineres]**

> "Vamos ao primeiro cenário: **a criação do zero**.
>
> Eu disparo a pipeline `PM04 Deploy`. O **Terraform** provisiona a infraestrutura — VPC, subnets, security groups, as duas EC2 e a chave. Em seguida, o **Ansible** instala as dependências do sistema e o **Docker**, e sobe os contêineres: o Nginx, o Next.js, a FastAPI, os dois storages e o PostgreSQL. No final, o smoke test confirma que o `/healthz` respondeu **200**.
>
> Ou seja: a partir de **nada**, uma única execução entrega a aplicação funcionando. A Fernanda mostra o segundo cenário."

---

## Slide 14 — Demo · Cenário 2: atualização · **Fernanda** · 1:30

**[Tela: rodar o workflow com dois parâmetros alterados (`instance_type` t3.micro → t2.micro e `extra_packages` + `htop`) → mostrar o `terraform plan` com "1 to change" e o Ansible instalando o pacote]**

> "No segundo cenário, a gente faz uma **atualização** com parâmetros alterados — e mostramos **duas mudanças ao mesmo tempo**.
>
> Primeiro, uma **mudança de infraestrutura via Terraform**: trocamos o `instance_type` de `t3.micro` para `t2.micro`. O Terraform mostra o **diff** no `plan` — uma instância a alterar — e aplica, sem recriar nada.
>
> Segundo, uma **mudança de manutenção via Ansible**: alteramos o `extra_packages` para instalar um pacote novo, o `htop`. O Ansible executa e instala o pacote na máquina.
>
> Tudo isso **sem acessar nenhum servidor manualmente** — só alteramos os parâmetros no GitHub e reexecutamos a pipeline."

---

## Slide 15 — Demo · Cenário 3: reexecução (idempotência) · **João** · 1:30

**[Tela: reexecutar o workflow com os MESMOS parâmetros do cenário 2 → mostrar "No changes" + recap `changed=0`]**

> "O terceiro e último cenário é a **reexecução**, com os **mesmos parâmetros** do cenário anterior.
>
> A gente roda a pipeline de novo, e o Terraform responde exatamente: **'No changes. Your infrastructure matches the configuration.'** — ou seja, ele reconhece que nada precisa mudar e **não faz alterações desnecessárias**. O Ansible, idem: se mostra **idempotente**, com zero mudanças, e os contêineres continuam no ar sem reiniciar.
>
> É isso que torna a automação **segura de repetir**: rodar a pipeline várias vezes não quebra nada e não custa nada."

---

## Slide 16 — Validação dos critérios de aceite · **Fernanda** · 1:10

**[Tela: slide com a tabela critério × evidência + demonstração rápida do catálogo e do login admin]**

> "Para fechar a parte técnica, a gente valida os critérios de aceite:
>
> - O **catálogo e a busca** estão no ar em HTTPS;
> - O **cadastro** de um profissional ou empresa é **persistido** no PostgreSQL;
> - O **login administrativo** protege consulta, edição e aprovação;
> - O profissional **aprovado** fica público, os demais permanecem privados;
> - O **banco** está em VM exclusiva, **sem porta pública**;
> - **Dados e imagens** sobrevivem a reinício e atualização, graças aos volumes nomeados;
> - E o **backup** pode ser restaurado em ambiente isolado — está documentado no runbook.
>
> Tudo reproduzível, com segredos protegidos. O João encerra com os custos."

---

## Slide 17 — Custos (FinOps) · **João** · 1:00

**[Tela: slide com a estimativa de custo — tabela dos serviços Free Tier → total $0,00]**

> "E quanto custa tudo isso? **Zero dólares por mês.**
>
> As duas instâncias `t3.micro` ficam dentro das 750 horas mensais do Free Tier, mais 30 GB de disco EBS, S3 para o state e o bucket de assets, e 100 GB de egress — tudo dentro do gratuito. E como a gente evitou o NAT Gateway, usando a própria VM de aplicação como NAT, não tem aquele custo escondido de 32 dólares.
>
> Ainda temos **100 dólares de crédito AWS** como folga, e um workflow de relatório diário monitora o consumo. Ou seja: **custo zero**, com margem de segurança."

---

## Slide 18 — Encerramento · **Fernanda** · 0:40

**[Tela: slide de encerramento — repositório, equipe, obrigado]**

> "Resumindo: a equipe SUDO entregou o Smart Construction **publicado em HTTPS**, com **banco isolado e protegido**, **dados persistentes**, **segredos fora do repositório** e **três cenários de automação** — criação, atualização e idempotência — todos executados por pipeline, a **custo zero**.
>
> O código está no repositório `equipe-sudo/infrastructure`, na pasta `pm04`, com toda a documentação de arquitetura, custos e recuperação. Obrigado pela atenção, e ficamos à disposição para perguntas."

---

# Parte C — Roteiro para montar os slides

> Guia visual. Não é o slide pronto — é o que cada tela deve conter e como organizar.

---

## Slide 1 — Capa

- **Título:** "PM-04 · Automação de Infraestrutura com Terraform, Ansible e CI/CD".
- **Subtítulo:** "Smart Construction — Bubikas Holdings".
- **Identidade:** nome/logotipo da equipe SUDO, nomes dos dois integrantes.
- **Rodapé:** disciplina, professor, data.
- **Visual:** fundo escuro com gradiente (azul/roxo), tipografia grande, sem poluição.

## Slide 2 — Contexto da demanda

- **Título:** "A demanda".
- **Conteúdo:** 3 bullet points curtos:
  1. Bubikas Holdings contratou (simulado) um especialista de infraestrutura.
  2. Publicar o **Smart Construction** — serviços, materiais e profissionais da construção.
  3. Requisitos: HTTPS, banco isolado, persistência, pipelines, custo controlado.
- **Visual:** uma imagem/ícone de "obra/construção" + os bullets.

## Slide 3 — Componentes do sistema

- **Título:** "Componentes do sistema".
- **Conteúdo:** tabela com 5 linhas (Componente × Tecnologia × Papel):
  - Next.js → frontend/catálogo;
  - FastAPI → API/autenticação;
  - PostgreSQL 17 → banco;
  - SeaweedFS ×2 → storages (público/privado);
  - Nginx → gateway/TLS.
- **Visual:** tabela limpa, ícones das tecnologias (se houver logos oficiais).

## Slide 4 — Requisitos de infraestrutura

- **Título:** "Requisitos de infraestrutura".
- **Conteúdo:** os 8 requisitos em lista numerada, **destacando em cor** os 5 mais importantes (2 VMs, 5432, HTTPS, segredos, persistência).
- **Visual:** lista com ícones de check; destaque colorido nos itens-chave.

## Slide 5 — Decisão de provedor

- **Título:** "Provedor: de OCI para AWS".
- **Conteúdo:** duas colunas:
  - **OCI (descartada):** "Out of host capacity", 1 região.
  - **AWS (escolhida):** Free Tier, t3.micro 750h, S3/egress grátis, multi-região, US$ 100 de crédito.
- **Visual:** seta de "migração" entre os dois logos; check vermelho na OCI, verde na AWS.

## Slide 6 — Topologia (2 VMs)

- **Título:** "Topologia: 2 VMs".
- **Conteúdo:** **diagrama** (obrigatório — é o slide mais visual):
  - Caixa "Internet" → VM `app` (pública, com Docker: nginx/web/api/seaweedfs) → VM `db` (privada, PostgreSQL).
  - Seta "5432 (rede privada)" entre app e db; **sem** seta da internet para o db.
- **Visual:** diagrama com duas caixas, cores diferentes (verde = pública, laranja = privada).

## Slide 7 — Rede + isolamento do banco

- **Título:** "Rede e isolamento do banco".
- **Conteúdo:**
  - VPC `10.10.0.0/16`; subnets pública `10.10.1.0/24` e privada `10.10.2.0/24`.
  - Security Group `sc-db`: 5432 **só da subnet da app** (nunca `0.0.0.0/0`).
  - NAT pela VM app (sem NAT Gateway pago, economia ~US$32/mês).
- **Visual:** um recorte do `security.tf` em bloco de código + os bullets.

## Slide 8 — Visão geral da automação

- **Título:** "Automação: Terraform + Ansible + GitHub Actions".
- **Conteúdo:** fluxo vertical numerado:
  `workflow_dispatch` → `terraform init/plan/apply` → `inventory` → `ansible-playbook` → `smoke test`.
- **Visual:** diagrama de setas (topo→base), cada caixa com um ícone.

## Slide 9 — Terraform

- **Título:** "Terraform (IaC)".
- **Conteúdo:** screenshot/trecho de código real:
  - `compute.tf` (2× EC2 t3.micro, `associate_public_ip`, `ignore_changes`).
  - `security.tf` (SG 5432 restrito).
- **Visual:** bloco de código com syntax highlight, ~15–20 linhas por tela (não mais).

## Slide 10 — Ansible

- **Título:** "Ansible (configuração)".
- **Conteúdo:** as 5 roles + trecho do `postgres/tasks/main.yml` e `smartapp/tasks/main.yml` mostrando `.secrets` e `force: false` (idempotência).
- **Visual:** lista das roles + um bloco de código curto.

## Slide 11 — CI/CD

- **Título:** "Pipeline de CI/CD".
- **Conteúdo:** os 6 parâmetros do `workflow_dispatch` + os 4 workflows (`deploy`, `destroy`, `build-images`, `infra-report`).
- **Visual:** tabela de parâmetros + screenshot da aba Actions.

## Slide 12 — Segurança

- **Título:** "Segurança de ponta a ponta".
- **Conteúdo:** 4 bullets:
  - HTTPS via Cloudflare Tunnel (cert real);
  - cookies `Secure` (modo produção);
  - admin restrito (401 sem login);
  - segredos em `.secrets/` (0700), fora do repo.
- **Visual:** ícones de cadeado/escudo + screenshot do navegador mostrando o cadeado verde.

## Slide 13–15 — Demos (3 cenários)

- **Título:** "Demonstração — Cenário X".
- **Conteúdo:** em cada um, um screenshot do **log do GitHub Actions** com o trecho-chave destacado:
  - **Criação** → `terraform apply` provisionando (VPC, subnets, SGs, 2× EC2) + o Ansible instalando Docker e subindo os contêineres.
  - **Atualização** → dois parâmetros alterados: `instance_type` (Terraform, "1 to change") e `extra_packages` (Ansible instala o `htop`).
  - **Reexecução** → **"No changes. Your infrastructure matches the configuration."** + recap `changed=0`.
- **Visual:** captura de tela do log, com uma caixa/zoom no trecho importante.

## Slide 16 — Critérios de aceite

- **Título:** "Critérios de aceite — validação".
- **Conteúdo:** tabela "critério × como foi atendido", com checks verdes.
- **Visual:** tabela com checkmarks; pode ter mini-prints (catálogo, tela de login).

## Slide 17 — Custos

- **Título:** "Custo mensal: US$ 0,00".
- **Conteúdo:** tabela dos serviços Free Tier (2× t3.micro, EBS 30GB, S3, egress) → total **$0,00**; nota da economia do NAT Gateway (~US$32 evitados).
- **Visual:** número grande "$0,00" + tabela; cor verde.

## Slide 18 — Encerramento

- **Título:** "Obrigado!".
- **Conteúdo:** resumo de 1 linha (o que foi entregue) + link do repositório + nomes.
- **Visual:** fundo igual ao da capa (coerência visual).

---

## Dicas gerais de gravação

- **Uma pessoa fala, a outra opera a tela** (ou alternam conforme o slide) — evita silêncio durante a navegação.
- **Ensaie as transições de tela** (trocar do slide para o editor/aba do navegador) para não perder tempo procurando.
- **Deixe os logs das demos já capturados** como backup: se o workflow demorar ao vivo, mostre o screenshot do run anterior.
- **Zoom no terminal** (Ctrl +) para o código ficar legível na gravação.
- **Fale pausado** e nomeie os arquivos enquanto mostra (`compute.tf`, `security.tf`, `pm04-deploy.yml`).

---

*Fim do roteiro. Equipe SUDO — PM-04.*
