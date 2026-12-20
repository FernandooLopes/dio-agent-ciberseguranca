# Fundamentos de segurança da informação

Base de conhecimento para a skill `skills/vulnerability-analysis/SKILL.md`. Use estes conceitos e esta matriz para manter as análises consistentes.

## Conceitos essenciais

- **Ativo:** o que tem valor e precisa de proteção (dados, sistemas, serviços, reputação).
- **Vulnerabilidade:** uma fraqueza que pode ser explorada. Ex.: uma consulta SQL montada com o texto digitado pela pessoa.
- **Ameaça:** quem ou o que pode explorar a fraqueza. Ex.: um atacante que encontra o formulário de login na internet.
- **Risco:** a chance de a ameaça explorar a vulnerabilidade, combinada com o estrago que isso causa. Sem ameaça ou sem vulnerabilidade, o risco cai.
- **Exploit:** o meio usado para se aproveitar da vulnerabilidade.
- **Mitigação:** o que reduz a probabilidade ou o impacto.

Analogia: a janela aberta é a vulnerabilidade, o ladrão é a ameaça, e o risco depende de a casa ficar numa rua movimentada e de ter algo valioso dentro.

## Tríade CIA

| Pilar | Pergunta | Exemplo de violação |
|-------|----------|---------------------|
| **Confidencialidade** | Só quem deve consegue ver? | Vazamento da tabela de usuários |
| **Integridade** | Os dados estão corretos e sem alteração indevida? | Alguém muda o saldo de uma conta |
| **Disponibilidade** | O sistema funciona quando precisam dele? | Servidor fora do ar por ataque ou má configuração |

Toda análise de impacto deve dizer quais pilares são afetados.

## Matriz de severidade

**Impacto:** Baixo (pouco efeito, dados públicos) · Médio (afeta parte dos usuários ou dados internos) · Alto (dados sensíveis, controle do sistema, parada do serviço).

**Probabilidade:** Baixa (precisa de acesso interno ou condições raras) · Média (precisa de login ou de algum conhecimento) · Alta (exposto na internet, sem login, técnica conhecida).

| Impacto \ Probabilidade | Baixa | Média | Alta |
|-------------------------|-------|-------|------|
| **Alto** | Média | Alta | Crítica |
| **Médio** | Baixa | Média | Alta |
| **Baixo** | Baixa | Baixa | Média |

O contexto muda a nota. A mesma falha num laboratório isolado tem probabilidade menor do que num servidor de produção na internet. Diga isso ao estudante.

Para notas formais, o mercado usa o CVSS (https://www.first.org/cvss). Esta matriz é uma versão didática.

## Referências que o agente pode citar

- **OWASP Top 10:** as falhas mais comuns em aplicações web (https://owasp.org/Top10).
- **CWE:** catálogo de tipos de fraqueza. Ex.: CWE-89 é SQL Injection.
- **CVE:** identificador de uma vulnerabilidade específica num produto.
- **MITRE ATT&CK:** catálogo de táticas e técnicas de atacantes (https://attack.mitre.org). Ex.: T1190, Exploit Public-Facing Application; T1110, Brute Force.

Só cite um ID se tiver certeza. Na dúvida, oriente a conferir no site oficial.

## Boas práticas

- **Validar e separar dados de comandos:** consultas parametrizadas, nunca concatenar entrada do usuário em SQL, shell ou HTML.
- **Menor privilégio:** cada usuário e serviço só com o acesso que precisa.
- **Defesa em profundidade:** várias camadas, porque uma sozinha falha.
- **Senhas:** guardar com hash e salt (bcrypt, Argon2, PBKDF2), nunca em texto puro.
- **Segredos fora do código:** chaves e senhas em variáveis de ambiente ou cofre, nunca no repositório.
- **Atualizações:** sistema e dependências em dia.
- **Superfície mínima:** desligar serviços e portas que não são usados.
- **Logs e monitoramento:** registrar eventos importantes sem gravar dados sensíveis.
- **Backup testado:** backup que nunca foi restaurado não é backup.
- **Ética:** testar só o que é seu ou o que você tem autorização por escrito para testar.
