# EstudyBuddy

Diário de estudos com dois perfis: o estudante registra o que estudou e o professor acompanha a turma.

## O que tem

- Login e cadastro com dois perfis: estudante e professor
- Registro diário de conteúdo estudado, dúvidas, próximos passos e tempo dedicado
- Visão do professor: alunos sob responsabilidade, últimas atividades e dúvidas recentes
- Separação de telas e permissões por perfil

## Páginas

| Arquivo | Função |
|---|---|
| `login.html` | entrada no sistema |
| `cadastro.html` | criação de conta |
| `estudante.html` | diário do aluno |
| `professor.html` | acompanhamento da turma |

## Como rodar

Abra `login.html` no navegador. Não precisa de servidor, build ou instalação.

## Como os dados são guardados

Tudo fica no `localStorage` do navegador. Não existe backend: o projeto foi feito para rodar em qualquer máquina sem configuração.

Isso define as limitações: os dados não são compartilhados entre dispositivos, limpar os dados do site apaga os registros, e o login serve para separar os perfis, não como segurança real.

## Stack

HTML, CSS e JavaScript puros.

## Autor

Kauan Ferreira dos Santos — [LinkedIn](https://www.linkedin.com/in/kauan-santos-383273258/)
