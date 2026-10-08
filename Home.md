<html><body>
<!--StartFragment--><html><head></head><body><h1><span>Oracle Deep Data Security — Laboratório Prático (LAB 01 a LAB 04)</span></h1><h2><span>1. Objetivo</span></h2><p><span>Implementar e validar o Oracle Deep Data Security (Deep Sec), utilizando autenticação direta de End Users, Data Roles, Data Grants e End User Context customizado.</span></p><p><span>O laboratório demonstra:</span></p><ul><li><p><span>Controle de acesso por linha (Row-Level Security).</span></p></li><li><p><span>Autorização por Data Roles.</span></p></li><li><p><span>Isolamento de dados entre End Users.</span></p></li><li><p><span>Combinação de múltiplos Data Grants.</span></p></li><li><p><span>Segurança hierárquica baseada no relacionamento entre funcionários.</span></p></li><li><p><span>Utilização de atributos customizados do End User Context.</span></p></li><li><p><span>Inicialização dinâmica do contexto por um handler PL/SQL.</span></p></li></ul><h2><span>2. Ambiente utilizado</span></h2>
Componente | Versão / Configuração
-- | --
Oracle Database | Oracle AI Database 26ai EE Extreme Perf
Release Update | 23.26.3.0.0
SQLcl | 26.2
SQL*Plus | 23.26.3.0.0
PDB | PDB1
Serviço | DBNEW1_PDB1
Schema | DEEPSEC_LAB
Autenticação | Direct Logon — Local End Users

<h2><span>12. Referências</span></h2><ul><li><p><a href="https://docs.oracle.com/en/database/oracle/oracle-database/26/ddscg/"><span>Oracle Deep Data Security — Documentation</span></a></p></li><li><p><a href="https://docs.oracle.com/en/database/oracle/oracle-database/26/ddscg/configure-oracle-deep-data-security-direct-logon-local-end-users.html"><span>Oracle Deep Data Security — Direct Logon with Local End Users</span></a></p></li><li><p><a href="https://docs.oracle.com/en/error-help/db/"><span>Oracle Database Error Help</span></a></p></li></ul><div><hr></div><p><strong><span>Ambiente validado:</span></strong><span> Oracle AI Database 26ai — Release Update 23.26.3.0.0.</span></p><p><strong><span>Escopo documentado:</span></strong><span> LAB 01 a LAB 04.</span></p><p><strong><span>Próximo laboratório:</span></strong><span> Column-Level Security e Cell-Level Security.</span></p></body></html><!--EndFragment-->
</body>
</html># Oracle Deep Data Security — Laboratório Prático (LAB 01 a LAB 04)

## 1. Objetivo

Implementar e validar o Oracle Deep Data Security (Deep Sec), utilizando autenticação direta de End Users, Data Roles, Data Grants e End User Context customizado.

O laboratório demonstra:

- Controle de acesso por linha (Row-Level Security).
- Autorização por Data Roles.
- Isolamento de dados entre End Users.
- Combinação de múltiplos Data Grants.
- Segurança hierárquica baseada no relacionamento entre funcionários.
- Utilização de atributos customizados do End User Context.
- Inicialização dinâmica do contexto por um handler PL/SQL.

## 2. Ambiente utilizado

| Componente | Versão / Configuração |
|---|---|
| Oracle Database | Oracle AI Database 26ai EE Extreme Perf |
| Release Update | 23.26.3.0.0 |
| SQLcl | 26.2 |
| SQL*Plus | 23.26.3.0.0 |
| PDB | PDB1 |
| Serviço | DBNEW1_PDB1 |
| Schema | DEEPSEC_LAB |
| Autenticação | Direct Logon — Local End Users |

### Arquitetura

O ambiente possui dois tipos de identidade:

**Usuário convencional:** `DEEPSEC_LAB`, proprietário das tabelas e dos objetos de segurança do laboratório.

**End Users:** `ALICE`, `BOB` e `CAROL`, autenticados diretamente no banco, utilizando Data Roles e Data Grants para acesso aos dados.

O laboratório utiliza duas Data Roles:

- `EMPLOYEE_ROLE`: acesso aos próprios dados.
- `MANAGER_ROLE`: acesso aos subordinados diretos.

## 3. LAB 01 — Preparação do ambiente

### 3.1. Criar o schema

Executar como administrador na PDB1.

```sql
CREATE USER deepsec_lab
IDENTIFIED BY "<SENHA_FORTE_DO_SCHEMA>";

GRANT CREATE SESSION TO deepsec_lab;
GRANT CREATE TABLE TO deepsec_lab;
GRANT CREATE VIEW TO deepsec_lab;

ALTER USER deepsec_lab
QUOTA 100M ON USERS;
```

Ajustar a quota caso o ambiente utilize outro tablespace.

**Importante:** não publicar senhas reais no GitHub Wiki.

### 3.2. Criar as tabelas

Conectar como `DEEPSEC_LAB`.

**DEPARTMENTS**

```sql
CREATE TABLE departments (
    department_id   NUMBER PRIMARY KEY,
    department_name VARCHAR2(100) NOT NULL
);
```

**EMPLOYEES**

```sql
CREATE TABLE employees (
    employee_id   NUMBER PRIMARY KEY,
    first_name    VARCHAR2(100),
    last_name     VARCHAR2(100),
    email         VARCHAR2(100) UNIQUE NOT NULL,
    department_id NUMBER,
    manager_id    NUMBER,
    cpf           VARCHAR2(14),
    phone         VARCHAR2(20),
    hire_date     DATE,

    CONSTRAINT fk_emp_dept
        FOREIGN KEY (department_id)
        REFERENCES departments(department_id),

    CONSTRAINT fk_emp_manager
        FOREIGN KEY (manager_id)
        REFERENCES employees(employee_id)
);
```

**SALARIES**

```sql
CREATE TABLE salaries (
    employee_id NUMBER PRIMARY KEY,
    salary      NUMBER(12,2),
    bonus       NUMBER(12,2),

    CONSTRAINT fk_sal_employee
        FOREIGN KEY (employee_id)
        REFERENCES employees(employee_id)
);
```

**CUSTOMERS**

```sql
CREATE TABLE customers (
    customer_id       NUMBER PRIMARY KEY,
    customer_name     VARCHAR2(100),
    customer_email    VARCHAR2(100),
    credit_limit      NUMBER(12,2),
    owner_employee_id NUMBER,

    CONSTRAINT fk_cust_owner
        FOREIGN KEY (owner_employee_id)
        REFERENCES employees(employee_id)
);
```

### 3.3. Popular as tabelas

```sql
INSERT INTO departments VALUES (10, 'IT');
INSERT INTO departments VALUES (20, 'HR');
INSERT INTO departments VALUES (30, 'SALES');

INSERT INTO employees VALUES
(1, 'Alice', 'Silva', 'ALICE',
 10, NULL, '000.000.001-00', '1111-1111',
 DATE '2020-01-10');

INSERT INTO employees VALUES
(2, 'Bob', 'Santos', 'BOB',
 10, 1, '000.000.002-00', '2222-2222',
 DATE '2021-02-15');

INSERT INTO employees VALUES
(3, 'Carol', 'Costa', 'CAROL',
 10, 1, '000.000.003-00', '3333-3333',
 DATE '2022-03-20');

INSERT INTO employees VALUES
(4, 'David', 'Oliveira', 'DAVID',
 20, NULL, '000.000.004-00', '4444-4444',
 DATE '2019-04-12');

INSERT INTO employees VALUES
(5, 'Erin', 'Souza', 'ERIN',
 30, NULL, '000.000.005-00', '5555-5555',
 DATE '2023-05-05');

INSERT INTO employees VALUES
(6, 'Frank', 'Lima', 'FRANK',
 30, 5, '000.000.006-00', '6666-6666',
 DATE '2024-06-18');

INSERT INTO salaries VALUES (1, 15000, 3000);
INSERT INTO salaries VALUES (2, 7000, 1000);
INSERT INTO salaries VALUES (3, 8000, 1500);
INSERT INTO salaries VALUES (4, 12000, 2000);
INSERT INTO salaries VALUES (5, 14000, 2500);
INSERT INTO salaries VALUES (6, 6000, 800);

INSERT INTO customers VALUES
(101, 'Empresa Alpha', 'alpha@example.com',
 100000, 5);

INSERT INTO customers VALUES
(102, 'Empresa Beta', 'beta@example.com',
 50000, 6);

INSERT INTO customers VALUES
(103, 'Empresa Gamma', 'gamma@example.com',
 75000, 5);

INSERT INTO customers VALUES
(104, 'Empresa Delta', 'delta@example.com',
 30000, 6);

COMMIT;
```

Os CPFs são identificadores fictícios, utilizados exclusivamente para testes.

### 3.4. Validar

```sql
SELECT e.employee_id,
       e.first_name,
       e.email,
       e.manager_id,
       d.department_name,
       s.salary
FROM employees e
JOIN departments d
    ON e.department_id = d.department_id
JOIN salaries s
    ON e.employee_id = s.employee_id
ORDER BY e.employee_id;
```

**Resultado:** seis funcionários, três departamentos, seis salários e quatro clientes.

---

## 4. LAB 02 — End Users, Data Roles e primeiro Data Grant

### 4.1. Criar os End Users

Executar como `SYS` na `PDB1`.

```sql
CREATE END USER "ALICE"
IDENTIFIED BY "<SENHA_ALICE>";

CREATE END USER "BOB"
IDENTIFIED BY "<SENHA_BOB>";

CREATE END USER "CAROL"
IDENTIFIED BY "<SENHA_CAROL>";
```

Os End Users são identidades gerenciadas pelo Deep Data Security, diferentes dos usuários convencionais criados por `CREATE USER`.

### 4.2. Criar a Data Role

```sql
CREATE DATA ROLE employee_role;
```

### 4.3. Criar a role tradicional de conexão

```sql
CREATE ROLE deepsec_connect_role;

GRANT CREATE SESSION
TO deepsec_connect_role;

GRANT deepsec_connect_role
TO employee_role;
```

A role convencional fornece o privilégio necessário para conectar ao banco.

### 4.4. Associar os End Users à Data Role

```sql
GRANT DATA ROLE employee_role TO "ALICE";

GRANT DATA ROLE employee_role TO "BOB";

GRANT DATA ROLE employee_role TO "CAROL";
```

### 4.5. Conceder privilégios para administrar Data Grants

Executar como `SYS` na `PDB1`.

```sql
GRANT CREATE DATA GRANT
TO deepsec_lab;
```

Durante o laboratório, esse privilégio isoladamente não foi suficiente. A criação do Data Grant retornou:

```text
ORA-01031: insufficient privileges
```

A correção validada foi:

```sql
GRANT ADMINISTER ANY DATA GRANT
ON SCHEMA deepsec_lab
TO deepsec_lab;
```

Esse privilégio autoriza a administração dos Data Grants sobre os objetos do schema especificado.

Após essa concessão, o comando `CREATE DATA GRANT` foi executado com sucesso.

### 4.6. Criar o primeiro Data Grant

Conectar como `DEEPSEC_LAB`.

```sql
CREATE DATA GRANT deepsec_lab.employees_own_record
    AS SELECT
    ON deepsec_lab.employees
    WHERE email = ORA_END_USER_CONTEXT.username
    TO employee_role;
```

**Funcionamento:**

O Data Grant permite consultar somente os registros cujo campo `EMAIL` corresponde ao End User autenticado.

Exemplo: quando BOB se conecta, somente a linha cujo `EMAIL = 'BOB'` é autorizada por esse Data Grant.

Não foi necessário executar um `GRANT SELECT ON employees` tradicional para os End Users.

### 4.7. Validar a identidade autenticada

Conectar como Alice, utilizando o serviço da PDB.

```bash
sql alice/'<SENHA_ALICE>'@DBNEW1_PDB1
```

Consultar a identidade:

```sql
SELECT JSON_VALUE(
    ORA_END_USER_CONTEXT,
    '$.USERNAME'
    RETURNING VARCHAR2(128)
) AS end_user
FROM dual;
```

Resultado:

```text
END_USER
--------
ALICE
```

Consultar a Data Role:

```sql
SELECT role_name
FROM v$end_user_data_role;
```

Resultado:

```text
EMPLOYEE_ROLE
```

Consultar a tabela:

```sql
SELECT employee_id,
       first_name,
       email
FROM deepsec_lab.employees;
```

Resultado:

```text
EMPLOYEE_ID  FIRST_NAME  EMAIL
-----------  ----------  -----
1            Alice       ALICE
```

### Observação sobre SQLcl

A consulta direta:

```sql
SELECT ORA_END_USER_CONTEXT.username
FROM dual;
```

retornou:

```text
ORA-17001:
Unknown or unimplemented accessor type: 119
```

A utilização de `JSON_VALUE`, com `RETURNING VARCHAR2`, permitiu consultar a identidade corretamente.

A causa exata do erro do cliente não foi investigada até sua origem.

---

## 5. LAB 03 — Testes de Row-Level Security

Todos os testes foram realizados com o End User `BOB`.

### Teste A — Consulta sem filtro

```sql
SELECT employee_id,
       first_name,
       email
FROM deepsec_lab.employees
ORDER BY employee_id;
```

Resultado: somente Bob.

### Teste B — Tentativa de consultar Alice

```sql
SELECT *
FROM deepsec_lab.employees
WHERE employee_id = 1;
```

Resultado:

```text
no rows selected
```

### Teste C — Consulta agregada

```sql
SELECT COUNT(*)
FROM deepsec_lab.employees;
```

Resultado:

```text
1
```

### Teste D — Tentativa de ampliar o filtro

```sql
SELECT employee_id,
       first_name
FROM deepsec_lab.employees
WHERE employee_id IN (1, 2, 3);
```

Resultado: somente Bob.

### Conclusão do LAB 03

**Quatro testes executados e aprovados.**

O Deep Data Security aplicou a autorização do Data Grant, mesmo quando as consultas não possuíam filtro de segurança explícito ou tentavam acessar registros de outros funcionários.

---

## 6. LAB 04 — Segurança hierárquica dinâmica

### Objetivo

Permitir que um gerente consulte seus próprios dados e os funcionários diretamente subordinados a ele.

Requisitos:

- Não criar tabelas auxiliares.
- Não fixar nomes de usuários nos Data Grants.
- Não fixar IDs de gerentes nos Data Grants.
- Utilizar os relacionamentos existentes na tabela `EMPLOYEES`.
- Utilizar End User Context customizado.

### 6.1. Criar a Data Role de gerente

Executar como `SYS` na `PDB1`.

```sql
CREATE DATA ROLE manager_role;
```

Atribuir a Alice:

```sql
GRANT DATA ROLE manager_role TO "ALICE";
```

Com isso, Alice possui duas Data Roles:

```text
EMPLOYEE_ROLE
MANAGER_ROLE
```

### 6.2. Conceder privilégios para o contexto customizado

Executar como `SYS`.

```sql
GRANT CREATE END USER CONTEXT
TO deepsec_lab;
```

Para permitir que o handler atualize o contexto:

```sql
GRANT UPDATE ANY END USER CONTEXT
TO deepsec_lab;
```

**Atenção:** `UPDATE ANY END USER CONTEXT` é um privilégio abrangente. Neste laboratório, ele foi concedido a um schema isolado. Em produção, sua necessidade e alternativas de menor privilégio devem ser avaliadas.

### 6.3. Conceder CREATE PROCEDURE

Durante a criação do pacote PL/SQL, encontramos:

```text
ORA-01031: insufficient privileges
```

Foi necessário executar como `SYS`:

```sql
GRANT CREATE PROCEDURE
TO deepsec_lab;
```

### 6.4. Criar o pacote HR_SECURITY

Conectar como `DEEPSEC_LAB`.

**Especificação do pacote:**

```sql
CREATE OR REPLACE PACKAGE hr_security
AUTHID DEFINER AS
    PROCEDURE init_user_context;
END hr_security;
/
```

**Corpo do pacote:**

```sql
CREATE OR REPLACE PACKAGE BODY hr_security AS

    PROCEDURE init_user_context IS
        l_employee_id employees.employee_id%TYPE;
        l_username    VARCHAR2(128);
        l_sql         VARCHAR2(1000);
    BEGIN
        SELECT JSON_VALUE(
                   ORA_END_USER_CONTEXT,
                   '$.USERNAME'
                   RETURNING VARCHAR2(128)
               )
        INTO l_username
        FROM dual;

        SELECT employee_id
        INTO l_employee_id
        FROM employees
        WHERE email = l_username;

        l_sql :=
            'UPDATE SYS.END_USER_CONTEXT t ' ||
            'SET t.CONTEXT.employee_id = ' ||
            TO_CHAR(l_employee_id, 'TM9') ||
            ' WHERE owner = ''DEEPSEC_LAB'' ' ||
            'AND name = ''HR_CONTEXT''';

        EXECUTE IMMEDIATE l_sql;

    EXCEPTION
        WHEN NO_DATA_FOUND THEN
            RAISE_APPLICATION_ERROR(
                -20001,
                'End User nao encontrado em EMPLOYEES'
            );
    END init_user_context;

END hr_security;
/
```

O pacote realiza quatro operações:

1. Identifica o End User autenticado.
2. Consulta a tabela `EMPLOYEES`.
3. Recupera o `EMPLOYEE_ID` correspondente.
4. Atualiza o atributo `employee_id` do contexto customizado.

**Validação:**

```sql
SHOW ERRORS PACKAGE hr_security;
SHOW ERRORS PACKAGE BODY hr_security;
```

Resultado obtido:

```text
No errors.
No errors.
```

### 6.5. Criar o End User Context customizado

Conectado como `DEEPSEC_LAB`:

```sql
CREATE END USER CONTEXT deepsec_lab.hr_context
USING JSON SCHEMA '{
  "type": "object",
  "properties": {
    "employee_id": {
      "type": "integer",
      "o:onFirstRead": "deepsec_lab.hr_security.init_user_context"
    }
  }
}';
```

O atributo `employee_id` é preenchido dinamicamente quando acessado pela primeira vez.

**Erro encontrado durante a implementação:**

Na primeira tentativa, utilizamos somente:

```json
{
  "type": "integer"
}
```

O Oracle retornou:

```text
ORA-52653: Invalid format for property "employee_id"
```

A definição foi corrigida adicionando `o:onFirstRead`, que identifica o handler de inicialização.

### 6.6. Conceder EXECUTE ao papel convencional

Tentamos inicialmente:

```sql
GRANT EXECUTE ON hr_security
TO employee_role;
```

Resultado:

```text
ORA-01917:
user or role 'EMPLOYEE_ROLE' does not exist
```

Isso ocorreu porque `EMPLOYEE_ROLE` é uma Data Role, não uma role convencional que possa receber diretamente esse `GRANT EXECUTE`.

A correção utilizada foi:

```sql
GRANT EXECUTE ON hr_security
TO deepsec_connect_role;
```

Resultado obtido:

```text
Grant succeeded.
```

### 6.7. Autorizar acesso ao contexto

Executado administrativamente na `PDB1`:

```sql
CREATE DATA GRANT deepsec_hr_context_read
    AS SELECT
    ON SYS.END_USER_CONTEXT
    WHERE owner = 'DEEPSEC_LAB'
      AND name = 'HR_CONTEXT'
    TO employee_role;
```

Esse Data Grant restringe a autorização de leitura ao contexto customizado do laboratório.

### 6.8. Validar o End User Context

Conectar como `ALICE` em uma nova sessão.

Consultar o contexto customizado:

```sql
SELECT JSON_SERIALIZE(
    ORA_END_USER_CONTEXT.deepsec_lab.hr_context
    RETURNING VARCHAR2(4000) PRETTY
) AS hr_context
FROM dual;
```

**Resultado obtido:**

```json
{
  "employee_id": 1
}
```

Também validamos o atributo diretamente:

```sql
SELECT JSON_VALUE(
    JSON_OBJECT(
        'employee_id' VALUE
        ORA_END_USER_CONTEXT.deepsec_lab.hr_context.employee_id
    ),
    '$.employee_id'
    RETURNING NUMBER
    ERROR ON ERROR
) AS employee_id
FROM dual;
```

Resultado:

```text
EMPLOYEE_ID
-----------
1
```

Isso comprovou que o atributo foi carregado corretamente na sessão de Alice.

**Observação:** tentativas anteriores de consultar o atributo apenas pelo caminho JSON do contexto global retornaram `NULL` ou `ORA-40462`. A leitura explícita do contexto customizado funcionou e permitiu validar a inicialização.

### 6.9. Criar o Data Grant hierárquico

Conectar como `DEEPSEC_LAB`.

```sql
CREATE DATA GRANT deepsec_lab.manager_direct_reports
    AS SELECT
    ON deepsec_lab.employees
    WHERE manager_id =
          ORA_END_USER_CONTEXT.deepsec_lab.hr_context.employee_id
    TO manager_role;
```

Essa política não contém referências fixas a Alice, Bob, Carol ou qualquer identificador numérico.

A condição compara:

- `MANAGER_ID`: identificador do gerente da linha consultada.
- `HR_CONTEXT.EMPLOYEE_ID`: identificador do funcionário autenticado.

O predicado autoriza apenas os subordinados diretos correspondentes ao gerente.

### 6.10. Teste com Alice

Conectar como Alice e consultar as Data Roles.

```sql
SELECT role_name
FROM v$end_user_data_role;
```

**Resultado obtido:**

```text
MANAGER_ROLE
EMPLOYEE_ROLE
```

Consultar os funcionários:

```sql
SELECT employee_id,
       first_name,
       manager_id
FROM deepsec_lab.employees
ORDER BY employee_id;
```

**Resultado obtido:**

| EMPLOYEE_ID | FIRST_NAME | MANAGER_ID |
|---|---|---|
| 1 | Alice | NULL |
| 2 | Bob | 1 |
| 3 | Carol | 1 |

A autorização resulta da combinação dos dois Data Grants:

- `EMPLOYEES_OWN_RECORD`: acesso ao próprio registro.
- `MANAGER_DIRECT_REPORTS`: acesso aos subordinados diretos.

### 6.11. Teste com Bob

Conectar como Bob:

```bash
sql bob/'<SENHA_BOB>'@DBNEW1_PDB1
```

Executar a mesma consulta:

```sql
SELECT employee_id,
       first_name,
       manager_id
FROM deepsec_lab.employees
ORDER BY employee_id;
```

**Resultado obtido:**

| EMPLOYEE_ID | FIRST_NAME | MANAGER_ID |
|---|---|---|
| 2 | Bob | 1 |

Bob continua visualizando somente seu próprio registro, porque não possui `MANAGER_ROLE`.

### Conclusão do LAB 04

**Todos os testes realizados foram aprovados.**

O laboratório demonstrou uma política de segurança hierárquica e dinâmica, sem criar tabelas auxiliares e sem fixar usuários no Data Grant.

O resultado foi validado com Alice e Bob. A generalização para outros gerentes, como Erin, ainda poderá ser testada em exercícios futuros.

---

## 7. Consultas administrativas úteis

### 7.1. Verificar Data Roles

Executar com uma conta administrativa:

```sql
SELECT *
FROM dba_data_roles;
```

### 7.2. Verificar os Data Grants

```sql
SELECT owner,
       grant_name,
       privilege,
       object_owner,
       object_name,
       predicate,
       grantee
FROM dba_data_grants
ORDER BY owner, grant_name;
```

### 7.3. Verificar privilégios de sistema

Executar como `DEEPSEC_LAB`:

```sql
SELECT privilege
FROM session_privs
WHERE privilege LIKE '%DATA GRANT%';
```

### 7.4. Verificar as Data Roles de um End User

Executar na sessão do End User:

```sql
SELECT role_name
FROM v$end_user_data_role;
```

### 7.5. Verificar a identidade autenticada

```sql
SELECT JSON_VALUE(
    ORA_END_USER_CONTEXT,
    '$.USERNAME'
    RETURNING VARCHAR2(128)
) AS end_user
FROM dual;
```

### 7.6. Verificar o contexto customizado

```sql
SELECT JSON_SERIALIZE(
    ORA_END_USER_CONTEXT.deepsec_lab.hr_context
    RETURNING VARCHAR2(4000) PRETTY
) AS hr_context
FROM dual;
```

---

## 8. Principais erros encontrados

| Erro | Causa identificada ou diagnóstico | Correção / solução |
|---|---|---|
| ORA-01031 | Privilégio insuficiente para criar Data Grant sobre EMPLOYEES | `ADMINISTER ANY DATA GRANT ON SCHEMA` |
| ORA-00942 | Consulta a DBA_DATA_ROLES sem autorização adequada | Consultar administrativamente como SYS |
| ORA-17001 | Cliente SQLcl não interpretou diretamente o valor JSON retornado | Utilizar conversão explícita |
| ORA-52653 | Atributo do contexto sem inicialização válida | Configurar `o:onFirstRead` |
| ORA-01031 | Falta de CREATE PROCEDURE | Conceder `CREATE PROCEDURE` |
| ORA-01917 | Tentativa de conceder EXECUTE diretamente a uma Data Role | Utilizar role convencional |
| ORA-40462 | Caminho JSON consultado não encontrou valor | Acessar e validar explicitamente o contexto customizado |

---

## 9. Lições aprendidas

**1. Data Roles são diferentes de roles convencionais.**

As Data Roles representam autorizações para End Users. As roles tradicionais continuam necessárias para determinados privilégios de sistema e de objetos.

**2. Data Grants podem autorizar o SELECT sem GRANT SELECT tradicional.**

No laboratório, os End Users receberam autorização pela combinação de Data Roles e Data Grants.

**3. Múltiplos Data Grants podem ampliar o conjunto autorizado de linhas.**

Alice visualizou seu registro e seus subordinados por meio de duas autorizações independentes.

**4. End User Context permite políticas dinâmicas.**

O atributo customizado `EMPLOYEE_ID` permitiu construir uma política hierárquica sem escrever nomes específicos dentro do Data Grant.

**5. O handler PL/SQL é uma parte crítica da segurança.**

Ele deve recuperar o identificador do funcionário com base em uma identidade confiável e não permitir que o End User determine livremente seu próprio identificador.

**6. A análise dos privilégios ficou mais abrangente.**

O DBA precisa investigar não apenas privilégios tradicionais, mas também Data Roles, Data Grants, End User Context e políticas aplicadas aos objetos.

---

## 10. Considerações de segurança

Este laboratório foi executado em um ambiente isolado, com dados fictícios.

Antes de reproduzir a arquitetura em produção, devem ser avaliados:

- Privilégios administrativos concedidos ao schema.
- Restrições de acesso ao End User Context.
- Segurança e integridade do handler PL/SQL.
- Proteção contra alterações indevidas na associação entre identidade e `EMPLOYEE_ID`.
- Interação dos Data Grants com privilégios tradicionais.
- Comportamento de consultas administrativas e sessões privilegiadas.
- Auditoria dos acessos e das alterações das políticas.

O pacote `HR_SECURITY` é uma implementação didática. Sua compilação e execução bem-sucedidas não substituem uma revisão completa de segurança para produção.

---

## 11. Status final dos laboratórios

| LAB | Descrição | Status |
|---|---|---|
| 01 | Criação do schema, tabelas e dados | Concluído |
| 02 | End Users, Data Roles e primeiro Data Grant | Concluído |
| 03 | Isolamento de dados por linha | 4/4 testes aprovados |
| 04 | End User Context e segurança hierárquica | Concluído |
| 05 | Column-Level e Cell-Level Security | Próximo |

## 12. Referências

- [[Oracle Deep Data Security — Documentation](https://docs.oracle.com/en/database/oracle/oracle-database/26/ddscg/)](https://docs.oracle.com/en/database/oracle/oracle-database/26/ddscg/)
- [[Oracle Deep Data Security — Direct Logon with Local End Users](https://docs.oracle.com/en/database/oracle/oracle-database/26/ddscg/configure-oracle-deep-data-security-direct-logon-local-end-users.html)](https://docs.oracle.com/en/database/oracle/oracle-database/26/ddscg/configure-oracle-deep-data-security-direct-logon-local-end-users.html)
- [[Oracle Database Error Help](https://docs.oracle.com/en/error-help/db/)](https://docs.oracle.com/en/error-help/db/)

---

**Ambiente validado:** Oracle AI Database 26ai — Release Update 23.26.3.0.0.

**Escopo documentado:** LAB 01 a LAB 04.

**Próximo laboratório:** Column-Level Security e Cell-Level Security.