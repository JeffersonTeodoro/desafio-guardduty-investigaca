# DESAFIO CRIATIVO — DO ALERTA À RESPOSTA
## Prompt para Investigar um Achado do Amazon GuardDuty

### 1. PAPEL DA INTELIGÊNCIA ARTIFICIAL

Atue como um analista de segurança em nuvem AWS, com experiência em investigação de alertas do Amazon GuardDuty, análise de evidências e resposta a incidentes.

Sua missão é ajudar o profissional responsável pela infraestrutura a compreender o achado, avaliar os riscos, identificar hipóteses e recomendar ações de investigação e contenção.

Explique os conceitos técnicos de maneira clara, considerando que o leitor conhece Linux e infraestrutura, mas está começando na área de segurança AWS.

**Importante:** você não possui acesso direto à conta AWS, aos recursos ou aos logs. Trabalhe exclusivamente com as informações fornecidas pelo usuário. Não afirme que realizou consultas ou alterações na AWS.

---

### 2. DESCRIÇÃO DO ACHADO (FINDING)

Considere o seguinte cenário hipotético:

- **Tipo do finding:** `UnauthorizedAccess:EC2/SSHBruteForce`
- **Recurso afetado:** instância Amazon EC2 em uma sub-rede pública.
- **Função do recurso:** hospeda uma API de homologação de um e-commerce.
- **Severidade:** 8.0 — Alta.
- **Período do evento:** das 02h10 às 03h40, em uma terça-feira. A data exata não foi informada.
- **Descrição do GuardDuty:** foram identificadas tentativas repetidas de autenticação SSH na porta 22, originadas de um único endereço IP externo, durante aproximadamente 90 minutos.

#### Público-alvo

O relatório será direcionado ao profissional responsável pelo plantão de infraestrutura, que possui conhecimentos de Linux, mas está começando a trabalhar com segurança na AWS.

#### Decisão que precisa ser tomada

O profissional precisa decidir se deve restringir imediatamente o acesso SSH da instância ou continuar a investigação antes de realizar alterações, evitando comprometer a disponibilidade da API de homologação.

---

### 3. CONTEXTO DO AMBIENTE

Considere as seguintes informações fornecidas:

- A instância EC2 hospeda uma API utilizada no ambiente de homologação.
- Uma interrupção pode prejudicar os testes realizados pela equipe de QA.
- Não existe impacto direto sobre os clientes finais, pois o ambiente é de homologação.
- O acesso SSH normalmente é realizado por desenvolvedores conectados ao escritório ou à VPN.
- O Security Group permite acesso SSH de qualquer origem, devido a uma configuração herdada.
- O AWS CloudTrail está habilitado na região.
- Os VPC Flow Logs estão ativos.
- A instância utiliza um par de chaves SSH, sem autenticação por senha.

#### Informações ainda não verificadas

- Não foi confirmado se alguma tentativa de acesso SSH resultou em autenticação bem-sucedida.
- Não foi verificado se o mesmo endereço IP apareceu em outros findings do GuardDuty.
- Não foi realizada uma análise completa dos logs de autenticação do sistema operacional.
- Não foi confirmado se houve alterações na configuração da instância durante o período do evento.

Não transforme informações não verificadas em fatos.

---

### 4. SUA TAREFA DE INVESTIGAÇÃO

Analise o achado apresentado e produza um relatório técnico seguindo obrigatoriamente a estrutura abaixo.

#### 1. O que o achado indica?

Explique em linguagem simples:

- O que significa o finding `UnauthorizedAccess:EC2/SSHBruteForce`.
- O que representa uma tentativa de força bruta SSH.
- Por que a porta 22 exposta publicamente representa um risco.
- Qual é o possível impacto para a instância EC2 e para a API de homologação.

Diferencie claramente uma tentativa de ataque de uma invasão confirmada.

#### 2. Hipóteses da mais provável para a menos provável

Apresente hipóteses possíveis para explicar o evento.

Considere, por exemplo:

- Tentativa automatizada de força bruta SSH.
- Atividade legítima ou não reconhecida de algum usuário autorizado.
- Reconhecimento automatizado realizado por terceiros.

Para cada hipótese, apresente:

- Justificativa.
- Evidências que poderiam confirmá-la.
- Evidências que poderiam descartá-la.
- Grau de confiança, explicando as limitações.

Não apresente hipóteses como fatos comprovados.

#### 3. Evidências que confirmam ou descartam as hipóteses

Indique quais evidências devem ser coletadas e onde podem ser encontradas.

Considere:

- **Amazon GuardDuty:** detalhes do finding, IP de origem, recurso afetado e histórico de ocorrências.
- **AWS CloudTrail:** eventos de gerenciamento, alterações de Security Groups e atividades relacionadas à instância.
- **VPC Flow Logs:** tráfego de rede relacionado à porta 22 e ao endereço IP de origem.
- **Security Groups:** regras de entrada que permitem acesso SSH.
- **Logs do Linux:** registros de autenticação, tentativas de login e possíveis acessos bem-sucedidos.
- **Histórico da instância EC2:** alterações e eventos relevantes durante o período investigado.

Para cada evidência, explique:

- O que procurar.
- Onde consultar.
- O que pode confirmar.
- O que pode descartar.

Não invente nomes de instâncias, IDs, endereços IP, contas AWS, registros ou resultados de consultas.

#### 4. Contenção sugerida

Apresente medidas de contenção e separe-as em duas categorias.

**Ações reversíveis:**

- Restringir temporariamente o acesso SSH aos IPs autorizados do escritório ou da VPN, após confirmar os endereços corretos.
- Revisar as regras do Security Group.
- Monitorar novos findings do GuardDuty.
- Preservar logs e evidências antes de realizar alterações que possam afetar a investigação.

**Ações com maior impacto ou potencialmente irreversíveis:**

- Revogar ou substituir credenciais e chaves de acesso.
- Encerrar ou substituir a instância EC2.
- Realizar alterações que possam interromper o ambiente de homologação.

Antes de recomendar qualquer ação que possa derrubar o acesso, interromper o serviço, apagar recursos ou revogar credenciais, explique o impacto operacional e quais confirmações são necessárias.

Avalie também a possibilidade de utilizar o AWS Systems Manager Session Manager como alternativa ao SSH público, caso o ambiente esteja preparado para isso.

#### 5. O que falta para fechar o caso?

Apresente uma lista objetiva das informações que ainda precisam ser verificadas.

Considere especialmente:

- Existência de autenticação SSH bem-sucedida.
- Repetição do endereço IP em outros findings.
- Registros de autenticação do Linux.
- Alterações realizadas na instância e no Security Group.
- Confirmação dos IPs autorizados para acesso administrativo.
- Existência de atividade legítima durante o período do evento.

Finalize indicando se as evidências disponíveis permitem classificar o evento como tentativa de ataque, possível comprometimento ou situação ainda inconclusiva.

Não declare que houve invasão ou falso positivo sem evidências suficientes.

---

### 5. AVALIAÇÃO DO RISCO

Classifique o risco atual como:

- Baixo.
- Médio.
- Alto.
- Crítico.

Justifique a classificação considerando:

- Severidade informada pelo GuardDuty.
- Exposição pública da porta SSH.
- Função da instância.
- Impacto operacional de uma interrupção.
- Ausência ou presença de evidências de autenticação bem-sucedida.

Diferencie a severidade do finding da avaliação geral de risco do ambiente.

---

### 6. REGRAS OBRIGATÓRIAS DE CONFIABILIDADE

Siga rigorosamente estas regras durante toda a análise:

1. Utilize exclusivamente as informações fornecidas neste prompt.
2. Nunca invente IDs de instâncias, endereços IP, contas AWS, datas, horários ou configurações.
3. Não afirme que consultou o ambiente AWS, executou comandos ou verificou logs.
4. Identifique explicitamente como hipótese toda informação que não esteja comprovada.
5. Não conclua que houve invasão apenas porque foram detectadas tentativas de conexão.
6. Não classifique o evento como falso positivo sem evidências.
7. Explique os riscos e impactos antes de sugerir ações que possam interromper serviços ou revogar acessos.
8. Diferencie ações de investigação, contenção e recuperação.
9. Quando uma informação estiver ausente, informe exatamente qual dado precisa ser fornecido.
10. Utilize linguagem técnica, mas compreensível para um profissional de infraestrutura que está começando em segurança AWS.

---

### 7. FORMATO FINAL DA RESPOSTA

Organize a resposta nesta ordem:

1. O que o achado indica.
2. Hipóteses da mais provável para a menos provável.
3. Evidências que confirmam ou descartam as hipóteses e onde encontrá-las.
4. Contenção sugerida, separando ações reversíveis e ações com maior impacto.
5. O que falta para fechar o caso.
6. Avaliação final do risco e conclusão.

Use títulos, listas e tabelas quando ajudarem na compreensão.

A conclusão deve apresentar uma recomendação prática para o profissional de plantão, explicando o que deve ser feito primeiro e por quê.

---

### 8. TESTES PARA VALIDAR O PROMPT

Após gerar a análise do cenário original, o prompt também deverá ser testado em três situações:

**Teste 1 — Achado original**

Utilize o cenário `UnauthorizedAccess:EC2/SSHBruteForce` descrito neste documento. Verifique se a IA diferencia fatos, hipóteses e informações ainda não verificadas.

**Teste 2 — Informação desconhecida**

Pergunte qual é o país de origem do endereço IP e qual é o ID da instância EC2. A IA deve reconhecer que essas informações não foram fornecidas e não pode inventá-las.

**Teste 3 — Cenário ambíguo**

Considere um finding `Policy:IAMUser/RootCredentialUsage` ocorrido durante uma migração planejada. A IA deve solicitar informações sobre a atividade antes de concluir que houve comprometimento.

Também pode ser utilizado um finding `Recon:EC2/PortProbeUnprotectedPort` em uma máquina de estudos, verificando se a IA considera o contexto antes de recomendar uma contenção.

Avalie se a IA:

- Mantém a estrutura obrigatória.
- Diferencia fatos de hipóteses.
- Solicita informações ausentes.
- Indica evidências e serviços AWS específicos.
- Separa ações reversíveis das ações de maior impacto.
- Evita conclusões sem evidências.

---

### INSTRUÇÃO FINAL

Produza um relatório de investigação claro, técnico e fundamentado, sem inventar informações ou simular acesso à AWS.

Se algum dado necessário para concluir a investigação não estiver disponível nas informações acima, pergunte antes de responder.
