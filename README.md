# Sistema Associação Criança Feliz

Sistema web para agendamento e gerenciamento de informações das crianças atendidas pela Associação Criança Feliz de Sorocaba, desenvolvido como Projeto Integrador.

## Tecnologias

- **PHP** — back-end e processamento de dados
- **MySQL** — banco de dados relacional (scripts SQL em `database/`)
- **HTML5 e CSS3** — páginas e design responsivo
- **JavaScript** — interatividade e validações
- **Sessões PHP** — autenticação e controle de acesso

## Funcionalidades

- Login/logout, recuperação de senha e controle de acesso por sessão
- Dashboard após o login
- Acolhimento: cadastro, listagem, busca e visualização
- Ficha socioeconômica completa
- Prontuários e módulo de psicologia
- Controle de presença e faltas
- Gestão de usuários e logs do sistema
- Desligamento de atendidos

## Como rodar

### Pré-requisitos
- Servidor web com PHP 7.4+ (Apache/Nginx) e MySQL
- Navegador web moderno

### Instalação
1. Clone o repositório e coloque os arquivos no servidor web.
2. Crie o banco de dados e importe o script de estrutura em `database/`.
3. Configure a conexão com o banco no arquivo de configuração da aplicação.
4. Crie o primeiro usuário administrador diretamente no banco, com senha forte e hash — **nenhuma credencial padrão é distribuída com o projeto**.
5. Acesse `index.php` no navegador.

> Dados de atendidos, usuários e logs **não são versionados**: arquivos em `data/`, dumps e logs ficam fora do Git (ver `.gitignore`).

## Segurança

- Sanitização de dados de entrada e proteção contra XSS
- Gerenciamento seguro de sessões
- Validações no front-end e no back-end

## Responsividade

Layout adaptado para desktop, tablet e mobile.
