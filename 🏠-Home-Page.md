# 🏠 **Home**

O **B.O.A. - Busca de Ordenação Animada** é um jogo educacional interativo voltado para o ensino de algoritmos de ordenação, com foco em alunos do ensino médio. Criado por estudantes da UESB – Vitória da Conquista, o projeto tem como objetivo tornar o aprendizado de lógica e programação mais acessível e envolvente através da gamificação e visualização animada.

Utilizamos metodologia ágil (Scrum), com entregas por Sprint, priorizando o desenvolvimento incremental e validado constantemente pelo Product Owner.

***

# 🎯 **Project Objectives**

O **objetivo final** do B.O.A. é facilitar o aprendizado dos algoritmos de ordenação _**Bubble Sort, Insertion Sort e Selection Sort**_, especialmente para estudantes do ensino médio e técnico. Através de **etapas teóricas e fases práticas simuladas**, o jogo torna mais intuitivo compreender como cada algoritmo opera

***

# 👥 Development Team

| Nome | Função no Projeto | Papel Acadêmico |
|------|--------|----|
| **Gidevaldo Novais dos Santos** | Product Owner | Professor de Software Educativo - UESB |
| **Rafaela Pereira Santos** | Scrum Master / Dev UX/UI | Graduanda de Ciência da Computação - UESB |
| **Camille Rodrigues Costa** | Dev UX/UI | Graduanda de Ciência da Computação - UESB |
| **Cleiton Galvão Santana** | Dev Back-end | Graduando de Ciência da Computação - UESB |
| **Larissa Ribeiro Firminio** | Dev Back-end | Graduanda de Ciência da Computação - UESB |
| **Álisson Natan dos Anjos Pinheiro** | Dev Back-end | Graduando de Ciência da Computação - UESB |
| **Samanta Souza Barros** | Dev Front-end | Graduanda de Ciência da Computação - UESB |
| **Sanley Pires Ferreira** | QA (Testes) | Graduanda de Ciência da Computação - UESB |

***

# 🧩 Algorithms

## **🔁 Bubble Sort:**
É um algoritmo de ordenação simples que percorre a lista diversas vezes, comparando elementos adjacentes e os trocando de lugar se estiverem fora de ordem. Após cada passagem, o maior elemento "borbulha" para o final da lista.

**Complexidade:**
* Pior caso: O(n²)
* Melhor caso: O(n) (lista já ordenada)
* Estável: ✅
* _In-place_: ✅

## **➕ Insertion Sort:**

Esse algoritmo constrói a lista ordenada uma posição por vez, inserindo cada novo elemento na posição correta em relação aos anteriores. Funciona bem para listas pequenas ou quase ordenadas.

**Complexidade:**
* Pior caso: O(n²)
* Melhor caso: O(n)
* Estável: ✅
* _In-place_: ✅

## **📤 Selection Sort:**

Funciona selecionando repetidamente o menor elemento da parte não ordenada e movendo-o para a frente da lista. É eficiente em termos de número de trocas, mas não tão eficiente em comparação com outros algoritmos.

**Complexidade:**
* Pior e melhor caso: O(n²)
* Estável: ❌
* In-place: ✅

***

# 🧰 Technologies Used

- **Back-end**: Java + Spring Boot
- **Front-end**: Angular
- **Banco de Dados**: PostgreSQL
- **Controle de Versão**: Git + GitHub
- **CI/CD**: GitHub Actions
- **Gerenciamento Ágil**: Jira
- **Design/UI**: Figma

***

# 📁 Estrutura do Repositório

```bash
boa/
├── controller/        # Controladores REST
├── model/             # Entidades do banco de dados
├── view/              # Arquivos de mídia
```