# Arquitetura do Sistema — StreamID

## 1. Visão Geral
O **StreamID** adota uma arquitetura cliente-servidor voltada para gestão e exibição automatizada de mídia indoor (*Digital Signage*). A plataforma separa o gerenciamento de conteúdo (Painel Web) da camada de regras de negócio e persistência (API REST em Spring Boot + MySQL), permitindo que qualquer tela compatível reproduza playlists de imagens e vídeos de maneira contínua por meio de um link dedicado.

## 2. Componentes do Sistema
- **Front-End (Painel Web & Player):** Construído com **HTML5, CSS3 e JavaScript**, oferece a interface para autenticação do usuário, upload de mídias, montagem de playlists e a tela de exibição automática em tela cheia.
- **Back-End (API REST):** Desenvolvido em **Java com Spring Boot** (IDE Apache NetBeans), gerencia contas de usuários, armazenamento/referência de arquivos de mídia, criação de playlists e geração dos links exclusivos de reprodução.
- **Banco de Dados:** **MySQL** (gerenciado via MySQL Shell), responsável por armazenar usuários, metadados das mídias (imagens e vídeos), playlists e identificadores únicos dos links de reprodução.
- **Testes e Prototipação:** **Postman** para validação das rotas da API e **Figma** para definição do design das telas.

## 3. Fluxo de Funcionamento
1. **Acesso e Gestão:** O usuário acessa o painel web com sua conta.
2. **Upload e Curadoria:** No painel, ele anexa arquivos de **imagens ou vídeos** e monta uma **playlist** na ordem desejada.
3. **Persistência e Vínculo:** O Front-End envia os dados para a API **Spring Boot**, que salva a playlist vinculada à conta do usuário no banco **MySQL**.
4. **Geração do Link Exclusivo:** O Back-End gera um **link único de reprodução** associado àquela playlist.
5. **Reprodução Automática:** Ao abrir esse link na televisão do shopping, navegador ou aplicativo, o player carrega automaticamente os itens da playlist e inicia a reprodução contínua, sem necessidade de intervenção manual.