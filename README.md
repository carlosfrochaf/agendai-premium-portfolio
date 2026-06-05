
# agendai-premium-portfolio
Repositório privado — sistema em produção com dados reais de clientes e faturamento. Código-fonte disponível mediante solicitação direta.
# Agendaí Premium 💈✂️

🌐 **Demo ao vivo:** [agenda-ai-sigma-eight.vercel.app](https://agenda-ai-sigma-eight.vercel.app)

---

## 📌 Sobre o Projeto

**PWA mobile-first** de alto padrão para agendamento de horários, gestão de fidelidade, vendas de produtos e controle financeiro de barbearias e salões premium.

O sistema foi arquitetado sob o conceito **White-Label**: nome, imagens, serviços, profissionais e paleta de cores são configuráveis por um único arquivo (`config.js`), tornando o produto replicável para qualquer estabelecimento sem alterar o código-fonte.

---

## 🚀 Funcionalidades

### 🗓️ Wizard de Agendamento Inteligente
Fluxo passo a passo para o cliente selecionar serviço (por categoria), profissional, data e horário disponível. O cliente revisa tudo em um resumo antes de confirmar, inserindo apenas nome, WhatsApp e e-mail.

### 📲 Notificações via WhatsApp
- **Redirect gratuito:** ao confirmar, o app abre automaticamente o WhatsApp com a mensagem de solicitação direcionada ao número da barbearia.
- **Alertas administrativos:** barbeiros enviam com um clique mensagens de confirmação, cancelamento ou conclusão direto para o cliente.
- **Pronto para API SaaS:** arquitetura preparada para integração com Evolution API, Z-API, Z-PRO e similares para disparos automáticos em background.

### 🌟 Clube de Fidelidade Premium
Cartão de selos digital onde o cliente acumula estrelas douradas a cada corte finalizado. Ao atingir 10 selos, o sistema libera 1 corte premium gratuito. O incremento e resgate são calculados de forma **atômica no banco**, prevenindo race conditions. O módulo inteiro pode ser ativado ou desativado via `config.js`.

### 📦 Vitrine E-Commerce & Estoque
- Aba de loja integrada para compra e reserva de produtos.
- **Prevenção absoluta de estoque negativo** no checkout e no ajuste manual.
- **Extrato de auditoria** com histórico completo de entradas e saídas (data, hora, quantidade, motivo).
- Limpeza de histórico protegida por dupla confirmação textual (obriga digitar `"APAGAR"`).

### 💰 Painel do Administrador
| Módulo | Funcionalidade |
|---|---|
| Gestão de Equipe | Cadastro e exclusão de colaboradores em tempo real |
| Agenda Geral | Central de reservas com status (Pendente / Confirmado / Concluído / Cancelado) |
| Fluxo de Caixa | Lançamento de receitas e despesas com dashboard de saldo líquido em tempo real |

### 📱 Instalação PWA Facilitada
Modal elegante com `backdrop-filter` convidando o cliente a instalar o app, com instruções separadas para Android (Chrome) e iOS (Safari). O card se oculta automaticamente se o usuário já estiver no modo standalone (app instalado).

---

## 🛠️ Stack Técnica

```
Estrutura        →  HTML5 Semântico + Vanilla JavaScript (SPA modular)
Estilização      →  CSS3 customizado + TailwindCSS (variáveis de tema)
Banco & Auth     →  Google Firebase (Firestore Compat v10 + Authentication)
Cache Offline    →  Service Worker nativo (sw.js)
Hospedagem       →  Vercel (CI/CD automático via GitHub)
```

---

## 🔒 Segurança e Arquitetura

**Híbrido Firestore + LocalStorage:** dados sincronizados em nuvem com fallback transparente para offline — o app funciona mesmo sem conexão.

**Security Rules:** `firestore.rules` configurado de forma restritiva, separando as permissões de clientes, barbeiros e proprietário. Operações financeiras são reservadas exclusivamente ao owner.

**Autenticação unificada (Firebase Auth):** login centralizado para todos os perfis de usuário sob a mesma interface.

**Isolamento de credenciais:** `serviceAccountKey.json` no `.gitignore` — credenciais administrativas fora do código versionado.

**Prevenção de CORS Script Errors:** monitoramento global de erros configurado para ignorar ruídos de extensões de browser e menus nativos (ex: menu de compartilhamento do iOS).

---

## 📐 Decisões de Arquitetura

**Por que Vanilla JS e não React/Next.js?**
O projeto precisava funcionar como PWA estático hospedado na Vercel sem build step, com carregamento instantâneo em conexões móveis lentas. JavaScript puro modular entrega isso sem overhead de bundler, mantendo o Lighthouse score alto.

**Por que White-Label via `config.js`?**
A intenção desde o início foi criar um produto replicável. Um único arquivo de configuração permite instanciar o sistema para um novo cliente em minutos, sem duplicar código — o mesmo princípio de produtos SaaS, aplicado a uma arquitetura estática.

**Por que Firebase Firestore?**
Tempo real nativo sem WebSocket manual, autenticação integrada, e regras de segurança declarativas no próprio banco. Para um SPA sem backend dedicado, elimina a necessidade de uma API REST separada.

---

## 📁 Estrutura Geral

```
/
├── src/
│   └── assets/         # Ícones e imagens do PWA
├── scripts/            # Scripts administrativos
├── config.js           # Configuração White-Label (nome, cores, serviços)
├── index.html          # Entry point do SPA
├── sw.js               # Service Worker (cache offline)
├── manifest.json       # Manifesto PWA
├── firebase.json       # Configuração de deploy Firebase
└── firestore.rules     # Regras de segurança do banco
```

---

## 👨‍💻 Autor

**Carlos Ferreira Rocha Filho**
Estudante de Ciência da Computação (UNA, 2023–2027) · 

[![GitHub](https://img.shields.io/badge/GitHub-carlosfrochaf-181717?style=flat&logo=github)](https://github.com/carlosfrochaf)

---

> *Código-fonte disponível para avaliação técnica mediante solicitação direta.*
