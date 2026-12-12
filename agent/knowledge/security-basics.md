# Fundamentos de Segurança da Informação

## 1. Introdução

A segurança da informação reúne práticas, processos e tecnologias
utilizados para proteger informações, sistemas e aplicações
contra acessos não autorizados, alterações indevidas e
indisponibilidade.

Seu objetivo é preservar a confidencialidade, integridade
e disponibilidade das informações.

## 2. Tríade CIA

A tríade CIA representa três princípios fundamentais
da segurança da informação.

### Confidencialidade

Garante que as informações sejam acessadas somente por pessoas
ou sistemas autorizados.

Exemplos de medidas:
- Controle de acesso.
- Autenticação.
- Criptografia.

### Integridade

Garante que as informações permaneçam corretas e não sejam
alteradas indevidamente.

Exemplos de medidas:
- Hashes criptográficos.
- Controle de alterações.
- Assinaturas digitais.

### Disponibilidade

Garante que informações e serviços estejam acessíveis
quando necessários aos usuários autorizados.

Exemplos de medidas:
- Backups.
- Redundância.
- Monitoramento.
- Planos de recuperação.

## 3. Importância da tríade CIA

Uma análise de segurança deve considerar os três princípios.

Uma vulnerabilidade pode comprometer:
- A confidencialidade, permitindo acesso indevido a informações.
- A integridade, possibilitando alterações não autorizadas.
- A disponibilidade, prejudicando o funcionamento de sistemas.
## 4. Vulnerabilidade

Uma vulnerabilidade é uma fraqueza existente em um sistema,
aplicação, rede ou processo que pode ser explorada e
comprometer a segurança.

Exemplos:
- Senhas fracas.
- Software desatualizado.
- Falhas de validação de entrada.
- Consultas SQL construídas por concatenação inadequada.
- Configurações incorretas de segurança.

## 5. Ameaça

Uma ameaça é qualquer circunstância, evento ou agente capaz
de explorar uma vulnerabilidade e causar algum tipo de dano.

Exemplos:
- Malware.
- Engenharia social.
- Acesso não autorizado.
- Ataques contra aplicações web.
- Falhas humanas ou operacionais.

## 6. Risco

O risco representa a possibilidade de uma ameaça explorar
uma vulnerabilidade e causar impactos negativos.

A avaliação de risco considera principalmente:

- Probabilidade: possibilidade de o evento ocorrer.
- Impacto: consequências caso o evento aconteça.

Uma forma simplificada de representar essa relação é:

Risco = Probabilidade × Impacto

Essa expressão é conceitual e não substitui metodologias
formais de avaliação de riscos.

## 7. Relação entre vulnerabilidade, ameaça e risco

Os três conceitos estão relacionados:

- Vulnerabilidade: a fraqueza existente.
- Ameaça: aquilo que pode explorar essa fraqueza.
- Risco: a possibilidade e as consequências dessa exploração.

### Exemplo ilustrativo

Imagine uma aplicação que utiliza uma versão desatualizada
de um componente de software.

- Vulnerabilidade: falha de segurança no componente.
- Ameaça: possibilidade de exploração dessa falha.
- Risco: comprometimento dos dados ou funcionamento da aplicação.

A análise deve considerar o contexto, a exposição do sistema
e a existência de medidas de proteção.

## 8. Vulnerabilidades comuns em aplicações web

Aplicações web podem apresentar diferentes tipos de vulnerabilidades
quando não seguem boas práticas de desenvolvimento seguro.

### 8.1 SQL Injection

SQL Injection é uma vulnerabilidade que ocorre quando dados
fornecidos pelo usuário são incorporados inadequadamente
em consultas SQL.

Possíveis consequências:
- Acesso não autorizado a informações.
- Exposição de dados.
- Alteração indevida de registros.
- Comprometimento da aplicação.

Prevenção:
- Utilizar consultas parametrizadas.
- Evitar concatenação de entradas do usuário em comandos SQL.
- Aplicar o princípio do menor privilégio nas contas do banco.
- Validar os dados recebidos.

### 8.2 Cross-Site Scripting (XSS)

XSS ocorre quando uma aplicação permite que conteúdo não confiável
seja interpretado como código executável no navegador.

Possíveis consequências:
- Comprometimento da sessão do usuário.
- Alteração do conteúdo apresentado.
- Execução de ações não autorizadas no contexto da aplicação.

Prevenção:
- Aplicar codificação de saída adequada ao contexto.
- Validar e tratar entradas não confiáveis.
- Utilizar políticas de segurança de conteúdo (CSP).
- Evitar inserir conteúdo não confiável diretamente no HTML.

### 8.3 Falhas de autenticação

Ocorrem quando os mecanismos responsáveis por verificar
a identidade dos usuários apresentam deficiências.

Possíveis consequências:
- Acesso indevido a contas.
- Comprometimento de informações.
- Uso não autorizado de funcionalidades.

Prevenção:
- Utilizar autenticação multifator quando possível.
- Armazenar senhas com algoritmos apropriados de hash.
- Implementar políticas adequadas de sessão.
- Aplicar controles contra tentativas excessivas de autenticação.

### 8.4 Controle de acesso inadequado

Ocorre quando uma aplicação não verifica corretamente
se um usuário possui autorização para acessar determinado recurso.

Possíveis consequências:
- Acesso a informações de outros usuários.
- Alterações não autorizadas.
- Utilização indevida de funcionalidades administrativas.

Prevenção:
- Verificar permissões no servidor.
- Aplicar o princípio do menor privilégio.
- Validar a autorização em cada operação sensível.
- Não confiar somente em controles implementados na interface.

### 8.5 Configuração incorreta de segurança

Ocorre quando sistemas e aplicações são configurados
sem os controles de segurança necessários.

Exemplos:
- Serviços desnecessários habilitados.
- Credenciais padrão mantidas.
- Permissões excessivas.
- Informações sensíveis expostas em mensagens de erro.

Prevenção:
- Revisar configurações de segurança.
- Desabilitar serviços desnecessários.
- Remover credenciais padrão.
- Manter sistemas e componentes atualizados.
- Evitar exposição de informações internas.

## 9. Boas práticas de segurança da informação

O desenvolvimento e a manutenção de sistemas devem seguir
práticas que reduzam a possibilidade de falhas de segurança.

### 9.1 Atualizações

- Manter sistemas operacionais atualizados.
- Atualizar bibliotecas e dependências.
- Acompanhar avisos de segurança dos fabricantes.
- Remover componentes sem necessidade de utilização.

### 9.2 Controle de acesso

- Aplicar o princípio do menor privilégio.
- Utilizar contas individuais.
- Evitar compartilhamento de credenciais.
- Revisar permissões periodicamente.

### 9.3 Proteção de dados

- Utilizar criptografia quando apropriado.
- Evitar armazenar informações sensíveis sem necessidade.
- Proteger credenciais e chaves de acesso.
- Realizar backups periódicos.

### 9.4 Desenvolvimento seguro

- Validar entradas recebidas.
- Utilizar consultas parametrizadas.
- Tratar erros sem expor informações internas.
- Revisar códigos antes da publicação.
- Utilizar bibliotecas confiáveis.

### 9.5 Monitoramento

- Registrar eventos relevantes.
- Monitorar atividades suspeitas.
- Acompanhar alertas de segurança.
- Investigar comportamentos anormais.

### 9.6 Resposta a incidentes

- Identificar e registrar o incidente.
- Avaliar os sistemas e informações afetados.
- Adotar medidas de contenção apropriadas.
- Corrigir a causa do problema.
- Documentar as ações realizadas.
- Revisar os controles para evitar recorrências.

## 10. Diretrizes para o agente

Durante suas análises, o agente deve:

- Priorizar a prevenção e a correção de vulnerabilidades.
- Explicar os conceitos técnicos de maneira didática.
- Fundamentar recomendações em boas práticas reconhecidas.
- Considerar o contexto de cada aplicação.
- Diferenciar problemas confirmados de riscos potenciais.
- Informar limitações da análise.
- Respeitar os limites de autorização definidos na Skill.