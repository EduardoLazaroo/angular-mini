# angular-mini — roteiro de autenticação em Angular

Anotações de apoio, em um único arquivo de texto, com os trechos de código para montar telas de login e cadastro com rota protegida em Angular.

> Contexto: material de estudo de setembro de 2022. **Não é um projeto Angular executável**: o repositório contém só o arquivo [`codigo_angular.txt`](codigo_angular.txt), com os comandos e trechos usados em sala ou em um tutorial, numerados por etapa.

## Conteúdo do roteiro

| Etapa | O que traz |
|---|---|
| 1 | Comandos `ng generate` para os componentes `login`, `create-account`, `home`, `authentication` e `task-list`, o serviço `account` e o guard `auth` |
| 2 | Configuração de rotas com layout autenticado (`HomeComponent`) e layout público (`AuthenticationComponent`) com rotas filhas |
| 3 | Lógica do guard: libera a rota se houver `token` no `localStorage` e, caso contrário, redireciona para `/login` |
| 4 | `AccountService` simulado: `login()` grava um token fixo de exemplo e `createAccount()` só resolve a Promise, sem back-end |
| 5 | `onSubmit()` do login com `async/await` e navegação após o sucesso |
| 6 | Template e CSS da tela de login (formulário com `ngModel` e validação `required`) |
| 7 | Template e CSS da tela de criação de conta |

## Como usar

Os trechos servem de referência para quem estiver criando um projeto novo com o Angular CLI (`ng new`). Copie cada etapa para o arquivo correspondente gerado pelos comandos da etapa 1. A autenticação é apenas simulada no front-end e não deve ser usada em produção.

## Autor

**Eduardo Lázaro** — [GitHub](https://github.com/EduardoLazaroo) · [LinkedIn](https://www.linkedin.com/in/eduardo-lazaro666/)

## Licença

Distribuído sob a licença MIT. Veja [LICENSE](LICENSE).
