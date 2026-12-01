# 🎮 Meu Backlog

Uma biblioteca pessoal de jogos **100% offline** para Windows, feita para organizar seu backlog, registrar horas jogadas, escrever reviews, montar listas personalizadas e gerar Stories em 4K para compartilhar — sem depender de servidores externos ou contas online.

## ✨ Principais Recursos

- **📚 Catálogo Completo & Filtros Inteligentes:** Organize seus jogos por status (*Jogando*, *Na Fila*, *Zerado*, *100% / Platinado*, *Lista de Desejos*, *Pausado* e *Abandonado*), plataforma, gênero, favoritos e busca instantânea, com visualização em **Grade** ou **Tabela**.
- **🎨 7 Temas Autênticos + Temas Personalizados (`.json`):**
  - Temas integrados com fontes e UI dedicadas: **Escuro**, **Claro**, **Hades**, **Xenoblade Chronicles**, **Kingdom Hearts**, **Metal Gear Solid 2** e **Final Fantasy XV**.
  - Crie, importe e exporte seus próprios temas em JSON na pasta `temas/`.
- **📸 Gerador de Story em 4K (`2160×3840`):** Crie cards verticais em alta definição inspirados no estilo editorial do YourGamerProfile, com brilho ambiente extraído da capa, avatar no topo, nota em estrelas, badge de status, tempo jogado (`XXh XXm`), plataforma e datas de início/conclusão.
- **✍️ Diário & Leitor Editorial de Reviews:** Escreva análises completas e leia em modo editorial dedicado com banner e capa do jogo.
- **📋 Listas Personalizadas:** Crie rankings e coleções (ex.: *Top RPGs*, *Jogos do Ano*) com visualização em grade ou lista e reordenação rápida.
- **🖼️ Galeria de Prints:** Salve capturas de tela (inclusive colando direto com `Ctrl+V`), vincule aos seus jogos e filtre favoritos.
- **📊 Estatísticas Detalhadas:** Distribuição de notas, gêneros e plataformas mais jogados, total de horas e jogos zerados por ano.
- **🔌 Integrações Opcionais:**
  - **IGDB:** Busca automática de jogos, capas e banners em alta resolução (usando suas próprias chaves gratuitas da Twitch/IGDB).
  - **Extensão YGP (`extensao-ygp/`):** Sincronize sua biblioteca, reviews e listas do *YourGamerProfile* em 1 clique.
- **💾 100% Offline & Portátil:** Todos os seus dados ficam salvos localmente em um banco `SQLite` (`games.db`) na mesma pasta do executável, com exportação e importação de backup em `.json`.

## 🚀 Como Usar (Windows)

1. Baixe a versão mais recente na aba **Releases** (`Meu-Backlog-Distribuivel.zip`).
2. Extraia o arquivo `.zip` em uma pasta de sua preferência.
3. Execute o **`MeuBacklog.exe`**.
4. Na primeira abertura, a tela de **Menu Inicial & Configuração** permitirá definir seu nome, tema inicial e importar um backup ou começar do zero.

## 🧩 Extensão do Navegador (Opcional — Sincronização YGP)

1. Abra `edge://extensions` (Edge) ou `chrome://extensions` (Chrome).
2. Ative o **Modo do Desenvolvedor**.
3. Clique em **Carregar sem pacote** e selecione a pasta `extensao-ygp/`.
4. Com o `MeuBacklog.exe` aberto, acesse seu perfil no YourGamerProfile e clique no ícone da extensão para sincronizar.

## 🛠️ Tecnologias Utilizadas

- **Backend & Desktop:** Python 3, `http.server`, SQLite, `pywebview`, PyInstaller
- **Frontend:** HTML5, CSS3 (variáveis de tema & fontes offline embarcadas), JavaScript (Canvas 2D 4K)
- **Extensão:** Manifest V3 (Chrome / Edge)

## 📄 Licença

Este projeto é de código aberto. Sinta-se à vontade para usar, modificar e compartilhar!
