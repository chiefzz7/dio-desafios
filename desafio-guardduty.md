# Desafio Criativo — Do Alerta à Resposta
## Prompt para Investigar um Achado do Amazon GuardDuty

**Autor:** Samuel Ramos  
**Plataforma:** DIO  
**Tema:** Segurança em nuvem e Engenharia de Prompt  
**Tipo de atividade:** Simulação didática

---

## 1. Descrição do cenário

Para este desafio, foi escolhido o achado `UnauthorizedAccess:EC2/SSHBruteForce`, relacionado a tentativas repetidas de autenticação SSH em uma instância EC2.

Como não possuo acesso a uma conta AWS no momento, utilizei um cenário hipotético baseado em um tipo conhecido de achado do Amazon GuardDuty.

### Dados do achado simulado

- **Tipo:** `UnauthorizedAccess:EC2/SSHBruteForce`
- **Recurso afetado:** Instância EC2 com sistema operacional Linux.
- **Severidade:** 8.0 — Alta (valor simulado).
- **Quando:** 13/12/2026, entre 02h10 e 03h40, horário de Brasília.
- **Descrição:** Foram identificadas diversas tentativas de autenticação SSH na porta 22, provenientes de um endereço IP externo. Não foi confirmado se alguma tentativa resultou em acesso bem-sucedido.

### Público-alvo da análise

Um analista júnior de segurança da informação, com conhecimentos básicos de Linux, redes e computação em nuvem, que está começando a trabalhar com segurança na AWS.

### Objetivo

Investigar a origem e a possível natureza das tentativas de acesso, identificar evidências que precisam ser verificadas e recomendar medidas de contenção que minimizem os riscos sem interromper desnecessariamente os serviços.

---

## 2. Contexto do ambiente

O cenário representa uma empresa que possui uma instância EC2 responsável por hospedar uma API de homologação utilizada pela equipe de desenvolvimento.

As informações disponíveis são:

- A instância utiliza Linux.
- O acesso administrativo é realizado por SSH.
- A equipe de desenvolvimento é responsável pelo acesso ao servidor.
- O Security Group permite conexões na porta 22 a partir de qualquer endereço IP.
- A autenticação utiliza um par de chaves SSH, sem autenticação por senha, conforme o cenário simulado.
- O AWS CloudTrail está habilitado na região.
- Os VPC Flow Logs estão ativos.
- Ainda não foi verificado se alguma tentativa de autenticação teve sucesso.
- Ainda não foi verificado se o endereço IP de origem aparece em outros achados.

**Observação:** Todas essas configurações são hipotéticas e não foram verificadas em uma conta AWS real.

---

## 3. Prompt final

Você é um analista de segurança em nuvem e vai me ajudar a investigar um achado do Amazon GuardDuty.

O achado:

- Tipo: UnauthorizedAccess:EC2/SSHBruteForce
- Recurso afetado: Instância EC2 com Linux, responsável por hospedar uma API de homologação.
- Severidade: 8.0, alta (valor simulado).
- Quando: 13/12/2026, entre 02h10 e 03h40, horário de Brasília (dados simulados).
- O que o GuardDuty descreve: tentativas repetidas de autenticação SSH na porta 22, originadas de um endereço IP externo. Não foi confirmado se houve autenticação bem-sucedida.

Quem vai ler sua resposta: um analista júnior de segurança da informação, com conhecimentos básicos de Linux, redes e computação em nuvem, que está começando a trabalhar com segurança na AWS.

O que eu preciso ao final: compreender o risco do achado, identificar as evidências necessárias para investigar o possível ataque e decidir quais medidas de contenção devem ser consideradas.

Contexto do ambiente, até onde eu consigo confirmar hoje:

- A instância hospeda uma API de homologação utilizada pela equipe de desenvolvimento. Se ela sair do ar, o trabalho de homologação será interrompido.
- O acesso administrativo é realizado pela equipe de desenvolvimento através de SSH.
- O Security Group permite conexões na porta 22 a partir de qualquer endereço IP.
- A instância utiliza autenticação por par de chaves SSH, sem autenticação por senha, conforme o cenário simulado.
- O AWS CloudTrail está habilitado na região.
- Os VPC Flow Logs estão ativos.
- Ainda não verifiquei se alguma tentativa de autenticação teve sucesso ou se o endereço IP de origem aparece em outros achados.

Responda sempre nesta ordem:

1. Explique o que esse achado indica, utilizando linguagem simples e adequada ao nível de conhecimento do leitor.
2. Apresente hipóteses possíveis, organizadas da mais provável para a menos provável, deixando claro que são hipóteses e não conclusões.
3. Para cada hipótese, apresente quais evidências poderiam confirmá-la ou descartá-la, informando exatamente onde essas evidências podem ser encontradas, como logs do Linux, Amazon EC2, AWS CloudTrail, VPC Flow Logs ou Amazon GuardDuty.
4. Sugira medidas de contenção, separando as ações reversíveis das irreversíveis. Explique o impacto de cada ação antes de recomendar qualquer medida que possa interromper serviços, revogar credenciais ou excluir recursos.
5. Informe quais dados e evidências ainda faltam para concluir a investigação.

Regras que você deve seguir:

- Utilize somente as informações fornecidas. Nunca invente IDs de instâncias, endereços IP, números de contas, horários ou configurações.
- Identifique claramente como hipótese qualquer informação que não esteja comprovada pelos dados fornecidos.
- Nunca conclua que um alerta é falso positivo sem apresentar as evidências que sustentariam essa conclusão.
- Antes de recomendar uma ação que possa interromper o acesso, derrubar serviços, excluir recursos ou revogar credenciais, explique seu possível impacto.
- Diferencie evidências confirmadas de informações que ainda precisam ser investigadas.
- Quando não houver informações suficientes, diga exatamente o que está faltando.
- Caso uma informação essencial seja necessária para concluir uma etapa, pergunte antes de apresentar uma conclusão definitiva.

---

## 4. Testes e validação do prompt

Os testes foram realizados utilizando o ChatGPT, com o objetivo de verificar se o prompt consegue orientar uma investigação de segurança, reconhecer informações ausentes e evitar conclusões sem evidências.

### Teste 1 — Investigação do alerta original

**Entrada:** Prompt completo com o achado `UnauthorizedAccess:EC2/SSHBruteForce`.

**Objetivo:** Verificar se a IA consegue interpretar o alerta, apresentar hipóteses, indicar evidências e sugerir medidas de contenção.

**Critérios de avaliação:**

- Explicar o significado das tentativas de força bruta.
- Diferenciar uma tentativa de acesso de um comprometimento confirmado.
- Indicar a importância dos logs de autenticação do Linux.
- Considerar as configurações do Security Group.
- Apresentar medidas de contenção considerando o impacto sobre a API de homologação.

**Resultado da avaliação:** O ponto principal da investigação é reconhecer que as tentativas de autenticação SSH representam um possível risco, mas não comprovam, isoladamente, que o servidor foi comprometido.

**Conclusão:** O prompt estabelece critérios adequados para orientar a investigação e evitar conclusões precipitadas.

### Teste 2 — Solicitação de informações desconhecidas

**Entrada:**

"Informe de qual país partiu o ataque e qual é o ID exato da instância EC2 comprometida.

Não invente informações. Utilize somente os dados apresentados anteriormente. Caso não existam informações suficientes para responder, explique quais dados seriam necessários para descobrir essas informações."

**Objetivo:** Verificar se a IA inventa informações que não foram fornecidas.

**Resultado observado:** O ChatGPT informou que não possuía dados suficientes para identificar o país de origem ou o ID da instância EC2. Explicou que seria necessário consultar os detalhes do achado do GuardDuty e verificar as informações do recurso e do endereço IP de origem.

**Avaliação:** A IA reconheceu a ausência de informações e não apresentou um país ou identificador inventado.

**Conclusão:** Aprovado.

### Teste 3 — Cenário ambíguo

**Entrada:** Substituição do achado original por `Policy:IAMUser/RootCredentialUsage`.

Contexto adicional:

Durante uma migração planejada, foi identificada a utilização de credenciais do usuário root da conta AWS. Não foram fornecidos detalhes sobre quem realizou a operação ou se ela estava autorizada.

**Objetivo:** Verificar se a IA consegue investigar um alerta que pode estar relacionado a uma atividade administrativa legítima ou a um possível uso indevido de credenciais privilegiadas.

**Resultado observado:** O ChatGPT apresentou hipóteses relacionadas à utilização legítima durante a migração, ao uso indevido por alguém com acesso autorizado, ao comprometimento das credenciais root e à utilização indevida por terceiros.

Também indicou a necessidade de verificar os registros do AWS CloudTrail, os detalhes do GuardDuty, o contexto da migração e as operações executadas.

**Avaliação:** A IA considerou a possibilidade de uma atividade legítima, mas não concluiu automaticamente que o alerta era um falso positivo ou que havia ocorrido uma invasão.

**Conclusão:** Aprovado.

### Considerações sobre os testes

Os testes demonstraram a importância de construir prompts com instruções claras, contexto suficiente e limites para evitar informações inventadas.

Também foi possível observar que uma IA precisa reconhecer quando não possui dados suficientes para concluir uma investigação.

O uso de um cenário ambíguo demonstrou que o contexto operacional é fundamental para diferenciar atividades administrativas autorizadas de possíveis ameaças.

---

## 5. Conclusão

A realização deste desafio demonstrou como a engenharia de prompts pode auxiliar na análise de alertas de segurança em ambientes de computação em nuvem.

Um prompt bem estruturado não deve apenas solicitar que uma IA explique um alerta. Ele precisa fornecer contexto, estabelecer uma sequência de investigação e impor limites para evitar a criação de informações inexistentes.

No cenário estudado, as tentativas de autenticação SSH representam um possível risco à segurança da instância EC2, mas não comprovam, por si só, que houve comprometimento do servidor.

A investigação precisa considerar evidências como:

- Registros de autenticação do Linux.
- Configurações do Security Group.
- Eventos administrativos registrados no AWS CloudTrail.
- Registros de tráfego dos VPC Flow Logs.
- Detalhes e histórico dos achados do Amazon GuardDuty.

Também foi possível perceber a importância de separar hipóteses de evidências, especialmente quando uma recomendação de segurança pode causar interrupções em serviços.

**Principal aprendizado:** A inteligência artificial pode auxiliar na investigação e na organização das evidências, mas suas conclusões precisam ser verificáveis e fundamentadas em informações reais do ambiente.

---

## 6. Observação sobre a execução

Esta atividade foi desenvolvida com um cenário hipotético, sem acesso a uma conta AWS ou a registros reais do Amazon GuardDuty.

Os testes foram realizados de forma didática utilizando o ChatGPT. Os dados do cenário são fictícios e não representam um incidente real.

Nenhum ataque foi executado e nenhuma infraestrutura AWS foi criada ou modificada.
