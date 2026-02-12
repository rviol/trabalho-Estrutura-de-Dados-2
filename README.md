# 📚 Estruturas de Dados Avançadas & Compressão

![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white)
![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=for-the-badge&logo=visual-studio-code&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)

> Um projeto acadêmico focado na análise de desempenho de estruturas balanceadas (Árvore B) e na implementação de algoritmos clássicos de compressão de dados.

---

## 💻 Sobre o Projeto

Este projeto foi desenvolvido para a disciplina de **Estrutura de Dados II**. O sistema é uma aplicação console robusta que processa um dataset de **Game Reviews da Steam** para realizar duas tarefas principais:

1.  **Análise de Indexação:** Implementação e testes de desempenho de inserção e busca em Árvores B com diferentes ordens.
2.  **Compressão de Arquivos:** Comparação de eficiência entre os algoritmos Huffman, LZ77 e LZW.

---

## ✨ Funcionalidades Principais

### 🌳 Estruturas Balanceadas (Etapa 3)
* **Árvore B:** Implementação completa com operações de inserção e busca.
* **Métricas de Desempenho:** Análise do tempo de execução e número de comparações.
* **Testes Automatizados:** Execução de baterias de testes com diferentes ordens (m=20, m=200) e geração de relatórios estatísticos em `saida.txt`.

### 🗜️ Compressão de Dados (Etapa 4)
* **Múltiplos Algoritmos:**
    * **Huffman:** Compressão baseada em frequência de caracteres.
    * **LZ77:** Compressão baseada em dicionário deslizante.
    * **LZW:** Compressão baseada em dicionário dinâmico.
* **Relatórios de Taxa:** Cálculo automático da taxa de compressão (tamanho original vs. comprimido).
* **Importação Dinâmica:** Permite definir o tamanho da amostra de reviews a ser processada.

---

## 🛠️ Tecnologias Utilizadas

* **Linguagem:** C++ (Standard 11+)
* **Compilação:** G++ / Makefile
* **Ferramentas:** Visual Studio Code

---

## 🚀 Como Rodar o Projeto

Pré-requisitos: Ter o compilador `g++` instalado e configurado no PATH.

### 🪟 No Windows (VS Code)

1.  **Abra a pasta** do projeto no VS Code.
2.  Compile o projeto pressionando **Ctrl+Shift+B** (task "Compilar C++").
3.  Execute pressionando **Ctrl+F5** para abrir o console externo.

**Ou compile manualmente no terminal:**
```cmd
g++ main.cpp -o main.exe
main.exe
```

### 🐧 No Linux / WSL

**1. Instale as dependências** (caso não tenha):
```bash
sudo apt update
sudo apt install g++ build-essential
```

**2. Compile e execute** usando o Makefile facilitador:
```bash
make run
```

*Outros comandos úteis:*
* `make`: Apenas compila o projeto.
* `make clean`: Remove arquivos binários e temporários gerados.

---

## 📸 Exemplo de Uso

O programa funciona através de um menu interativo no terminal:

```text
MENU INTERATIVO:
1 - Estruturas balanceadas - Arvore B (Etapa 3)
2 - Compressão (Etapa 4)
0 - Sair
Opcao: 
```

---

## 📄 Licença

Este projeto é de cunho acadêmico. Sinta-se livre para estudar o código.

Copyright © 2026 Turma de ED2.
