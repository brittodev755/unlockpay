# UnlockPay - Sistema de Pagamentos

## 💳 Descrição
Sistema completo de pagamentos desenvolvido em Laravel com Inertia.js e Vue.js, integrado com MercadoPago e documentação Swagger.

## 🚀 Tecnologias Utilizadas
- **Backend**: Laravel 12.0 (PHP 8.2+)
- **Frontend**: Vue.js 3.3, Inertia.js 2.0
- **Styling**: TailwindCSS 3.4
- **Pagamentos**: MercadoPago SDK
- **API**: Swagger/OpenAPI Documentation
- **Autenticação**: Laravel Jetstream, Sanctum
- **Build**: Vite 6.0
- **Containerização**: Docker

## 📦 Instalação

### Pré-requisitos
- PHP 8.2+
- Composer
- Node.js & NPM
- MySQL/PostgreSQL
- Docker (opcional)

### Instalação Local
```bash
# Clone o repositório
git clone <repository-url>
cd unlockpay

# Instale dependências PHP
composer install

# Instale dependências Node.js
npm install

# Configure o ambiente
cp .env.example .env
php artisan key:generate

# Configure o banco de dados
php artisan migrate

# Compile assets
npm run build

# Inicie o servidor
php artisan serve
```

### Instalação com Docker
```bash
# Build da imagem
docker build -t unlockpay .

# Execute o container
docker run -p 8000:8000 unlockpay
```

## 🎯 Funcionalidades
- **Processamento de Pagamentos**: Integração completa MercadoPago
- **SPA**: Single Page Application com Inertia.js
- **API REST**: Documentação Swagger automática
- **Dashboard**: Interface moderna e responsiva
- **Autenticação**: Sistema completo com Jetstream
- **Webhooks**: Processamento de notificações
- **Relatórios**: Análise de transações
- **Multi-tenant**: Suporte a múltiplos clientes

## 🔧 Configuração
1. **Banco de Dados**: Configure no `.env`
2. **MercadoPago**: Configure credenciais da API
3. **Swagger**: Acesse `/api/documentation`
4. **Inertia**: Configure SSR se necessário

## 📊 API Documentation
- **Swagger UI**: `/api/documentation`
- **JSON Schema**: `/api/documentation.json`
- **Postman**: Importe a collection da API

## 🔒 Segurança
- **Sanctum**: Autenticação API segura
- **CSRF**: Proteção contra ataques
- **Validation**: Validação rigorosa de dados
- **Encryption**: Dados sensíveis criptografados

## 💰 Pagamentos Suportados
- **MercadoPago**: PIX, Cartão, Boleto
- **Webhooks**: Notificações automáticas
- **Refunds**: Estornos automatizados
- **Subscriptions**: Pagamentos recorrentes

## 🛠️ Desenvolvimento
```bash
# Desenvolvimento frontend
npm run dev

# Watch de mudanças
npm run watch

# Testes
php artisan test

# Logs
php artisan pail
```

## 🤝 Contribuição
Contribuições são bem-vindas! Abra uma issue ou envie um pull request.

## 📄 Licença
MIT License