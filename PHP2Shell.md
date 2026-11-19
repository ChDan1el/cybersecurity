# PHP2Shell — Da corrupção de memória à execução remota de código

**CVE-2026-109618 e CVE-2026-109619**

**Categoria:** Web Exploitation / Memory Corruption  
**Severidade:** Crítica — CVSS 4.0: 9,2  
**Data de divulgação das correções:** 21/10/2026  
**Plataforma de estudo:** TryHackMe

## 1. Introdução

PHP2Shell é o nome atribuído a duas vulnerabilidades críticas identificadas no interpretador PHP em outubro de 2026, registradas como CVE-2026-109618 e CVE-2026-109619.

Ambas estão relacionadas a falhas no gerenciamento de memória e podem permitir a execução remota de código (RCE) sem autenticação prévia, sob determinadas condições.

Diferentemente de vulnerabilidades web convencionais, como SQL Injection e Cross-Site Scripting (XSS), o PHP2Shell não depende necessariamente de erros cometidos pelo desenvolvedor da aplicação. O problema encontra-se no próprio interpretador PHP, mais especificamente no gerenciamento de suas estruturas internas durante o processamento das requisições.

Isso significa que até mesmo uma aplicação composta pelo seguinte código pode estar exposta:

```php
<?php
echo "OK";
?>
```

Embora esse código não processe explicitamente entradas do usuário, o interpretador realiza diversas operações internas antes de executá-lo.

Para compreender como essas vulnerabilidades funcionam, é necessário estudar alguns conceitos relacionados ao protocolo HTTP, à arquitetura do PHP e ao gerenciamento de memória.

## 2. Fundamentação técnica

### 2.1. Funcionamento do interpretador PHP

Quando um cliente envia uma requisição HTTP para uma aplicação PHP, o servidor web recebe a solicitação e aciona o interpretador.

Entretanto, o código da aplicação não é executado imediatamente. Antes disso, o PHP precisa preparar suas estruturas internas, processar os dados recebidos e alocar os recursos necessários.

O processamento pode ser representado pelas seguintes etapas:

```text
Requisição HTTP
       |
       v
Servidor Web (Apache)
       |
       v
Inicialização da requisição (RINIT)
       |
       v
Processamento de dados e memória
       |
       v
Execução do código PHP
       |
       v
Encerramento da requisição (RSHUTDOWN)
       |
       v
Liberação dos recursos temporários
```

As vulnerabilidades PHP2Shell estão relacionadas ao processamento interno e ao gerenciamento dos recursos associados às requisições.

### 2.2. Workers

Workers são unidades de execução responsáveis pelo processamento das requisições recebidas pelo servidor.

Para evitar o custo computacional de criar um novo processo para cada requisição, determinados servidores reutilizam seus processos.

Por exemplo:

```text
Worker — PID 1234
    |
    +-- Requisição 1
    |
    +-- Requisição 2
    |
    +-- Requisição 3
```

Apesar de cada requisição possuir seus próprios recursos temporários, o processo permanece em execução.

Dessa forma, é fundamental que, ao finalizar uma requisição, o interpretador libere corretamente os recursos utilizados e remova referências que não são mais válidas.

Caso contrário, informações internas de uma requisição anterior podem afetar o processamento das próximas.

### 2.3. Stack e Heap

Durante a execução de um programa, sua memória virtual é organizada em diferentes regiões, entre elas a Stack e a Heap.

A Stack é utilizada principalmente para armazenar informações relacionadas às chamadas de funções e variáveis locais.

A Heap é utilizada para alocações dinâmicas de memória, permitindo que um programa solicite regiões de armazenamento conforme suas necessidades durante a execução.

No contexto do PHP2Shell, o gerenciamento das alocações dinâmicas possui especial importância.

### 2.4. malloc() e free()

O interpretador PHP é implementado principalmente na linguagem C.

Em C, a função `malloc()` permite solicitar dinamicamente uma região de memória.

```c
int *p = malloc(sizeof(int));
```

Nesse exemplo, o ponteiro `p` recebe o endereço de uma região capaz de armazenar um número inteiro, caso a alocação seja bem-sucedida.

Após verificar o sucesso da alocação, podemos armazenar um valor:

```c
*p = 42;
```

A representação conceitual dessa operação é:

```text
STACK                 HEAP

Ponteiro p            Endereço 0x1000
+----------+          +----------+
| 0x1000   | -------> |    42    |
+----------+          +----------+
```

Quando a região de memória não é mais necessária, utiliza-se a função `free()`.

```c
free(p);
```

Entretanto, a função `free()` não atribui automaticamente o valor `NULL` ao ponteiro.

O PHP possui um mecanismo próprio de gerenciamento de memória denominado Zend Memory Manager, que disponibiliza funções conceitualmente semelhantes, como `emalloc()` e `efree()`.

### 2.5. Dangling Pointer

Um dangling pointer, ou ponteiro pendente, é uma referência para um objeto cujo tempo de vida já terminou.

Considere dois ponteiros que referenciam o mesmo objeto:

```text
p ------+
        |
        v
     Objeto A
        ^
        |
q ------+
```

Caso a memória do objeto seja liberada, as referências anteriores deixam de ser válidas.

Mesmo que um dos ponteiros seja posteriormente definido como `NULL`, o outro não é automaticamente atualizado.

Esse tipo de situação exige que o programa controle corretamente todas as referências associadas ao objeto.

### 2.6. Use-After-Free (UAF)

Use-After-Free é uma vulnerabilidade que ocorre quando um programa acessa uma região de memória após sua liberação.

Uma região liberada pode ser reutilizada pelo alocador para armazenar outros objetos.

Dessa forma, uma referência antiga pode apontar para uma região que já não pertence ao objeto original.

As consequências podem incluir:

- Exposição indevida de informações.
- Corrupção de memória.
- Encerramento inesperado do processo.
- Comprometimento do fluxo de execução.

Esse conceito está diretamente relacionado à CVE-2026-109619.

### 2.7. Out of Memory (OOM)

Out of Memory representa uma condição na qual uma solicitação de memória não pode ser atendida.

O PHP possui uma configuração denominada `memory_limit`, responsável por limitar a quantidade de memória gerenciada pelo interpretador durante o processamento.

Por exemplo:

```ini
memory_limit = 128M
```

Mesmo que um servidor possua vários gigabytes de memória RAM disponíveis, o PHP pode interromper uma operação que exceda seu limite configurado.

O problema relacionado ao PHP2Shell não é simplesmente a ocorrência de falta de memória, mas a maneira como determinadas versões do interpretador tratavam essa condição.

### 2.8. Bailout

O bailout é um mecanismo interno do Zend Engine utilizado para interromper a execução em determinadas situações de erro fatal.

Seu funcionamento utiliza mecanismos associados às funções `setjmp()` e `longjmp()` da linguagem C.

A função `setjmp()` permite estabelecer um contexto de recuperação, enquanto `longjmp()` permite retornar a esse contexto sem seguir a sequência convencional de retornos das funções.

Considere o seguinte fluxo:

```text
Função A
    |
    v
Função B
    |
    v
Função C
    |
    +-- Erro fatal
           |
           +-- Bailout para a recuperação
```

Uma consequência dessa transferência é que determinadas operações podem ser interrompidas antes de sua conclusão.

Caso os mecanismos de recuperação não tratem adequadamente essas operações, estruturas internas podem permanecer parcialmente inicializadas ou inconsistentes.

O bailout não é uma vulnerabilidade por si só. A falha está no tratamento inadequado das consequências dessa interrupção.

### 2.9. HTTP, cookies e sessões

O protocolo HTTP é stateless, ou seja, não mantém automaticamente o estado das interações anteriores entre cliente e servidor.

Para solucionar esse problema, aplicações podem utilizar cookies e sessões.

Um servidor PHP pode enviar um identificador de sessão ao navegador:

```http
Set-Cookie: PHPSESSID=abc123
```

Em uma requisição posterior, o navegador pode retornar esse identificador:

```http
Cookie: PHPSESSID=abc123
```

O PHP utiliza o identificador para recuperar as informações associadas à sessão.

Enquanto o cookie normalmente armazena o identificador, os dados da sessão são mantidos no servidor.

O processamento dessas informações exige operações internas de gerenciamento de memória.

### 2.10. Multipart/form-data

O formato `multipart/form-data` permite transmitir diferentes campos e arquivos dentro do corpo de uma requisição HTTP.

Cada parte é separada por um delimitador denominado boundary.

Exemplo simplificado:

```http
Content-Type: multipart/form-data; boundary=ABC

--ABC
Content-Disposition: form-data; name="usuario"

aluno
--ABC
Content-Disposition: form-data; name="arquivo"; filename="teste.txt"
Content-Type: text/plain

Ola, mundo!
--ABC--
```

O interpretador PHP processa essas informações e disponibiliza os dados para a aplicação por meio de variáveis como `$_POST` e `$_FILES`.

Esse processamento pode ocorrer antes da execução do código da aplicação.

### 2.11. Session Upload Progress

O PHP possui uma funcionalidade denominada `session.upload_progress`, utilizada para acompanhar o progresso do envio de arquivos.

Por exemplo, durante o envio de um arquivo de 100 MB, o PHP pode armazenar informações indicando que 35 MB já foram processados.

Essas informações podem incluir:

- Quantidade total de bytes.
- Quantidade de bytes processados.
- Estado de conclusão do upload.
- Informações sobre os arquivos enviados.

O processamento dessa funcionalidade envolve sessões, estruturas internas e alocações de memória.

Sua relevância para o PHP2Shell está no fato de que essas operações podem acontecer antes da execução do código PHP da aplicação.

### 2.12. Address Space Layout Randomization (ASLR)

ASLR é um mecanismo de proteção utilizado pelos sistemas operacionais para randomizar a localização de determinadas regiões da memória virtual de um processo.

Sem randomização, determinados endereços poderiam ser previsíveis entre execuções.

Com ASLR, regiões como bibliotecas, Heap e Stack podem apresentar localizações diferentes.

O objetivo dessa proteção é dificultar a exploração de vulnerabilidades relacionadas à memória.

Entretanto, quando informações sobre os endereços internos de um processo são expostas indevidamente, a eficácia dessa proteção pode ser reduzida.

### 2.13. Remote Code Execution (RCE)

Remote Code Execution é a possibilidade de executar código não autorizado em um sistema por meio de uma interação remota.

Em um servidor web, uma vulnerabilidade dessa natureza pode comprometer arquivos, informações e serviços acessíveis ao processo afetado.

É importante destacar que RCE não significa necessariamente acesso como administrador ou root.

Inicialmente, o código executado estará sujeito às permissões atribuídas ao processo comprometido.

## 3. Vulnerabilidades identificadas

### 3.1. CVE-2026-109618 — RCE via OOM Corruption

**Severidade:** Crítica.

**CVSS 4.0:** 9,2.

**Causa:** tratamento inadequado de estruturas internas durante erros de memória.

**Impacto principal:** execução remota de código.

Essa vulnerabilidade está relacionada ao comportamento do PHP quando determinadas operações internas são interrompidas por condições de Out of Memory.

Uma estrutura que ainda está sendo inicializada pode permanecer em um estado inconsistente após a interrupção.

Caso seja posteriormente interpretada como uma estrutura válida, podem ocorrer operações incorretas sobre a memória.

Entre as possíveis consequências estão:

- Corrupção de memória.
- Exposição de informações internas.
- Interrupção do processo.
- Execução remota de código.

Na cadeia apresentada pelo laboratório da TryHackMe, a exposição de informações de memória é abordada como um elemento relevante para a redução da eficácia do ASLR.

### 3.2. CVE-2026-109619 — RCE via Stale Global State

**Severidade:** Crítica.

**CVSS 4.0:** 9,2.

**Causa:** permanência indevida de referências internas associadas a objetos já liberados.

**Impacto principal:** execução remota de código.

Essa vulnerabilidade está relacionada à existência de estados internos obsoletos entre diferentes requisições.

Após o encerramento de uma requisição, determinados objetos temporários são destruídos.

Entretanto, referências internas podem permanecer armazenadas indevidamente, mesmo após a liberação da memória correspondente.

Como o worker pode continuar atendendo outras requisições, essas referências inválidas representam um risco à segurança do processo.

Entre as possíveis consequências estão:

- Use-After-Free.
- Corrupção de estruturas internas.
- Comprometimento do fluxo de execução.
- Execução remota de código.

### 3.3. Comparação entre as vulnerabilidades

| Característica | CVE-2026-109618 | CVE-2026-109619 |
|---|---|---|
| Natureza | OOM Corruption | Stale Global State |
| Problema | Inicialização incompleta | Referências obsoletas |
| Origem | Tratamento de erros | Gerenciamento do tempo de vida |
| Corrupção de memória | Sim | Sim |
| Possibilidade de RCE | Sim | Sim |
| Gravidade | Crítica | Crítica |

A diferença fundamental é que a primeira vulnerabilidade envolve estruturas que não foram completamente inicializadas, enquanto a segunda envolve referências para objetos que já foram destruídos.

É importante destacar que ambas possuem potencial de RCE. A divisão entre vazamento de memória e execução de código descreve aspectos da cadeia demonstrada no laboratório, e não uma limitação dos impactos individuais das CVEs.

## 4. Funcionamento do PHP2Shell

### 4.1. Ambiente de estudo

Para estudar as vulnerabilidades, a TryHackMe apresenta um ambiente controlado composto por um servidor Apache integrado ao PHP.

| Componente | Configuração |
|---|---|
| Servidor web | Apache |
| Interpretador | PHP 8.4.26 |
| Integração | mod_php |
| Isolamento | Docker |
| Aplicação | index.php |
| Porta de acesso local | 8088 |

O código disponibilizado pela aplicação é:

```php
<?php
echo "OK\n";
?>
```

A simplicidade da aplicação permite demonstrar que a superfície vulnerável se encontra no interpretador.

A identificação do ambiente pode ser realizada por meio dos seguintes comandos:

```bash
docker ps

docker exec php2shell-target php -v

curl -i http://127.0.0.1:8088/index.php
```

Esses comandos permitem verificar os contêineres, identificar a versão do interpretador e analisar a resposta HTTP da aplicação.

### 4.2. Processamento interno da requisição

Ao receber uma requisição HTTP, o servidor encaminha seu processamento ao PHP.

Antes de executar o arquivo `index.php`, o interpretador pode realizar operações relacionadas a:

- Interpretação dos dados HTTP.
- Processamento de formulários.
- Gerenciamento de sessões.
- Acompanhamento de uploads.
- Alocação de estruturas internas.

Essas operações representam uma superfície de exposição que existe independentemente das funcionalidades implementadas pelo desenvolvedor.

### 4.3. Corrupção de memória durante o tratamento de erros

Durante o processamento interno, o PHP necessita alocar memória para armazenar informações relacionadas à requisição.

Em condições normais, essas estruturas são inicializadas, utilizadas e posteriormente destruídas.

Entretanto, uma condição de falta de memória pode interromper uma operação antes de sua conclusão.

A utilização de bailout transfere o controle para mecanismos de recuperação, que precisam lidar corretamente com estruturas que podem estar apenas parcialmente inicializadas.

Considere a seguinte representação conceitual:

```text
Estrutura completamente inicializada:

+----------+----------+----------+
| Campo A  | Campo B  | Campo C  |
| Válido   | Válido   | Válido   |
+----------+----------+----------+

Estrutura após interrupção:

+----------+----------+----------+
| Campo A  | Campo B  | Campo C  |
| Válido   | Indef.   | Indef.   |
+----------+----------+----------+
```

Caso a rotina de recuperação trate todos os campos como válidos, poderá ocorrer corrupção de memória.

Esse comportamento representa a causa geral associada à CVE-2026-109618.

### 4.4. Exposição de informações internas

Falhas de segurança da memória podem provocar a exposição de informações que deveriam permanecer restritas ao processo.

No laboratório da TryHackMe, o vazamento de informações internas é relacionado ao gerenciamento de sessões e aos cabeçalhos HTTP de resposta.

Um cabeçalho `Set-Cookie`, que normalmente deveria transportar informações válidas de sessão, pode apresentar dados anormais em decorrência de uma falha de memória.

Esse comportamento compromete a confidencialidade das informações do processo.

Além disso, caso informações sobre o espaço de endereçamento sejam expostas, mecanismos de proteção como o ASLR podem perder parte de sua eficácia.

### 4.5. Persistência de referências inválidas

Ao finalizar uma requisição, o PHP precisa liberar os recursos temporários utilizados.

Entretanto, determinadas estruturas internas podem continuar existindo durante o tempo de vida do worker.

A CVE-2026-109619 está relacionada à permanência de referências inválidas nessas estruturas.

```text
REQUISIÇÃO 1

Estado global -----> Objeto válido


ENCERRAMENTO DA REQUISIÇÃO

Estado global -----> Objeto destruído


REQUISIÇÃO POSTERIOR

Estado global -----> Referência inválida
```

O problema ocorre porque o tempo de vida da referência ultrapassa indevidamente o tempo de vida do objeto referenciado.

A utilização posterior dessa referência caracteriza uma condição de Use-After-Free.

### 4.6. Comprometimento do fluxo de execução

A corrupção de memória pode comprometer estruturas importantes para o funcionamento de um programa.

Entre essas estruturas estão referências para objetos, metadados internos e informações utilizadas durante o processamento de funções.

Quando a integridade desses elementos é comprometida, o interpretador pode apresentar comportamentos diferentes daqueles previstos pelos desenvolvedores.

Em condições exploráveis, esse comprometimento pode resultar em execução remota de código.

No ambiente apresentado pela TryHackMe, o impacto demonstrado envolve a execução de código no contexto do usuário responsável pelo servidor web.

### 4.7. Visão geral da vulnerabilidade

O funcionamento conceitual do PHP2Shell pode ser resumido da seguinte forma:

```text
Processamento HTTP pelo PHP
              |
              v
Falhas no gerenciamento de memória
              |
              +---------------------+
              |                     |
              v                     v
Estruturas incompletas       Referências inválidas
CVE-2026-109618             CVE-2026-109619
              |                     |
              v                     v
Corrupção e exposição       Use-After-Free e
de informações              corrupção de memória
              |                     |
              +----------+----------+
                         |
                         v
Comprometimento da segurança
do interpretador
                         |
                         v
Possibilidade de RCE
```

Essa representação descreve os mecanismos gerais de segurança envolvidos, sem pressupor que todas as configurações do PHP apresentem exatamente o mesmo comportamento.

O aspecto mais relevante é que as vulnerabilidades podem comprometer o interpretador independentemente da existência de falhas explícitas no código da aplicação.

## 5. Correções e formas de mitigação

### 5.1. Atualização do PHP

A principal forma de corrigir as vulnerabilidades é atualizar o interpretador PHP.

Em 21 de outubro de 2026, foram disponibilizadas as seguintes versões com as correções iniciais:

| Linha | Versão com correção inicial |
|---|---|
| PHP 8.2 | 8.2.35 |
| PHP 8.3 | 8.3.36 |
| PHP 8.4 | 8.4.27 |
| PHP 8.5 | 8.5.12 |

Em ambientes de produção, recomenda-se a instalação da versão de segurança mais recente disponibilizada pelo fornecedor.

Também é necessário verificar eventuais backports de segurança, pois distribuições Linux podem incorporar correções sem utilizar exatamente a mesma numeração das versões oficiais.

### 5.2. Alterações no tratamento de memória

Uma das principais alterações introduzidas pelas atualizações está relacionada ao comportamento do `memory_limit`.

Anteriormente, uma falha de alocação poderia interromper imediatamente determinadas operações internas, deixando estruturas inconsistentes.

O novo comportamento introduziu uma distinção entre dois limites:

**Soft limit:** limite flexível que permite, em determinadas condições, adiar o tratamento do erro fatal até um ponto seguro da execução.

**Hard limit:** limite rígido destinado a impedir o consumo excessivo de memória.

A diferença pode ser representada da seguinte forma:

```text
ANTES DA CORREÇÃO

Operação interna
       |
Limite atingido
       |
Interrupção imediata
       |
Possível estado inconsistente


DEPOIS DA CORREÇÃO

Operação interna
       |
Limite flexível atingido
       |
Conclusão segura, quando possível
       |
Tratamento do erro fatal
```

Caso o limite rígido seja ultrapassado, o processo pode ser encerrado, evitando a continuidade de uma execução potencialmente inconsistente.

Essa alteração representa uma parte das correções introduzidas, e não necessariamente a totalidade das modificações responsáveis pela resolução das duas CVEs.

### 5.3. Desativação do Session Upload Progress

Quando a funcionalidade de acompanhamento de uploads não é necessária, pode-se desativá-la no arquivo de configuração do PHP:

```ini
session.upload_progress.enabled = 0
```

Essa medida reduz determinadas superfícies de exposição associadas ao processamento de sessões e uploads.

Entretanto, não elimina todas as causas fundamentais das vulnerabilidades e não deve substituir a atualização.

### 5.4. Utilização de Web Application Firewall (WAF)

Um WAF pode auxiliar na identificação e no bloqueio de requisições HTTP anormais.

Algumas medidas complementares incluem:

- Validação da estrutura das requisições.
- Restrição de tamanhos excessivos.
- Monitoramento de comportamentos incomuns.
- Limitação de requisições suspeitas.

Apesar de contribuir para a redução da exposição, o WAF não corrige diretamente os problemas de memória existentes no interpretador.

### 5.5. Princípio do menor privilégio

O processo responsável pelo servidor web deve possuir somente as permissões necessárias para executar suas funções.

Essa medida contribui para reduzir os impactos caso ocorra um comprometimento.

Os serviços não devem utilizar privilégios administrativos desnecessários, e o acesso a arquivos sensíveis deve ser devidamente restringido.

### 5.6. Monitoramento e detecção

Possíveis indicadores que merecem investigação incluem:

- Erros recorrentes de Out of Memory.
- Segmentation faults.
- Reinicializações inesperadas de workers.
- Cabeçalhos de sessão anormais.
- Processos filhos inesperados associados ao servidor web.
- Requisições multipart com características incomuns.

A presença isolada desses indicadores não comprova a exploração das vulnerabilidades.

É necessário correlacionar eventos, registros HTTP, logs do sistema e informações dos processos.

### 5.7. Validação das correções

Após a atualização, recomenda-se:

1. Confirmar a versão instalada do PHP.
2. Consultar os boletins de segurança do fornecedor.
3. Reiniciar os processos responsáveis pelas aplicações.
4. Confirmar que o servidor web utiliza a versão atualizada.
5. Realizar testes de funcionamento.
6. Monitorar erros e comportamentos inesperados.
7. Realizar testes de regressão em ambientes isolados.

A identificação da versão pode ser realizada por meio do comando:

```bash
php -v
```

Entretanto, deve-se verificar também a versão efetivamente utilizada pelo servidor web, pois o PHP CLI pode apresentar uma configuração diferente.

### 5.8. Resumo das medidas de proteção

| Medida | Finalidade |
|---|---|
| Atualização do PHP | Corrigir as vulnerabilidades |
| Desativação do upload progress | Reduzir a exposição |
| WAF | Filtrar requisições suspeitas |
| Menor privilégio | Reduzir possíveis impactos |
| Monitoramento | Identificar comportamentos anormais |
| Isolamento | Limitar o comprometimento |
| Testes de regressão | Validar o funcionamento após a correção |

## 6. Conclusão

O PHP2Shell representa um exemplo de como vulnerabilidades de gerenciamento de memória podem comprometer a segurança de aplicações web.

A CVE-2026-109618 está relacionada ao tratamento inadequado de erros de memória, enquanto a CVE-2026-109619 envolve a permanência de referências internas inválidas após o encerramento de requisições.

Embora apresentem causas distintas, ambas podem resultar em corrupção de memória e execução remota de código.

O estudo demonstra que a segurança web não depende exclusivamente da implementação da aplicação, mas também dos componentes utilizados em sua infraestrutura.

A atualização do interpretador PHP representa a principal medida corretiva, devendo ser complementada por monitoramento, isolamento de processos e restrição de privilégios.

Além disso, o PHP2Shell evidencia a relação existente entre Web Exploitation e Binary Exploitation, uma vez que conceitos como ponteiros, Heap, Use-After-Free e ASLR são fundamentais para compreender vulnerabilidades presentes em componentes utilizados por aplicações web.

## 7. Referências

- TryHackMe. PHP2Shell. https://tryhackme.com/room/cvephp2shell

- TryHackMe. The PHP Patch Is Out. The Bug Wasn’t Where Anyone Thought. https://tryhackme.com/resources/blog/php2shell-patch

- PHP Group. News Archive — 2026. https://www.php.net/archive/2026.php

- PHP Group. Session Upload Progress. https://www.php.net/manual/en/session.upload-progress.php

- PHP Group. Description of core php.ini directives. https://www.php.net/manual/en/ini.core.php

- PHP Internals Book. Zend Memory Manager. https://www.phpinternalsbook.com/php7/memory_management/zend_memory_manager.html

- Red Hat. RHSB-2026-013 — Request handling memory corruption. https://access.redhat.com/security/vulnerabilities/RHSB-2026-013

- Canadian Centre for Cyber Security. AL26-026 — Critical vulnerabilities impacting PHP. https://www.cyber.gc.ca/en/alerts-advisories/al26-026-critical-vulnerabilities-impacting-php-cve-2026-109618-cve-2026-109619
