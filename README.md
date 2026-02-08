# 🎓 Jovens Programadores | UFU - Projeto de Extensão

![Status do Projeto](https://img.shields.io/badge/Status-Em_Desenvolvimento-blue)
![Licença](https://img.shields.io/badge/Licença-MIT-green)
![Versão](https://img.shields.io/badge/Versão-1.0.0-orange)

Bem-vindo ao repositório oficial do website do **Jovens Programadores**, um projeto de extensão da **Universidade Federal de Uberlândia (UFU)** dedicado a oferecer cursos gratuitos de tecnologia para a comunidade e alunos do ensino básico.

---

## 📋 Tabela de Conteúdos

* [Sobre o Projeto](#-sobre-o-projeto)
* [Tecnologias Utilizadas](#-tecnologias-utilizadas)
* [Estrutura de Arquivos](#-estrutura-de-arquivos)
* [Funcionalidades](#-funcionalidades-de-destaque)
* [Como Executar](#-como-executar)
* [Contribuição](#-contribuição)
* [Licença](#-licença)

---

## 🚀 Sobre o Projeto

Este website serve como a principal plataforma de divulgação, inscrição e informação para o projeto. Ele foi desenvolvido com foco em **Modernidade**, **Acessibilidade** e **Interatividade**, utilizando tecnologias web atuais para atrair o público jovem.

O site apresenta uma estrutura multipágina (fragmentada) para facilitar a navegação e o compartilhamento de cursos específicos, sem a complexidade de frameworks pesados.

## 🛠️ Tecnologias Utilizadas

O projeto foi construído utilizando uma stack leve e performática, sem necessidade de *build tools* complexos:

* ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) **HTML5 Semântico:** Estrutura base acessível.
* ![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white) **Tailwind CSS:** Framework utilitário via CDN para estilização rápida.
* ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) **Swiper.js:** Biblioteca para sliders e carrosséis táteis.
* ![Google](https://img.shields.io/badge/Model_Viewer-4285F4?style=flat-square&logo=google&logoColor=white) **Model Viewer:** Componente web para renderização de objetos 3D (`.glb`).
* **Lucide Icons:** Ícones vetoriais leves.
* **Google Fonts:** Tipografias *Inter* e *Space Grotesk*.

## 📂 Estrutura de Arquivos

O projeto está organizado em arquivos HTML individuais para facilitar a manutenção e o deploy estático:

| Arquivo | Descrição |
| :--- | :--- |
| `index.html` | **Página Inicial.** Visão geral, estatísticas e parceiros. |
| `resultados.html` | **Área do Candidato.** Editais e listas de aprovados. |
| `robotica.html` | Curso de **Robótica** (com modelo 3D de robô e timeline). |
| `python.html` | Curso de **Python** (com modelo 3D de bot e ementa). |
| `desenvolvimento-site.html` | Curso de **Web Design** (com modelo 3D de astronauta). |
| `tech-kids.html` | Curso **Tech Kids** (lógica lúdica para crianças). |
| `educa-game.html` | Curso **Educa Game** (criação de jogos com Scratch). |
| `educa-game-plus.html` | Curso **Educa Game+** (desenvolvimento avançado). |
| `english-lab.html` | Curso **EnglishLab** (inglês técnico para TI). |

## ✨ Funcionalidades de Destaque

1.  **🧊 Modelos 3D Interativos:**
    As páginas principais dos cursos possuem modelos 3D (`.glb`) manipuláveis, permitindo rotação e zoom diretamente no navegador.

2.  **🎭 Animações de Entrada:**
    Elementos surgem suavemente na tela (`fade-in-up`) utilizando *Intersection Observers*.

3.  **👆 Galeria "Drag-to-Scroll":**
    Sliders de projetos que permitem navegação por arraste (mouse ou touch), simulando aplicativos nativos.

4.  **📱 Design Responsivo:**
    Layout fluido que se adapta perfeitamente a desktops, tablets e smartphones.

## 📦 Como Executar

Como é um site estático, não é necessário instalar dependências (Node.js, Python, etc) para visualizá-lo.

1.  **Clone o repositório:**
    ```bash
    git clone [https://github.com/seu-usuario/jovens-programadores-ufu.git](https://github.com/seu-usuario/jovens-programadores-ufu.git)
    ```

2.  **Abra a pasta:**
    Navegue até o diretório do projeto.

3.  **Execute:**
    Basta abrir o arquivo `index.html` em qualquer navegador moderno (Chrome, Firefox, Edge).

> **⚠️ Nota Importante:**
> Para que os **modelos 3D** carreguem corretamente, alguns navegadores podem exigir que o site seja servido através de um servidor local (devido a políticas de CORS para arquivos locais `file://`).
>
> Se os modelos não aparecerem, use uma extensão como **"Live Server"** no VS Code ou rode este comando na pasta:
> ```bash
> python -m http.server
> ```

## 🤝 Contribuição

Este é um projeto acadêmico de extensão. Sugestões e Pull Requests são bem-vindos!

1.  Faça um Fork do projeto
2.  Crie uma Branch para sua Feature (`git checkout -b feature/IncrívelFeature`)
3.  Faça o Commit (`git commit -m 'Add: IncrívelFeature'`)
4.  Faça o Push (`git push origin feature/IncrívelFeature`)
5.  Abra um Pull Request

## 📄 Licença

Este projeto é desenvolvido para fins educacionais e de extensão da **Universidade Federal de Uberlândia**.