<img src="assets/banner.svg" width="100%" alt="Diogenes" />

# Construo sistemas e testo o que eles deixam escapar

Sou Diogenes Medeiros, desenvolvedor em um sistema financeiro e estudante de Ciência da Computação. Meu foco é segurança da informação: SOC e segurança de aplicações. Também trabalhei com suporte de TI, redes e Windows.

<a href="https://www.linkedin.com/in/diogenesmedeirosy/"><img src="assets/linkedin.svg" height="40" alt="LinkedIn" /></a> <a href="https://ctf.hackthebox.com/user/profile/819115"><img src="assets/hackthebox.svg" height="40" alt="Hack The Box" /></a> <a href="https://tryhackme.com/p/zyz814"><img src="assets/tryhackme.svg" height="40" alt="TryHackMe" /></a> <a href="https://discord.com/users/562758552456921110"><img src="assets/discord.svg" height="40" alt="Discord" /></a>

## Supabase Toolkit

Todo app com Supabase entrega uma chave pública ao navegador. Esta ferramenta em Python mostra o que um desconhecido consegue fazer com ela.

<a href="https://github.com/diogenesmedeiros/supabase_toolkit"><img src="assets/matriz.svg" width="100%" alt="Exemplo de matriz de permissões: para cada tabela, o que a chave anon consegue ler, inserir, alterar e apagar" /></a>

<sub>Exemplo ilustrativo, com tabelas fictícias.</sub>

**Como testar a escrita sem gravar dados?** A ferramenta envia um valor que o Postgres não consegue converter e lê o código do erro:

| Resposta do banco | O que significa |
|:--|:--|
| `42501` | A política de acesso barrou. A tabela está protegida. |
| `22P02` | O erro foi só no valor. A autorização passou, e a tabela está vulnerável. |

Ela também audita Auth, Storage, Realtime, Edge Functions e GraphQL, e exporta os achados por severidade.

**[Ver o código e a documentação](https://github.com/diogenesmedeiros/supabase_toolkit)**

## Com o que trabalho

| Área | O que uso |
|:--|:--|
| **Segurança** | Wazuh, Nmap, firewall, OWASP Top 10, controle de acesso e sessões |
| **Infraestrutura** | Redes, Linux, Windows, Docker, AWS, GCP, GitHub Actions |
| **Desenvolvimento** | Python, Java com Spring Boot, PHP com Laravel, TypeScript, Node.js |
| **Dados** | PostgreSQL, MySQL, Redis |

## Também fiz

- **Minicurso de cibersegurança**, apresentado na Faculdade Católica da Paraíba.
- **[CineSertão](https://github.com/diogenesmedeiros/cineSertao)**, sistema de cinema em Python e Flask, com área do cliente e do administrador.
