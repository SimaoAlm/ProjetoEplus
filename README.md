# Configurador de Soluções de Iluminação LED Personalizadas

Plataforma full-stack desenvolvida para a **EPlus Lighting** no âmbito do estágio curricular na **EntreLED**. Combina um catálogo de produtos de iluminação LED, um **configurador de soluções LED assistido por IA**, geração automática de **orçamentos em PDF** e um **painel de administração** completo para gestão do negócio.

## ✨ Destaques

- **Configurador inteligente de kits LED** — o cliente descreve em linguagem natural o que precisa (ex: *"preciso de iluminar uma cozinha de 4 metros"*) e a IA (Mistral, via SDK da OpenAI) interpreta o pedido e sugere a combinação ideal de fita LED, perfil, fonte de alimentação e acessórios.
- **Geração de orçamentos em PDF** — a partir da configuração escolhida, o sistema gera automaticamente um documento de orçamento profissional e envia por email ao cliente.
- **Painel de administração** — gestão de produtos (fitas LED, perfis, neon flex, controladores, fontes de alimentação, acessórios), utilizadores, permissões e registo de logs de atividade.
- **Autenticação e segurança** — login com JWT em cookies HttpOnly, passwords cifradas com bcrypt, proteção de rotas por role (admin/utilizador), rate limiting nos endpoints sensíveis (incluindo o endpoint de IA) e reCAPTCHA no formulário público.
- **Gestão de imagens na cloud** — upload e otimização de imagens de produtos via Cloudinary.

## 🧱 Arquitetura

Projeto organizado em dois módulos independentes:

ProjetoEplus/
├── backend/     # API REST (Node.js + Express)
└── frontend/    # Interface (React + Vite)

### Backend
- **Node.js + Express** — API REST modular, com rotas dedicadas por domínio (produtos, fitas LED, perfis, neon, controladores, fontes de alimentação, acessórios, configurador, orçamentos, utilizadores, logs).
- **PostgreSQL** — persistência de dados.
- **Mistral AI** — interpretação de pedidos em linguagem natural no configurador.
- **PDFKit** — geração de orçamentos em PDF.
- **Nodemailer / Resend** — envio de emails com o orçamento ao cliente.
- **Cloudinary** — armazenamento e gestão de imagens de produtos.
- **JWT + bcrypt + express-rate-limit + reCAPTCHA** — autenticação e proteção contra abuso.

### Frontend
- **React 19 + Vite** — SPA rápida e modular.
- **React Router** — navegação entre catálogo, páginas de produto, configurador, área de administração e autenticação.
- **React Icons** — iconografia da interface.

## 📸 Screenshots

- **Página inicial**
<img width="1918" height="865" alt="image" src="https://github.com/user-attachments/assets/ba0a01b8-e642-405b-b24d-b7573623a69e" />

- **Catálogo**
<img width="1918" height="862" alt="image" src="https://github.com/user-attachments/assets/67426581-398f-4e67-86b8-be38872c239d" />

- **Configurador sem descrição do problema**
<img width="1918" height="862" alt="image" src="https://github.com/user-attachments/assets/e3d4967c-f826-4cfa-b813-a2816fdafbff" />

- **Configurador com 3 listas de sugestão**
<img width="1918" height="862" alt="image" src="https://github.com/user-attachments/assets/1c31ca15-1a4a-4ec3-ac1c-e9db293b0641" />
<img width="1918" height="860" alt="image" src="https://github.com/user-attachments/assets/dcdbe7cd-9202-41df-8d51-1db36a21d830" />

- **Formulário de pedido de orçamento**
<img width="1918" height="858" alt="image" src="https://github.com/user-attachments/assets/4e21478e-d4f4-408e-aef3-8dcbcdacb10d" />

## 👤 Autor

**Simão Almeida**
Projeto desenvolvido no âmbito do estágio curricular em Engenharia Informática (ESTGV/IPV) na EntreLED, para a marca EPlus Lighting.
