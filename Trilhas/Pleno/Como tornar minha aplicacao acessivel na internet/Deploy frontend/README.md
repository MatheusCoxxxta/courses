Nessa seção vamos passar por deploy de aplicações frontend utilizando AWS Amplify. Temos soluções mais óbvias e fáceis como Vercel, Netlify, mas considero importante uma desenvolvedora pleno conseguir lidar com provisionamento mínimo de recursos, além de pormenores técnicos que são abstraídos pelas provedoras citadas: definição de domínio, segurança, além de que com Amplify conseguimos aprender com um recurso muito difundido no mercado.

Para sincronizar nosso código com o Amplify usaremos a integração com GitHub, o que facilita muito nossa etapa de entrega de software, mas traz alguns pontos de atenção:

## Variáveis de Ambiente

Variáveis de ambiente permitem configurar comportamentos diferentes conforme o ambiente de deploy (desenvolvimento, staging, produção). No React, usamos variáveis prefixadas com `REACT_APP_` que são injetadas em tempo de build.

Exemplo:
```
REACT_APP_API_URL=https://api.exemplo.com
REACT_APP_AMBIENTE=producao
```

Mas essas variáveis não podem chegar ao GitHub, devem ficar apenas no ambiente de deploy, e uma cópia pública deve ir ao GitHub em `.env.example`. Para impedir da `.env` chegar ao GitHub, adicione ao `.gitignore`

## Branches e Ambientes

O Amplify nos permite publicar código de diferentes branches em diferentes ambientes, possibilitando variáveis diferentes para cada branch.

Padrão comum de branches para ambiente:
- `main` → Produção (deploy automático)
- `staging` → Ambiente de teste (preview antes de ir para prod)
- `develop` → Desenvolvimento (validação contínua)

Vamos usar apenas 2: staging e main.

# Passo a passo:

Se quiser usar nosso exemplo, clone o repositório fornecido como exemplo neste curso.

- Faça push do código no GitHub na branch main. Acesse a AWS no Amplify:

- Clique em criar um novo app

- Selecione a opção "Código do GitHub".

- Sincronize seu perfil dando permissões à conta AWS

- Selecione o repositório e a branch main.


Para configurar variáveis de ambiente:

Busque por **Environment variables** na aba de build settings. Valores sensíveis (tokens, chaves de API) devem usar **Secrets Manager** da AWS, não variáveis simples, mas aqui vamos manter o foco em variáveis um pouco mais simples, apenas via Amplify.

Para adicionar mais uma branch e ambiente, no nosso caso `staging`:

Na tela inicial do app, busque **Connected branches**, que lista branches conectadas para fazer deploy automático em seu próprio ambiente, terá apenas main. Adicione a branch `staging` clicando em **Connect branch** e selecionando `staging` do seu repositório GitHub.

Configure variáveis específicas para staging em **Environment variables** da branch staging, como uma URL de API de teste diferente da produção.

Pronto! Agora ambas as branches (main e staging) farão deploy automático em seus próprios ambientes isolados quando houver push.