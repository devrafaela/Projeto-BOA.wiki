# 🎮 Busca e Ordenação Animada (B.O.A.)

Bem-vindo ao repositório oficial do **B.O.A. (Busca e Ordenação Animada)**, um jogo educativo que une teoria e prática para ensinar algoritmos de ordenação de forma intuitiva e divertida!

> ✨ Idealizado para facilitar o aprendizado de estudantes do ensino médio e técnico, com uma abordagem visual, interativa e leve.

---

# 🎯 Objetivo do Projeto

O **objetivo principal** do B.O.A. é promover o ensino de algoritmos de ordenação por meio de uma experiência divertida, pedagógica e interativa. Unindo teoria com prática gamificada, o jogo torna a lógica mais visual, intuitiva e engajante para quem está dando os primeiros passos em programação.

Além de apresentar o conteúdo de forma clara, o jogo estimula o raciocínio lógico, o pensamento computacional e o aprendizado por tentativa e erro.

---

# 👥 Time de Desenvolvimento

| Nome                              | Função no Projeto         | Papel Acadêmico        |
|-----------------------------------|--------------------------|-----------------------|
| **Gidevaldo Novais dos Santos**   | Product Owner            | Professor de Software Educativo no Curso        |
| **Rafaela Pereira Santos**        | Scrum Master / UX/UI     | Graduanda em Ciência da Computação UESB     |
| **Camille Rodrigues Costa**       | UX/UI                    | Graduanda em Ciência da Computação UESB     |
| **Cleiton Galvão Santana**        | Back-end                 | Graduando em Ciência da Computação UESB     |
| **Larissa Ribeiro Firminio**      | Back-end                 | Graduanda em Ciência da Computação UESB     |
| **Álisson Natan dos Anjos Pinheiro** | Back-end             | Graduando em Ciência da Computação UESB     |
| **Samanta Souza Barros**          | Front-end                | Graduanda em Ciência da Computação UESB     |
| **Sanley Pires Ferreira**         | QA                       | Graduando em Ciência da Computação UESB     |

---

# 📁 Estrutura do Repositório

```bash
boa/
├── .idea/               # Configurações do IntelliJ/IDE
├── .mvn/wrapper/        # Scripts Maven Wrapper
├── assets/              # Recursos visuais, áudio, vídeos
├── controller/          # Controladores REST
├── front/               # Aplicação Angular (front-end)
├── model/               # Entidades e modelos de dados
├── src/                 # Código-fonte Java
├── target/              # Arquivos compilados (build)
├── view/                # Interfaces e visualizações do jogo
```

---

# 🔧 Funcionalidades

- Cadastro e login de usuário com validação básica;
- Tela inicial com acesso ao modo de ensino e jogo;
- Módulo teórico com explicações visuais e textuais de cada algoritmo;
- Nível 1 totalmente funcional (Bubble Sort), com simulação interativa;
- Sistema de progresso por níveis e lógica de desbloqueio planejada;
- Feedback imediato para jogadas certas e erradas;
- Tela de tutorial (em desenvolvimento) e tela de conclusão por nível.

---

# 🗺️ Roadmap das Sprints

- **Sprint 0**: Alinhamento da equipe, definição de papéis, requisitos e backlog inicial. Estabelecimento da arquitetura e planejamento das próximas etapas, incluindo estratégias de testes e qualidade
- **Sprint 1 (24/04 à 01/05)**: Cadastro/Login, interfaces iniciais, estruturação do repositório  
- **Sprint 2 (01/05 à 15/05)**: Protótipos UX/UI dos níveis, progresso e tela inicial  
- **Sprint 3 (15/05 à 29/05)**: Protótipo validado do Nível 1, tela interativa iniciada, backend da fase  
- **Sprint 4 (29/05 à 12/06)**: Integração da jogabilidade com o backend, sistema de progresso  
- **Sprint 5 (12/06 à ~03/07~ 18/07)**: Finalização do Nível 1 como entrega funcional, com integração completa, telas de tutorial e conclusão implementadas, correções visuais, testes manuais realizados e documentação atualizada para a apresentação

---

# 🏗️ Arquitetura do Projeto

O B.O.A. segue a arquitetura **MVC (Model-View-Controller)**:

- **Model**: entidades, repositórios e DTOs implementados em Java  
- **View**: componentes visuais e lógicas do jogo desenvolvidas em Angular  
- **Controller**: endpoints REST para interações entre frontend e backend  
- **Service**: lógica de negócio como sistema de progresso e validações de fase  

---

# 🧠 Algoritmos Utilizados no Jogo

## 🔁 Bubble Sort
Algoritmo que compara pares de elementos adjacentes e os troca de lugar caso estejam fora de ordem. Repete esse processo diversas vezes até que a lista esteja ordenada. É fácil de visualizar e ideal para introduzir o conceito de ordenação.

- Pior caso: O(n²) – lista invertida  
- Melhor caso: O(n) – lista já ordenada  
- Estável: Sim ✅  
- In-place: Sim ✅  

## ➕ Insertion Sort *(implementação futura)*
Insere cada elemento na posição correta dentro de uma sublista já ordenada. Costuma ser eficiente para listas pequenas e quase ordenadas.

- Pior caso: O(n²)  
- Melhor caso: O(n)  
- Estável: Sim ✅  
- In-place: Sim ✅  

## 📤 Selection Sort *(implementação futura)*
Percorre a lista para encontrar o menor elemento e o move para o início, repetindo o processo para os demais. Embora simples, é menos eficiente que outras abordagens.

- Pior/Melhor caso: O(n²)  
- Estável: Não ❌  
- In-place: Sim ✅  

---

# 📸 Screenshots das Telas

Este tópico apresenta as principais telas do projeto, com imagens ilustrativas e descrições breves de cada uma.

## Tela Inicial

![Tela Incial - Menu](https://github.com/user-attachments/assets/976bf6d5-f290-4a59-adf7-d4617636854e)
Descrição breve: Botões para Iniciar, Tutorial, Sair e Informações que levam às respectivas telas.

---

## Login

![Tela Login](https://github.com/user-attachments/assets/1619f1f9-89cb-477a-a65e-274a17e1b899)
Descrição breve: Tela para autenticação do usuário com campos de email e senha.

---

## Cadastro

![Tela Cadastro](https://github.com/user-attachments/assets/ea014f69-3991-4112-9742-370001f0a81e)
Descrição breve: Formulário para criação de nova conta com validação.

---

## Recuperação de Senha *(Futuro)*
![Tela Recuperação](https://github.com/user-attachments/assets/da107ee6-1b1b-4d10-bd37-8fdc8b1a625e)
Implementação prevista para próximas versões.

---

## Informações

![Tela Informações - Parte 1](https://github.com/user-attachments/assets/0b2cf2b3-359f-43f3-af8f-b6d59160679e)
![Tela Informações - Parte 2](https://github.com/user-attachments/assets/da2322a4-591b-4ce3-a155-7bad15d75798)
![Tela Informações - Parte 3](https://github.com/user-attachments/assets/e3c2beb4-b0ff-4db2-815e-86ba7dceb969)
![Tela Informações - Parte 4](https://github.com/user-attachments/assets/3b912a25-1d2a-4068-8a5c-70dff5e591c1)
Descrição breve: Tela que apresenta informações sobre o jogo, seus objetivos e a equipe.

---

## Tutorial

![Tela Tutorial - Parte 1](https://github.com/user-attachments/assets/e7ba936d-3fd6-43bd-ad71-01c0b1a0ac2a)
![Tela Tutorial - Parte 2](https://github.com/user-attachments/assets/eeff3a94-7551-4d1c-8a26-327741c2ceaf)
![Tela Tutorial - Parte 3](https://github.com/user-attachments/assets/e863c964-23a1-45cf-bdcf-c575e4292e7e)
![Tela Tutorial - Parte 4](https://github.com/user-attachments/assets/b71ba482-a64a-4911-ace2-002c07e43b64)
![Tela Tutorial - Parte 5](https://github.com/user-attachments/assets/0e1ab4cc-356b-4ee9-b8ba-cccf402fdb92)
Descrição breve: Guia inicial para ajudar o usuário a entender como jogar.

---

## Níveis

![Tela Níveis](https://github.com/user-attachments/assets/703c77fe-d96e-482e-a791-9f5d8b45d9cf)
Descrição breve: Mostra os níveis 1, 2 e 3, correspondentes aos algoritmos Bubble Sort, Selection Sort e Insertion Sort.

---

## Nível 1 - Bubble Sort

![Tela Nível 1 - Bubble Sort (passo 4)](https://github.com/user-attachments/assets/aaf74c9e-6c19-4f41-9a22-b5f4dfc1cb4e)
Descrição breve: Tela interativa do nível 1 com simulação do algoritmo Bubble Sort.

---

## Tela de Conclusão do Nível 1

![quadro-conclusao](https://github.com/user-attachments/assets/d50328c0-4ca5-4a3c-bb5a-83397f8738fa)
Descrição breve: Feedback ao usuário após completar o nível 1.

---

## Níveis 2 e 3 *(Bloqueados)*
![Tela Nível 2 - Selection Sort](https://github.com/user-attachments/assets/5a315198-6ccb-496f-9b83-c77b10a625aa)
![Tela Nível 3 - Insertion Sort](https://github.com/user-attachments/assets/1b1b1adc-43b7-4bc2-a59f-d888fa41d17d)
Estão planejados para futuras versões.

---

# 🧰 Tecnologias Usadas

- **Back-end**: Java + Spring Boot (APIs REST, lógica de negócio, repositórios)  
- **Front-end**: Angular (componentes, rotas, animações)  
- **Banco de Dados**: PostgreSQL (armazenamento de usuários, progresso)  
- **Controle de Versão**: Git + GitHub (usando Git Flow)  
- **Design/Protótipos**: Figma (interfaces, animações e assets visuais)  
- **Gerenciamento do Projeto**: Jira (backlog, sprints, épicos, tarefas)  
- **Documentação e Colaboração**: Wiki GitHub (este documento)  

---

> 🚧 *Este projeto está em construção contínua. Níveis 2 e 3 serão implementados futuramente com base na estrutura e aprendizados obtidos no Nível 1.*

