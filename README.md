<div align="center">

# 📺 StreamID

### Plataforma de Mídia Indoor (*Digital Signage*) para Gestão e Reprodução Automática em Telas

![Status](https://img.shields.io/badge/Status-Em_Desenvolvimento-007ACC?style=for-the-badge)
![Turma](https://img.shields.io/badge/Turma-3DI_SESI_2026-2EA44F?style=for-the-badge)

</div>

> **Professores(as):** Henderson, Peterson, Kleber Geli e João Francisco e Thiago 
> **Ano:** 2026  
> **Turma/Curso:** 3DI - SESI  

---

## 📌 Sobre o Projeto

O **StreamID** transforma televisores e totens de shoppings em painéis digitais inteligentes, substituindo banners estáticos e flyers impressos por uma comunicação visual dinâmica e totalmente automatizada.

Por meio de um painel web intuitivo, o usuário envia **imagens e vídeos**, organiza o conteúdo em **playlists personalizadas** vinculadas à sua conta e gera um **link exclusivo de reprodução**. Ao abrir esse link na TV ou tela desejada, toda a mídia começa a ser exibida de forma contínua e automática, sem necessidade de operação manual.

- **🎯 Problema que resolve:** Elimina gastos recorrentes com impressão gráfica e dispensa a troca manual de arquivos em cada televisão.
- **🏪 Público-alvo:** Administrações de shoppings, lojistas, equipes de marketing e estabelecimentos comerciais.

---

## 👥 Integrantes do Grupo

| Foto | Nome Completo | Turma | GitHub |
| :---: | :--- | :---: | :---: |
| <img src="https://github.com/nicolasv1eir4.png" width="60" height="60" alt="Nicolas Vieira Santana"> | **Nicolas Vieira Santana** | 3DI SESI - 2026 | [@nicolasv1eir4](https://github.com/nicolasv1eir4) |
| <img src="https://github.com/Marcog345.png" width="60" height="60" alt="Marco Antônio Souza Santos"> | **Marco Antônio Souza Santos** | 3DI SESI - 2026 | [@Marcog345](https://github.com/Marcog345) |

---

## 🛠️ Tecnologias Utilizadas

<p align="left">
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java" />
  <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" alt="Spring Boot" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/Apache_NetBeans-1B6AC6?style=for-the-badge&logo=apachenetbeanside&logoColor=white" alt="Apache NetBeans" />
  <img src="https://img.shields.io/badge/VS_Code-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white" alt="VS Code" />
  <img src="https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white" alt="Postman" />
  <img src="https://img.shields.io/badge/Figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white" alt="Figma" />
</p>

- **Linguagens:** Java, JavaScript, HTML5 e CSS3
- **Framework:** Spring Boot
- **Banco de Dados:** MySQL (MySQL Shell)
- **Outras ferramentas:** Apache NetBeans, Visual Studio Code (*Live Server* e *HTML CSS Support*), Postman e Figma

---

## 📂 Estrutura do Repositório

| Pasta / Arquivo | Descrição |
| :--- | :--- |
| [`docs/arquitetura.md`](./docs/arquitetura.md) | Arquitetura e fluxo de funcionamento do sistema |
| [`docs/relatorios/`](./docs/relatorios/) | Dump do banco de dados, protótipo Figma e APK do aplicativo |
| [`src/`](./src/) | Links para os repositórios de Back-End, Front-End e Mobile |
| [`tests/`](./tests/) | Registro de testes e template de acompanhamento de versão (PR) |

---

## 🚀 Como Executar o Projeto

### Pré-requisitos
Certifique-se de ter instalado na máquina:
- **Java (JDK 17+)** e **Apache NetBeans** (Back-End Spring Boot)
- **MySQL** com **MySQL Shell** configurado
- **Visual Studio Code** com as extensões **Live Server** e **HTML CSS Support** (Front-End)

```bash
# Verificar versões instaladas
java -version
mysql --version
```

### Passo a passo
1. **Banco de Dados:** Importe o dump `.sql` disponível em `docs/relatorios/` para o seu servidor MySQL.
2. **Back-End:** Clone o repositório [StreamID-backend-](https://github.com/nicolasv1eir4/StreamID-backend-), abra no **Apache NetBeans**, configure o `application.properties` com as credenciais do MySQL e execute o projeto.
3. **Front-End:** Abra o projeto Front-End no **VS Code**, clique com o botão direito em `index.html` e selecione **Open with Live Server**.
4. **Aplicativo Mobile:** Instale o arquivo `.apk` localizado em `docs/relatorios/` em um dispositivo Android compatível.