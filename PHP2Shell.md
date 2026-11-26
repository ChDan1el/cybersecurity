# Write-up — PHP2Shell

**Plataforma:** TryHackMe  
**Room:** PHP2Shell  
**Categoria:** Web Exploitation / Memory Corruption  
**Vulnerabilidades:** CVE-2026-109618 e CVE-2026-109619  
**Severidade:** Crítica — CVSS 4.0: 9,2

## 1. Introdução

Em outubro de 2026, foram divulgadas duas vulnerabilidades críticas no interpretador PHP, conhecidas coletivamente como PHP2Shell.

As falhas permitem, sob determinadas condições, que um atacante sem autenticação comprometa a memória de um processo PHP e consiga executar código remotamente no servidor.

O aspecto mais importante é que a vulnerabilidade não depende necessariamente de um erro no código da aplicação.

Mesmo uma aplicação que apenas executa:

```php
<?php
echo "OK";
?>
```

pode estar vulnerável caso utilize uma versão afetada do interpretador PHP.

Isso acontece porque o interpretador realiza operações internas, como o processamento de sessões, uploads e alocações de memória, antes mesmo de executar o código da aplicação.

Neste write-up, analisamos os conceitos fundamentais, as causas das duas CVEs, a cadeia demonstrada no laboratório e as medidas necessárias para corrigir as vulnerabilidades.

## 2. Conceitos fundamentais

### 2.1. Workers

Um worker é um processo responsável por atender requisições recebidas pelo servidor web.

Em determinadas configurações, um mesmo worker pode atender várias requisições consecutivamente.

```text
Worker PHP
    |
    +-- Requisição 1
    |
    +-- Requisição 2
    |
    +-- Requisição 3
```

Essa reutilização melhora o desempenho, mas exige que o interpretador limpe corretamente os dados temporários de cada requisição.

Caso uma referência inválida permaneça na memória do worker, ela poderá comprometer requisições posteriores.

### 2.2. Heap e ponteiros

A Heap é uma região da memória utilizada para alocações dinâmicas.

Em C, funções como `malloc()` e `free()` permitem alocar e liberar memória.

```c
int *p = malloc(sizeof(int));

if (p != NULL) {
    *p = 42;

    free(p);
    p = NULL;
}
```

Um ponteiro armazena o endereço de uma região de memória.

O problema aparece quando uma região é liberada, mas alguma referência continua apontando para ela.

Essa referência inválida é chamada de *dangling pointer*.

### 2.3. Use-After-Free (UAF)

Use-After-Free ocorre quando um programa utiliza uma referência para um objeto cuja memória já foi liberada.

```text
Antes:

Ponteiro ------> Objeto A


Depois da liberação:

Ponteiro - - -> Memória liberada


Após a reutilização:

Ponteiro - - -> Objeto B
```

O programa pode tentar acessar o objeto original, embora aquela região já não pertença a ele.

Esse comportamento pode provocar corrupção de memória, vazamento de informações e comprometimento do fluxo de execução.

### 2.4. Out of Memory (OOM)

Out of Memory é uma condição de falha relacionada à disponibilidade de memória.

No PHP, a configuração `memory_limit` estabelece restrições ao consumo de memória gerenciado pelo interpretador.

Por exemplo:

```ini
memory_limit = 128M
```

O PHP pode gerar um erro fatal quando uma alocação ultrapassa o limite permitido.

### 2.5. Bailout

O bailout é um mecanismo interno do Zend Engine utilizado para interromper a execução diante de determinados erros fatais.

Ele utiliza recursos associados às funções `setjmp()` e `longjmp()` da linguagem C.

Diferentemente do retorno convencional de uma função, um bailout pode abandonar várias chamadas de funções e transferir o controle diretamente para uma rotina de recuperação.

Se essa interrupção ocorrer durante uma operação crítica de gerenciamento de memória, estruturas internas podem permanecer inconsistentes.

### 2.6. ASLR

Address Space Layout Randomization é uma proteção que randomiza a localização de determinadas regiões da memória.

Sua finalidade é dificultar a previsão dos endereços utilizados pelo processo.

Quando uma vulnerabilidade expõe endereços internos, a eficácia dessa proteção pode ser reduzida.

### 2.7. RCE

Remote Code Execution significa execução remota de código.

Uma vulnerabilidade RCE pode permitir que código não autorizado seja executado no servidor.

O impacto depende das permissões do processo comprometido, não significando necessariamente acesso administrativo.

## 3. Vulnerabilidades do PHP2Shell

### 3.1. CVE-2026-109618 — OOM Corruption

A CVE-2026-109618 está relacionada ao tratamento inadequado de erros de memória.

Durante uma operação interna, uma falha de alocação pode interromper o processamento quando determinadas estruturas ainda estão parcialmente inicializadas.

Se o mecanismo de recuperação tratar essas estruturas como válidas, poderá ocorrer corrupção de memória.

Na cadeia demonstrada pela TryHackMe, essa vulnerabilidade permite um vazamento de informações internas do processo.

Essas informações podem incluir endereços utilizados pelo interpretador, reduzindo a eficácia da proteção ASLR.

A vulnerabilidade também possui potencial de execução remota de código, conforme o aviso oficial do PHP.

### 3.2. CVE-2026-109619 — Stale Global State

A CVE-2026-109619 está relacionada à permanência de referências internas após a liberação de objetos temporários.

Quando uma requisição termina, a memória de determinados objetos é liberada.

Entretanto, referências internas podem permanecer armazenadas no processo worker.

Se outra requisição utilizar essas referências, poderá ocorrer uma condição de Use-After-Free.

Na demonstração da TryHackMe, essa falha é utilizada na etapa que compromete o fluxo de execução do interpretador.

### 3.3. Comparação

| Característica | CVE-2026-109618 | CVE-2026-109619 |
|---|---|---|
| Causa | Tratamento incorreto de OOM | Referências internas obsoletas |
| Problema | Estruturas parcialmente inicializadas | Uso de referências inválidas |
| Efeito demonstrado na room | Vazamento de memória | Execução de código |
| Impacto potencial | RCE | RCE |
| CVSS | 9,2 | 9,2 |

## 4. Análise do laboratório

### 4.1. Ambiente utilizado

A room apresenta um ambiente controlado com as seguintes características:

| Componente | Configuração |
|---|---|
| Servidor | Apache |
| Interpretador | PHP 8.4.26 |
| Integração | mod_php |
| Isolamento | Docker |
| Aplicação | index.php |
| Endereço local | 127.0.0.1:8088 |

A versão PHP 8.4.26 é anterior à correção disponibilizada na versão 8.4.27.

O laboratório utiliza uma configuração com um worker para facilitar a observação da reutilização do processo entre requisições.

### 4.2. Reconhecimento

A primeira etapa consiste em identificar os componentes do ambiente.

O comando abaixo permite listar os contêineres em execução:

```bash
docker ps
```

Para verificar a versão do interpretador dentro do contêiner:

```bash
docker exec php2shell-target php -v
```

Segundo a documentação da room, o ambiente utiliza PHP 8.4.26.

Em seguida, podemos analisar a resposta HTTP da aplicação:

```bash
curl -i http://127.0.0.1:8088/index.php
```

O corpo esperado da resposta é:

```text
OK
```

Isso demonstra que a aplicação possui uma implementação mínima, sem funcionalidades de autenticação ou upload implementadas pelo desenvolvedor.

A vulnerabilidade está relacionada ao processamento realizado pelo próprio interpretador.

## 5. Funcionamento da cadeia de exploração

### 5.1. Processamento de uploads

O PHP possui uma funcionalidade denominada `session.upload_progress`, responsável por acompanhar o progresso de arquivos enviados ao servidor.

Esse recurso utiliza informações transmitidas por requisições HTTP do tipo `multipart/form-data`.

Um campo importante é:

```text
PHP_SESSION_UPLOAD_PROGRESS
```

Esse é o nome padrão utilizado pelo recurso de acompanhamento de uploads.

O detalhe mais importante é que seu processamento pode ocorrer antes da execução do código da aplicação.

Portanto, a funcionalidade pode ser alcançada durante o processamento interno da requisição, sem depender de um formulário de upload implementado no arquivo PHP.

### 5.2. Falha no gerenciamento de memória

Durante o processamento, o interpretador precisa criar e destruir estruturas temporárias.

Uma interrupção provocada por erro de memória pode impedir que determinadas operações sejam concluídas corretamente.

Se o mecanismo de recuperação não restaurar o estado interno, referências inválidas podem permanecer no processo.

Em servidores que reutilizam workers, essas referências podem afetar requisições posteriores.

Esse comportamento cria as condições necessárias para os problemas de corrupção e exposição de memória estudados no PHP2Shell.

### 5.3. Vazamento de memória

A primeira etapa demonstrada pela room envolve a exposição de informações internas.

A documentação apresenta um cenário em que dados de memória são indevidamente retornados no cabeçalho HTTP:

```http
Set-Cookie: PHPSESSID=...
```

Normalmente, esse cabeçalho deveria transportar apenas informações válidas do identificador da sessão.

Entretanto, a falha pode causar a exposição de dados que pertencem à memória do processo.

Esses dados podem incluir informações sobre endereços de memória.

### 5.4. Redução da eficácia do ASLR

O ASLR dificulta a exploração de vulnerabilidades ao tornar menos previsível a localização de regiões de memória.

No laboratório, a etapa de vazamento permite identificar informações sobre a localização da Heap e da biblioteca do interpretador PHP.

Com isso, a randomização deixa de oferecer a mesma proteção contra ataques que dependem desses endereços.

É importante destacar que o ASLR não é desativado; sua eficácia é reduzida pelo vazamento de informações.

### 5.5. Corrupção do estado interno

A segunda etapa da cadeia envolve o uso de referências inválidas presentes no processo.

O interpretador pode encontrar estruturas cujo conteúdo já não corresponde ao objeto original.

Na demonstração documentada pela room, a corrupção afeta uma estrutura interna relacionada ao gerenciamento de valores e aos procedimentos de limpeza do PHP.

O problema ocorre quando informações internas comprometidas passam a influenciar operações que deveriam ser executadas exclusivamente pelo interpretador.

### 5.6. Execução remota de código

O comprometimento das estruturas internas pode alterar o comportamento esperado do processo.

Em um cenário explorável, operações internas passam a executar ações diferentes daquelas previstas pelos desenvolvedores.

A room demonstra que essa condição pode resultar em execução remota de código no contexto do usuário do servidor web.

A identidade do processo apresentada na demonstração é:

```text
uid=33(www-data)
gid=33(www-data)
groups=33(www-data)
```

Esse resultado, documentado pela TryHackMe, demonstra execução no contexto do usuário `www-data`, não como `root`.

O sucesso depende das condições específicas de memória, arquitetura e configuração do servidor vulnerável.

### 5.7. Resumo do funcionamento

```text
Requisição HTTP
       |
       v
Processamento interno do PHP
       |
       v
Gerenciamento de sessões e uploads
       |
       v
Falha no tratamento de memória
       |
       v
Estado interno inconsistente
       |
       +----------------------+
       |                      |
       v                      v
Vazamento de memória     Referências inválidas
       |                      |
       v                      |
Redução da eficácia           |
do ASLR                       |
       |                      |
       +-----------+----------+
                   |
                   v
Comprometimento de estruturas
internas do interpretador
                   |
                   v
Possível execução remota
de código (RCE)
```

Esse diagrama representa conceitualmente a cadeia descrita na room, sem reproduzir os detalhes operacionais de um exploit.

## 6. Impactos na segurança

As duas vulnerabilidades podem afetar os três pilares fundamentais da segurança da informação.

**Confidencialidade:** informações internas da memória podem ser expostas indevidamente.

**Integridade:** a execução não autorizada de código pode permitir alterações em arquivos e recursos acessíveis ao processo.

**Disponibilidade:** falhas de memória podem provocar encerramentos inesperados e instabilidade do servidor.

A gravidade depende das permissões do processo, da configuração utilizada e das condições efetivamente exploráveis.

## 7. Correção e mitigação

### 7.1. Atualização do interpretador

A principal medida de correção é atualizar o PHP.

As primeiras versões corrigidas foram:

| Linha | Correção inicial |
|---|---|
| PHP 8.2 | 8.2.35 |
| PHP 8.3 | 8.3.36 |
| PHP 8.4 | 8.4.27 |
| PHP 8.5 | 8.5.12 |

Em ambientes de produção, deve-se utilizar a versão de segurança mais recente disponibilizada pelo fornecedor.

Após a atualização, todos os workers antigos precisam ser reiniciados para que não continuem utilizando código vulnerável.

### 7.2. Alteração do gerenciamento de memória

As atualizações introduziram mudanças no tratamento dos limites de memória.

O `memory_limit` passou a funcionar, na maioria dos casos, como um limite flexível.

Isso permite que determinadas alocações sejam concluídas antes do tratamento do erro fatal.

Também foi introduzido um limite rígido, controlado pela diretiva:

```ini
memory_hard_limit_percent
```

Essa mudança contribui para evitar interrupções em momentos que poderiam deixar estruturas internas inconsistentes.

### 7.3. Desativação do acompanhamento de uploads

Quando o recurso não é necessário, pode-se desabilitar o acompanhamento de uploads por sessão:

```ini
session.upload_progress.enabled = 0
```

Essa configuração reduz determinadas rotas de exposição, mas não substitui a atualização do interpretador.

### 7.4. Restrições de requisições

Também é recomendável estabelecer limites adequados para requisições HTTP.

Entre as medidas possíveis estão:

- Limitar o tamanho de requisições.
- Restringir uploads desnecessários.
- Aplicar limites de recursos no servidor.
- Monitorar requisições multipart anormais.
- Utilizar proteções na camada anterior ao PHP.

Essas medidas devem ser compatíveis com as funcionalidades legítimas da aplicação.

### 7.5. Menor privilégio

O servidor web deve operar com o menor conjunto possível de permissões.

Essa medida não elimina a vulnerabilidade, mas reduz os impactos de um eventual comprometimento.

### 7.6. Monitoramento

Indicadores que merecem investigação incluem:

- Falhas recorrentes de memória.
- Segmentation faults.
- Reinicializações inesperadas de workers.
- Cabeçalhos HTTP anormais.
- Processos inesperados associados ao servidor web.

Nenhum desses indicadores comprova isoladamente uma exploração.

## 8. Conclusão

O PHP2Shell demonstra que uma aplicação web pode estar vulnerável mesmo quando seu código não apresenta falhas aparentes.

As vulnerabilidades CVE-2026-109618 e CVE-2026-109619 estão relacionadas ao gerenciamento incorreto de memória no interpretador PHP.

A primeira está associada ao tratamento inadequado de condições Out of Memory, enquanto a segunda envolve a permanência de referências internas inválidas entre requisições.

Na cadeia apresentada pela TryHackMe, o vazamento de memória contribui para reduzir a eficácia do ASLR, enquanto a corrupção do estado interno pode resultar em execução remota de código.

O estudo evidencia a importância de compreender conceitos como Heap, ponteiros, Use-After-Free, bailout e gerenciamento do tempo de vida dos objetos.

A principal forma de correção é a atualização do interpretador PHP, complementada por restrições de recursos, monitoramento e aplicação do princípio do menor privilégio.

Assim, o PHP2Shell representa um exemplo importante da relação entre Web Exploitation e Binary Exploitation, demonstrando como vulnerabilidades de memória podem comprometer aplicações web.

## 9. Referências

1. PHP GROUP. *Security advisory: Critical remote code execution vulnerabilities, update now*. 21 out. 2026. https://www.php.net/archive/2026.php

2. TRYHACKME. *PHP2Shell*. https://tryhackme.com/room/cvephp2shell

3. PHP GROUP. *Session Upload Progress*. https://www.php.net/manual/en/session.upload-progress.php

4. PHP GROUP. *Description of core php.ini directives*. https://www.php.net/manual/en/ini.core.php

5. PHP INTERNALS BOOK. *Zend Memory Manager*. https://www.phpinternalsbook.com/php7/memory_management/zend_memory_manager.html

6. RED HAT. *RHSB-2026-013 — Request handling memory corruption*. https://access.redhat.com/security/vulnerabilities/RHSB-2026-013
