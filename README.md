# Agente Especialista em Segurança de Autenticação (AppSec)

Evolução do agente base [`dio-agent`](https://github.com/digitalinnovationone/dio-agent), especializado em **revisão defensiva de fluxos de login e armazenamento de credenciais em Python/SQLite**, utilizando um ambiente de laboratório controlado (`app.py`).

## Especialização e Motivação

O agente foi especializado para atuar como um **revisor de segurança de aplicações (AppSec)** focado em autenticação. Enquanto um chat genérico costuma dar respostas superficiais ou apontar apenas vulnerabilidades óbvias, este agente aplica um checklist técnico rigoroso baseado em recomendações da **OWASP**:

- **Prevenção de SQL Injection:** validação do uso de consultas parametrizadas (`?`) em vez de concatenação de strings.
- **Armazenamento seguro de senhas:** verificação do uso de `PBKDF2-HMAC-SHA256` com `600.000` iterações e *salt* criptográfico aleatório de 16 bytes por usuário (`os.urandom`).
- **Comparação em tempo constante:** exigência de `hmac.compare_digest` para mitigar *timing attacks* na validação do hash.
- **Higiene de entrada e recursos:** checagem de tipos, limites máximos de tamanho (`MAX_USUARIO`, `MAX_SENHA`) e fechamento seguro de conexões com `try...finally`.
- **Enumeração de usuários por tempo:** identificação de diferença de tempo de resposta quando o usuário não existe no banco.

## Código de Laboratório (`app.py`)

O arquivo `app.py` contém a implementação de referência corrigida, utilizando apenas a biblioteca padrão do Python (`hashlib`, `hmac`, `os`, `sqlite3`):

- `gerar_hash_senha(senha)`: gera um hash no formato `pbkdf2_sha256$600000$<sal_hex>$<hash_hex>` com *salt* aleatório único.
- `verificar_hash_senha(senha, armazenado)`: reconstrói o hash com o mesmo *salt* e número de iterações e compara em tempo constante via `hmac.compare_digest`.
- `fazer_login(usuario, senha, caminho_banco)`: valida tipos e tamanhos, consulta o SQLite de forma parametrizada e retorna mensagem padronizada (`"acesso negado"` ou `"acesso permitido"`).

## Arquivos Criados e Alterados

| Arquivo | Tipo | Descrição |
| --- | --- | --- |
| `app.py` | Criado | Código de laboratório com o fluxo de login corrigido e seguro. |
| `AGENTS.md` | Alterado | Inclusão da skill `revisao-autenticacao` na tabela oficial do harness. |
| `skills/revisao-autenticacao/SKILL.md` | Criado | Nova skill com frontmatter (`name` e `description`) e roteiro de auditoria defensiva. |
| `conhecimento/owasp-login-seguro.md` | Criado | Base de conhecimento com parâmetros recomendados (PBKDF2, salt, SQLi e timing attacks). |
| `persona/appsec-reviewer.md` | Criado | Definição do tom técnico, postura defensiva e perguntas obrigatórias de contexto. |
| `prints/` | Criado | Evidências visuais da execução no harness e comparação com chat genérico. |

## Como Rodar no Harness
