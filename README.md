Frontend (React + Vite + TypeScript)

Instalação e execução:

1. Entre em `frontend`:

   cd frontend

2. Instale dependências:

   npm install

3. Rode em dev:

   npm run dev

Configurar API quando usar ngrok:

- Defina a variável de ambiente VITE_API_URL com a URL do ngrok (ex: https://abcd-1234.ngrok.io) quando iniciar o frontend.

No Windows cmd.exe você pode executar:

set VITE_API_URL=https://abcd-1234.ngrok.io && npm run dev
