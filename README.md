# Dashboard de Captação — Workshop Por Trás da Caneta

Dashboard integrado com **Meta Ads API** + **Google Analytics 4**, com deploy no Netlify.

---

## Estrutura do projeto

```
dashboard-lancamento/
├── public/
│   └── index.html          ← frontend do dashboard
├── netlify/
│   └── functions/
│       ├── meta.js          ← função serverless Meta Ads
│       └── ga4.js           ← função serverless GA4
├── netlify.toml             ← config do Netlify
├── package.json
└── README.md
```

---

## Deploy no Netlify (passo a passo)

### 1. Suba o projeto no GitHub

1. Crie um repositório no [github.com](https://github.com) (pode ser privado)
2. Faça upload desta pasta inteira

### 2. Conecte ao Netlify

1. Acesse [app.netlify.com](https://app.netlify.com)
2. Clique em **"Add new site" → "Import an existing project"**
3. Escolha o repositório do GitHub
4. Em **Build settings**, deixe assim:
   - Publish directory: `public`
   - Build command: *(deixe vazio)*
5. Clique em **Deploy site**

### 3. Configure as variáveis de ambiente

No Netlify: **Site configuration → Environment variables → Add variable**

| Variável | Onde pegar | Exemplo |
|---|---|---|
| `META_ACCESS_TOKEN` | Meta Business Suite → Configurações → Usuários do sistema → Gerar token | `EAABsbCS...` |
| `META_AD_ACCOUNT_ID` | Meta Ads Manager → URL da conta | `act_1234567890` |
| `GA4_PROPERTY_ID` | GA4 → Admin → Propriedade → ID da propriedade | `123456789` |
| `GA4_SERVICE_ACCOUNT_JSON` | Google Cloud → IAM → Contas de serviço (ver abaixo) | `{"type":"service_account",...}` |
| `CAPTURE_PAGE_PATH` | Caminho da sua página de captura | `/inscricao` |

### 4. Como gerar o token do Meta Ads

1. Acesse [business.facebook.com](https://business.facebook.com)
2. Vá em **Configurações → Usuários do sistema**
3. Crie um usuário do sistema (Admin)
4. Clique em **Gerar novo token**
5. Selecione o app e as permissões: `ads_read`, `read_insights`
6. Copie o token gerado

### 5. Como gerar a chave do Google Analytics 4

1. Acesse [console.cloud.google.com](https://console.cloud.google.com)
2. Crie um projeto (ou use um existente)
3. Ative a **Google Analytics Data API**
4. Vá em **IAM & Admin → Contas de serviço**
5. Crie uma conta de serviço
6. Gere uma chave JSON → faça download
7. No GA4: **Admin → Gerenciamento de acesso à propriedade → Adicionar usuário**
   - E-mail: o e-mail da conta de serviço criada
   - Função: Leitor
8. Cole o conteúdo inteiro do JSON na variável `GA4_SERVICE_ACCOUNT_JSON`

### 6. Faça redeploy

Após adicionar as variáveis, vá em **Deploys → Trigger deploy**.

---

## Metas configuradas no dashboard

| Métrica | Meta |
|---|---|
| Leads | 714 (mínimo) |
| Orçamento | R$ 5.000 |
| CPL | R$ 5 a R$ 8 |
| CTR | acima de 1,5% |
| Taxa de conversão da página | 30% a 50% |

---

## Atualização automática

O dashboard atualiza sozinho a cada **5 minutos**. Você também pode clicar em **↻ Atualizar** a qualquer momento.
