# 💰 Dashboard Financeiro

Sistema moderno de gestão financeira com visualizações em tempo real, suporte a grupos de usuários e persistência de dados.

## 🚀 Deploy no Vercel

### Configuração das Variáveis de Ambiente

Para que o dashboard funcione corretamente no Vercel, você precisa configurar as seguintes variáveis de ambiente:

1. **Acesse o Dashboard do Vercel**
   - Vá para [vercel.com](https://vercel.com)
   - Selecione seu projeto

2. **Configure as Variáveis de Ambiente**
   - Vá em `Settings` > `Environment Variables`
   - Adicione as seguintes variáveis:

   ```
   VITE_SUPABASE_URL=https://seu-projeto.supabase.co
   VITE_SUPABASE_ANON_KEY=sua-chave-anonima-aqui
   ```

3. **Valores do Supabase**
   - Acesse seu projeto no [Supabase Dashboard](https://supabase.com/dashboard)
   - Vá em `Settings` > `API`
   - Copie a `URL` e a `anon public key`

4. **Redeploy**
   - Após adicionar as variáveis, faça um novo deploy
   - O sistema detectará automaticamente as configurações

### ✅ Verificação de Funcionamento

O dashboard possui verificações automáticas que mostram:
- ✅ Variáveis de ambiente configuradas
- ✅ Conectividade com Supabase
- ✅ Dados carregados com sucesso

Se algo não estiver funcionando, verifique o console do navegador para logs detalhados.

## 🎨 Recursos Implementados

### ✨ Calendário Moderno
- Design futurista com gradientes e animações
- Seleção única e por período
- Hover effects e transições suaves
- Totalmente responsivo

### 📊 Gráficos Aprimorados
- Gráfico de rosca para despesas por categoria
- Comparação entre Adriel e Larissa
- Tooltips informativos com percentuais
- Dados em tempo real

### 🔧 Configuração Robusta do Supabase
- Detecção automática de ambiente (desenvolvimento/produção)
- Fallback para dados locais quando offline
- Logs detalhados para debugging
- Timeout otimizado para Vercel (15s)

## 🛠️ Desenvolvimento Local

```bash
# Instalar dependências
npm install

# Executar em desenvolvimento
npm run dev

# Build para produção
npm run build
```

## 📱 Funcionalidades

- 💰 Gestão de receitas e despesas
- 👥 Sistema de grupos de usuários
- 📊 Visualizações interativas com gráficos
- 🏷️ Categorização com emojis
- 📅 Filtros por data e período
- 💾 Persistência local de dados
- 🔄 Compartilhamento entre usuários do mesmo grupo
- 🌙 Design dark mode futurista
- 📱 Totalmente responsivo

## 👥 Grupos de Usuários

- **Grupo 1:** adriel e larissa (compartilham transações)
- **Grupo 2:** murilo e zayra (compartilham transações)
- Dados isolados entre grupos para privacidade

## 🔒 Segurança

- Autenticação via Supabase Auth
- RLS (Row Level Security) configurado
- Variáveis de ambiente seguras
- Headers CORS apropriados

---

**Desenvolvido com ❤️ para Larissa & Adriel**