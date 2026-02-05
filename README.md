# 🏥 Sistema Oftalmológico - React + Next.js + WebSocket

Sistema completo de gestão oftalmológica desenvolvido com as tecnologias mais modernas do ecossistema React.

## 🚀 Tecnologias Utilizadas

### Frontend
- **Next.js 14** - Framework React com App Router
- **React 18** - Biblioteca UI
- **TypeScript** - Tipagem estática
- **Tailwind CSS** - Framework CSS utility-first
- **Framer Motion** - Animações fluidas
- **Zustand** - Gerenciamento de estado global
- **Lucide React** - Ícones modernos
- **React Hot Toast** - Notificações elegantes
- **Axios** - Cliente HTTP

### Backend
- **Node.js** - Runtime JavaScript
- **Express** - Framework web
- **Socket.io** - WebSocket em tempo real
- **Multer** - Upload de arquivos
- **UUID** - Geração de IDs únicos

## ✨ Funcionalidades

### 🔐 Autenticação
- Login com usuário/senha
- Login com certificado digital (simulado)
- Sessão persistente com token
- WebSocket conectado ao fazer login

### 📋 Laudos Oftalmológicos
- Criação de laudos completos
- Campos OD/OE separados
- Múltiplos tipos de exames
- Sincronização em tempo real via WebSocket

### 💊 Prescrições Médicas
- Sistema de múltiplos medicamentos
- Dosagem, frequência e duração
- Observações gerais
- Atualização automática para todos os usuários online

### 📸 Galeria de Imagens
- Upload de múltiplas imagens
- Suporte a JPEG, PNG, DICOM
- Filtros por tipo de exame
- Preview e visualização ampliada

### 👥 Gestão de Pacientes
- Cadastro completo
- Busca inteligente
- Histórico de atendimentos

### 📊 Dashboard em Tempo Real
- Estatísticas atualizadas
- Contador de usuários online
- Indicador de conexão WebSocket
- Cards animados

## 📦 Instalação

### 1. Instalar Dependências

```bash
npm install
```

### 2. Iniciar Backend (Servidor WebSocket)

Terminal 1:
```bash
npm run server
```

O servidor iniciará em `http://localhost:4000`

### 3. Iniciar Frontend (Next.js)

Terminal 2:
```bash
npm run dev
```

A aplicação iniciará em `http://localhost:3000`

### 4. Ou Iniciar Tudo de Uma Vez

```bash
npm run dev:all
```

## 🔑 Credenciais de Teste

```
Usuário: admin
Senha: admin123

OU

Usuário: medico@clinica.com
Senha: medico123

OU

Usuário: CRM123456
Senha: 123456
```

## 📁 Estrutura do Projeto

```
sistema-oftalmologia-react/
├── app/                          # App Router do Next.js
│   ├── page.tsx                 # Página de login
│   ├── dashboard/
│   │   └── page.tsx            # Dashboard principal
│   ├── layout.tsx              # Layout global
│   └── globals.css             # Estilos globais
│
├── components/                   # Componentes React
│   ├── auth/                    # Componentes de autenticação
│   ├── dashboard/
│   │   ├── Header.tsx
│   │   └── StatsCards.tsx      # Cards de estatísticas
│   ├── laudos/
│   │   └── LaudosTab.tsx       # Tab de laudos
│   ├── prescricoes/
│   │   └── PrescricoesTab.tsx  # Tab de prescrições
│   ├── imagens/
│   │   └── ImagensTab.tsx      # Tab de imagens
│   └── pacientes/
│       └── PacientesTab.tsx    # Tab de pacientes
│
├── store/                        # Zustand Store
│   └── useStore.ts              # Estado global + WebSocket
│
├── lib/                          # Utilitários
│   └── api.ts                   # Cliente API com Axios
│
├── server/                       # Backend Express
│   └── index.js                 # Servidor + WebSocket
│
├── public/                       # Arquivos estáticos
│   └── uploads/                 # Imagens enviadas
│
├── hooks/                        # Custom hooks
│
├── next.config.js               # Configuração Next.js
├── tailwind.config.js           # Configuração Tailwind
├── tsconfig.json                # Configuração TypeScript
└── package.json                 # Dependências
```

## 🔌 WebSocket - Eventos em Tempo Real

### Eventos do Cliente → Servidor

```javascript
socket.emit('user:login', userData);
socket.emit('laudo:created', laudo);
socket.emit('prescricao:created', prescricao);
socket.emit('imagem:uploaded', imagem);
socket.emit('paciente:created', paciente);
```

### Eventos do Servidor → Cliente

```javascript
socket.on('users:update', (data) => { /* atualizar contadores */ });
socket.on('laudo:new', (laudo) => { /* novo laudo criado */ });
socket.on('prescricao:new', (prescricao) => { /* nova prescrição */ });
socket.on('imagem:new', (imagem) => { /* nova imagem */ });
socket.on('paciente:new', (paciente) => { /* novo paciente */ });
```

## 🎨 Design System

### Cores Principais
```css
--primary: #0a4d68      /* Azul escuro */
--primary-light: #088395 /* Azul médio */
--accent: #05bfdb        /* Azul claro */
```

### Componentes Tailwind Customizados
- `.btn-primary` - Botão principal com gradiente
- `.btn-secondary` - Botão secundário
- `.input-field` - Campo de entrada estilizado
- `.card` - Card com sombra
- `.stat-card` - Card de estatística animado
- `.badge` - Badge colorido
- `.modal-overlay` - Overlay de modal

## 🔐 API Endpoints

### Autenticação
- `POST /api/auth/login` - Login com credenciais
- `POST /api/auth/certificado` - Login com certificado

### Laudos
- `GET /api/laudos` - Listar todos
- `POST /api/laudos` - Criar novo
- `GET /api/laudos/:id` - Buscar por ID
- `DELETE /api/laudos/:id` - Deletar

### Prescrições
- `GET /api/prescricoes` - Listar todas
- `POST /api/prescricoes` - Criar nova
- `GET /api/prescricoes/:id` - Buscar por ID

### Imagens
- `GET /api/imagens?tipo=OCT` - Listar (com filtro)
- `POST /api/imagens` - Upload (multipart/form-data)
- `GET /api/imagens/:id` - Buscar por ID

### Pacientes
- `GET /api/pacientes?busca=Maria` - Listar (com busca)
- `POST /api/pacientes` - Criar novo
- `GET /api/pacientes/:id/historico` - Histórico completo

### Estatísticas
- `GET /api/stats` - Estatísticas gerais
- `GET /api/health` - Health check

## 🎯 Próximos Passos (Roadmap)

### Implementações Recomendadas

1. **Banco de Dados**
   - Integrar MongoDB ou PostgreSQL
   - Persistência real de dados
   - Migrations e seeds

2. **Autenticação Completa**
   - JWT real
   - Refresh tokens
   - Certificado digital real (ICP-Brasil)
   - 2FA

3. **Upload de Arquivos**
   - AWS S3 ou similar
   - Compressão de imagens
   - Thumbnails automáticos

4. **Relatórios e PDFs**
   - Geração de laudos em PDF
   - Impressão de prescrições
   - Export de dados

5. **Notificações**
   - Push notifications
   - Email notifications
   - SMS para pacientes

6. **Dashboard Avançado**
   - Gráficos e analytics
   - Relatórios personalizados
   - Exportação de dados

7. **Mobile App**
   - React Native
   - Compartilhar código com web

## 🛠️ Desenvolvimento

### Adicionar Novo Componente

```typescript
// components/exemplo/MeuComponente.tsx
'use client';

import { useStore } from '@/store/useStore';

export default function MeuComponente() {
  const { user } = useStore();
  
  return (
    <div className="card">
      <h2>Olá, {user?.nome}!</h2>
    </div>
  );
}
```

### Adicionar Nova Rota API

```javascript
// server/index.js
app.get('/api/nova-rota', (req, res) => {
  res.json({ message: 'Funcionando!' });
});
```

### Adicionar Novo Evento WebSocket

```typescript
// store/useStore.ts
socket.on('novo:evento', (data) => {
  // Atualizar estado
  set({ novosDados: data });
});
```

## 📱 Responsividade

O sistema é totalmente responsivo e funciona em:
- 📱 Mobile (320px+)
- 📱 Tablet (768px+)
- 💻 Desktop (1024px+)
- 🖥️ Large Desktop (1440px+)

## ⚡ Performance

- **Code Splitting** automático do Next.js
- **Lazy Loading** de componentes
- **Otimização de imagens** com next/image
- **Caching** inteligente
- **WebSocket** eficiente

## 🔒 Segurança

⚠️ **IMPORTANTE**: Este é um projeto de demonstração. Para produção:

- [ ] Implementar autenticação JWT real
- [ ] Criptografar senhas com bcrypt
- [ ] Validar todos os inputs (backend e frontend)
- [ ] Implementar rate limiting
- [ ] Configurar CORS adequadamente
- [ ] Usar HTTPS obrigatório
- [ ] Sanitizar queries SQL/NoSQL
- [ ] Implementar CSRF protection
- [ ] Logs de auditoria
- [ ] Backup automático
- [ ] Monitoramento e alertas

## 📝 Scripts Disponíveis

```bash
npm run dev          # Inicia Next.js em modo dev
npm run build        # Build para produção
npm run start        # Inicia Next.js em produção
npm run server       # Inicia apenas o backend
npm run dev:all      # Inicia backend + frontend
```

## 🐛 Troubleshooting

### Porta já em uso
```bash
# Matar processo na porta 3000
npx kill-port 3000

# Matar processo na porta 4000
npx kill-port 4000
```

### WebSocket não conecta
1. Verificar se o backend está rodando na porta 4000
2. Verificar console do navegador para erros
3. Verificar CORS no servidor

### Imagens não aparecem
1. Verificar se a pasta `/public/uploads` existe
2. Verificar permissões da pasta
3. Verificar URL das imagens no console

## 📄 Licença

Este é um projeto de demonstração para fins educacionais.

## 🤝 Contribuindo

Para contribuir com o projeto:

1. Fork o repositório
2. Crie uma branch (`git checkout -b feature/NovaFuncionalidade`)
3. Commit suas mudanças (`git commit -m 'Adiciona nova funcionalidade'`)
4. Push para a branch (`git push origin feature/NovaFuncionalidade`)
5. Abra um Pull Request

## 📞 Suporte

Para dúvidas ou sugestões, abra uma issue no repositório.

---

**Desenvolvido com ❤️ para a área de Oftalmologia**

🚀 **Stack**: React + Next.js + TypeScript + WebSocket + Tailwind CSS
