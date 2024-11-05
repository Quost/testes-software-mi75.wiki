# Introdução ao Git e Controle de Versão

![image](https://github.com/user-attachments/assets/0fbfb08e-bfb1-491d-8809-01b2f15b9d46)

## O que é Git?

Git é uma ferramenta de controle de versão muito usada por programadores e equipes de desenvolvimento para acompanhar as mudanças em um projeto. Ele permite criar uma “linha do tempo” de todas as alterações feitas nos arquivos, facilitando o trabalho em equipe e o rastreamento do histórico de um projeto.

## Por que usar Git?

Imagine que você está desenvolvendo um software com outras pessoas. Se todos fizerem mudanças nos arquivos sem controle, pode ser difícil manter o projeto organizado e rastrear quem fez o quê. Com o Git, cada pessoa pode fazer mudanças de forma independente, e o Git ajuda a gerenciar e combinar essas alterações de maneira segura.

## Passos Básicos para Usar o Git

### 1. Instalação e Configuração Inicial

Antes de começar a usar o Git, é necessário configurá-lo para identificar as mudanças feitas por você. Isso é feito uma vez por máquina. 

Abra o terminal (ou Git Bash no Windows) e execute os seguintes comandos:

```bash
git config --global user.name "Seu Nome"
git config --global user.email "seu.email@exemplo.com"
```
Esses comandos informam ao Git seu nome e email, que serão associados aos seus commits.

### 2. Criando um Repositório

O repositório é onde o Git armazena todas as informações e mudanças do projeto.

Para iniciar um repositório, vá até a pasta do seu projeto e digite o comando:

```bash
git init
```

Esse comando cria uma nova pasta `.git` dentro do seu projeto, onde o Git guardará o histórico.

### 3. Primeiros Comandos

Aqui estão alguns dos comandos mais comuns do Git:

- **Adicionar arquivos ao repositório**  
  Sempre que você faz mudanças nos arquivos, precisa informá-las ao Git antes de criar um ponto de histórico. Use o comando:

  ```bash
  git add nome_do_arquivo
  ```

- **Salvar as mudanças**  
  Depois de adicionar as alterações, você precisa "commitar" (salvar) as mudanças. Um commit representa um ponto de versão no projeto. Execute:

  ```bash
  git commit -m "Mensagem que descreve a mudança"
  ```

- **Verificar o status do repositório**  
  Para ver quais arquivos foram modificados e ainda não foram salvos, use:

  ```bash
  git status
  ```

- **Ver o histórico de mudanças**  
  Para ver todos os commits feitos no repositório, use:

  ```bash
  git log
  ```

### 4. Trabalhando com Repositórios Remotos

Git permite que você armazene seu repositório na nuvem, facilitando o trabalho em equipe. GitHub é um dos serviços mais populares para isso.

- **Clonar um repositório**  
  Para copiar um repositório do GitHub para sua máquina, use o comando:

  ```bash
  git clone url_do_repositorio
  ```

- **Enviar mudanças para o GitHub**  
  Depois de fazer um commit, você pode enviar as mudanças para o GitHub com:

  ```bash
  git push
  ```

### 5. Trabalhando com Branches

Branches (ou ramificações) permitem que você trabalhe em novas funcionalidades ou correções de bugs sem alterar o código principal. Isso facilita o trabalho em equipe e permite que diferentes pessoas trabalhem em diferentes partes do projeto ao mesmo tempo.

- **Criar uma nova branch**  
  Para criar uma nova branch, use o comando:

  ```bash
  git branch nome_da_branch
  ```

  Esse comando cria uma nova branch localmente, mas você ainda não está nela.

- **Trocar para a nova branch**  
  Para começar a trabalhar na branch que você criou, use:

  ```bash
  git checkout nome_da_branch
  ```

  Ou, a partir do Git 2.23, você pode criar e trocar para a branch ao mesmo tempo com:

  ```bash
  git switch -c nome_da_branch
  ```

- **Fazer alterações e commit na nova branch**  
  Agora, qualquer alteração que você fizer e commitar ficará salva apenas nessa branch, mantendo a branch principal (`main` ou `master`) intacta.

- **Enviar a branch para o repositório remoto**  
  Quando você termina de trabalhar na branch e deseja enviar suas alterações para o repositório remoto, use:

  ```bash
  git push -u origin nome_da_branch
  ```

  O parâmetro `-u` define a branch no repositório remoto como o padrão para futuros `git push`, facilitando o envio de novas alterações na mesma branch.

- **Voltar para a branch principal**  
  Se precisar voltar para a branch principal, use:

  ```bash
  git checkout main
  ```

  Ou, a partir do Git 2.23, você pode usar:

  ```bash
  git switch main
  ```

### Exercício Prático com Branches

1. Crie uma nova branch chamada `nova_funcionalidade`:

   ```bash
   git branch nova_funcionalidade
   ```

2. Troque para essa nova branch:

   ```bash
   git checkout nova_funcionalidade
   ```

3. Faça algumas alterações em um arquivo e commit na branch `nova_funcionalidade`.

4. Envie a nova branch para o repositório remoto:

   ```bash
   git push -u origin nova_funcionalidade
   ```

5. Volte para a branch principal (`main`):

   ```bash
   git checkout main
   ```
