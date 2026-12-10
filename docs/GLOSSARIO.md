# Dicionário de Bolso — Termos Técnicos em Português Claro (`GLOSSARIO.md`)

Usar a palavra certa ajuda a IA a entender exatamente o que você quer já na primeira tentativa — economizando cota e evitando retrabalho. Sempre que aparecer um termo novo durante o projeto, você também pode perguntar no chat: `/btw o que significa <termo>?`.

*(Este arquivo é para consulta sua; a IA não o carrega automaticamente em toda mensagem.)*

---

## 1. Telas e Interface

| Termo | O que significa na prática |
| :--- | :--- |
| **Sidebar** | Barra lateral de menu (geralmente à esquerda, com ícones e links das páginas). |
| **Navbar / Topbar** | Barra fixa no topo da tela (onde ficam logo, busca, notificações e perfil). |
| **Modal / Popup** | Janela que abre por cima da tela atual para confirmar algo ou preencher um formulário rápido. |
| **Toast** | Aviso rápido que aparece no canto da tela por alguns segundos (ex.: *"Salvo com sucesso!"*). |
| **Card** | Cartão/bloco visual que agrupa uma informação (ex.: resumo de vendas, perfil de cliente). |
| **Dashboard** | Painel principal com números, gráficos e indicadores resumidos. |
| **Responsivo** | Tela que se adapta bem tanto no computador quanto no celular sem cortar botões. |
| **Dark Mode** | Tema escuro da interface para descansar a vista. |

---

## 2. Dados e Funcionalidades

| Termo | O que significa na prática |
| :--- | :--- |
| **CRUD** | As 4 operações básicas de qualquer sistema: **C**riar, **L**er/Listar, **E**ditar e **E**xcluir. |
| **JSON** | Formato simples de texto para guardar dados ou configurações (pares de chave e valor). |
| **SQLite vs. PostgreSQL** | Bancos de dados. **SQLite** é um arquivo único no seu computador (ótimo para começar); **PostgreSQL** é um servidor robusto para vários usuários simultâneos. |
| **Soft Delete** | "Apagar" um registro só escondendo da tela (`ativo = falso`) em vez de destruir os dados do banco. |
| **Upload / Anexo** | Enviar um arquivo (foto, PDF, planilha) do seu computador para o sistema. |
| **Exportação (CSV / PDF)** | Baixar dados da tela em planilha (`CSV`) ou documento pronto para imprimir (`PDF`). |

---

## 3. Usuários e Segurança

| Termo | O que significa na prática |
| :--- | :--- |
| **Login / Sessão** | Autenticação do usuário com senha e a "lembrança" de que ele continua conectado. |
| **Permissões / RBAC** | Regras que definem o que cada perfil pode ver ou fazer (ex.: *Admin* vs. *Usuário comum*). |
| **`.env`** | Arquivo secreto (ignorado pelo Git) onde ficam senhas, tokens e chaves de API — nunca vai para o GitHub. |
| **Logs** | Diário técnico onde o sistema anota o que aconteceu e os detalhes de qualquer erro. |

---

## 4. Construção, Versões e IA

| Termo | O que significa na prática |
| :--- | :--- |
| **Frontend vs. Backend** | **Frontend** é a tela que a pessoa vê e clica; **Backend** é o motor nos bastidores que processa regras e salva dados. |
| **API** | A "ponte" por onde o Frontend conversa com o Backend ou com serviços externos (WhatsApp, pagamentos, IA). |
| **Git / Commit** | Um "save game" do seu código. Cada `commit` grava um ponto seguro para voltar atrás se algo quebrar. |
| **Build** | Processo de empacotar e preparar o código para rodar em produção. |
| **Deploy** | Colocar o site ou sistema no ar na internet (hospedagem/servidor). |
| **Rollback** | Voltar o sistema para uma versão anterior que funcionava. Código volta fácil via Git; banco de dados exige backup/cuidado. |
| **KV Cache** | Memória de curto prazo da IA que dá ~95% de desconto quando o início do chat não muda. |
| **MCP** | Conector que dá ferramentas extras para a IA (ex.: GitHub, navegador, banco de dados). |
| **Skill** | Receita passo a passo que a IA só carrega quando precisa executar aquela tarefa específica. |
